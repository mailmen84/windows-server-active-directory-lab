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
