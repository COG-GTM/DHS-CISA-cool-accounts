# Variable Documentation Guide #

This document provides comprehensive guidance on Terraform variables used across
the COOL accounts infrastructure. It includes usage examples, security
implications, and best practices for variable configuration.

## Table of Contents ##

- [Overview](#overview)
- [Common Variables](#common-variables)
- [Account-Specific Variables](#account-specific-variables)
- [Security-Sensitive Variables](#security-sensitive-variables)
- [Environment-Specific Examples](#environment-specific-examples)
- [Variable Validation](#variable-validation)

## Overview ##

Variables in the COOL accounts infrastructure are defined in `variables.tf`
files within each account directory. Most variables have sensible defaults, but
some require explicit configuration in `*.tfvars` files.

### Variable File Structure ###

Each account directory typically contains:

- `variables.tf`: Variable definitions with types, descriptions, and defaults
- `dev.tfvars`: Development environment variable values
- `staging.tfvars`: Staging environment variable values (if applicable)
- `prod.tfvars`: Production environment variable values (if applicable)

### Variable Naming Conventions ###

Variables follow these naming conventions:

- Use snake_case for all variable names
- Prefix role-related variables with the role name (e.g.,
  `provisionaccount_role_name`)
- Prefix policy-related variables with the policy name (e.g.,
  `read_lambda_bucket_policy_name`)
- Use `_description` suffix for description variables
- Use `_name` suffix for name variables

## Common Variables ##

These variables are used across multiple accounts:

### aws_region ###

```hcl
variable "aws_region" {
  type        = string
  description = "The AWS region where non-global resources are provisioned."
  default     = "us-east-1"
}
```

**Usage Example**:

```hcl
aws_region = "us-east-1"
```

**Security Implications**: Region selection affects data residency and
compliance. Ensure the selected region meets organizational and regulatory
requirements.

### tags ###

```hcl
variable "tags" {
  type        = map(string)
  description = "Tags to apply to all AWS resources created."
  default     = {}
}
```

**Usage Example**:

```hcl
tags = {
  Team        = "VM Fusion - Development"
  Application = "COOL - Audit Account"
  Workspace   = "dev"
  Environment = "Development"
  CostCenter  = "12345"
}
```

**Security Implications**: Tags can contain sensitive information. Avoid
including secrets, credentials, or PII in tag values. Tags are visible in AWS
Console and API responses.

### provisionaccount_role_name ###

```hcl
variable "provisionaccount_role_name" {
  type        = string
  description = "The name for the IAM role that allows provisioning."
  default     = "ProvisionAccount"
}
```

**Usage Example**:

```hcl
provisionaccount_role_name = "ProvisionAccount"
```

**Security Implications**: This role has broad permissions. Changing the name
requires updating AWS CLI profiles and trust relationships.

### lambda_bucket_name ###

```hcl
variable "lambda_bucket_name" {
  type        = string
  description = "The S3 bucket containing Lambda deployment packages."
}
```

**Usage Example**:

```hcl
lambda_bucket_name = "cool-lambda-deployments-dev"
```

**Security Implications**: This bucket contains executable code. Ensure
appropriate access controls and versioning are enabled.

### lambda_key ###

```hcl
variable "lambda_key" {
  type        = string
  description = "The S3 key for the Lambda deployment package."
}
```

**Usage Example**:

```hcl
lambda_key = "disable_inactive_iam_users.zip"
```

**Security Implications**: Ensure the Lambda package is from a trusted source
and has been security reviewed.

## Account-Specific Variables ##

### Terraform Account ###

#### state_bucket_name ####

```hcl
variable "state_bucket_name" {
  type        = string
  description = "The name for the S3 bucket storing Terraform state."
}
```

**Usage Example**:

```hcl
state_bucket_name = "cool-terraform-state-dev"
```

**Security Implications**: This bucket contains sensitive infrastructure state.
Ensure encryption, versioning, and strict access controls.

**Validation Rules**:

- Must be globally unique
- Must comply with S3 bucket naming rules
- Should include environment identifier

#### state_table_name ####

```hcl
variable "state_table_name" {
  type        = string
  description = "The name for the DynamoDB table used for state locking."
  default     = "terraform-state-lock"
}
```

**Usage Example**:

```hcl
state_table_name = "terraform-state-lock"
```

**Security Implications**: This table controls access to state modifications.
Ensure appropriate IAM policies.

### Users Account ###

#### godlike_usernames ####

```hcl
variable "godlike_usernames" {
  type        = list(string)
  description = "Usernames for god-like accounts with elevated privileges."
}
```

**Usage Example**:

```hcl
godlike_usernames = [
  "firstname.lastname",
  "another.user",
]
```

**Security Implications**: These users have broad access across all accounts.
Limit this list to essential personnel only. Regular access reviews are
critical.

**Validation Rules**:

- Use firstname.lastname format
- Minimum one user required
- Each username must be unique

#### Password Policy Variables ####

```hcl
variable "password_policy_minimum_password_length" {
  type        = number
  description = "Minimum required password length."
  default     = 12
}

variable "password_policy_require_lowercase_characters" {
  type        = bool
  description = "Require lowercase letters in passwords."
  default     = true
}

variable "password_policy_require_uppercase_characters" {
  type        = bool
  description = "Require uppercase letters in passwords."
  default     = true
}

variable "password_policy_require_numbers" {
  type        = bool
  description = "Require numbers in passwords."
  default     = true
}

variable "password_policy_require_symbols" {
  type        = bool
  description = "Require special characters in passwords."
  default     = true
}
```

**Usage Example**:

```hcl
password_policy_minimum_password_length       = 14
password_policy_require_lowercase_characters  = true
password_policy_require_uppercase_characters  = true
password_policy_require_numbers               = true
password_policy_require_symbols               = true
```

**Security Implications**: Password policy affects account security. Ensure
settings meet compliance requirements (e.g., NIST 800-63B).

### Images Account ###

#### extraorg_account_ids ####

```hcl
variable "extraorg_account_ids" {
  type        = list(string)
  description = "AWS account IDs outside the organization needing AMI access."
  default     = []
}
```

**Usage Example**:

```hcl
extraorg_account_ids = [
  "123456789012",
  "234567890123",
]
```

**Security Implications**: These accounts gain access to encrypted AMIs. Only
add trusted accounts. Document the business justification for each entry.

#### ami_kms_key_alias ####

```hcl
variable "ami_kms_key_alias" {
  type        = string
  description = "Alias for the KMS key used to encrypt AMIs."
  default     = "cool-amis"
}
```

**Usage Example**:

```hcl
ami_kms_key_alias = "cool-amis"
```

**Security Implications**: This key encrypts all AMIs. Key policy changes affect
AMI accessibility across accounts.

## Security-Sensitive Variables ##

The following variables have significant security implications:

| Variable | Account | Risk Level | Consideration |
|----------|---------|------------|---------------|
| `godlike_usernames` | Users | High | Controls privileged access |
| `extraorg_account_ids` | Images | High | Grants cross-org access |
| `state_bucket_name` | Terraform | High | Contains infrastructure state |
| `lambda_bucket_name` | Terraform | Medium | Contains executable code |
| `password_policy_*` | Users | Medium | Affects authentication security |

### Best Practices for Sensitive Variables ###

1. **Review Changes**: All changes to sensitive variables should be reviewed by
   security team
1. **Document Justification**: Document why each value is set, especially for
   access grants
1. **Regular Audits**: Periodically review sensitive variable values
1. **Version Control**: Track all changes through version control
1. **Least Privilege**: Use the most restrictive values that meet requirements

## Environment-Specific Examples ##

### Development Environment ###

```hcl
# dev.tfvars - Terraform Account
state_bucket_name  = "cool-terraform-state-dev"
lambda_bucket_name = "cool-lambda-deployments-dev"
lambda_key         = "disable_inactive_iam_users.zip"

tags = {
  Team        = "VM Fusion - Development"
  Application = "COOL - Terraform Account"
  Workspace   = "dev"
  Environment = "Development"
}
```

```hcl
# dev.tfvars - Users Account
godlike_usernames = [
  "dev.admin",
]

lambda_bucket_name = "cool-lambda-deployments-dev"
lambda_key         = "disable_inactive_iam_users.zip"

tags = {
  Team        = "VM Fusion - Development"
  Application = "COOL - Users Account"
  Workspace   = "dev"
  Environment = "Development"
}
```

### Production Environment ###

```hcl
# prod.tfvars - Terraform Account
state_bucket_name  = "cool-terraform-state-prod"
lambda_bucket_name = "cool-lambda-deployments-prod"
lambda_key         = "disable_inactive_iam_users.zip"

tags = {
  Team        = "VM Fusion - Production"
  Application = "COOL - Terraform Account"
  Workspace   = "prod"
  Environment = "Production"
}
```

```hcl
# prod.tfvars - Users Account
godlike_usernames = [
  "prod.admin1",
  "prod.admin2",
]

# Stricter password policy for production
password_policy_minimum_password_length = 14

lambda_bucket_name = "cool-lambda-deployments-prod"
lambda_key         = "disable_inactive_iam_users.zip"

tags = {
  Team        = "VM Fusion - Production"
  Application = "COOL - Users Account"
  Workspace   = "prod"
  Environment = "Production"
}
```

## Variable Validation ##

Terraform supports variable validation blocks to enforce constraints:

### Example Validation Rules ###

```hcl
variable "aws_region" {
  type        = string
  description = "AWS region for resource provisioning."
  default     = "us-east-1"

  validation {
    condition     = can(regex("^us-", var.aws_region))
    error_message = "Region must be in the US for compliance."
  }
}

variable "password_policy_minimum_password_length" {
  type        = number
  description = "Minimum password length."
  default     = 12

  validation {
    condition     = var.password_policy_minimum_password_length >= 12
    error_message = "Password length must be at least 12 characters."
  }
}

variable "godlike_usernames" {
  type        = list(string)
  description = "God-like user accounts."

  validation {
    condition     = length(var.godlike_usernames) > 0
    error_message = "At least one god-like user must be specified."
  }

  validation {
    condition = alltrue([
      for username in var.godlike_usernames :
      can(regex("^[a-z]+\\.[a-z]+$", username))
    ])
    error_message = "Usernames must be in firstname.lastname format."
  }
}
```

### Implementing Validation ###

When adding validation to existing variables:

1. Identify constraints that should be enforced
1. Add validation blocks to `variables.tf`
1. Test with valid and invalid values
1. Update documentation to reflect constraints
1. Submit changes via pull request

## Contributing ##

We welcome contributions! Please see [`CONTRIBUTING.md`](../CONTRIBUTING.md) for
details.

## License ##

This project is in the worldwide [public domain](../LICENSE).
