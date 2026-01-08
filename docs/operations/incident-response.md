# Incident Response Runbooks #

This document provides runbooks for responding to security and operational
incidents in the COOL accounts infrastructure.

## Overview ##

Incident response in the COOL infrastructure follows a structured approach
consisting of preparation, detection, containment, eradication, recovery, and
lessons learned phases. This document provides specific runbooks for common
incident types.

## Incident Classification ##

### Severity Levels ###

| Level | Description | Response Time | Examples |
|-------|-------------|---------------|----------|
| Critical | Immediate threat to operations or security | < 15 minutes | Credential compromise, active breach |
| High | Significant impact requiring urgent attention | < 1 hour | Unauthorized access, service outage |
| Medium | Moderate impact with workaround available | < 4 hours | Configuration drift, failed deployments |
| Low | Minor impact, no immediate action required | < 24 hours | Documentation issues, minor alerts |

### Incident Categories ###

- **Security**: Unauthorized access, credential compromise, policy violations
- **Operational**: Service outages, deployment failures, resource exhaustion
- **Compliance**: Audit findings, policy violations, regulatory issues

## General Response Procedure ##

### Step 1: Detection and Triage ###

1. Identify the incident source (alarm, report, observation)
1. Classify severity and category
1. Assign incident owner
1. Begin incident documentation

### Step 2: Containment ###

1. Isolate affected resources if necessary
1. Preserve evidence (logs, snapshots)
1. Prevent further damage
1. Communicate status to stakeholders

### Step 3: Investigation ###

1. Gather relevant logs and data
1. Identify root cause
1. Determine scope of impact
1. Document findings

### Step 4: Eradication ###

1. Remove threat or fix issue
1. Patch vulnerabilities
1. Update configurations
1. Verify remediation

### Step 5: Recovery ###

1. Restore normal operations
1. Verify system integrity
1. Monitor for recurrence
1. Update documentation

### Step 6: Post-Incident ###

1. Conduct post-incident review
1. Document lessons learned
1. Update runbooks and procedures
1. Implement preventive measures

## Security Incident Runbooks ##

### Runbook: Compromised IAM Credentials ###

**Severity**: Critical

**Indicators**:

- Unusual API activity from IAM user
- Access from unexpected IP addresses
- Failed authentication attempts followed by success
- Unauthorized resource creation or modification

**Response Steps**:

1. **Immediate Actions** (< 15 minutes)
   - Disable all access keys for the affected user
   - Revoke any active sessions
   - Remove user from all groups temporarily

   ```console
   # Disable access keys
   aws iam update-access-key --user-name <username> \
     --access-key-id <key-id> --status Inactive

   # List and delete active sessions (if using STS)
   # Review CloudTrail for assumed roles
   ```

1. **Investigation** (< 1 hour)
   - Review CloudTrail logs for the affected user
   - Identify all actions taken with compromised credentials
   - Determine how credentials were compromised
   - Identify any resources created or modified

   ```text
   # CloudWatch Logs Insights query
   fields @timestamp, eventName, sourceIPAddress, userAgent
   | filter userIdentity.userName = "<username>"
   | sort @timestamp desc
   | limit 1000
   ```

1. **Containment**
   - If resources were created, isolate or terminate them
   - If data was accessed, assess data sensitivity
   - If roles were assumed, review actions in target accounts

1. **Eradication**
   - Delete compromised access keys
   - Reset user password
   - Re-enroll MFA device
   - Review and update IAM policies if needed

1. **Recovery**
   - Create new access keys for the user
   - Restore user to appropriate groups
   - Verify user can perform normal operations
   - Implement additional monitoring

1. **Post-Incident**
   - Document the incident timeline
   - Identify root cause of compromise
   - Implement preventive measures
   - Update security training if needed

### Runbook: Unauthorized Cross-Account Access ###

**Severity**: High

**Indicators**:

- Role assumption from unexpected principals
- Access from accounts not in the organization
- Unusual cross-account API patterns

**Response Steps**:

1. **Immediate Actions**
   - Review the role's trust policy
   - Temporarily restrict the trust policy if needed
   - Enable additional CloudTrail logging

1. **Investigation**
   - Identify the source of unauthorized access
   - Review all actions taken via the role
   - Check for trust policy modifications

1. **Containment**
   - Update trust policy to remove unauthorized principals
   - Add conditions to restrict access (e.g., `aws:PrincipalOrgID`)

1. **Recovery**
   - Apply Terraform to restore correct configuration
   - Verify trust relationships are correct
   - Test authorized access still works

### Runbook: Suspicious God-like User Activity ###

**Severity**: Critical

**Indicators**:

- God-like user accessing unusual resources
- Activity outside normal working hours
- Access from unexpected locations
- Bulk data access or export

**Response Steps**:

1. **Immediate Actions**
   - Contact the user to verify activity
   - If unverified, disable user immediately
   - Preserve CloudTrail logs

1. **Investigation**
   - Review all activity by the user
   - Check for lateral movement to other accounts
   - Identify any data accessed or modified

1. **Containment**
   - Disable user access keys
   - Remove from gods group
   - Revoke any assumed role sessions

1. **Recovery**
   - If legitimate, restore access after verification
   - If compromised, follow credential compromise runbook
   - Review access patterns for other god-like users

## Operational Incident Runbooks ##

### Runbook: Terraform State Lock ###

**Severity**: Medium

**Indicators**:

- Terraform operations fail with lock error
- DynamoDB shows stale lock entry
- Multiple users report inability to run Terraform

**Response Steps**:

1. **Investigation**
   - Identify who holds the lock
   - Determine if a Terraform operation is still running
   - Check for interrupted operations

   ```console
   # Check DynamoDB for lock
   aws dynamodb scan --table-name terraform-state-lock \
     --filter-expression "LockID = :lockid" \
     --expression-attribute-values '{":lockid":{"S":"<state-path>"}}'
   ```

1. **Resolution**
   - If operation is still running, wait for completion
   - If operation was interrupted, force unlock

   ```console
   terraform force-unlock <LOCK_ID>
   ```

1. **Prevention**
   - Ensure Terraform operations complete cleanly
   - Use CI/CD pipelines to prevent concurrent runs
   - Document lock release procedures

### Runbook: Failed Account Bootstrapping ###

**Severity**: Medium

**Indicators**:

- Terraform apply fails during bootstrapping
- IAM role creation errors
- Backend configuration errors

**Response Steps**:

1. **Investigation**
   - Review Terraform error output
   - Check AWS SSO credentials are valid
   - Verify provider configuration

1. **Common Issues and Fixes**

   **SSO Credentials Expired**:

   ```console
   # Obtain fresh credentials from AWS SSO portal
   # Update ~/.aws/credentials
   ```

   **Backend Not Accessible**:

   ```console
   # Verify bucket exists and is accessible
   aws s3 ls s3://<state-bucket-name>/
   ```

   **Role Already Exists**:

   ```console
   # Import existing role into state
   terraform import aws_iam_role.provisionaccount_role <role-arn>
   ```

1. **Recovery**
   - Fix the identified issue
   - Re-run Terraform apply
   - Verify resources are created correctly

### Runbook: Lambda Function Failure ###

**Severity**: Medium

**Indicators**:

- CloudWatch alarm for Lambda errors
- Inactive users not being disabled
- SNS notifications not being sent

**Response Steps**:

1. **Investigation**
   - Review CloudWatch Logs for the Lambda function
   - Check Lambda configuration and permissions
   - Verify Lambda deployment package is correct

   ```console
   # View recent Lambda logs
   aws logs filter-log-events \
     --log-group-name /aws/lambda/<function-name> \
     --start-time $(date -d '1 hour ago' +%s000)
   ```

1. **Common Issues**

   **Permission Denied**:
   - Review Lambda execution role permissions
   - Check resource policies on target resources

   **Timeout**:
   - Increase Lambda timeout configuration
   - Optimize function code

   **Package Error**:
   - Rebuild and redeploy Lambda package
   - Verify dependencies are included

1. **Recovery**
   - Apply fix via Terraform or manual intervention
   - Test Lambda function manually
   - Verify scheduled execution works

## Communication Templates ##

### Initial Notification ###

```text
Subject: [SEVERITY] Security/Operational Incident - [Brief Description]

An incident has been detected in the COOL infrastructure.

Severity: [Critical/High/Medium/Low]
Category: [Security/Operational/Compliance]
Detected: [Timestamp]
Status: [Investigating/Contained/Resolved]

Summary:
[Brief description of the incident]

Impact:
[Description of impact to operations or security]

Current Actions:
[What is being done to address the incident]

Next Update: [Timestamp]
```

### Resolution Notification ###

```text
Subject: [RESOLVED] Security/Operational Incident - [Brief Description]

The previously reported incident has been resolved.

Resolution Time: [Timestamp]
Root Cause: [Brief description]
Resolution: [What was done to resolve]

Preventive Measures:
[Actions being taken to prevent recurrence]

Post-Incident Review: [Scheduled date/time]
```

## Contributing ##

We welcome contributions! Please see [`CONTRIBUTING.md`](../../CONTRIBUTING.md)
for details.
