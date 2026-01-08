# ADR-003: IAM Role Hierarchy Design #

## Status ##

Accepted

## Context ##

The COOL multi-account infrastructure requires a robust identity and access
management strategy. With multiple AWS accounts serving different purposes, we
needed a way to manage access that provides centralized identity management to
simplify user lifecycle, enables cross-account access without credential
sharing, implements the principle of least privilege, supports audit and
compliance requirements, and scales with organizational growth.

AWS IAM roles with trust relationships provide a mechanism for cross-account
access that meets these requirements. The challenge was designing a role
hierarchy that balances security with operational efficiency.

## Decision ##

We decided to implement a centralized identity model with a hierarchical role
structure. All human users are created in the Users account and access other
accounts through IAM role assumption.

### Role Categories ###

The role hierarchy consists of three categories:

#### 1. Identity Roles (Users Account) ####

- **God-like Users**: IAM users in the `gods` group with the
  `AssumeAnyRoleAnywhere` policy. These users can assume any role that trusts
  the Users account.

- **Self-Managed Credentials Policies**: Policies allowing users to manage their
  own credentials and MFA devices.

#### 2. Provisioning Roles (All Accounts) ####

- **ProvisionAccount**: Present in every account, this role provides sufficient
  permissions to provision AWS resources. Created by the
  `cisagov/provisionaccount-role-tf-module` module with a trust relationship to
  the Users account.

#### 3. Specialized Roles (Account-Specific) ####

Each account may have additional roles for specific purposes:

| Account | Role | Purpose |
|---------|------|---------|
| Terraform | AccessTerraformBackend | Access state backend |
| Terraform | ReadTerraformState | Read-only state access |
| Terraform | WriteLambdaBucket | Write Lambda packages |
| Master | AdministerSSO | Manage AWS SSO |
| Master | ControlTowerAdmin | Provision accounts |
| Master | OrganizationsReadOnly | Read org information |
| Images | EC2AMICreate | Create encrypted AMIs |
| Images | AdministerKMSKeys | Manage KMS keys |
| DNS | ProvisionPublishEgressIP | Provision egress IP Lambda |
| Shared Services | AssessmentFindingsBucketWrite | Write findings |

### Trust Relationship Model ###

All roles that need to be assumed by human users trust the Users account:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::USERS_ACCOUNT_ID:root"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Some roles use additional conditions such as `aws:PrincipalOrgID` for
organization-scoped access.

### Role Naming Conventions ###

- Provisioning roles: `ProvisionAccount`, `Provision{Resource}`
- Administrative roles: `Administer{Service}`
- Read-only roles: `{Resource}ReadOnly`
- Functional roles: `{Action}{Resource}` (e.g., `EC2AMICreate`)

### Alternatives Considered ###

1. **IAM Users in Each Account**: Rejected due to credential management
   complexity and lack of centralized control.

1. **AWS SSO Only**: Rejected as it doesn't provide the granularity needed for
   programmatic access and Terraform operations.

1. **Federated Identity (SAML/OIDC)**: Considered for future enhancement but not
   implemented initially due to complexity.

1. **Service Control Policies Only**: Rejected as SCPs are preventive controls
   and don't provide the access enablement needed.

## Consequences ##

### Positive ###

- Centralized identity management simplifies user lifecycle
- Clear separation between identity and resource accounts
- Principle of least privilege through role-specific permissions
- Comprehensive audit trail through CloudTrail
- Scalable model that works with additional accounts
- No credential sharing between accounts
- MFA can be enforced at the Users account level

### Negative ###

- God-like users have broad access, increasing blast radius if compromised
- Role assumption adds complexity to AWS CLI configuration
- Trust relationships must be carefully managed
- Bootstrapping requires temporary use of SSO admin credentials
- Users must understand role assumption workflow

### Neutral ###

- Requires consistent role naming across accounts
- AWS CLI profiles must be configured for each role
- Role session names should be used for audit purposes
- Session duration limits apply to assumed roles

## References ##

- [AWS IAM Roles Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [AWS Cross-Account Access](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)
- [SECURITY.md](../../SECURITY.md)
- [ADR-001: Multi-Account Structure](ADR-001-multi-account-structure.md)
