# Module 04 - User and Group Management

Build the Organizational Unit structure, then create users and groups in it.

---

## Step 04.1 - Organizational Unit (OU) design

**Completed:** 2026-12-17

### Theory

- OUs are containers in a domain used for **structure**, **Group Policy links** and
  **delegation** of administration.
- The default `Users` and `Computers` containers are **not OUs**: Group Policy cannot be
  linked to them. They stay empty; objects are created in or moved to our own OUs.
- Design OUs by **how objects are managed** (policies, administrators), not by the
  organisation chart. Keep the tree shallow.
- Domain Controllers stay in the built-in `Domain Controllers` OU.

### Structure

```
ad.nodecrafts.org
└─ HOMELAB
   ├─ Users              standard accounts (e.g. jkowalski)
   ├─ Admins             adm- accounts (stricter policies)
   ├─ Groups             security groups
   ├─ Service Accounts   svc- accounts
   ├─ Computers
   │   ├─ Desktops
   │   ├─ Laptops        (e.g. BitLocker policy only for laptops)
   │   └─ Test           test VM for new GPOs before rollout
   ├─ Servers            member servers (FS01, ...)
   └─ Disabled           disabled accounts before deletion
```

Planned domain computers: two desktops (Windows 10 Pro), one laptop (Windows 11 Pro) and
one Windows 11 Pro test VM. Windows Home editions cannot join a domain. Windows 10 is out
of support since October 2025; an upgrade to Windows 11 is recommended.

### GUI method

**Active Directory Users and Computers** -> right-click the parent -> **New** ->
**Organizational Unit**, with **Protect container from accidental deletion** enabled.

Mistakes made and fixed (useful lessons):

- `Desktops`, `Laptops` and `Test` were first created with **New -> Computer** (computer
  objects) directly in `HOMELAB`. They were deleted and recreated as OUs under
  `HOMELAB\Computers`.
- `Service` and `Accounts` were created as two OUs. `Service` was renamed to
  `Service Accounts`; `Accounts` was deleted after **View -> Advanced Features** ->
  **Properties** -> **Object** -> clearing **Protect object from accidental deletion**.
- Right-click the correct parent before **New**: there are two `Computers` folders (the
  default container and `HOMELAB\Computers`).

### PowerShell verification

```powershell
Get-ADOrganizationalUnit -Filter * -SearchBase "OU=HOMELAB,DC=ad,DC=nodecrafts,DC=org" -Properties ProtectedFromAccidentalDeletion |
    Select-Object Name, DistinguishedName, ProtectedFromAccidentalDeletion | Format-Table -AutoSize
```

PowerShell equivalent of the GUI work (for reference):

```powershell
$root = "DC=ad,DC=nodecrafts,DC=org"
New-ADOrganizationalUnit -Name "HOMELAB" -Path $root
$base = "OU=HOMELAB,$root"
"Users","Admins","Groups","Service Accounts","Computers","Servers","Disabled" |
    ForEach-Object { New-ADOrganizationalUnit -Name $_ -Path $base }
"Desktops","Laptops","Test" |
    ForEach-Object { New-ADOrganizationalUnit -Name $_ -Path "OU=Computers,$base" }
```

`New-ADOrganizationalUnit` protects new OUs from accidental deletion by default.

### Verification results

- 11 OUs under `HOMELAB` (including `HOMELAB` itself), all with
  `ProtectedFromAccidentalDeletion = True`.
- A misspelled property (`DistingushedName`) produced an empty column without an error:
  the same lesson as in step 02.2.

---

## Step 04.2 - User accounts

**Completed:** 2026-12-18

### Theory

- Every administrator has **two accounts**: a standard account for daily work (no admin
  rights) and an `adm-` account used only for administration. Malware caught while
  browsing gets only standard user rights, and logs show **who** did what.
- The built-in `Administrator` account becomes a **break-glass** account, used only in
  emergencies.
- **SamAccountName** (`HOMELAB\jkowalski`) and **UserPrincipalName**
  (`jkowalski@ad.nodecrafts.org`) can both be used to log on.
- **UAC:** an administrator gets two tokens at logon. Programs start with the filtered
  token, where admin groups are "used for deny only"; full rights need
  **Run as administrator**.

### GUI method (example names)

1. **HOMELAB\Users** -> **New -> User**: `jkowalski`, strong password stored in a
   password manager, "User must change password at next logon" cleared (own account).
2. **HOMELAB\Admins** -> **New -> User**: `adm-jkowalski`, display name
   `Jan Kowalski (Admin)`, a different strong password.
3. `adm-jkowalski` -> **Properties** -> **Member Of** -> **Add** -> `Domain Admins`.
4. Sign out, sign in to DC01 as `HOMELAB\adm-jkowalski`.

PowerShell equivalent (for reference):

```powershell
$base = "OU=HOMELAB,DC=ad,DC=nodecrafts,DC=org"
New-ADUser -Name "Jan Kowalski" -GivenName Jan -Surname Kowalski -SamAccountName jkowalski `
    -UserPrincipalName jkowalski@ad.nodecrafts.org -Path "OU=Users,$base" `
    -AccountPassword (Read-Host -AsSecureString "Password") -Enabled $true
New-ADUser -Name "Jan Kowalski (Admin)" -SamAccountName adm-jkowalski `
    -UserPrincipalName adm-jkowalski@ad.nodecrafts.org -Path "OU=Admins,$base" `
    -AccountPassword (Read-Host -AsSecureString "Password") -Enabled $true
Add-ADGroupMember "Domain Admins" -Members adm-jkowalski
```

`Read-Host -AsSecureString` asks for the password interactively, so it never appears in
a script or in the command history.

### PowerShell verification

```powershell
Get-ADUser -Filter * -SearchBase "OU=HOMELAB,DC=ad,DC=nodecrafts,DC=org" |
    Select-Object Name, SamAccountName, UserPrincipalName, Enabled, DistinguishedName | Format-Table -AutoSize
Get-ADGroupMember "Domain Admins" | Select-Object Name, SamAccountName
whoami
whoami /groups | Select-String "Domain Admins"
```

### Verification results

- Standard account in `OU=Users`, admin account in `OU=Admins`, both enabled, each with
  its own UPN.
- `Domain Admins`: only `Administrator` and the `adm-` account.
- Logon as `HOMELAB\adm-...` works. In a normal PowerShell window `Domain Admins` is
  "Group used for deny only"; in **Run as administrator** it is
  "Mandatory group, Enabled by default, Enabled group" (UAC).
- Both accounts first had the same display name; the admin account was renamed to
  `... (Admin)` to tell them apart.

---

## Step 04.3 - Groups: scope and type, AGDLP

**Completed:** 2026-12-18

### Theory

- Permissions are granted to **groups**, never to individual users.
- **Type:** Security (permissions) or Distribution (mailing lists only).
- **Scope:** **Global** groups people by role; **Domain Local** describes access to one
  resource and receives the permission; **Universal** is for multi-domain forests.
- **AGDLP:** Accounts -> Global groups -> Domain Local groups -> Permissions.
  A new person is added to the role group only and gets every resource of that role.

### GUI method

In **HOMELAB\Groups**:

1. **New -> Group**: `GG_Family`, Global, Security.
2. **New -> Group**: `DL_Printer_HP-M234_Print`, Domain local, Security.
3. `GG_Family` -> **Members** -> add the standard user account (not the `adm-` account).
4. `DL_Printer_HP-M234_Print` -> **Members** -> add `GG_Family`.

The printer group was first named `..._Printer`; it was renamed to `..._Print`, changing
both the name and the **pre-Windows 2000** name.

The permission on the printer itself is granted in step 08.5.

PowerShell equivalent (for reference):

```powershell
$path = "OU=Groups,OU=HOMELAB,DC=ad,DC=nodecrafts,DC=org"
New-ADGroup -Name GG_Family -GroupScope Global -GroupCategory Security -Path $path
New-ADGroup -Name DL_Printer_HP-M234_Print -GroupScope DomainLocal -GroupCategory Security -Path $path
Add-ADGroupMember GG_Family -Members jkowalski
Add-ADGroupMember DL_Printer_HP-M234_Print -Members GG_Family
```

### PowerShell verification

```powershell
Get-ADGroup -Filter * -SearchBase "OU=Groups,OU=HOMELAB,DC=ad,DC=nodecrafts,DC=org" |
    Select-Object Name, SamAccountName, GroupScope, GroupCategory
Get-ADGroupMember "DL_Printer_HP-M234_Print"
Get-ADGroupMember "DL_Printer_HP-M234_Print" -Recursive | Select-Object Name, SamAccountName
```

### Verification results

- `GG_Family`: Global, Security. `DL_Printer_HP-M234_Print`: DomainLocal, Security;
  `SamAccountName` matches the new name.
- Direct member of the DL group: `GG_Family`. With `-Recursive`: the standard user
  account (the effective member).

---

## Step 04.4 - Bulk operations with PowerShell (CSV import)

**Completed:** 2026-12-18

### Goal

Create many accounts at once from a CSV file, then remove them, using a safe workflow.
There is no bulk import in the GUI.

### Script building blocks

- **Variables** (`$path`) store values once.
- **Cmdlets** use Verb-Noun names (`Get-`, `New-`, `Set-`, `Remove-`).
- **Parameters** (`-Path`, `-Enabled`) refine a cmdlet.
- **Pipeline** `|` passes objects to the next command.
- **`ForEach-Object { }`** runs the block for each object; `$_` is the current object.
- `"$($_.FirstName) $($_.LastName)"` inserts values into a string; a backtick at the end
  of a line continues the command.

### Safe workflow

1. One command for one object with fixed values; test it.
2. Replace fixed values with variables / CSV fields.
3. Wrap it in a loop.
4. Dry run with **`-WhatIf`**.
5. Run for real.
6. Verify.

Test accounts use the `test-` prefix so a filter cannot match real accounts.
`Get-Help <cmdlet> -Examples` shows ready-made examples.

### Commands

```powershell
# CSV file (here-string avoids the hidden .txt extension of Notepad)
New-Item -ItemType Directory -Path C:\LabScripts -Force
@"
FirstName,LastName,SamAccountName
Test,User01,test-user01
Test,User02,test-user02
Test,User03,test-user03
"@ | Set-Content -Path C:\LabScripts\test-users.csv -Encoding UTF8
Import-Csv C:\LabScripts\test-users.csv

# Create (first with -WhatIf, then without it)
$path = "OU=Users,OU=HOMELAB,DC=ad,DC=nodecrafts,DC=org"
$password = Read-Host -AsSecureString "Initial password"
Import-Csv C:\LabScripts\test-users.csv | ForEach-Object {
    New-ADUser -Name "$($_.FirstName) $($_.LastName)" `
        -GivenName $_.FirstName -Surname $_.LastName `
        -SamAccountName $_.SamAccountName `
        -UserPrincipalName "$($_.SamAccountName)@ad.nodecrafts.org" `
        -Path $path -AccountPassword $password `
        -ChangePasswordAtLogon $true -Enabled $true -WhatIf
}

# Verify
Get-ADUser -Filter "SamAccountName -like 'test-user*'" |
    Select-Object Name, SamAccountName, Enabled, DistinguishedName

# Clean up (first with -WhatIf)
Get-ADUser -Filter "SamAccountName -like 'test-user*'" | Remove-ADUser -WhatIf
Get-ADUser -Filter "SamAccountName -like 'test-user*'" | Remove-ADUser -Confirm:$false
```

The initial password is read with `Read-Host -AsSecureString`, so it is never stored in a
file, a script or the command history. `-ChangePasswordAtLogon $true` forces users to set
their own password.

### Verification results

- `-WhatIf` listed three `New` operations with the correct DNs.
- Three enabled accounts created in `OU=Users,OU=HOMELAB`.
- `-WhatIf` listed exactly three `Remove` operations; after removal the filter returns
  nothing.

Module 04 is completed.
