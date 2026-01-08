# Monitoring and Alerting #

This document describes the monitoring and alerting infrastructure for the COOL
accounts. It covers CloudWatch alarms, SNS notifications, and procedures for
responding to alerts.

## Overview ##

The COOL infrastructure implements monitoring and alerting through several
mechanisms including CloudWatch alarms for resource monitoring, SNS topics for
alert notifications, Lambda functions for automated responses, and CloudTrail
for audit logging.

## CloudWatch Alarms ##

Each account is configured with CloudWatch alarms to monitor critical resources
and events.

### Standard Alarms ###

The following alarms are deployed across all accounts:

| Alarm | Description | Threshold |
|-------|-------------|-----------|
| IAM User/Group Modifications | Alerts on IAM changes | Any modification |
| Inactive IAM Users | Monitors user activity | Configurable inactivity period |

### Account-Specific Alarms ###

#### Terraform Account ####

- State bucket access errors
- DynamoDB throttling events
- Lambda function errors

#### Users Account ####

- Failed authentication attempts
- MFA device changes
- Password policy violations

#### Images Account ####

- KMS key usage anomalies
- AMI creation failures
- VPC security group changes

## SNS Topics ##

Each account has an SNS topic for CloudWatch alarm notifications. The topic is
created by the `cisagov/sns-send-to-account-email-tf-module` module.

### Topic Configuration ###

```hcl
module "cw_alarm_sns" {
  source = "github.com/cisagov/sns-send-to-account-email-tf-module"
  # Configuration...
}
```

### Subscribing to Alerts ###

To subscribe to alarm notifications:

1. Navigate to the SNS console in the target account
1. Select the CloudWatch alarm SNS topic
1. Create a subscription with your preferred protocol (email, SMS, etc.)
1. Confirm the subscription

### Alert Routing ###

Consider implementing alert routing based on severity:

- **Critical**: Page on-call personnel immediately
- **Warning**: Send email notification for review
- **Informational**: Log for audit purposes

## User and Group Modification Alerts ##

The `cisagov/user-group-mod-alert-tf-module` module monitors IAM user and group
changes and sends alerts via SNS.

### Monitored Events ###

- IAM user creation/deletion
- IAM group creation/deletion
- User added to/removed from group
- Policy attachments/detachments

### Alert Format ###

Alerts include the following information:

- Event type (CreateUser, DeleteGroup, etc.)
- Principal who made the change
- Affected resource ARN
- Timestamp
- Source IP address

## Inactive User Monitoring ##

The `cisagov/disable-inactive-iam-users-tf-module` module automatically disables
IAM users who have been inactive for a configurable period.

### Configuration ###

The Lambda function runs on a schedule and checks for users who have not
performed any API calls or console logins within the inactivity threshold.

### Monitoring the Lambda ###

Monitor the Lambda function through CloudWatch Logs and metrics. Key metrics to
watch include invocation count, error count, and duration.

## CloudTrail Integration ##

CloudTrail provides comprehensive audit logging across all accounts.

### Key Events to Monitor ###

- `ConsoleLogin`: User console access
- `AssumeRole`: Role assumption events
- `CreateAccessKey`: New access key creation
- `DeleteAccessKey`: Access key deletion
- `UpdateAccessKey`: Access key status changes
- `CreateUser`: New IAM user creation
- `DeleteUser`: IAM user deletion
- `AttachUserPolicy`: Policy attachment to user
- `AttachRolePolicy`: Policy attachment to role

### CloudTrail Log Analysis ###

Use CloudWatch Logs Insights to query CloudTrail logs:

```text
fields @timestamp, eventName, userIdentity.arn, sourceIPAddress
| filter eventSource = "iam.amazonaws.com"
| sort @timestamp desc
| limit 100
```

## Monitoring Procedures ##

### Daily Checks ###

1. Review CloudWatch alarm dashboard for any triggered alarms
1. Check SNS topic for unacknowledged notifications
1. Review CloudTrail for unusual activity patterns

### Weekly Checks ###

1. Review inactive user Lambda execution logs
1. Analyze CloudTrail logs for access patterns
1. Check for any failed Terraform operations

### Monthly Checks ###

1. Review and update alarm thresholds as needed
1. Audit SNS topic subscriptions
1. Generate compliance reports from CloudTrail

## Alert Response Procedures ##

### Alarm Triggered ###

1. Acknowledge the alarm in CloudWatch
1. Investigate the root cause
1. Take corrective action if needed
1. Document the incident and resolution
1. Update monitoring if false positive

### IAM Modification Alert ###

1. Verify the change was authorized
1. Check if the change follows security policies
1. If unauthorized, follow incident response procedures
1. Document the change in change management system

### Inactive User Disabled ###

1. Verify the user should remain disabled
1. If user needs reactivation, follow access request process
1. Update user documentation

## Dashboard Setup ##

Create CloudWatch dashboards for operational visibility:

### Recommended Widgets ###

- Alarm status summary
- Lambda invocation metrics
- API call volume trends
- Error rate graphs
- Cost and usage metrics

### Dashboard Template ###

```json
{
  "widgets": [
    {
      "type": "alarm",
      "properties": {
        "title": "Account Alarms",
        "alarms": ["arn:aws:cloudwatch:..."]
      }
    }
  ]
}
```

## Contributing ##

We welcome contributions! Please see [`CONTRIBUTING.md`](../../CONTRIBUTING.md)
for details.
