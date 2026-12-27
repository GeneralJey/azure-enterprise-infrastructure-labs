# Azure Enterprise Infrastructure Labs

Production-style Azure infrastructure, governance, identity, networking, and operations work for **Iron Blue Defender** (`ironbluedefender.com`).

This repository documents real enterprise cloud engineering implementations executed through change-management workflows. Each change includes a ticket, architecture context, Portal, Azure CLI, and PowerShell execution, validation evidence, and a teardown runbook. Authored by **Jermaine Faltine**.

## Enterprise Standards

### Naming Convention

Resource names follow a Cloud Adoption Framework (CAF)-aligned pattern so operators can identify organization, workload, environment, and instance at a glance.

| Resource type | Pattern | Example |
| --- | --- | --- |
| Resource group | `rg-<org>-<workload>-<environment>-<instance>` | `rg-ibd-platform-sandbox-01` |
| Cost Management budget | `budget-<org>-<environment>-<period>` | `budget-ibd-sandbox-monthly` |

### Mandatory Governance Tagging Schema

Every billable or operational resource carries the following tags before it is considered production-ready for the sandbox estate.

| Tag | Purpose | Example |
| --- | --- | --- |
| `Environment` | Lifecycle classification for policy, RBAC, and cost rollup | `Sandbox` |
| `Owner` | Accountable engineer for operations and incident routing | `JermaineFaltine` |
| `CostCenter` | Finance allocation code for chargeback and showback | `IBD-PLAT-100` |
| `Ticket` | Change-management identifier that authorized the deployment | `CHG-2026-1222A` |

### Security and Redaction Hygiene

All Subscription IDs, Tenant IDs, emails, keys, tokens, and public IP addresses are redacted prior to commit. Screenshots and command output in this repository are sanitized so the engineering record remains reviewable without exposing tenant identifiers or contact data.

## Implementations Index

| Lab | Ticket | Implementation | Focus | Date |
| --- | --- | --- | --- | --- |
| `#01` | `CHG-2026-1222A` | [Sandbox Foundation & Cost Governance](labs/01-sandbox-foundation-and-cost-governance/README.md) | Governance, Cost Management, Azure CLI, PowerShell | `2026-12-22` |
| `#02` | `CHG-2026-1226A` | [Microsoft Entra ID Users, B2B Guests & Groups](labs/02-entra-id-users-and-groups/README.md) | Entra ID, Identity Governance, B2B, Dynamic Groups, Azure CLI, Microsoft Graph PowerShell | `2026-12-26` |
