# Backup and Recovery Procedures #

This document describes backup and recovery procedures for the COOL accounts
infrastructure. It covers Terraform state backup, resource recovery, and
disaster recovery planning.

## Overview ##

The COOL infrastructure relies on several critical components that require
backup and recovery planning including Terraform state files, IAM
configurations, KMS keys, and Lambda deployment packages.

## Terraform State Backup ##

Terraform state is the most critical data for infrastructure recovery. The state
is stored in S3 with versioning enabled, providing automatic backup
capabilities.

### S3 Versioning ###

The state bucket is configured with versioning enabled:

```hcl
resource "aws_s3_bucket_versioning" "state_bucket" {
  bucket = aws_s3_bucket.state_bucket.id
  versioning_configuration {
    status = "Enabled"
  }
}
```

### Recovering Previous State Version ###

To recover a previous version of Terraform state:

1. **List Available Versions**

   ```console
   aws s3api list-object-versions \
     --bucket <state-bucket-name> \
     --prefix "env:/<workspace>/<account>/terraform.tfstate"
   ```

1. **Download Specific Version**

   ```console
   aws s3api get-object \
     --bucket <state-bucket-name> \
     --key "env:/<workspace>/<account>/terraform.tfstate" \
     --version-id <version-id> \
     terraform.tfstate.backup
   ```

1. **Review the State**

   ```console
   terraform show terraform.tfstate.backup
   ```

1. **Restore if Needed**

   ```console
   # Upload the backup as the current state
   aws s3 cp terraform.tfstate.backup \
     s3://<state-bucket-name>/env:/<workspace>/<account>/terraform.tfstate
   ```

### State Backup Best Practices ###

- Enable S3 versioning (already configured)
- Configure lifecycle rules to retain versions for compliance period
- Periodically export state to separate backup location
- Test state recovery procedures regularly

## IAM Configuration Backup ##

IAM configurations are defined in Terraform and can be recovered by re-applying
Terraform. However, some elements require special consideration.

### IAM User Credentials ###

IAM user access keys and passwords are not stored in Terraform state. Recovery
procedures include creating new access keys via AWS Console, distributing new
credentials securely, and updating local AWS CLI configurations.

### MFA Devices ###

MFA device configurations are user-specific and must be re-enrolled after
recovery. Maintain a secure process for MFA re-enrollment.

### IAM Backup Procedure ###

1. **Export IAM Configuration**

   ```console
   # List all users
   aws iam list-users > iam-users-backup.json

   # List all groups
   aws iam list-groups > iam-groups-backup.json

   # List all policies
   aws iam list-policies --scope Local > iam-policies-backup.json
   ```

1. **Store Backups Securely**
   - Encrypt backup files
   - Store in secure, separate location
   - Maintain access controls

## KMS Key Recovery ##

KMS keys in the Images account are critical for AMI encryption. Key recovery
depends on key configuration.

### Key Backup Considerations ###

- KMS keys cannot be exported from AWS
- Key material can be imported if using BYOK (Bring Your Own Key)
- Key policies and aliases can be recreated from Terraform

### KMS Recovery Procedure ###

If a KMS key is deleted (pending deletion period):

1. **Cancel Key Deletion** (if within pending period)

   ```console
   aws kms cancel-key-deletion --key-id <key-id>
   ```

1. **Re-enable the Key**

   ```console
   aws kms enable-key --key-id <key-id>
   ```

If a KMS key is permanently deleted:

1. Create a new KMS key via Terraform
1. Update key policy to match previous configuration
1. Re-encrypt any AMIs that used the old key
1. Update references to the key alias

## Lambda Deployment Package Recovery ##

Lambda deployment packages are stored in the Terraform account's Lambda bucket.

### Lambda Backup Procedure ###

1. **Enable S3 Versioning** (already configured)

   ```hcl
   resource "aws_s3_bucket_versioning" "lambda_bucket" {
     bucket = aws_s3_bucket.lambda_bucket.id
     versioning_configuration {
       status = "Enabled"
     }
   }
   ```

1. **Maintain Source Code**
   - Keep Lambda source code in version control
   - Document build procedures
   - Store build artifacts in CI/CD system

### Lambda Recovery Procedure ###

1. **From S3 Versioning**

   ```console
   aws s3api list-object-versions \
     --bucket <lambda-bucket-name> \
     --prefix "disable_inactive_iam_users.zip"

   aws s3api get-object \
     --bucket <lambda-bucket-name> \
     --key "disable_inactive_iam_users.zip" \
     --version-id <version-id> \
     lambda-backup.zip
   ```

1. **From Source Code**
   - Clone the Lambda repository
   - Follow build instructions
   - Upload new package to S3

## Disaster Recovery Scenarios ##

### Scenario: Terraform Account Unavailable ###

**Impact**: Cannot access Terraform state, blocking all infrastructure changes.

**Recovery Steps**:

1. Assess the cause of unavailability
1. If S3 bucket is deleted, restore from cross-region replica (if configured)
1. If account is compromised, follow security incident procedures
1. If temporary outage, wait for AWS to resolve

**Prevention**:

- Enable S3 cross-region replication for state bucket
- Maintain offline state backups
- Document manual recovery procedures

### Scenario: Users Account Compromised ###

**Impact**: All IAM users potentially compromised, cross-account access at risk.

**Recovery Steps**:

1. Disable all IAM users immediately
1. Rotate all access keys
1. Review CloudTrail for unauthorized activity
1. Re-provision users from Terraform
1. Distribute new credentials securely
1. Re-enroll MFA devices

**Prevention**:

- Enforce MFA for all users
- Monitor for suspicious activity
- Regular access reviews
- Implement break-glass procedures

### Scenario: State File Corruption ###

**Impact**: Terraform cannot manage infrastructure correctly.

**Recovery Steps**:

1. Identify the corrupted state file
1. Restore from S3 versioning
1. If no valid version, rebuild state using `terraform import`
1. Verify state matches actual infrastructure

**Prevention**:

- Enable state locking (already configured)
- Use CI/CD pipelines to prevent concurrent modifications
- Regular state validation

### Scenario: Accidental Resource Deletion ###

**Impact**: Critical resources deleted, service disruption.

**Recovery Steps**:

1. Identify deleted resources from CloudTrail
1. Re-apply Terraform to recreate resources
1. Restore data from backups if applicable
1. Verify service restoration

**Prevention**:

- Enable deletion protection where available
- Use `prevent_destroy` lifecycle rule for critical resources
- Implement change management processes

## Recovery Testing ##

Regular testing of recovery procedures is essential.

### Testing Schedule ###

| Procedure | Frequency | Last Tested |
|-----------|-----------|-------------|
| State recovery from S3 versioning | Quarterly | |
| IAM user credential rotation | Monthly | |
| Lambda package rebuild | Quarterly | |
| Full disaster recovery drill | Annually | |

### Testing Procedure ###

1. **Plan the Test**
   - Define scope and objectives
   - Identify resources to test
   - Schedule during low-impact period

1. **Execute the Test**
   - Follow documented recovery procedures
   - Document any deviations or issues
   - Measure recovery time

1. **Review Results**
   - Compare against recovery objectives
   - Identify improvements needed
   - Update documentation

## Recovery Time Objectives ##

| Component | RTO | RPO |
|-----------|-----|-----|
| Terraform State | 1 hour | 0 (versioned) |
| IAM Users | 4 hours | 24 hours |
| KMS Keys | 4 hours | N/A |
| Lambda Functions | 2 hours | 0 (versioned) |

**RTO**: Recovery Time Objective - maximum acceptable downtime

**RPO**: Recovery Point Objective - maximum acceptable data loss

## Contributing ##

We welcome contributions! Please see [`CONTRIBUTING.md`](../../CONTRIBUTING.md)
for details.
