# ADR-004: Provider Configuration Patterns #

## Status ##

Accepted

## Context ##

Terraform requires provider configuration to interact with AWS services. In a
multi-account environment, provider configuration becomes more complex because
different resources may need to be provisioned in different accounts, some
operations require cross-account access, bootstrapping requires different
credentials than normal operations, and multiple AWS regions may be involved.

We needed a provider configuration pattern that supports both bootstrapping
(using SSO admin credentials) and normal operations (using IAM role assumption),
enables cross-account resource access where needed, is consistent across all
account directories, and is secure and follows AWS best practices.

## Decision ##

We decided to implement a provider configuration pattern using AWS CLI profiles
with role assumption, with special handling for bootstrapping scenarios.

### Standard Provider Configuration ###

Each account directory contains a `providers.tf` file with the following
pattern:

```hcl
provider "aws" {
  profile = "cool-{account}-provisionaccount"
  # profile = "cool-{account}-account-admin"
  region  = var.aws_region
}

provider "aws" {
  alias   = "organizationsreadonly"
  profile = "cool-master-organizationsreadonly"
  # profile = "cool-master-account-admin"
  region  = var.aws_region
}
```

The commented lines are used during bootstrapping and then reverted.

### Profile Naming Convention ###

AWS CLI profiles follow a consistent naming pattern:

- **Provisioning profiles**: `cool-{account}-provisionaccount`
- **Admin profiles (bootstrapping)**: `cool-{account}-account-admin`
- **Specialized profiles**: `cool-{account}-{role}` (e.g.,
  `cool-terraform-backend`)

### Profile Configuration ###

Profiles are configured in `~/.aws/config` using role assumption:

```ini
[profile cool-audit-provisionaccount]
role_arn = arn:aws:iam::111111111111:role/ProvisionAccount
role_session_name = terraform.session
source_profile = cool-user-base-profile
```

The `source_profile` references a profile with IAM user credentials from the
Users account.

### Cross-Account Provider Aliases ###

When resources in one account need to reference resources in another account,
provider aliases are used:

```hcl
provider "aws" {
  alias   = "organizationsreadonly"
  profile = "cool-master-organizationsreadonly"
  region  = var.aws_region
}

data "aws_organizations_organization" "cool" {
  provider = aws.organizationsreadonly
}
```

### Backend Provider Configuration ###

The backend configuration in `backend.tf` also uses profiles:

```hcl
terraform {
  backend "s3" {
    profile        = "cool-terraform-backend"
    # profile      = "cool-terraform-account-admin"
    encrypt        = true
    bucket         = "terraform-state-bucket"
    key            = "cool-accounts/{account}/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-state-lock"
  }
}
```

### Bootstrapping Pattern ###

During bootstrapping, the provider configuration is temporarily modified:

1. Comment out the provisionaccount profile line
1. Uncomment the account-admin profile line
1. Apply Terraform with SSO admin credentials
1. Revert the changes after the ProvisionAccount role is created

### Alternatives Considered ###

1. **Hardcoded Credentials**: Rejected due to security concerns and lack of
   rotation support.

1. **Environment Variables**: Rejected as it doesn't support multiple profiles
   for cross-account access.

1. **Instance Profiles**: Not applicable for local development; may be used for
   CI/CD in the future.

1. **AWS SSO Profiles**: Considered for future enhancement but requires
   additional tooling integration.

## Consequences ##

### Positive ###

- Consistent pattern across all account directories
- Clear separation between bootstrapping and normal operations
- Supports cross-account access through provider aliases
- No credentials stored in code
- Role assumption provides temporary credentials
- Profile names are self-documenting
- Easy to audit which roles are being used

### Negative ###

- Requires manual profile configuration in `~/.aws/config`
- Bootstrapping requires manual editing of provider files
- Profile configuration can be error-prone
- SSO credential refresh may interrupt long-running operations
- Multiple profiles to manage and maintain

### Neutral ###

- Team members must understand the profile naming convention
- Documentation must clearly explain the bootstrapping process
- CI/CD pipelines may need different authentication mechanisms
- Profile configuration is user-specific (not version controlled)

## References ##

- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [AWS CLI Named Profiles](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html)
- [AWS IAM Role Assumption](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-cli.html)
- [BOOTSTRAPPING.md](../../BOOTSTRAPPING.md)
- [ADR-003: IAM Role Hierarchy Design](ADR-003-iam-role-hierarchy.md)
