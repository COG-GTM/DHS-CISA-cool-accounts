# Architecture Decision Records #

This directory contains Architecture Decision Records (ADRs) for the COOL
accounts infrastructure. ADRs document significant architectural decisions made
during the development and evolution of the project.

## What is an ADR? ##

An Architecture Decision Record captures an important architectural decision
made along with its context and consequences. ADRs help team members understand
why certain decisions were made and provide historical context for future
development.

## ADR Format ##

Each ADR follows a standard format:

- **Title**: A short, descriptive title
- **Status**: Proposed, Accepted, Deprecated, or Superseded
- **Context**: The circumstances and forces that led to this decision
- **Decision**: The decision that was made
- **Consequences**: The resulting effects of the decision

## Index ##

| ADR | Title | Status |
|-----|-------|--------|
| [ADR-001](ADR-001-multi-account-structure.md) | Multi-Account Structure | Accepted |
| [ADR-002](ADR-002-terraform-state-management.md) | Terraform State Management | Accepted |
| [ADR-003](ADR-003-iam-role-hierarchy.md) | IAM Role Hierarchy Design | Accepted |
| [ADR-004](ADR-004-provider-configuration.md) | Provider Configuration Patterns | Accepted |

## Creating New ADRs ##

When creating a new ADR:

1. Copy the template from `ADR-TEMPLATE.md`
1. Number the ADR sequentially (e.g., ADR-005)
1. Fill in all sections
1. Update this README with the new ADR
1. Submit a pull request for review

## Contributing ##

We welcome contributions! Please see [`CONTRIBUTING.md`](../../CONTRIBUTING.md)
for details.
