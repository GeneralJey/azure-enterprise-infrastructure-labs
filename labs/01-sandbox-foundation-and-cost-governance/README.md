# Lab 01 — Sandbox Foundation & Cost Governance

**Change ticket:** `CHG-2026-1222A`  
**Organization:** Iron Blue Defender (`ironbluedefender.com`)  
**Author:** Jermaine Faltine, Systems Engineer III  
**Status:** Implemented & Validated

This change establishes the governed Azure sandbox foundation used by Iron Blue Defender platform engineering. The work creates a CAF-aligned resource group with mandatory cost-allocation tags and a subscription-scoped monthly budget with actual-cost email alerts. Compute, networking, and identity workloads land on this foundation in later changes.

## Change Request Summary

| Field | Value |
| --- | --- |
| Ticket | `CHG-2026-1222A` |
| Date | `2026-12-22` |
| Organization | Iron Blue Defender (`ironbluedefender.com`) |
| Environment | Sandbox |
| Region | East US (`eastus`) |
| Owner | Jermaine Faltine |
| Cost Center | `IBD-PLAT-100` |
| Status | Implemented & Validated |

## Business & Engineering Problem

Enterprise cloud teams establish a governed sandbox before they deploy compute, networking, or identity workloads. Without a named resource group, mandatory tags, and a subscription budget, early experiments create unowned spend, inconsistent resource names, and no finance trail back to a change ticket.

Iron Blue Defender platform engineering needed a durable sandbox control plane that:

- Places all subsequent sandbox resources in one East US resource group with a CAF-aligned name.
- Stamps every resource with `Environment`, `Owner`, `CostCenter`, and `Ticket` so cost, ownership, and change history stay queryable.
- Caps monthly sandbox consumption at `$25.00 USD` and emails operators at 50%, 80%, and 100% of actual spend.
- Leaves an auditable record of Portal, Azure CLI, and Azure PowerShell execution for operations and review.

This change implements that foundation and records the validation evidence.

## Architecture Overview

```mermaid
flowchart TD
    Tenant["Iron Blue Defender Tenant<br/>ironbluedefender.com"]
    Sub["Azure Subscription"]
    Budget["Subscription-Scoped Budget<br/>budget-ibd-sandbox-monthly<br/>$25/mo · 50% / 80% / 100% Actual Alerts"]
    RG["Resource Group<br/>rg-ibd-platform-sandbox-01<br/>eastus"]
    Tags["Governance Tags<br/>Environment=Sandbox<br/>Owner=JermaineFaltine<br/>CostCenter=IBD-PLAT-100<br/>Ticket=CHG-2026-1222A"]

    Tenant --> Sub
    Sub --> Budget
    Sub --> RG
    RG --> Tags
```

The budget is scoped to the subscription so it observes all sandbox spend, including resources created in later changes. The resource group is the deployment boundary for those workloads and carries the four governance tags required by the enterprise tagging schema.

## Governance, Naming & Tagging Decisions

| Decision | Value | Operational purpose |
| --- | --- | --- |
| Resource group name | `rg-ibd-platform-sandbox-01` | CAF pattern: resource type `rg`, organization `ibd`, workload `platform`, environment `sandbox`, instance `01`. Operators can identify scope from the name alone. |
| Budget name | `budget-ibd-sandbox-monthly` | CAF-aligned cost control name that states organization, environment, and reset period. |
| Region | `eastus` | Primary East US region for the sandbox estate. |
| `Environment` | `Sandbox` | Separates experimental platform work from production cost, policy, and access reviews. |
| `Owner` | `JermaineFaltine` | Routes operational questions and incident follow-up to the accountable engineer. |
| `CostCenter` | `IBD-PLAT-100` | Allocates sandbox spend to the platform cost center for finance reporting. |
| `Ticket` | `CHG-2026-1222A` | Ties the deployed resources to the approved change record. |

## Implementation (Portal, Azure CLI & Azure PowerShell)

Execution used Azure Portal for visual confirmation, Azure CLI in Cloud Shell Bash, and Azure PowerShell in Cloud Shell. Commands below use placeholders where a live tenant value would otherwise appear.

### Step 1: Verify Azure Subscription & Tenant Context

Confirm the signed-in identity is operating in the intended enabled subscription before creating resources.

**Azure CLI**

```bash
az account list -o table
```

**Azure PowerShell**

```powershell
Get-AzContext
```

![Cloud Shell az account list showing the enabled default subscription with SubscriptionId and TenantId redacted](screenshots/01-cloud-shell-subscription-context.png)

The CLI output confirms one enabled default subscription. Subscription ID and Tenant ID are redacted in the evidence screenshot.

### Step 2: Provision Governed Resource Group `rg-ibd-platform-sandbox-01`

Create the sandbox resource group in East US and apply the four mandatory tags in the same operation so the group is never untagged.

**Portal (concise)**

1. Open **Resource groups** and select **Create**.
2. Set subscription to the Iron Blue Defender sandbox subscription.
3. Set **Resource group** to `rg-ibd-platform-sandbox-01` and **Region** to `East US`.
4. On **Tags**, add `Environment=Sandbox`, `Owner=JermaineFaltine`, `CostCenter=IBD-PLAT-100`, and `Ticket=CHG-2026-1222A`.
5. Review and create.

**Azure CLI**

```bash
az group create \
  --name rg-ibd-platform-sandbox-01 \
  --location eastus \
  --tags Environment=Sandbox Owner=JermaineFaltine CostCenter=IBD-PLAT-100 Ticket=CHG-2026-1222A
```

| Flag | Purpose |
| --- | --- |
| `--name` | CAF-aligned resource group name. |
| `--location` | Azure region; `eastus` is East US. |
| `--tags` | Applies the mandatory governance tags at creation time. |

**Azure PowerShell**

```powershell
New-AzResourceGroup `
  -Name "rg-ibd-platform-sandbox-01" `
  -Location "eastus" `
  -Tag @{
    Environment = "Sandbox"
    Owner       = "JermaineFaltine"
    CostCenter  = "IBD-PLAT-100"
    Ticket      = "CHG-2026-1222A"
  }
```

| Parameter | Purpose |
| --- | --- |
| `-Name` | CAF-aligned resource group name. |
| `-Location` | Azure region; `eastus` is East US. |
| `-Tag` | Hashtable of the mandatory governance tags. |

### Step 3: Configure Subscription-Scoped Cost Management Budget `budget-ibd-sandbox-monthly`

Create a subscription-scoped monthly cost budget so sandbox spend is visible and alertable before additional resources are deployed.

| Budget setting | Value |
| --- | --- |
| Name | `budget-ibd-sandbox-monthly` |
| Scope | Azure subscription |
| Amount | `$25.00 USD` per month |
| Reset period | Billing month / Monthly |
| Category | Cost |
| Start | `2026-12-01` |
| Expiration | `2028-12-30` |
| Alert 1 | Actual cost at 50% (`$12.50`, displayed as `$13` in Portal) |
| Alert 2 | Actual cost at 80% (`$20.00`) |
| Alert 3 | Actual cost at 100% (`$25.00`) |
| Alert action | Email to `<alert-email>` |

**Portal (concise)**

1. Open the subscription, then **Cost Management** → **Budgets** → **Add**.
2. Set scope to the subscription and name the budget `budget-ibd-sandbox-monthly`.
3. Set reset period to **Monthly**, creation/start date `2026-12-01`, and expiration `2028-12-30`.
4. Set amount to `25.00` USD and category to **Cost**.
5. Add actual-cost alerts at 50%, 80%, and 100%, each sending email to the operations recipient.
6. Create the budget.

**Azure CLI**

Replace `<alert-email>` with the operations mailbox before running. The command is subscription-scoped; omit `--resource-group`.

```bash
az consumption budget create \
  --budget-name budget-ibd-sandbox-monthly \
  --amount 25 \
  --category Cost \
  --time-grain Monthly \
  --start-date 2026-12-01 \
  --end-date 2028-12-30 \
  --notifications '{
    "actual-50": {
      "enabled": true,
      "operator": "GreaterThan",
      "threshold": 50,
      "contactEmails": ["<alert-email>"],
      "thresholdType": "Actual"
    },
    "actual-80": {
      "enabled": true,
      "operator": "GreaterThan",
      "threshold": 80,
      "contactEmails": ["<alert-email>"],
      "thresholdType": "Actual"
    },
    "actual-100": {
      "enabled": true,
      "operator": "GreaterThan",
      "threshold": 100,
      "contactEmails": ["<alert-email>"],
      "thresholdType": "Actual"
    }
  }'
```

| Flag | Purpose |
| --- | --- |
| `--budget-name` | CAF-aligned budget name. |
| `--amount` | Monthly cost ceiling in USD. |
| `--category Cost` | Evaluates spend in currency, matching the Portal Cost budget. |
| `--time-grain Monthly` | Resets on the billing month. |
| `--start-date` / `--end-date` | Budget window covering `2026-12-01` through `2028-12-30`. |
| `--notifications` | Actual-cost email alerts at 50%, 80%, and 100%. |

**Azure PowerShell**

```powershell
$alertEmail = "<alert-email>"

$notifications = @{
  "actual-50" = @{
    Enabled       = $true
    Operator      = "GreaterThan"
    Threshold     = 50
    ContactEmails = @($alertEmail)
    ThresholdType = "Actual"
  }
  "actual-80" = @{
    Enabled       = $true
    Operator      = "GreaterThan"
    Threshold     = 80
    ContactEmails = @($alertEmail)
    ThresholdType = "Actual"
  }
  "actual-100" = @{
    Enabled       = $true
    Operator      = "GreaterThan"
    Threshold     = 100
    ContactEmails = @($alertEmail)
    ThresholdType = "Actual"
  }
}

New-AzConsumptionBudget `
  -Name "budget-ibd-sandbox-monthly" `
  -Amount 25 `
  -Category Cost `
  -TimeGrain Monthly `
  -StartDate "2026-12-01" `
  -EndDate "2028-12-30" `
  -Notification $notifications
```

| Parameter | Purpose |
| --- | --- |
| `-Name` | CAF-aligned budget name. |
| `-Amount` | Monthly cost ceiling in USD. |
| `-Category Cost` | Currency-based cost budget. |
| `-TimeGrain Monthly` | Monthly reset period. |
| `-StartDate` / `-EndDate` | Budget effective window. |
| `-Notification` | Actual-cost email alerts at 50%, 80%, and 100%. |

## Validation & Verification Proof

Validation used the Portal for visual confirmation and both CLIs for machine-readable proof of name, region, provisioning state, tags, and budget configuration.

### Portal Resource Group Overview

The Overview blade for `rg-ibd-platform-sandbox-01` shows East US, a successful deployment state, and the four governance tags. Subscription ID is redacted.

![Azure Portal Overview for rg-ibd-platform-sandbox-01 in East US with governance tags and Subscription ID redacted](screenshots/02-portal-resource-group-overview.png)

### Azure CLI Validation

```bash
az group show --name rg-ibd-platform-sandbox-01 --output jsonc
```

Expected fields: `name` = `rg-ibd-platform-sandbox-01`, `location` = `eastus`, `properties.provisioningState` = `Succeeded`, and tags `CostCenter`, `Environment`, `Owner`, and `Ticket`.

![Cloud Shell Bash az group show output for rg-ibd-platform-sandbox-01 with Subscription ID redacted](screenshots/03-cli-resource-group-validation.png)

### Azure PowerShell Validation

```powershell
Get-AzResourceGroup -Name "rg-ibd-platform-sandbox-01" | Format-List ResourceGroupName, Location, ProvisioningState, Tags
```

Expected fields: `ResourceGroupName` = `rg-ibd-platform-sandbox-01`, `Location` = `eastus`, `ProvisioningState` = `Succeeded`, and the four governance tag keys.

![Cloud Shell PowerShell Get-AzResourceGroup output for rg-ibd-platform-sandbox-01](screenshots/04-powershell-resource-group-validation.png)

### Cost Management Budget Validation

The Budgets blade for `budget-ibd-sandbox-monthly` shows `$25.00 USD`, monthly reset, creation `12/1/2026`, expiration `12/30/2028`, and actual-cost alerts at 50% (`$13`), 80% (`$20`), and 100% (`$25`). Scope and alert recipients are redacted.

![Azure Portal Budgets blade for budget-ibd-sandbox-monthly with scope and alert recipients redacted](screenshots/05-portal-cost-budget-alerts.png)

**Azure CLI**

```bash
az consumption budget show --budget-name budget-ibd-sandbox-monthly --output jsonc
```

**Azure PowerShell**

```powershell
Get-AzConsumptionBudget -Name "budget-ibd-sandbox-monthly"
```

These commands confirm the budget name, amount, monthly grain, cost category, effective dates, and notification thresholds after Portal creation.

## Cost Impact & Cleanup Runbook

Resource groups and Cost Management budgets incur `$0.00/month`. Both remain active as the persistent sandbox foundation for upcoming infrastructure changes.

Use the following commands only when a repeatable teardown of this foundation is required.

**Azure CLI**

```bash
az consumption budget delete --budget-name budget-ibd-sandbox-monthly
az group delete --name rg-ibd-platform-sandbox-01 --yes --no-wait
```

**Azure PowerShell**

```powershell
Remove-AzConsumptionBudget -Name "budget-ibd-sandbox-monthly"
Remove-AzResourceGroup -Name "rg-ibd-platform-sandbox-01" -Force
```

Delete the budget first so the subscription no longer evaluates the sandbox ceiling, then delete the resource group. `--yes` / `-Force` skip the interactive confirmation prompt. `--no-wait` returns the CLI session immediately while Azure completes deletion.

## Security & Sanitization Checklist

- [x] Subscription IDs redacted in screenshots and command output
- [x] Tenant IDs redacted in screenshots and command output
- [x] Scope URIs redacted in screenshots and command output
- [x] Alert recipient email addresses redacted in screenshots and command output
- [x] Keys, tokens, and public IP addresses absent from committed evidence
- [x] Documentation uses `<alert-email>` placeholders in executable examples

Evidence in this change record is sanitized for public engineering review while remaining sufficient to confirm resource names, region, tags, provisioning state, and budget thresholds.
