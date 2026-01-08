# Cost Optimization Guidelines #

This document provides guidelines for managing and optimizing AWS costs across
the COOL accounts infrastructure.

## Overview ##

Cost optimization in the COOL infrastructure involves understanding cost
drivers, implementing cost controls, and continuously monitoring and optimizing
resource usage. The multi-account structure provides natural cost allocation
boundaries.

## Cost Allocation ##

### Tagging Strategy ###

All resources should be tagged for cost allocation:

```hcl
tags = {
  Team        = "VM Fusion - Development"
  Application = "COOL - Audit Account"
  Workspace   = "dev"
  Environment = "Development"
  CostCenter  = "12345"
}
```

### Required Tags for Cost Tracking ###

| Tag | Purpose | Example Values |
|-----|---------|----------------|
| Team | Team responsible for the resource | "VM Fusion - Development" |
| Application | Application or account name | "COOL - Audit Account" |
| Environment | Environment type | "Development", "Production" |
| CostCenter | Financial cost center | "12345" |
| Workspace | Terraform workspace | "dev", "prod" |

### Cost Allocation Reports ###

Enable AWS Cost Allocation Tags in the Master account to generate cost reports
by tag.

## Cost Drivers ##

### Primary Cost Components ###

| Service | Account | Cost Driver |
|---------|---------|-------------|
| S3 | Terraform | State storage, Lambda packages |
| DynamoDB | Terraform | State locking |
| IAM | Users | User management (minimal cost) |
| Lambda | Multiple | Function invocations |
| KMS | Images | Key usage, API calls |
| Route 53 | DNS | Hosted zones, queries |
| VPC | Images | NAT Gateway, data transfer |

### Cost Estimation ###

For a typical COOL deployment:

- **S3 Storage**: ~$0.023/GB/month for state files
- **DynamoDB**: On-demand pricing, typically < $5/month
- **Lambda**: First 1M requests free, then $0.20/1M requests
- **KMS**: $1/key/month + $0.03/10,000 requests
- **Route 53**: $0.50/hosted zone/month + query charges

## Optimization Strategies ##

### S3 Optimization ###

#### State Bucket ####

- Enable Intelligent-Tiering for automatic cost optimization
- Configure lifecycle rules to transition old versions to cheaper storage
- Monitor bucket size and growth trends

```hcl
resource "aws_s3_bucket_lifecycle_configuration" "state_bucket" {
  bucket = aws_s3_bucket.state_bucket.id

  rule {
    id     = "transition-old-versions"
    status = "Enabled"

    noncurrent_version_transition {
      noncurrent_days = 30
      storage_class   = "STANDARD_IA"
    }

    noncurrent_version_transition {
      noncurrent_days = 90
      storage_class   = "GLACIER"
    }

    noncurrent_version_expiration {
      noncurrent_days = 365
    }
  }
}
```

#### Lambda Bucket ####

- Remove unused Lambda versions
- Compress deployment packages
- Use layers for shared dependencies

### DynamoDB Optimization ###

The state lock table uses on-demand capacity, which is cost-effective for
sporadic Terraform operations. For high-volume environments, consider
provisioned capacity with auto-scaling.

### Lambda Optimization ###

- Right-size memory allocation
- Optimize function code for faster execution
- Use appropriate timeout values
- Monitor invocation patterns

### KMS Optimization ###

- Consolidate keys where security requirements allow
- Monitor key usage and remove unused keys
- Use symmetric keys (cheaper than asymmetric)

### VPC Optimization ###

The Images account VPC is used for AMI builds. Optimize by scheduling AMI builds
during off-peak hours, using spot instances for builds where possible, and
minimizing data transfer.

## Cost Monitoring ##

### AWS Cost Explorer ###

Use Cost Explorer in the Master account to analyze costs across the
organization. Key reports to create include cost by account, cost by service,
cost trends over time, and forecasted costs.

### Budget Alerts ###

Configure AWS Budgets to alert on cost thresholds:

```hcl
resource "aws_budgets_budget" "monthly" {
  name              = "monthly-budget"
  budget_type       = "COST"
  limit_amount      = "1000"
  limit_unit        = "USD"
  time_period_start = "2024-01-01_00:00"
  time_unit         = "MONTHLY"

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 80
    threshold_type             = "PERCENTAGE"
    notification_type          = "FORECASTED"
    subscriber_email_addresses = ["team@example.com"]
  }
}
```

### Cost Anomaly Detection ###

Enable AWS Cost Anomaly Detection to identify unexpected cost increases:

- Set up monitors for each account
- Configure alert thresholds
- Review anomalies weekly

## Reserved Capacity ##

For predictable workloads, consider reserved capacity options.

### Savings Plans ###

Compute Savings Plans can reduce costs for Lambda and EC2 (if used for AMI
builds). Evaluate usage patterns before committing.

### Reserved Capacity Considerations ###

- Analyze at least 3 months of usage data
- Start with 1-year commitments
- Review and adjust annually

## Cost Review Process ##

### Monthly Review ###

1. Review Cost Explorer reports
1. Analyze cost trends by account and service
1. Identify any unexpected increases
1. Document findings and actions

### Quarterly Review ###

1. Evaluate reserved capacity opportunities
1. Review and update budgets
1. Assess optimization opportunities
1. Update cost allocation tags if needed

### Annual Review ###

1. Comprehensive cost analysis
1. Reserved capacity planning
1. Budget planning for next year
1. Architecture review for cost efficiency

## Cost Optimization Checklist ##

Use this checklist for regular cost reviews:

### Storage ###

- [ ] S3 lifecycle policies configured
- [ ] Unused S3 objects identified and removed
- [ ] S3 Intelligent-Tiering enabled where appropriate
- [ ] Old state versions transitioned to cheaper storage

### Compute ###

- [ ] Lambda memory right-sized
- [ ] Lambda timeout values appropriate
- [ ] Unused Lambda functions removed
- [ ] EC2 instances (if any) right-sized

### Data Transfer ###

- [ ] VPC endpoints used where beneficial
- [ ] Data transfer patterns optimized
- [ ] Cross-region transfer minimized

### Governance ###

- [ ] Cost allocation tags applied to all resources
- [ ] Budgets configured and monitored
- [ ] Cost anomaly detection enabled
- [ ] Regular cost reviews scheduled

## Terraform Cost Considerations ##

### State File Size ###

Large state files increase S3 costs and slow Terraform operations. Keep state
files manageable by using workspaces appropriately, splitting large
configurations, and removing unused resources.

### Provider Calls ###

Terraform makes API calls that can incur costs (e.g., KMS API calls). Optimize
by using targeted applies (`-target`) when appropriate, avoiding unnecessary
refreshes, and caching provider data where possible.

## Reporting Templates ##

### Monthly Cost Report ###

```text
COOL Infrastructure Monthly Cost Report
Period: [Month Year]

Total Cost: $X,XXX.XX
Change from Previous Month: +/-X%

Cost by Account:
- Terraform: $XXX.XX
- Users: $XXX.XX
- Master: $XXX.XX
- Images: $XXX.XX
- DNS: $XXX.XX
- Other: $XXX.XX

Top Cost Drivers:
1. [Service] - $XXX.XX
2. [Service] - $XXX.XX
3. [Service] - $XXX.XX

Optimization Actions Taken:
- [Action 1]
- [Action 2]

Recommendations:
- [Recommendation 1]
- [Recommendation 2]
```

## Contributing ##

We welcome contributions! Please see [`CONTRIBUTING.md`](../../CONTRIBUTING.md)
for details.
