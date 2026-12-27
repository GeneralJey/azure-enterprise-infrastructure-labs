# Lab 02 — Microsoft Entra ID Users, B2B Guests & Groups

**Change ticket:** `CHG-2026-1226A`  
**Organization:** Iron Blue Defender (`ironbluedefender.com`)  
**Author:** Jermaine Faltine  
**Status:** Implemented & Validated

This change establishes the Microsoft Entra ID identity foundation for Iron Blue Defender Cloud Security Operations. The work provisions internal members, invites one external B2B guest, builds assigned, Microsoft 365, and dynamic security groups, and exercises the full offboarding path of disable, session revocation, soft delete, and 30-day restore. Licensing and Azure RBAC assignments land on this identity plane in later changes.

## Change Request Summary

| Field | Value |
| --- | --- |
| Ticket | `CHG-2026-1226A` |
| Date | `2026-12-26` |
| Organization | Iron Blue Defender (`ironbluedefender.com`) |
| Requester | Elena Vasquez (Director of Cloud Security) |
| Author | Jermaine Faltine |
| Environment | Entra ID Tenant (`ironbluedefender.com`) |
| Cost Impact | `$0.00/month` |
| Status | Implemented & Validated |

## Business & Engineering Problem

Iron Blue Defender is expanding its Cloud Security Operations (SecOps) function ahead of Q1 2027. The expansion onboards three internal employees across SecOps and Platform Engineering, plus one external penetration-testing consultant from Partner Audit LLC. Those identities must exist in the `ironbluedefender.com` tenant before license assignment, group-based access, and collaboration workspaces can proceed.

Ad-hoc identity operations create security and audit gaps that a governed tenant cannot accept:

- Creating users one-off in the Portal, without a recorded UPN, department, and usage location, produces incomplete directory objects that later fail license assignment and dynamic membership evaluation.
- Granting Azure RBAC or application access directly to individual users bypasses group-based access control, so joiner, mover, and leaver events require hunting through role assignments instead of updating one membership.
- Sharing a contractor password with an external consultant collapses accountability, leaves a local credential in the tenant, and makes session revocation and offboarding unreliable.
- Deleting an account without first blocking sign-in and revoking refresh tokens leaves active sessions in place. Skipping the 30-day Deleted Users recycle bin turns a reversible offboarding error into a permanent identity loss.

Standardized Entra ID lifecycle controls close those gaps. Internal members are provisioned with a corporate UPN, `UsageLocation=US`, and a department value that dynamic rules can evaluate. External collaboration uses a B2B invitation so the guest authenticates with the home identity and the tenant stores no local password. Access is granted through CAF-aligned groups rather than user-level assignments. Offboarding follows a sequenced disable, revoke, soft-delete, and restore path that operations can repeat and auditors can reconstruct.

This change implements that identity lifecycle and records the validation evidence.

## Architecture Overview

```mermaid
flowchart TD
    Tenant["Iron Blue Defender Entra ID Tenant<br/>ironbluedefender.com"]
    Marcus["Marcus Vance<br/>Internal Member · SecOps"]
    Priya["Priya Nair<br/>Internal Member · SecOps"]
    Devon["Devon Brooks<br/>Internal Member · Platform Engineering"]
    Carlos["Carlos Mendez<br/>External B2B Guest · Partner Audit LLC<br/>#EXT#"]
    Analysts["grp-ibd-secops-analysts<br/>Assigned Security Group<br/>Marcus Vance · Priya Nair"]
    Collab["grp-ibd-secops-collab<br/>Microsoft 365 Group<br/>Owner: Jermaine Faltine<br/>Marcus Vance · Priya Nair"]
    Dynamic["grp-ibd-secops-dynamic<br/>Dynamic User Security Group<br/>department = SecOps and accountEnabled = true<br/>Marcus Vance · Priya Nair"]

    Tenant --> Marcus
    Tenant --> Priya
    Tenant --> Devon
    Tenant --> Carlos
    Marcus --> Analysts
    Priya --> Analysts
    Marcus --> Collab
    Priya --> Collab
    Marcus --> Dynamic
    Priya --> Dynamic
```

Internal members and the B2B guest land in the same tenant, then receive access through groups. `grp-ibd-secops-analysts` is the assigned security group for later RBAC. `grp-ibd-secops-collab` is the Microsoft 365 collaboration workspace owned by Jermaine Faltine. `grp-ibd-secops-dynamic` evaluates `(user.department -eq "SecOps") -and (user.accountEnabled -eq true)`, so Marcus Vance and Priya Nair join automatically and Devon Brooks remains excluded. Carlos Mendez is invited for external collaboration and is not placed in the SecOps groups by this change.

## Identity & Group Governance Blueprint

| User | UPN | Type | Title/Dept | Usage location | Provisioning method |
| --- | --- | --- | --- | --- | --- |
| Marcus Vance | `marcus.vance@ironbluedefender.com` | Member | SecOps | `US` | Individual Portal, Azure CLI, and Microsoft Graph create |
| Priya Nair | `priya.nair@ironbluedefender.com` | Member | SecOps | `US` | Bulk CSV onboarding |
| Devon Brooks | `devon.brooks@ironbluedefender.com` | Member | Platform Engineering | `US` | Bulk CSV onboarding |
| Carlos Mendez | Guest UPN issued by Entra ID (`#EXT#`) | Guest | Partner Audit LLC | `US` | B2B invitation to `carlos.mendez@partner-audit.example` |

| Group | CAF-aligned name | Group type | Membership type | Operational purpose |
| --- | --- | --- | --- | --- |
| SecOps analysts | `grp-ibd-secops-analysts` | Security | Assigned | Stable RBAC and application-access principal for named SecOps members. |
| SecOps collaboration | `grp-ibd-secops-collab` | Microsoft 365 | Assigned | Shared mailbox, calendar, and workspace for SecOps collaboration. Owner: Jermaine Faltine. Mail: `grp-ibd-secops-collab@ironbluedefender.com`. |
| Active SecOps users | `grp-ibd-secops-dynamic` | Security | Dynamic user | Automatically includes enabled users whose department is `SecOps`. Rule: `(user.department -eq "SecOps") -and (user.accountEnabled -eq true)`. |

`UsageLocation=US` is mandatory before a license can be assigned. Microsoft 365 license SKUs are sold and enforced by country or region, and Entra ID rejects license assignment when `usageLocation` is empty. Setting the value at provisioning time keeps later licensing changes from stalling on incomplete user objects.

Security, Microsoft 365, and dynamic groups serve distinct operational roles. An assigned security group is the access-control object for Azure RBAC and enterprise applications; membership changes only when an operator adds or removes a principal. A Microsoft 365 group provisions collaboration resources with the membership, which is why SecOps needs a dedicated workspace separate from the RBAC group. A dynamic user security group evaluates directory attributes on every relevant user change, so a department move or account disable updates membership without a manual roster edit. Using all three types keeps access, collaboration, and attribute-driven population from sharing one overloaded group.

Group names follow the CAF-aligned pattern `grp-ibd-<team>-<purpose>` so operators can identify organization, team, and function from the name alone.

## Implementation (Azure Portal, Azure CLI & Microsoft Graph PowerShell)

Execution used Azure Portal for visual confirmation, Azure CLI in Cloud Shell, and Microsoft Graph PowerShell. Commands below use placeholders where a live tenant value or secret would otherwise appear. Connect Microsoft Graph PowerShell before the Graph cmdlets:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All","Group.ReadWrite.All","Directory.AccessAsUser.All","User.Invite.All"
```

| Scope | Purpose |
| --- | --- |
| `User.ReadWrite.All` | Create, update, disable, and delete users. |
| `Group.ReadWrite.All` | Create groups and manage membership. |
| `Directory.AccessAsUser.All` | Restore and permanently purge deleted directory objects. |
| `User.Invite.All` | Send B2B guest invitations. |

### Task 1 — Individual User Provisioning (`marcus.vance@ironbluedefender.com`)

Provision the first SecOps member as a complete directory object: corporate UPN, enabled account, department `SecOps`, and `UsageLocation=US`. Department and usage location are required later for dynamic membership and licensing.

**Portal (concise)**

1. Open **Microsoft Entra ID** → **Users** → **New user** → **Create new user**.
2. Set **User principal name** to `marcus.vance`, domain `ironbluedefender.com`, and **Display name** to `Marcus Vance`.
3. Auto-generate the initial password, leave **Account enabled** selected, and require a password change at first sign-in.
4. On **Properties**, set first name `Marcus`, last name `Vance`, user type **Member**, department `SecOps`, and usage location **United States**.
5. Review and create.

![Azure Portal Review + create for Marcus Vance with UPN marcus.vance@ironbluedefender.com, department SecOps, and usage location United States](screenshots/01-create-user-marcus-vance.png)

The Review + create blade confirms the corporate UPN, Member user type, department `SecOps`, usage location United States, and an enabled account. The initial password remains masked.

**Azure CLI**

```bash
az ad user create \
  --display-name "Marcus Vance" \
  --user-principal-name marcus.vance@ironbluedefender.com \
  --password '<temporary-password>' \
  --force-change-password-next-sign-in true \
  --mail-nickname marcus.vance

az ad user update \
  --id marcus.vance@ironbluedefender.com \
  --given-name Marcus \
  --surname Vance \
  --department SecOps \
  --usage-location US
```

| Flag | Purpose |
| --- | --- |
| `--display-name` | Directory display name shown in Portal and group membership lists. |
| `--user-principal-name` | Tenant-unique sign-in name on `ironbluedefender.com`. |
| `--password` | Initial credential. Documentation uses `<temporary-password>`; the operator supplies the live value at runtime. |
| `--force-change-password-next-sign-in true` | Requires the user to replace the initial password at first sign-in. |
| `--mail-nickname` | Mail alias derived from the UPN local part. |
| `--department` | Attribute evaluated by the dynamic SecOps membership rule. |
| `--usage-location` | ISO country code required before license assignment. `US` is United States. |

**Microsoft Graph PowerShell**

```powershell
$passwordProfile = @{
  Password                      = '<temporary-password>'
  ForceChangePasswordNextSignIn = $true
}

New-MgUser `
  -DisplayName "Marcus Vance" `
  -UserPrincipalName "marcus.vance@ironbluedefender.com" `
  -MailNickname "marcus.vance" `
  -AccountEnabled `
  -PasswordProfile $passwordProfile `
  -GivenName "Marcus" `
  -Surname "Vance" `
  -Department "SecOps" `
  -UsageLocation "US"
```

| Parameter | Purpose |
| --- | --- |
| `-UserPrincipalName` | Tenant-unique sign-in name. |
| `-PasswordProfile` | Initial password and forced change at next sign-in. The password value is `<temporary-password>`. |
| `-AccountEnabled` | Leaves the account able to sign in after creation. |
| `-Department` | Dynamic-membership attribute. |
| `-UsageLocation` | Licensing prerequisite; `US` matches the Portal United States selection. |

### Task 2 — Bulk CSV Onboarding (`priya.nair@ironbluedefender.com`, `devon.brooks@ironbluedefender.com`)

Onboard the remaining internal members from a CSV so display name, UPN, department, and usage location stay consistent. Priya Nair joins SecOps. Devon Brooks joins Platform Engineering and is the later offboarding subject.

**Portal bulk-create CSV**

Portal bulk create expects the Microsoft Entra `version:v1.0` template. Download the template from **Users** → **Bulk operations** → **Bulk create**, then populate one row per user. **Block sign in** = `No` leaves the account enabled.

```csv
version:v1.0
Name [displayName] Required,User principal name [userPrincipalName] Required,Initial password [passwordProfile] Required,Block sign in (Yes/No) [accountEnabled] Required,First name [givenName],Last name [surname],Department [department],Usage location [usageLocation]
Priya Nair,priya.nair@ironbluedefender.com,<temporary-password>,No,Priya,Nair,SecOps,US
Devon Brooks,devon.brooks@ironbluedefender.com,<temporary-password>,No,Devon,Brooks,Platform Engineering,US
```

Upload the file, wait for the bulk operation to succeed, and confirm both users appear under **All users** with the intended department and usage location.

**Azure CLI**

For CLI onboarding, use a headered operational CSV without the Portal `version:v1.0` line. `tail -n +2` skips the header so the loop reads only user rows. Replace the password field with the live initial password at runtime; committed examples keep `<temporary-password>`.

```csv
DisplayName,UserPrincipalName,Password,GivenName,Surname,Department,UsageLocation
Priya Nair,priya.nair@ironbluedefender.com,<temporary-password>,Priya,Nair,SecOps,US
Devon Brooks,devon.brooks@ironbluedefender.com,<temporary-password>,Devon,Brooks,Platform Engineering,US
```

```bash
tail -n +2 ibd_onboarding.csv | while IFS=, read -r displayName upn password givenName surname department usageLocation
do
  az ad user create \
    --display-name "$displayName" \
    --user-principal-name "$upn" \
    --password "$password" \
    --force-change-password-next-sign-in true \
    --mail-nickname "${upn%@*}"

  az ad user update \
    --id "$upn" \
    --given-name "$givenName" \
    --surname "$surname" \
    --department "$department" \
    --usage-location "$usageLocation"
done
```

| Flag / construct | Purpose |
| --- | --- |
| `tail -n +2` | Skips the CSV header row. |
| `IFS=, read -r` | Splits each row on commas into identity attributes. |
| `${upn%@*}` | Derives the mail nickname from the UPN local part. |
| `az ad user create` | Creates the enabled member with a forced password change. |
| `az ad user update` | Stamps given name, surname, department, and usage location after create. |

**Microsoft Graph PowerShell**

```powershell
Import-Csv -Path .\ibd_onboarding.csv | ForEach-Object {
  $passwordProfile = @{
    Password                      = $_.Password
    ForceChangePasswordNextSignIn = $true
  }

  New-MgUser `
    -DisplayName $_.DisplayName `
    -UserPrincipalName $_.UserPrincipalName `
    -MailNickname ($_.UserPrincipalName.Split('@')[0]) `
    -AccountEnabled `
    -PasswordProfile $passwordProfile `
    -GivenName $_.GivenName `
    -Surname $_.Surname `
    -Department $_.Department `
    -UsageLocation $_.UsageLocation
}
```

| Parameter | Purpose |
| --- | --- |
| `Import-Csv` | Reads one object per onboarding row. |
| `ForEach-Object` | Creates each user with the same Graph properties used for Marcus Vance. |
| `$_.Password` | Supplies the initial password from the CSV at runtime. Committed CSV examples use `<temporary-password>`. |
| `-Department` / `-UsageLocation` | Writes the attributes required for dynamic membership and later licensing. |

### Task 3 — External B2B Guest Collaboration (`carlos.mendez@partner-audit.example`)

Invite the Partner Audit LLC consultant as a B2B guest. Entra ID federates authentication to the guest's home identity, so Iron Blue Defender stores no local password for Carlos Mendez. After redemption, Entra ID issues a guest UPN in `#EXT#` form. Guest UPNs are formatted with the tenant's initial `.onmicrosoft.com` domain, which is why later lookup and teardown use the invited mail address rather than a constructed corporate UPN.

**Portal (concise)**

1. Open **Microsoft Entra ID** → **Users** → **New user** → **Invite external user**.
2. Set **Email** to `carlos.mendez@partner-audit.example` and **Display name** to `Carlos Mendez (External)`.
3. Send the invitation message with the Q1 2027 Security Assessment welcome text for `CHG-2026-1226A`.
4. On **Properties**, set first name `Carlos`, last name `Mendez`, user type **Guest**, company name `Partner Audit LLC`, and usage location **United States**.
5. Review and invite.

![Azure Portal Review + invite for Carlos Mendez with invited email carlos.mendez@partner-audit.example, Guest user type, and company Partner Audit LLC](screenshots/02-invite-external-guest-carlos-mendez.png)

The Review + invite blade confirms the external email, Guest user type, Partner Audit LLC company name, United States usage location, and the invitation message. Cc recipient and invite redirect URL are redacted.

![Azure Portal Overview for Carlos Mendez External showing Guest user type, Enabled account, and Pending acceptance B2B invitation](screenshots/03-external-guest-user-overview.png)

The Overview blade shows the guest as Enabled with B2B invitation state Pending acceptance. Entra ID issued the `#EXT#` guest UPN on the tenant initial domain. Object ID and created date are redacted.

**Azure CLI**

`az ad user create` provisions local members. B2B guests are invited through Microsoft Graph `/v1.0/invitations`.

```bash
az rest \
  --method POST \
  --uri "https://graph.microsoft.com/v1.0/invitations" \
  --headers "Content-Type=application/json" \
  --body '{
    "invitedUserEmailAddress": "carlos.mendez@partner-audit.example",
    "inviteRedirectUrl": "https://myapps.microsoft.com",
    "sendInvitationMessage": true,
    "invitedUserDisplayName": "Carlos Mendez (External)",
    "invitedUserMessageInfo": {
      "customizedMessageBody": "Welcome to Iron Blue Defender Q1 2027 Security Assessment (CHG-2026-1226A)"
    }
  }'

GUEST_ID=$(az ad user list \
  --filter "mail eq 'carlos.mendez@partner-audit.example'" \
  --query "[0].id" -o tsv)

az ad user update \
  --id "$GUEST_ID" \
  --given-name Carlos \
  --surname Mendez \
  --usage-location US
```

| Flag | Purpose |
| --- | --- |
| `--method POST` | Creates the invitation through Microsoft Graph. |
| `--uri` | Graph invitations endpoint. |
| `invitedUserEmailAddress` | External mailbox that receives the B2B invitation. |
| `inviteRedirectUrl` | Destination after the guest redeems the invitation. |
| `sendInvitationMessage` | Sends the invitation email from Entra ID. |
| `--filter "mail eq ..."` | Resolves the guest by invited mail address instead of a constructed `#EXT#` UPN. |
| `--usage-location US` | Sets the licensing country code on the guest object. |

**Microsoft Graph PowerShell**

```powershell
New-MgInvitation `
  -InvitedUserEmailAddress "carlos.mendez@partner-audit.example" `
  -InviteRedirectUrl "https://myapps.microsoft.com" `
  -SendInvitationMessage:$true `
  -InvitedUserDisplayName "Carlos Mendez (External)" `
  -InvitedUserMessageInfo @{
    CustomizedMessageBody = "Welcome to Iron Blue Defender Q1 2027 Security Assessment (CHG-2026-1226A)"
  }

$guest = Get-MgUser -Filter "mail eq 'carlos.mendez@partner-audit.example'"

Update-MgUser `
  -UserId $guest.Id `
  -GivenName "Carlos" `
  -Surname "Mendez" `
  -UsageLocation "US"
```

| Parameter | Purpose |
| --- | --- |
| `-InvitedUserEmailAddress` | External identity that authenticates the guest. |
| `-SendInvitationMessage` | Delivers the invitation from the tenant. |
| `-Filter "mail eq ..."` | Locates the guest object by invited mail after Entra ID issues the `#EXT#` UPN. |
| `-UsageLocation` | Licensing prerequisite on the guest account. |

### Task 4 — Enterprise Group Architecture (Assigned Security, Microsoft 365, and Dynamic User Security)

Create the three SecOps groups and populate them according to each group's membership model. Assigned groups receive explicit members. The Microsoft 365 group also receives an owner. The dynamic group receives a membership rule and no manual member adds.

#### Assigned Security Group `grp-ibd-secops-analysts`

This security group is the named-access principal for SecOps analysts. Members are Marcus Vance and Priya Nair.

**Portal (concise)**

1. Open **Microsoft Entra ID** → **Groups** → **New group**.
2. Set **Group type** to **Security** and **Membership type** to **Assigned**.
3. Set **Group name** to `grp-ibd-secops-analysts` and the description to `Iron Blue Defender SecOps Analysts - RBAC Access`.
4. Add members Marcus Vance and Priya Nair.
5. Create the group.

![Azure Portal Overview for grp-ibd-secops-analysts showing Security type, Assigned membership, and two direct user members](screenshots/04-assigned-security-group-overview.png)

The Overview blade confirms Security type, Assigned membership, Cloud source, two direct user members, and one owner. Object ID and created timestamp are redacted.

**Azure CLI**

```bash
az ad group create \
  --display-name grp-ibd-secops-analysts \
  --mail-nickname grp-ibd-secops-analysts \
  --description "Iron Blue Defender SecOps Analysts - RBAC Access"

MARCUS_ID=$(az ad user show --id marcus.vance@ironbluedefender.com --query id -o tsv)
PRIYA_ID=$(az ad user show --id priya.nair@ironbluedefender.com --query id -o tsv)

az ad group member add --group grp-ibd-secops-analysts --member-id "$MARCUS_ID"
az ad group member add --group grp-ibd-secops-analysts --member-id "$PRIYA_ID"
```

| Flag | Purpose |
| --- | --- |
| `--display-name` | CAF-aligned group name. |
| `--mail-nickname` | Unique alias required at group creation. |
| `--description` | States the RBAC-oriented purpose of the assigned security group. |
| `--member-id` | Object ID of the user added to the assigned membership. |

**Microsoft Graph PowerShell**

```powershell
$analysts = New-MgGroup `
  -DisplayName "grp-ibd-secops-analysts" `
  -MailEnabled:$false `
  -MailNickname "grp-ibd-secops-analysts" `
  -SecurityEnabled `
  -Description "Iron Blue Defender SecOps Analysts - RBAC Access"

$marcus = Get-MgUser -UserId "marcus.vance@ironbluedefender.com"
$priya  = Get-MgUser -UserId "priya.nair@ironbluedefender.com"

New-MgGroupMember -GroupId $analysts.Id -DirectoryObjectId $marcus.Id
New-MgGroupMember -GroupId $analysts.Id -DirectoryObjectId $priya.Id
```

| Parameter | Purpose |
| --- | --- |
| `-SecurityEnabled` | Creates a security group that can receive Azure RBAC and application assignments. |
| `-MailEnabled:$false` | Keeps the group a security group rather than a mail-enabled distribution or Microsoft 365 group. |
| `-DirectoryObjectId` | Object ID of the member added to the group. |

#### Microsoft 365 Group `grp-ibd-secops-collab`

This Microsoft 365 group provisions the SecOps collaboration workspace, including the group mailbox `grp-ibd-secops-collab@ironbluedefender.com`. Jermaine Faltine is the owner. Members are Marcus Vance and Priya Nair.

**Portal (concise)**

1. Open **Microsoft Entra ID** → **Groups** → **New group**.
2. Set **Group type** to **Microsoft 365** and **Membership type** to **Assigned**.
3. Set **Group name** to `grp-ibd-secops-collab` and the description to `Iron Blue Defender SecOps Collaboration - Shared Workspace`.
4. Add owner Jermaine Faltine and members Marcus Vance and Priya Nair.
5. Create the group.

![Azure Portal Overview for grp-ibd-secops-collab showing Microsoft 365 type, group email, two members, and one owner](screenshots/05-microsoft-365-collaboration-group.png)

The Overview blade confirms Microsoft 365 type, Assigned membership, group email `grp-ibd-secops-collab@ironbluedefender.com`, two direct user members, and one owner. Object ID and created timestamp are redacted.

**Azure CLI**

Microsoft 365 groups are created through Microsoft Graph because they require `groupTypes=["Unified"]`.

```bash
az rest \
  --method POST \
  --uri "https://graph.microsoft.com/v1.0/groups" \
  --headers "Content-Type=application/json" \
  --body '{
    "displayName": "grp-ibd-secops-collab",
    "description": "Iron Blue Defender SecOps Collaboration - Shared Workspace",
    "mailEnabled": true,
    "mailNickname": "grp-ibd-secops-collab",
    "securityEnabled": false,
    "groupTypes": ["Unified"],
    "visibility": "Private"
  }'

COLLAB_ID=$(az ad group show --group grp-ibd-secops-collab --query id -o tsv)
OWNER_ID=$(az ad signed-in-user show --query id -o tsv)
MARCUS_ID=$(az ad user show --id marcus.vance@ironbluedefender.com --query id -o tsv)
PRIYA_ID=$(az ad user show --id priya.nair@ironbluedefender.com --query id -o tsv)

az rest --method POST \
  --uri "https://graph.microsoft.com/v1.0/groups/${COLLAB_ID}/owners/\$ref" \
  --headers "Content-Type=application/json" \
  --body "{\"@odata.id\": \"https://graph.microsoft.com/v1.0/directoryObjects/${OWNER_ID}\"}"

az ad group member add --group grp-ibd-secops-collab --member-id "$MARCUS_ID"
az ad group member add --group grp-ibd-secops-collab --member-id "$PRIYA_ID"
```

| Flag / property | Purpose |
| --- | --- |
| `groupTypes: ["Unified"]` | Creates a Microsoft 365 group rather than a security group. |
| `mailEnabled: true` | Provisions the group mailbox `grp-ibd-secops-collab@ironbluedefender.com`. |
| `visibility: Private` | Restricts workspace visibility to owners and members. |
| `/owners/$ref` | Assigns the signed-in operator as group owner. |
| `az ad signed-in-user show` | Resolves the current operator object ID for the owner assignment. |

**Microsoft Graph PowerShell**

```powershell
$collab = New-MgGroup `
  -DisplayName "grp-ibd-secops-collab" `
  -Description "Iron Blue Defender SecOps Collaboration - Shared Workspace" `
  -MailEnabled `
  -MailNickname "grp-ibd-secops-collab" `
  -SecurityEnabled:$false `
  -GroupTypes @("Unified") `
  -Visibility "Private"

$owner  = Get-MgUser -UserId (Get-MgContext).Account
$marcus = Get-MgUser -UserId "marcus.vance@ironbluedefender.com"
$priya  = Get-MgUser -UserId "priya.nair@ironbluedefender.com"

New-MgGroupOwnerByRef -GroupId $collab.Id -BodyParameter @{
  "@odata.id" = "https://graph.microsoft.com/v1.0/directoryObjects/$($owner.Id)"
}

New-MgGroupMember -GroupId $collab.Id -DirectoryObjectId $marcus.Id
New-MgGroupMember -GroupId $collab.Id -DirectoryObjectId $priya.Id
```

| Parameter | Purpose |
| --- | --- |
| `-GroupTypes @("Unified")` | Creates the Microsoft 365 collaboration group. |
| `-MailEnabled` | Enables the group mailbox. |
| `-Visibility "Private"` | Limits membership visibility to the collaboration group. |
| `New-MgGroupOwnerByRef` | Assigns Jermaine Faltine as owner when that operator is signed in. |

#### Dynamic User Security Group `grp-ibd-secops-dynamic`

This security group calculates membership from directory attributes. The rule `(user.department -eq "SecOps") -and (user.accountEnabled -eq true)` includes enabled SecOps users and excludes Platform Engineering.

**Portal (concise)**

1. Open **Microsoft Entra ID** → **Groups** → **New group**.
2. Set **Group type** to **Security** and **Membership type** to **Dynamic User**.
3. Set **Group name** to `grp-ibd-secops-dynamic` and the description to `Iron Blue Defender SecOps - Dynamic Membership (Active SecOps Users)`.
4. Open **Add dynamic query**, then enter the rule `(user.department -eq "SecOps") -and (user.accountEnabled -eq true)`.
5. On **Validate Rules**, add Marcus Vance, Priya Nair, and Devon Brooks, then validate.
6. Save the rule and create the group.

![Azure Portal Validate Rules for the dynamic SecOps membership rule showing Marcus Vance and Priya Nair matching and Devon Brooks excluded](screenshots/06-validate-dynamic-membership-rules.png)

Validate Rules confirms Marcus Vance and Priya Nair match the rule. Devon Brooks fails because department is Platform Engineering, even though the account is enabled.

![Azure Portal Overview for grp-ibd-secops-dynamic showing Dynamic membership, Security type, and membership processing not yet started](screenshots/07-dynamic-security-group-overview.png)

This Overview was captured before rule evaluation finished. Membership type is Dynamic, group type is Security, total members is `0`, and dynamic rules processing status is Not started. Final populated membership is verified in Cloud Shell in Task 6.

**Azure CLI**

```bash
az rest \
  --method POST \
  --uri "https://graph.microsoft.com/v1.0/groups" \
  --headers "Content-Type=application/json" \
  --body '{
    "displayName": "grp-ibd-secops-dynamic",
    "description": "Iron Blue Defender SecOps - Dynamic Membership (Active SecOps Users)",
    "mailEnabled": false,
    "mailNickname": "grp-ibd-secops-dynamic",
    "securityEnabled": true,
    "groupTypes": ["DynamicMembership"],
    "membershipRule": "(user.department -eq \"SecOps\") -and (user.accountEnabled -eq true)",
    "membershipRuleProcessingState": "On"
  }'
```

| Property | Purpose |
| --- | --- |
| `groupTypes: ["DynamicMembership"]` | Marks the group as rule-driven rather than assigned. |
| `membershipRule` | Includes enabled users whose department equals `SecOps`. |
| `membershipRuleProcessingState: On` | Starts evaluation so matching users are added automatically. |
| `securityEnabled: true` | Keeps the dynamic group usable for later access assignments. |

**Microsoft Graph PowerShell**

```powershell
New-MgGroup `
  -DisplayName "grp-ibd-secops-dynamic" `
  -Description "Iron Blue Defender SecOps - Dynamic Membership (Active SecOps Users)" `
  -MailEnabled:$false `
  -MailNickname "grp-ibd-secops-dynamic" `
  -SecurityEnabled `
  -GroupTypes @("DynamicMembership") `
  -MembershipRule '(user.department -eq "SecOps") -and (user.accountEnabled -eq true)' `
  -MembershipRuleProcessingState "On"
```

| Parameter | Purpose |
| --- | --- |
| `-GroupTypes @("DynamicMembership")` | Creates the dynamic user security group. |
| `-MembershipRule` | Department and account-enabled expression evaluated by Entra ID. |
| `-MembershipRuleProcessingState "On"` | Enables continuous membership processing. |

### Task 5 — Offboarding, Session Revocation, Soft Delete & 30-Day Recovery (`devon.brooks@ironbluedefender.com`)

Exercise the Platform Engineering leaver path on Devon Brooks. Block sign-in first, revoke active sessions, soft-delete the user into the 30-day recycle bin, then restore the account and confirm it is enabled. This sequence is the repeatable offboarding control for the tenant.

**Portal (concise)**

1. Open **Devon Brooks** → **Properties** → **Settings**.
2. Clear **Account enabled** and save.
3. From Overview, select **Revoke sessions** and confirm.
4. Confirm Overview shows Account status **Disabled**.
5. Select **Delete** and confirm the 30-day restore notice.
6. Open **Users** → **Deleted users**, select Devon Brooks, and restore the user.
7. Open the restored user Overview and confirm Account status **Enabled**.

![Azure Portal Settings for Devon Brooks with Account enabled cleared and usage location United States](screenshots/08-disable-devon-brooks-account.png)

Settings shows **Account enabled** cleared while usage location remains United States. Saving this change blocks new sign-in.

![Azure Portal confirmation prompt to revoke all sessions for Devon Brooks](screenshots/09-revoke-devon-brooks-sessions.png)

The revoke-sessions prompt requires Devon Brooks to sign in again from all devices. Object ID is redacted.

![Azure Portal Overview for Devon Brooks showing Account status Disabled](screenshots/10-devon-brooks-account-disabled.png)

Overview confirms the member account is Disabled after sign-in was blocked. Object ID and created date are redacted.

![Azure Portal delete confirmation for Devon Brooks stating the user can be reinstated up to 30 days after deletion](screenshots/11-delete-devon-brooks-confirmation.png)

The delete confirmation records that the user can be reinstated up to 30 days after deletion, with zero associated roles and groups.

![Azure Portal Deleted users restore confirmation for Devon Brooks](screenshots/12-restore-devon-brooks-user.png)

Deleted users shows Devon Brooks selected for restore. User principal name, deletion timestamps, and Object ID are redacted.

![Azure Portal Overview for Devon Brooks after restore showing Account status Enabled](screenshots/13-devon-brooks-restored-enabled.png)

Devon Brooks was restored from Deleted Users and verified active on Overview, with Account status **Enabled**. Object ID and created date are redacted.

**Azure CLI**

```bash
az ad user update \
  --id devon.brooks@ironbluedefender.com \
  --account-enabled false

az rest \
  --method POST \
  --uri "https://graph.microsoft.com/v1.0/users/devon.brooks@ironbluedefender.com/revokeSignInSessions"

az ad user delete --id devon.brooks@ironbluedefender.com

DELETED_ID=$(az rest \
  --method GET \
  --uri "https://graph.microsoft.com/v1.0/directory/deletedItems/microsoft.graph.user" \
  --query "value[?userPrincipalName=='devon.brooks@ironbluedefender.com'].id | [0]" \
  -o tsv)

az rest \
  --method POST \
  --uri "https://graph.microsoft.com/v1.0/directory/deletedItems/${DELETED_ID}/restore"
```

| Flag / endpoint | Purpose |
| --- | --- |
| `--account-enabled false` | Blocks sign-in while the user object remains in the tenant. |
| `/revokeSignInSessions` | Invalidates refresh tokens so existing sessions cannot continue. |
| `az ad user delete` | Soft-deletes the user into Deleted Users for 30 days. |
| `/directory/deletedItems/.../restore` | Restores the soft-deleted user during the retention window. |

**Microsoft Graph PowerShell**

```powershell
Update-MgUser -UserId "devon.brooks@ironbluedefender.com" -AccountEnabled:$false

Revoke-MgUserSignInSession -UserId "devon.brooks@ironbluedefender.com"

Remove-MgUser -UserId "devon.brooks@ironbluedefender.com"

$deleted = Get-MgDirectoryDeletedItemAsUser -Filter "userPrincipalName eq 'devon.brooks@ironbluedefender.com'"

Restore-MgDirectoryDeletedItem -DirectoryObjectId $deleted.Id
```

| Cmdlet | Purpose |
| --- | --- |
| `Update-MgUser -AccountEnabled:$false` | Disables the account before deletion. |
| `Revoke-MgUserSignInSession` | Revokes refresh tokens and active sessions. |
| `Remove-MgUser` | Soft-deletes the user. |
| `Get-MgDirectoryDeletedItemAsUser` | Locates the user in the 30-day Deleted Users container. |
| `Restore-MgDirectoryDeletedItem` | Restores the deleted directory object. |

### Task 6 — End-to-End Validation & Negative Proof-of-Enforcement

Validate assigned, Microsoft 365, and dynamic membership in Cloud Shell, confirm the restored user inventory, and prove that Entra ID rejects a duplicate UPN.

**Azure CLI**

```bash
az ad group member list \
  --group "grp-ibd-secops-analysts" \
  --query "[].{Name:displayName, UPN:userPrincipalName}" \
  -o table

az ad group member list \
  --group "grp-ibd-secops-collab" \
  --query "[].{Name:displayName, UPN:userPrincipalName}" \
  -o table

az ad user list \
  --query "[?ends_with(userPrincipalName,'@ironbluedefender.com')].{Name:displayName, UPN:userPrincipalName, Dept:department, Loc:usageLocation, Enabled:accountEnabled}" \
  -o table

az ad group member list \
  --group "grp-ibd-secops-dynamic" \
  --query "[].{Name:displayName, UPN:userPrincipalName}" \
  -o table
```

| Command | Expected result |
| --- | --- |
| Assigned group member list | Marcus Vance and Priya Nair. |
| Microsoft 365 group member list | Marcus Vance and Priya Nair. |
| Corporate user inventory | Marcus Vance, Priya Nair, and Devon Brooks on `@ironbluedefender.com`, with Devon restored. Tenant utility and administrative rows are redacted in the evidence screenshot. |
| Dynamic group member list | Marcus Vance and Priya Nair after rule processing. Devon Brooks remains excluded. |

![Cloud Shell az ad group member list output for grp-ibd-secops-analysts and grp-ibd-secops-collab showing Marcus Vance and Priya Nair](screenshots/14-cli-verify-assigned-group-members.png)

Cloud Shell confirms both the assigned security group and the Microsoft 365 collaboration group contain Marcus Vance and Priya Nair.

**Negative test — duplicate UPN**

```bash
az ad user create \
  --display-name "Marcus Duplicate" \
  --user-principal-name "marcus.vance@ironbluedefender.com" \
  --password '<temporary-password>'
```

Entra ID enforces tenant-wide UPN uniqueness. The create fails with:

```text
Another object with the same value for property userPrincipalName already exists.
```

![Cloud Shell user inventory, dynamic group membership for Marcus Vance and Priya Nair, and duplicate UPN error for marcus.vance@ironbluedefender.com](screenshots/15-cli-verify-users-and-duplicate-upn.png)

Cloud Shell shows the corporate user inventory, dynamic group membership for Marcus Vance and Priya Nair, and the duplicate-UPN rejection. Administrative and tenant utility rows, plus the runtime password argument, are redacted.

**Microsoft Graph PowerShell**

```powershell
Get-MgGroupMember -GroupId (Get-MgGroup -Filter "displayName eq 'grp-ibd-secops-analysts'").Id |
  ForEach-Object { Get-MgUser -UserId $_.Id } |
  Select-Object DisplayName, UserPrincipalName

Get-MgGroupMember -GroupId (Get-MgGroup -Filter "displayName eq 'grp-ibd-secops-collab'").Id |
  ForEach-Object { Get-MgUser -UserId $_.Id } |
  Select-Object DisplayName, UserPrincipalName

Get-MgGroupMember -GroupId (Get-MgGroup -Filter "displayName eq 'grp-ibd-secops-dynamic'").Id |
  ForEach-Object { Get-MgUser -UserId $_.Id } |
  Select-Object DisplayName, UserPrincipalName

Get-MgUser -Filter "endswith(userPrincipalName,'@ironbluedefender.com')" |
  Select-Object DisplayName, UserPrincipalName, Department, UsageLocation, AccountEnabled
```

These cmdlets confirm the same membership and inventory results after Portal and CLI execution.

## Cost Impact & Cleanup / Permanent Purge Runbook

All provisioned users and groups incur `$0.00/month`. The identities remain in the tenant as the active identity foundation for upcoming licensing and RBAC deployments.

Use the following commands only when a repeatable teardown and permanent purge of this identity set is required. Resolve the external guest by `mail eq 'carlos.mendez@partner-audit.example'` rather than a constructed `#EXT#@ironbluedefender.com` UPN, because Entra ID formats B2B guest UPNs with the tenant's initial `.onmicrosoft.com` domain.

**Azure CLI**

```bash
# Capture object IDs before deletion. Guest lookup uses invited mail, not a constructed #EXT# UPN.
MARCUS_ID=$(az ad user show --id marcus.vance@ironbluedefender.com --query id -o tsv)
PRIYA_ID=$(az ad user show --id priya.nair@ironbluedefender.com --query id -o tsv)
DEVON_ID=$(az ad user show --id devon.brooks@ironbluedefender.com --query id -o tsv)
CARLOS_ID=$(az ad user list --filter "mail eq 'carlos.mendez@partner-audit.example'" --query "[0].id" -o tsv)
COLLAB_ID=$(az ad group show --group grp-ibd-secops-collab --query id -o tsv)

# Remove the three groups. Microsoft 365 groups soft-delete into deletedItems.
az ad group delete --group grp-ibd-secops-analysts
az ad group delete --group grp-ibd-secops-dynamic
az ad group delete --group grp-ibd-secops-collab

# Soft-delete all four users.
az ad user delete --id "$MARCUS_ID"
az ad user delete --id "$PRIYA_ID"
az ad user delete --id "$DEVON_ID"
az ad user delete --id "$CARLOS_ID"

# Permanently purge the four users from deletedItems.
for USER_ID in "$MARCUS_ID" "$PRIYA_ID" "$DEVON_ID" "$CARLOS_ID"; do
  az rest --method DELETE --uri "https://graph.microsoft.com/v1.0/directory/deletedItems/${USER_ID}"
done

# Permanently purge the soft-deleted Microsoft 365 group.
az rest --method DELETE --uri "https://graph.microsoft.com/v1.0/directory/deletedItems/${COLLAB_ID}"
```

**Microsoft Graph PowerShell**

```powershell
$marcus = Get-MgUser -UserId "marcus.vance@ironbluedefender.com"
$priya  = Get-MgUser -UserId "priya.nair@ironbluedefender.com"
$devon  = Get-MgUser -UserId "devon.brooks@ironbluedefender.com"
$carlos = Get-MgUser -Filter "mail eq 'carlos.mendez@partner-audit.example'"
$analysts = Get-MgGroup -Filter "displayName eq 'grp-ibd-secops-analysts'"
$dynamic  = Get-MgGroup -Filter "displayName eq 'grp-ibd-secops-dynamic'"
$collab   = Get-MgGroup -Filter "displayName eq 'grp-ibd-secops-collab'"

Remove-MgGroup -GroupId $analysts.Id
Remove-MgGroup -GroupId $dynamic.Id
Remove-MgGroup -GroupId $collab.Id

Remove-MgUser -UserId $marcus.Id
Remove-MgUser -UserId $priya.Id
Remove-MgUser -UserId $devon.Id
Remove-MgUser -UserId $carlos.Id

Remove-MgDirectoryDeletedItem -DirectoryObjectId $marcus.Id
Remove-MgDirectoryDeletedItem -DirectoryObjectId $priya.Id
Remove-MgDirectoryDeletedItem -DirectoryObjectId $devon.Id
Remove-MgDirectoryDeletedItem -DirectoryObjectId $carlos.Id
Remove-MgDirectoryDeletedItem -DirectoryObjectId $collab.Id
```

Delete groups first so membership is removed before the user objects. Soft-delete the four users, then permanently purge those users from `deletedItems`. Microsoft 365 group `grp-ibd-secops-collab` also enters the deleted-items container and must be purged separately. Assigned and dynamic security groups are removed by the group delete and do not require the Microsoft 365 soft-delete purge path. Guest lookup by invited mail keeps the Carlos Mendez purge reliable after Entra ID issues the `#EXT#` UPN.

## Security & Sanitization Checklist

- [x] Tenant IDs redacted in screenshots and command output
- [x] Object IDs redacted in screenshots and command output
- [x] Administrative and personal email addresses redacted in screenshots
- [x] Real tenant utility mailboxes redacted in screenshots
- [x] Temporary passwords absent from screenshots and replaced with `<temporary-password>` in CLI and PowerShell examples
- [x] Invite redirect URL and Cc recipient redacted on the B2B invitation evidence
- [x] Keys, tokens, and public IP addresses absent from committed evidence

Evidence in this change record is sanitized for public engineering review while remaining sufficient to confirm user principal names, group names, membership, guest invitation state, offboarding status, restore outcome, and duplicate-UPN enforcement.
