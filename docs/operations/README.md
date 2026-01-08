# Operational Documentation #

This directory contains operational documentation for the COOL accounts
infrastructure. These documents provide guidance for day-to-day operations,
incident response, and maintenance procedures.

## Contents ##

| Document | Description |
|----------|-------------|
| [Monitoring and Alerting](monitoring-alerting.md) | CloudWatch alarms, SNS notifications, and monitoring procedures |
| [Incident Response](incident-response.md) | Runbooks for responding to security and operational incidents |
| [Backup and Recovery](backup-recovery.md) | Procedures for backing up and recovering infrastructure |
| [Cost Optimization](cost-optimization.md) | Guidelines for managing and optimizing AWS costs |

## Quick Reference ##

### Common Operational Tasks ###

- **Check account health**: Review CloudWatch dashboards and alarms
- **Rotate credentials**: Follow procedures in [SECURITY.md](../../SECURITY.md)
- **Apply Terraform changes**: Use `terraform apply -var-file=<env>.tfvars`
- **Review audit logs**: Check CloudTrail in each account

### Emergency Contacts ###

For security incidents, follow the incident response procedures in
[incident-response.md](incident-response.md).

## Contributing ##

We welcome contributions! Please see [`CONTRIBUTING.md`](../../CONTRIBUTING.md)
for details.
