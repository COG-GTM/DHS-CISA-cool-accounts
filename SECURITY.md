# Security Documentation #

This document provides comprehensive security guidance for the COOL (CISA
Operational Landscape) accounts infrastructure. It covers the security model,
access patterns, and best practices for maintaining a secure multi-account AWS
environment.

## Table of Contents ##

- [Identity and Access Management](#identity-and-access-management)
- [God-like Users](#god-like-users)
- [IAM Role Trust Relationships](#iam-role-trust-relationships)
- [Password Policy](#password-policy)
- [Cross-Account Access Patterns](#cross-account-access-patterns)
- [Security Review Checklist](#security-review-checklist)
- [Incident Response](#incident-response)

## Identity and Access Management ##

The COOL infrastructure implements a centralized identity management model where
all human users are created in the Users account and access other accounts
through IAM role assumption. This design provides several security benefits
including centralized credential management, consistent access policies, and
comprehensive audit trails through CloudTrail.

### Key Principles ###

- All human users exist only in the Users account
- Access to other accounts is granted through IAM role assumption
- Multi-factor authentication (MFA) is required for sensitive operations
- Inactive users are automatically disabled via Lambda function
- User and group modifications trigger SNS alerts for audit purposes

## God-like Users ##

God-like users are IAM users in the Users account with elevated privileges that
allow them to assume any role in any account that has a trust relationship with
the Users account. These users are defined in the `godlike_usernames` variable
and are members of the `gods` IAM group.

### Capabilities ###

God-like users have the following capabilities:

- Access to the Terraform state backend (S3 bucket and DynamoDB table)
- IAM administrator privileges in the Users account
- Ability to assume any role that trusts the Users account
- Self-managed credentials including MFA device management

### Security Implications ###

The god-like user model provides broad access across the organization. This
design requires careful consideration of the following security implications:

- **Blast Radius**: Compromise of a god-like user's credentials could affect all
  accounts in the organization
- **Audit Requirements**: All actions by god-like users should be logged and
  monitored via CloudTrail
- **Access Reviews**: Regular reviews of the `godlike_usernames` list should be
  conducted to ensure only authorized personnel have elevated access

### Rotation Procedures ###

God-like user credentials should be rotated regularly following these
procedures:

1. **Access Key Rotation**: Rotate IAM access keys at least every 90 days
   - Create a new access key in the AWS Console or via CLI
   - Update local AWS credentials configuration
   - Test access to ensure the new key works
   - Disable the old access key
   - After confirming no issues, delete the old access key

1. **MFA Device Rotation**: Rotate MFA devices when:
   - A device is lost or compromised
   - An employee leaves the organization
   - As part of regular security hygiene (annually recommended)

1. **User Offboarding**: When a god-like user leaves the organization:
   - Immediately disable all access keys
   - Remove the user from the `godlike_usernames` variable
   - Apply Terraform changes to remove the user
   - Review CloudTrail logs for any suspicious activity
   - Rotate any shared secrets the user may have had access to

### Adding New God-like Users ###

To add a new god-like user:

1. Add the username to the `godlike_usernames` variable in `users/dev.tfvars`
1. Apply the Terraform changes: `terraform apply -var-file=dev.tfvars`
1. Create an access key for the new user via the AWS Console
1. Provide the access key to the user through a secure channel
1. Ensure the user configures MFA immediately

## IAM Role Trust Relationships ##

The COOL infrastructure uses IAM role trust relationships to enable
cross-account access. This section describes the trust relationship model and
security considerations.

### Trust Relationship Model ###

Each account contains a `ProvisionAccount` role that trusts the Users account.
This role provides sufficient permissions to provision AWS resources in that
account. The trust relationship is established through the
`cisagov/provisionaccount-role-tf-module` module.

```hcl
# Example trust policy allowing Users account to assume the role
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

### Role Hierarchy ###

The following roles exist across the COOL accounts:

| Account | Role | Purpose |
|---------|------|---------|
| All | ProvisionAccount | Provision AWS resources in the account |
| Terraform | AccessTerraformBackend | Access Terraform state backend |
| Terraform | ReadTerraformState | Read-only access to Terraform state |
| Terraform | WriteLambdaBucket | Write Lambda deployment packages |
| Master | AdministerSSO | Manage AWS Single Sign-On |
| Master | ControlTowerAdmin | Provision accounts via Control Tower |
| Master | OrganizationsReadOnly | Read-only access to Organizations |
| Images | EC2AMICreate | Create encrypted AMIs |
| Images | AdministerKMSKeys | Manage KMS keys for AMI encryption |
| DNS | ProvisionPublishEgressIP | Provision egress IP Lambda resources |
| Shared Services | AssessmentFindingsBucketWrite | Write assessment findings |

### Security Best Practices ###

- **Principle of Least Privilege**: Each role should have only the permissions
  necessary for its intended purpose
- **Role Session Names**: Use descriptive role session names to aid in audit
  trail analysis
- **External ID**: Consider using external IDs for roles assumed by third
  parties
- **Session Duration**: Configure appropriate session durations based on use
  case requirements

## Password Policy ##

The Users account enforces a password policy for IAM users. This policy is
configured through Terraform variables and ensures passwords meet security
requirements.

### Current Policy Settings ###

| Setting | Value | Description |
|---------|-------|-------------|
| `password_policy_minimum_password_length` | 12 | Minimum password length |
| `password_policy_require_lowercase_characters` | true | Require lowercase letters |
| `password_policy_require_uppercase_characters` | true | Require uppercase letters |
| `password_policy_require_numbers` | true | Require numeric characters |
| `password_policy_require_symbols` | true | Require special characters |
| `password_policy_allow_users_to_change_password` | true | Allow self-service password changes |

### Rationale ###

The password policy is designed to meet common security standards and compliance
requirements:

- **Length**: 12 characters provides adequate entropy against brute-force
  attacks
- **Complexity**: Requiring multiple character types increases password strength
- **Self-Service**: Allowing users to change their own passwords reduces
  administrative burden while maintaining security

### Recommendations ###

- Enable MFA for all users in addition to strong passwords
- Consider implementing password expiration policies
- Use AWS Secrets Manager or similar tools for programmatic credential storage
- Regularly audit password policy compliance

## Cross-Account Access Patterns ##

The COOL infrastructure implements several cross-account access patterns to
enable secure resource sharing and management.

### Terraform State Access ###

All accounts access the shared Terraform state backend in the Terraform account
through the `AccessTerraformBackend` role. This pattern ensures:

- Centralized state management
- Consistent locking via DynamoDB
- Audit trail of state access

### Lambda Deployment Packages ###

Lambda deployment packages are stored in the Terraform account and accessed by
other accounts through the `LambdaBucketReadOnly` policy. This pattern:

- Centralizes Lambda code management
- Ensures consistent Lambda versions across accounts
- Simplifies deployment workflows

### AMI Sharing ###

The Images account creates encrypted AMIs that can be used by other accounts.
The KMS key policy grants decrypt permissions to:

- All accounts in the organization (via `aws:PrincipalOrgID` condition)
- Specific external accounts listed in `extraorg_account_ids`

### Assessment Findings ###

Assessment accounts write findings to the Shared Services account through the
`AssessmentFindingsBucketWrite` role. This pattern:

- Centralizes assessment data
- Enables cross-account analysis
- Maintains separation of duties

### Organizations Read Access ###

All accounts can read AWS Organizations information through the
`OrganizationsReadOnly` role in the Master account. This enables:

- Dynamic account discovery
- Organization-aware resource policies
- Consistent account identification

## Security Review Checklist ##

Use this checklist when reviewing changes to the COOL accounts infrastructure:

### IAM Changes ###

- [ ] New IAM roles follow the principle of least privilege
- [ ] Trust relationships are limited to necessary principals
- [ ] Policy conditions are used where appropriate
- [ ] No wildcard (`*`) resources unless absolutely necessary
- [ ] No inline policies (use managed policies instead)
- [ ] Role names follow naming conventions

### Network Changes ###

- [ ] Security groups follow least-privilege principles
- [ ] No unrestricted inbound access (0.0.0.0/0) unless required
- [ ] VPC flow logs are enabled
- [ ] Network ACLs are appropriately configured

### Data Protection ###

- [ ] S3 buckets have appropriate access policies
- [ ] S3 buckets block public access
- [ ] Encryption at rest is enabled for sensitive data
- [ ] KMS key policies follow least privilege

### Logging and Monitoring ###

- [ ] CloudTrail is enabled in all accounts
- [ ] CloudWatch alarms are configured for security events
- [ ] SNS notifications are set up for critical alerts

### Compliance ###

- [ ] Changes comply with organizational security policies
- [ ] Changes are documented appropriately
- [ ] Changes have been reviewed by security team (if required)

## Incident Response ##

In the event of a security incident involving the COOL infrastructure, follow
these general guidelines:

### Immediate Actions ###

1. **Contain**: Isolate affected resources to prevent further damage
1. **Assess**: Determine the scope and impact of the incident
1. **Notify**: Alert appropriate personnel and stakeholders

### Investigation ###

1. Review CloudTrail logs for suspicious activity
1. Check CloudWatch metrics for anomalies
1. Examine IAM access analyzer findings
1. Review VPC flow logs if network-related

### Recovery ###

1. Rotate compromised credentials
1. Patch or remediate vulnerabilities
1. Restore from backups if necessary
1. Document lessons learned

### Post-Incident ###

1. Conduct a post-incident review
1. Update security controls as needed
1. Improve monitoring and alerting
1. Update documentation and runbooks

## Contributing ##

We welcome contributions! Please see [`CONTRIBUTING.md`](CONTRIBUTING.md) for
details.

## License ##

This project is in the worldwide [public domain](LICENSE).

This project is in the public domain within the United States, and copyright and
related rights in the work worldwide are waived through the [CC0 1.0 Universal
public domain dedication](https://creativecommons.org/publicdomain/zero/1.0/).

All contributions to this project will be released under the CC0 dedication. By
submitting a pull request, you are agreeing to comply with this waiver of
copyright interest.
