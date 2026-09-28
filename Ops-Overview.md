<!-- wiki-page: Ops-Overview | source: docs/operations/README.md | source_class: secondary | source_weight: 60 | generated: 2026-09-28T05:20:03Z | themisdb: 1.9.0-beta -->
> **Navigation:** [[Home|Home]] > Operations

# Operations Documentation

**Version:** 1.8.1  
**Last Updated:** May 2026  
**Target Audience:** Site Reliability Engineers, Database Administrators, Security Operations, Compliance Officers

---

## Overview

This directory contains operational handbooks, runbooks, and specialized guides for ThemisDB day-to-day operations. It covers access management, incident response, disaster recovery, logging, and the admin CLI.

---

## Contents

### Core Handbooks & Runbooks

| Document | Purpose |
|----------|---------|
| [OPERATIONS_HANDBOOK.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/OPERATIONS_HANDBOOK.md) | Comprehensive operational procedures: access management, incident response, DR, logging, compliance, CI/CD automation |
| [OPERATIONS_RUNBOOK.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/OPERATIONS_RUNBOOK.md) | Phase 5 operational tooling runbook: startup, monitoring, troubleshooting, backup/recovery, scaling |
| [THEMISCTL_ADMIN_GUIDE.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/THEMISCTL_ADMIN_GUIDE.md) | Admin CLI (`themisctl`) reference: installation, all commands, REPL, configuration |
| [PIPELINE_E2E_SOPs.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/PIPELINE_E2E_SOPs.md) | Role-based SOPs for the full RAG→Package→Build→Deploy→Recover pipeline (Dev, Operator, Auditor, Data Owner) |

### Access Management

| Document | Purpose |
|----------|---------|
| [access-management/ACCESS_REVIEW_AUTOMATION.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/access-management/ACCESS_REVIEW_AUTOMATION.md) | Automated quarterly access review procedures and scripts |
| [access-management/RIGHTS_REVOCATION.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/access-management/RIGHTS_REVOCATION.md) | Immediate access revocation procedures for offboarding / security incidents |

### Disaster Recovery

| Document | Purpose |
|----------|---------|
| [disaster-recovery/DR_CHECKLISTS.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/disaster-recovery/DR_CHECKLISTS.md) | Step-by-step DR execution checklists |
| [disaster-recovery/DR_TESTING.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/disaster-recovery/DR_TESTING.md) | Quarterly DR drill procedures and pass/fail criteria |

### Incident Response

| Document | Purpose |
|----------|---------|
| [incident-response/INCIDENT_RESPONSE_PLAYBOOK.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/incident-response/INCIDENT_RESPONSE_PLAYBOOK.md) | Complete incident response playbook (severity classification, escalation, communication) |
| [incident-response/INCIDENT_RESPONSE_TESTING.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/incident-response/INCIDENT_RESPONSE_TESTING.md) | Incident response drill procedures and review criteria |

### Logging & Observability

| Document | Purpose |
|----------|---------|
| [logging/LOGGING_CONFIGURATION.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/logging/LOGGING_CONFIGURATION.md) | Log configuration, retention policies, and shipping to log aggregation systems |

---

## Operational Objectives

| Objective | Target |
|-----------|--------|
| Availability | 99.95% uptime |
| Recovery Time (RTO) | ≤ 1 hour |
| Recovery Point (RPO) | ≤ 15 minutes |
| Access Review Frequency | Quarterly (automated monthly) |
| Compliance Standards | ISO 27001, BSI C5, GDPR, SOC 2 |

---

## Common Operational Procedures

### Health Check

```bash
themisctl --port 8765 health
```

### Emergency Stop

```bash
sudo systemctl stop themisdb
```

### Create Full Backup

```bash
themisdb-cli backup create --type full
```

→ Full backup guide: [../backup_recovery_system.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/backup_recovery_system.md)  
→ Restore runbook: [../production/RUNBOOKS/RESTORE_RUNBOOK.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/production/RUNBOOKS/RESTORE_RUNBOOK.md)

### Incident Response Quick Start

1. **Assess severity** (P0=Critical, P1=High, P2=Medium, P3=Low)
2. Follow [Incident Response Playbook](https://github.com/makr-code/ThemisDB/blob/develop/docs/operations/incident-response/INCIDENT_RESPONSE_PLAYBOOK.md)
3. Use [Troubleshooting Guide](https://github.com/makr-code/ThemisDB/blob/develop/docs/production/TROUBLESHOOTING.md)
4. Execute [Emergency Procedures](https://github.com/makr-code/ThemisDB/blob/develop/docs/production/RUNBOOKS.md)

---

## Related Documentation

- **Main Operations Hub**: [[../OPERATIONS.md|Operations]]
- **Production Operations**: [../production/README.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/production/README.md)
- **Deployment Guide**: [../deployment/README.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/deployment/README.md)
- **Maintenance Schedule**: [../maintenance/README.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/maintenance/README.md)
- **Security Guide**: [../security/README.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/security/README.md)
- **CI/CD Documentation**: [../ci-cd/README.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/ci-cd/README.md)
- **CDC Operations**: [../CDC_OPERATIONS_RUNBOOK.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/CDC_OPERATIONS_RUNBOOK.md)
- **Backup & Recovery**: [../backup_recovery_system.md](https://github.com/makr-code/ThemisDB/blob/develop/docs/backup_recovery_system.md)

---

**Document Classification:** Internal – Operations  
**Review Cycle:** Quarterly  
**Maintained by:** Operations Team / SRE


---

_ThemisDB 1.9.0-beta_ · [[Home]] · [[Module-Index]] · [GitHub](https://github.com/makr-code/ThemisDB) · [Issues](https://github.com/makr-code/ThemisDB/issues)
