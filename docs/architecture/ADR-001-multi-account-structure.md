# ADR-001: Multi-Account Structure #

## Status ##

Accepted

## Context ##

The COOL (CISA Operational Landscape) infrastructure requires a secure,
scalable, and manageable AWS environment. A single AWS account approach would
present several challenges including blast radius concerns for security
incidents, difficulty in implementing least-privilege access controls, and
challenges in cost allocation and resource management.

AWS best practices recommend using multiple accounts to isolate workloads,
separate environments, and implement defense in depth. The AWS Organizations
service provides centralized management capabilities for multi-account
environments.

Key requirements driving this decision included the need for clear separation of
duties between identity management, infrastructure provisioning, and operational
workloads, as well as the ability to implement granular access controls and
maintain comprehensive audit trails.

## Decision ##

We decided to implement a multi-account structure with specialized accounts for
different functions. The account structure includes the following account types:

### Foundation Accounts ###

- **Terraform Account**: Hosts the shared Terraform state backend (S3 bucket and
  DynamoDB table) and Lambda deployment packages. This account is the foundation
  for all infrastructure-as-code operations.

- **Users Account**: Serves as the identity hub containing all IAM users. Users
  in this account can assume roles in other accounts through trust
  relationships. This centralizes identity management and credential lifecycle.

- **Master Account**: The AWS Organizations root account that manages the
  organizational structure, AWS SSO, and Control Tower for account provisioning.

### Operational Accounts ###

- **Images Account**: Manages AMI creation, encryption, and storage. Contains
  KMS keys for AMI encryption and VPC infrastructure for AMI builds.

- **DNS Account**: Manages Route 53 DNS zones and the publish-egress-ip Lambda
  function for publishing NAT gateway IPs.

- **Shared Services Account**: Hosts shared resources including assessment
  findings storage and SSM Session Manager configuration.

- **Audit Account**: Provides logging, compliance monitoring, and security
  alerting capabilities.

- **Log Archive Account**: Centralized storage for logs from all accounts.

### Dynamic Accounts ###

- **Environment Accounts (env0, env1, etc.)**: Assessment and operational
  environment accounts provisioned as needed.

### Alternatives Considered ###

1. **Single Account**: Rejected due to security concerns, lack of isolation, and
   difficulty implementing least-privilege access.

1. **Two-Account Model (Production/Non-Production)**: Rejected as insufficient
   for the separation of duties required.

1. **Account-per-Application**: Rejected as overly complex for the current scale
   and requirements.

## Consequences ##

### Positive ###

- Clear separation of duties between identity, infrastructure, and operations
- Reduced blast radius for security incidents
- Granular access controls through IAM role assumption
- Simplified cost allocation and resource tracking
- Ability to apply different security policies per account
- Centralized identity management simplifies user lifecycle
- Audit trails are comprehensive and account-specific

### Negative ###

- Increased complexity in initial setup and bootstrapping
- Cross-account access patterns require careful configuration
- More AWS accounts to manage and monitor
- Potential for configuration drift between accounts
- Learning curve for team members unfamiliar with multi-account patterns

### Neutral ###

- Requires consistent naming conventions across accounts
- Documentation must clearly explain account relationships
- Terraform state is centralized, creating a dependency on the Terraform account

## References ##

- [AWS Organizations Best Practices](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_best-practices.html)
- [AWS Multi-Account Strategy](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
- [ADR-002: Terraform State Management](ADR-002-terraform-state-management.md)
- [ADR-003: IAM Role Hierarchy Design](ADR-003-iam-role-hierarchy.md)
