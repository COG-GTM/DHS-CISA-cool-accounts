# ADR-002: Terraform State Management #

## Status ##

Accepted

## Context ##

Terraform requires state to map real-world resources to configuration, track
metadata, and improve performance for large infrastructures. The default local
state storage is unsuitable for team environments because it cannot be shared,
lacks locking mechanisms, and is prone to loss or corruption.

For the COOL multi-account infrastructure, we needed a state management solution
that supports multiple team members working concurrently, provides state locking
to prevent conflicts, enables state sharing across accounts, maintains security
of potentially sensitive state data, and supports multiple environments
(workspaces).

## Decision ##

We decided to implement a centralized Terraform state backend using S3 for state
storage and DynamoDB for state locking, hosted in a dedicated Terraform account.

### Implementation Details ###

The Terraform account contains the following resources for state management:

- **S3 Bucket (`state_bucket`)**: Stores Terraform state files for all COOL
  accounts. The bucket is configured with versioning enabled for state history
  and recovery, server-side encryption for data protection, public access
  blocked, and bucket policy restricting access to organization accounts.

- **DynamoDB Table (`state_lock_table`)**: Provides distributed locking to
  prevent concurrent state modifications. Configured with on-demand capacity for
  cost efficiency.

- **IAM Roles**: Two roles provide different levels of access. The
  `AccessTerraformBackend` role provides read/write access for Terraform
  operations, while the `ReadTerraformState` role provides read-only access for
  state inspection.

### State Organization ###

State is organized using Terraform workspaces, with each environment (dev,
staging, production) having its own workspace. State files are stored with the
pattern `env:/{workspace}/{account}/terraform.tfstate`.

### Backend Configuration ###

Each account directory uses a backend configuration file (`*.tfconfig`) to
specify the state bucket:

```hcl
bucket = "my-terraform-state-bucket"
```

The backend is configured in `backend.tf`:

```hcl
terraform {
  backend "s3" {
    encrypt        = true
    key            = "cool-accounts/{account}/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-state-lock"
  }
}
```

### Alternatives Considered ###

1. **Local State**: Rejected due to inability to share state and lack of
   locking.

1. **Terraform Cloud/Enterprise**: Rejected due to external dependency and
   potential data sovereignty concerns.

1. **State Per Account**: Rejected as it would complicate cross-account resource
   references and increase management overhead.

1. **GitOps with State in Git**: Rejected due to security concerns with storing
   potentially sensitive state in version control.

## Consequences ##

### Positive ###

- Centralized state enables team collaboration
- DynamoDB locking prevents concurrent modification conflicts
- S3 versioning provides state history and recovery options
- Encryption protects sensitive data in state
- Single source of truth for infrastructure state
- Workspace support enables environment isolation
- IAM roles provide granular access control

### Negative ###

- Terraform account becomes a critical dependency
- Bootstrapping requires special handling (local state first, then migration)
- Cross-account IAM configuration required for state access
- State bucket outage would block all Terraform operations
- Potential for state file growth over time

### Neutral ###

- Requires consistent backend configuration across all accounts
- Team members need appropriate IAM permissions to access state
- State locking may occasionally require manual intervention if locks become
  stale

## References ##

- [Terraform S3 Backend Documentation](https://www.terraform.io/language/settings/backends/s3)
- [AWS S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [ADR-001: Multi-Account Structure](ADR-001-multi-account-structure.md)
- [BOOTSTRAPPING.md](../../BOOTSTRAPPING.md)
