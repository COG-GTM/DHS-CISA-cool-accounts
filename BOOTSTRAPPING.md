# Bootstrapping Guide #

This document provides comprehensive guidance for bootstrapping the COOL (CISA
Operational Landscape) accounts infrastructure. It consolidates the common
bootstrapping procedures, explains the dependency order, and provides
troubleshooting guidance.

## Table of Contents ##

- [Overview](#overview)
- [Bootstrap Dependency Diagram](#bootstrap-dependency-diagram)
- [Prerequisites](#prerequisites)
- [Account Bootstrapping Order](#account-bootstrapping-order)
- [Detailed Bootstrapping Procedures](#detailed-bootstrapping-procedures)
- [Bootstrap Verification Checklist](#bootstrap-verification-checklist)
- [Troubleshooting](#troubleshooting)

## Overview ##

Bootstrapping is the process of initially configuring each COOL account with the
necessary IAM roles and resources to enable ongoing Terraform management. This
process is required because initially there are no IAM roles that can be assumed
to build out resources in each account.

The bootstrapping process involves:

1. Using AWS SSO AWSAdministratorAccess credentials for initial access
1. Applying Terraform code to create the ProvisionAccount role
1. Configuring AWS CLI profiles to use the new role
1. Migrating to the remote Terraform backend (for Terraform and Users accounts)

## Bootstrap Dependency Diagram ##

The following diagram shows the required order for bootstrapping accounts:

```text
                    ┌─────────────────┐
                    │    Terraform    │
                    │     Account     │
                    │   (FIRST)       │
                    └────────┬────────┘
                             │
                             │ Creates S3 state bucket
                             │ and DynamoDB lock table
                             ▼
                    ┌─────────────────┐
                    │     Users       │
                    │     Account     │
                    │   (SECOND)      │
                    └────────┬────────┘
                             │
                             │ Creates IAM users and
                             │ gods group
                             ▼
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│    Master     │   │    Images     │   │     DNS       │
│    Account    │   │    Account    │   │    Account    │
└───────────────┘   └───────────────┘   └───────────────┘
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│    Audit      │   │ Shared        │   │  Log Archive  │
│    Account    │   │ Services      │   │    Account    │
└───────────────┘   └───────────────┘   └───────────────┘
        │
        ▼
┌───────────────┐
│   Dynamic     │
│   Accounts    │
│  (env0, etc.) │
└───────────────┘
```

### Dependency Explanation ###

- **Terraform Account (FIRST)**: Must be bootstrapped first because it creates
  the S3 bucket and DynamoDB table used for Terraform remote state storage by
  all other accounts.

- **Users Account (SECOND)**: Must be bootstrapped second because it creates the
  IAM users and the "gods" group that will be used to assume roles in all other
  accounts.

- **All Other Accounts**: Can be bootstrapped in any order after the Terraform
  and Users accounts are complete. These accounts use the remote backend from
  the start and rely on IAM users from the Users account.

## Prerequisites ##

Before beginning the bootstrapping process, ensure you have:

### Tools ###

- Terraform >= 1.1 installed
- AWS CLI v2 installed and configured
- Access to AWS SSO for the COOL organization
- Text editor for modifying configuration files

### AWS SSO Access ###

You will need AWSAdministratorAccess credentials from AWS SSO for each account
you are bootstrapping. These credentials are temporary and obtained from the AWS
SSO portal.

### Local Configuration ###

Create a directory structure for your AWS credentials:

```console
mkdir -p ~/.aws
touch ~/.aws/credentials
touch ~/.aws/config
```

## Account Bootstrapping Order ##

### Phase 1: Foundation Accounts ###

1. **Terraform Account** - Creates state backend infrastructure
1. **Users Account** - Creates IAM users and access policies

### Phase 2: Core Accounts ###

These can be bootstrapped in parallel after Phase 1:

- Master Account
- Images Account
- DNS Account
- Audit Account
- Shared Services Account
- Log Archive Account

### Phase 3: Dynamic Accounts ###

- Environment accounts (env0, env1, etc.)
- Assessment accounts

## Detailed Bootstrapping Procedures ##

### Common Steps for All Accounts ###

The following steps are common to bootstrapping most accounts (except Terraform
and Users which have additional requirements):

1. **Obtain SSO Credentials**: Log into AWS SSO and obtain
   AWSAdministratorAccess credentials for the target account.

1. **Configure Admin Profile**: Create an AWS profile with the SSO credentials:

   ```console
   [cool-<account>-account-admin]
   aws_access_key_id = <MY_ACCESS_KEY_ID>
   aws_secret_access_key = <MY_SECRET_ACCESS_KEY>
   aws_session_token = <MY_SESSION_TOKEN>
   ```

1. **Modify providers.tf**: Comment out the provisionaccount profile and
   uncomment the account-admin profile:

   ```hcl
   # profile = "cool-<account>-provisionaccount"
   profile = "cool-<account>-account-admin"
   ```

1. **Create Backend Configuration**: Create a `dev.tfconfig` file:

   ```hcl
   bucket = "my-dev-terraform-state-bucket"
   ```

1. **Initialize Terraform**:

   ```console
   terraform init -upgrade -backend-config=dev.tfconfig
   ```

   For additional environments, use `-reconfigure`:

   ```console
   terraform init -upgrade -backend-config=other-env.tfconfig -reconfigure
   ```

1. **Create Workspace**:

   ```console
   terraform workspace new dev
   ```

1. **Create Variables File**: Create a `dev.tfvars` file with required and
   optional variables.

1. **Apply Terraform**:

   ```console
   terraform apply -var-file=dev.tfvars
   ```

1. **Revert providers.tf**: Uncomment the provisionaccount profile and comment
   out the account-admin profile.

1. **Configure ProvisionAccount Profile**: Create a profile for the new role:

   ```ini
   [cool-<account>-provisionaccount]
   role_arn = arn:aws:iam::<ACCOUNT_ID>:role/ProvisionAccount
   role_session_name = your.session.name
   source_profile = cool-user-base-profile
   ```

1. **Final Apply**:

   ```console
   terraform apply -var-file=dev.tfvars
   ```

### Terraform Account (Special Procedure) ###

The Terraform account requires additional steps because it hosts the state
backend:

1. **Comment out backend.tf**: Initially, use local state by commenting out all
   content in `backend.tf`.

1. **Configure Multiple Admin Profiles**: You need admin profiles for both
   Terraform and Master accounts.

1. **Initial Apply with Local State**:

   ```console
   terraform init -upgrade
   terraform workspace new dev
   terraform apply -var-file=dev.tfvars
   ```

1. **Upload Lambda Package**: The apply will fail until you upload the
   disable-inactive-iam-users Lambda package to the Lambda bucket.

1. **Migrate to Remote State**: After the initial apply:
   - Revert `backend.tf`
   - Create `dev.tfconfig`
   - Run `terraform init -upgrade -backend-config=dev.tfconfig`
   - Answer "yes" to migrate state to S3

### Users Account (Special Procedure) ###

The Users account also requires special handling:

1. **Configure Multiple Admin Profiles**: You need admin profiles for Users,
   Master, and Terraform accounts.

1. **Modify backend.tf**: Comment out the backend profile and use the admin
   profile.

1. **Create IAM User Access Keys**: After the initial apply, manually create
   access keys for your IAM user via the AWS Console.

1. **Update Local Credentials**: Add your new IAM user credentials to your local
   AWS credentials file.

1. **Revert and Reinitialize**: Revert all provider and backend changes, then
   run `terraform init -reconfigure`.

## Bootstrap Verification Checklist ##

Use these checklists to verify successful bootstrapping of each account type.

### Terraform Account ###

- [ ] S3 state bucket exists and is accessible
- [ ] DynamoDB lock table exists
- [ ] AccessTerraformBackend role exists and is assumable
- [ ] ReadTerraformState role exists and is assumable
- [ ] WriteLambdaBucket role exists and is assumable
- [ ] Lambda bucket exists with deployment package
- [ ] ProvisionAccount role exists and is assumable
- [ ] Terraform state has been migrated to S3

### Users Account ###

- [ ] God-like IAM users exist
- [ ] Gods IAM group exists with correct policies
- [ ] AssumeAnyRoleAnywhere policy is attached to gods group
- [ ] Password policy is configured
- [ ] IAM user access keys are created and working
- [ ] ProvisionAccount role exists and is assumable
- [ ] Terraform state is stored in remote backend

### Master Account ###

- [ ] ProvisionAccount role exists and is assumable
- [ ] AdministerSSO role exists and is assumable
- [ ] ControlTowerAdmin role exists and is assumable
- [ ] OrganizationsReadOnly role exists and is assumable
- [ ] Service Catalog portfolio is created

### Images Account ###

- [ ] ProvisionAccount role exists and is assumable
- [ ] EC2AMICreate role exists and is assumable
- [ ] AdministerKMSKeys role exists and is assumable
- [ ] AMI KMS key exists with correct policy
- [ ] AMI build VPC and subnet exist
- [ ] Third-party S3 bucket exists

### DNS Account ###

- [ ] ProvisionAccount role exists and is assumable
- [ ] ProvisionPublishEgressIP role exists and is assumable
- [ ] Route 53 delegation set exists
- [ ] LambdaBucketReadOnly policy is attached

### Audit Account ###

- [ ] ProvisionAccount role exists and is assumable
- [ ] LambdaBucketReadOnly policy is attached
- [ ] CloudWatch alarm SNS topic exists
- [ ] Disable inactive IAM users Lambda is configured

### Shared Services Account ###

- [ ] ProvisionAccount role exists and is assumable
- [ ] Assessment findings S3 bucket exists
- [ ] AssessmentFindingsBucketWrite role exists and is assumable

### Log Archive Account ###

- [ ] ProvisionAccount role exists and is assumable
- [ ] LambdaBucketReadOnly policy is attached

### Dynamic Accounts ###

- [ ] ProvisionAccount role exists and is assumable
- [ ] Account-specific resources are provisioned
- [ ] Cross-account access is working

## Troubleshooting ##

### Common Issues ###

#### "Access Denied" When Assuming Role ####

**Symptom**: Error message indicating access denied when trying to assume a
role.

**Possible Causes**:

- IAM user credentials are expired or incorrect
- Role trust policy does not include the Users account
- MFA is required but not provided

**Solutions**:

1. Verify your AWS credentials are current:

   ```console
   aws sts get-caller-identity
   ```

1. Check the role's trust policy in the AWS Console
1. Ensure MFA is configured if required

#### Terraform State Lock Error ####

**Symptom**: Error indicating the state is locked by another process.

**Possible Causes**:

- Previous Terraform run was interrupted
- Another user is running Terraform

**Solutions**:

1. Wait for the other process to complete
1. If the lock is stale, manually release it:

   ```console
   terraform force-unlock <LOCK_ID>
   ```

#### Backend Configuration Error ####

**Symptom**: Error during `terraform init` related to backend configuration.

**Possible Causes**:

- Incorrect bucket name in tfconfig file
- Missing permissions to access the state bucket
- Backend profile not configured correctly

**Solutions**:

1. Verify the bucket name matches the Terraform account configuration
1. Check that your profile has the AccessTerraformBackend role
1. Ensure the backend profile is correctly configured in `~/.aws/config`

#### SSO Credentials Expired ####

**Symptom**: Operations fail with authentication errors during bootstrapping.

**Possible Causes**:

- SSO session has expired (typically 1-12 hours)

**Solutions**:

1. Return to the AWS SSO portal
1. Obtain fresh credentials for the account
1. Update your AWS credentials file
1. Retry the operation

#### Lambda Package Not Found ####

**Symptom**: Terraform apply fails with error about missing Lambda package.

**Possible Causes**:

- Lambda deployment package not uploaded to S3
- Incorrect S3 key specified in variables

**Solutions**:

1. Build the Lambda package following the instructions in
   [cisagov/disable-inactive-iam-users-lambda](https://github.com/cisagov/disable-inactive-iam-users-lambda)
1. Upload the package to the Lambda bucket
1. Verify the `lambda_key` variable matches the uploaded file name

#### Workspace Does Not Exist ####

**Symptom**: Error indicating the workspace does not exist.

**Possible Causes**:

- Workspace was not created
- Using wrong backend configuration

**Solutions**:

1. List available workspaces:

   ```console
   terraform workspace list
   ```

1. Create the workspace if it doesn't exist:

   ```console
   terraform workspace new dev
   ```

1. Select the correct workspace:

   ```console
   terraform workspace select dev
   ```

### Getting Help ###

If you encounter issues not covered in this guide:

1. Check the account-specific README.md for additional details
1. Review CloudTrail logs for access-related issues
1. Consult the [CONTRIBUTING.md](CONTRIBUTING.md) for development setup
1. Open an issue in the repository for persistent problems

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
