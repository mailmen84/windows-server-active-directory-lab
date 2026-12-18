# Module 03 - Active Directory Fundamentals

Create the Active Directory forest `ad.nodecrafts.org` on DC01 and verify that the first
Domain Controller is healthy.

---

## Step 03.1 - AD DS concepts

**Completed:** 2026-12-13

- **Forest:** the top-level security boundary. Its name is the name of the first domain.
- **Domain:** a set of users, computers and groups with one database and shared policies.
  Most companies use a single domain.
- **Domain Controller (DC):** a server that holds a copy of the AD database and handles
  logons (Kerberos). Several DCs of the **same domain** replicate with each other.
  Companies always have at least two: if the only DC fails, nobody can log on with a new
  session, domain DNS stops and the domain is lost without a backup.
- **Schema:** the definition of object types and attributes; one per forest.
- **Global Catalog (GC):** a partial index of all objects in the forest, used during
  logon. The first DC is a GC.
- **Organizational Units (OU):** containers inside a domain for structure, delegation and
  Group Policy (Module 04).
- Separating normal users from administration is done with separate accounts
  (`jkowalski` / `adm-jkowalski`), groups and OUs, not with separate domains.

### Decision: dedicated VLAN for domain computers

Domain-joined computers will use a new VLAN 80 (`CORP_V80`, `192.168.80.0/24`) whose DHCP
hands out DC01 as DNS. Other devices in VLAN 30 keep Pi-hole and are not affected.
Built in step 05.0; see [`docs/lab/ip-plan.md`](../lab/ip-plan.md).

---

## Step 03.2 - Installing the AD DS role

**Completed:** 2026-12-13

Installing the role only adds the binaries and tools; promotion is a separate step.

### GUI method

**Server Manager** -> **Manage** -> **Add Roles and Features** -> role-based ->
`DC01` -> **Active Directory Domain Services** -> **Add Features** -> **Install**.
The link "Promote this server to a domain controller" was not used at this point.

### PowerShell verification

```powershell
Get-WindowsFeature AD-Domain-Services, RSAT-AD-Tools, RSAT-AD-PowerShell
Get-Command -Module ADDSDeployment
```

PowerShell equivalent (for reference):

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

### Verification results

- All three features `Installed`; `ADDSDeployment` cmdlets available
  (`Install-ADDSForest`, `Test-ADDSForestInstallation`, ...).
- Server Manager showed a stopped service alert for **InventorySvc** (Inventory and
  Compatibility Appraisal service, Automatic Delayed Start). It starts, runs and stops by
  itself; a known false alarm on Windows Server 2025. Left unchanged.

---

## Step 03.3 - Promoting the first Domain Controller

**Completed:** 2026-12-13

### Preparation

- Protected snapshot-mode backup of VM 116 on Proxmox Backup Server, notes
  `Before AD DS promotion` (rollback point).
- A strong DSRM (Directory Services Restore Mode) password stored only in a password
  manager. It is never written in chat, screenshots or this repository.

### GUI method

**Server Manager** -> notification -> **Promote this server to a domain controller**:

| Page | Value |
|------|-------|
| Deployment Configuration | Add a new forest, `ad.nodecrafts.org` |
| Domain Controller Options | Forest and domain functional level Windows Server 2025; DNS server and Global Catalog; not RODC; DSRM password |
| DNS Options | Warning "A delegation for this DNS server cannot be created" is expected (no public delegation needed) |
| Additional Options | NetBIOS name changed from the suggested `AD` to **`HOMELAB`** |
| Paths | Defaults (`C:\Windows\NTDS`, `C:\Windows\SYSVOL`) |
| Prerequisites Check | All prerequisite checks passed (only the delegation warning) |

The server restarted automatically. Logon after promotion: `HOMELAB\Administrator`
(the former local Administrator became the domain Administrator).

PowerShell equivalent (shown by **View script**, for reference):

```powershell
Install-ADDSForest -DomainName "ad.nodecrafts.org" -DomainNetbiosName "HOMELAB" `
    -ForestMode "Win2025" -DomainMode "Win2025" -InstallDns:$true `
    -CreateDnsDelegation:$false -DatabasePath "C:\Windows\NTDS" `
    -LogPath "C:\Windows\NTDS" -SysvolPath "C:\Windows\SYSVOL" -NoRebootOnCompletion:$false
```

### PowerShell verification

```powershell
Get-ADForest | Select-Object Name, ForestMode, RootDomain, GlobalCatalogs
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DomainMode, PDCEmulator
Get-Service ADWS, KDC, Netlogon, NTDS, DNS | Select-Object Name, DisplayName, Status
```

### Verification results

- Server Manager: domain `ad.nodecrafts.org`, firewall profile **Domain**.
- Forest `ad.nodecrafts.org`, `Windows2025Forest`, Global Catalog `DC01.ad.nodecrafts.org`.
- Domain NetBIOS `HOMELAB`, `Windows2025Domain`, PDC Emulator `DC01.ad.nodecrafts.org`.
- Services ADWS, DNS, KDC, Netlogon, NTDS: `Running`.

---

## Step 03.4 - Post-promotion verification

**Completed:** 2026-12-14

### DNS configuration

- The promotion wizard moved the previous DNS server (`192.168.10.2`, Pi-hole) to the DNS
  server **forwarders** automatically and set the adapter DNS to `127.0.0.1`.
- Adapter DNS set in `ncpa.cpl` to `192.168.20.20` (preferred) and `127.0.0.1`
  (alternate), as planned in step 02.3.

### PowerShell verification

```powershell
Get-DnsClientServerAddress -InterfaceAlias Ethernet -AddressFamily IPv4
Get-DnsServerForwarder
Resolve-DnsName dc01.ad.nodecrafts.org
Resolve-DnsName _ldap._tcp.dc._msdcs.ad.nodecrafts.org -Type SRV
Resolve-DnsName microsoft.com
Get-SmbShare
dcdiag /q
Get-WinEvent -LogName "DFS Replication" -MaxEvents 15 |
    Format-Table TimeCreated, Id, LevelDisplayName, Message -Wrap
```

### Verification results

- Adapter DNS `192.168.20.20, 127.0.0.1`; forwarder `192.168.10.2`.
- `dc01.ad.nodecrafts.org` -> `192.168.20.20`.
- SRV `_ldap._tcp.dc._msdcs.ad.nodecrafts.org` -> `dc01.ad.nodecrafts.org`, port 389.
- `microsoft.com` resolves (DC01 -> Pi-hole -> internet).
- Shares `SYSVOL` and `NETLOGON` present.
- `dcdiag /q`: only **DFSREvent** failed. Cause: one warning **6016** (error 1355,
  "domain does not exist") written during promotion, before the domain was available.
  It was followed by **4602** (SYSVOL initialized) and **6018** (configuration updated
  successfully). The test reports any warning from the last 24 hours, so it is expected
  to pass when run again after 24 hours.

### Re-check after 24 hours (2026-12-14)

- `dcdiag /q`: **DFSREvent passed**. The only failure was **SystemLog**: event **1801**
  (`0x709`), "Secure Boot certificates have been updated but are not yet applied to the
  device firmware". It is not related to Active Directory.
- `Confirm-SecureBootUEFI`: `True`. Registry
  `HKLM:\SYSTEM\CurrentControlSet\Control\SecureBoot\Servicing`:
  `UEFICA2023Status = NotStarted`.
- Background: Microsoft replaces the 2011 Secure Boot certificates (expiring in 2026)
  with the 2023 certificates. Changing Secure Boot/EFI variables of a VM can make it
  unbootable, so this is handled as a separate task with a backup (see `PROGRESS.md`).

Active Directory health checks passed. Step 03.4 is completed.
