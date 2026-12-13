# Module 01 - Windows Server Environment Preparation

Notes for the steps completed in Module 01.

---

## Step 01.1 - Inventory of the existing Windows Server VM

**Completed:** 2026-11-30 (GUI method)

### Goal

Find out what the existing Windows Server VM is before changing anything, and decide
whether it is suitable as the future Domain Controller.

### Theory

| Item | Why it matters |
|------|----------------|
| Version | Defines the support lifecycle and available AD features. |
| Edition | Standard vs Datacenter; **Evaluation** editions expire after 180 days and then shut down every hour. |
| Installation option | Desktop Experience (full GUI) or Server Core. |
| Resources | A lab Domain Controller needs at least 2 vCPU and 4 GB RAM. |
| Installed roles | Roles already in use can break after changes. |

### Real-world application

Before changing any server, an administrator records its current state. Without a
"before" baseline it is impossible to tell what a change broke or what to restore.

### GUI method

- **Server Manager** -> **Local Server** (computer name, workgroup, updates, time zone,
  network, OS version, CPU, RAM, disk).
- **Server Manager** -> **Dashboard** (installed roles).
- `winver` (version and OS build).
- `ipconfig /all` (network details).

Product ID and product keys are never recorded or shared.

### Results

| Item | Value | Assessment |
|------|-------|------------|
| OS | Windows Server 2022 Datacenter **Evaluation**, 21H2, build 20348.587 | Evaluation licence; very old build |
| Installation option | Desktop Experience | OK for learning |
| Computer name | Random default name (`WIN-...`) | To be renamed |
| Membership | `WORKGROUP` | Clean server, not in a domain |
| Roles | File and Storage Services only (default) | Nothing in use |
| RAM / disk | 11.93 GB / 119 GB | Sufficient |
| CPU | `QEMU Virtual CPU version 2.5+` | Generic Proxmox CPU type; should be `host` |
| Platform | QEMU Q35, VirtIO network adapter | OK |
| Network | DHCP address in the `192.168.20.0/24` network, DNS server in `192.168.10.0/24`, DHCP domain suffix `lab.local` | A DC needs a static IP |
| Updates | Last installed updates: **Never** | Not patched |
| Events | Security-SPP licensing errors, Time-Service warning, DHCP lease date in 1890 | Licensing and time sync to check |

### Decision

The existing VM will **not** be used as the Domain Controller:

- An Evaluation edition cannot be converted to a full edition after the server is
  promoted to a Domain Controller, and the learner does not want to reinstall the
  same version.
- The VM has never been updated and uses a generic CPU type.

A **new VM with Windows Server 2025** will be created and configured with the correct
Proxmox settings from the start. The old VM is kept until the new one is installed
and verified (step 01.8). The new server runs unactivated for now; a licence will be
applied before the server is promoted to a Domain Controller.

Placement decision (2026-11-29): the Domain Controller runs as a **VM on the
HP DL380 Gen9 (Proxmox)**, because the host runs 24/7. Mitigations: home DNS stays on
pfSense / Pi-hole with forwarding of the AD domain to the DC (Module 07), and an
optional second DC on separate hardware (Module 11).

### References

- [Microsoft Learn - Windows Server 2025 hardware requirements](https://learn.microsoft.com/en-us/windows-server/get-started/hardware-requirements)
- [Microsoft Learn - Upgrade and conversion options for Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/upgrade-conversion-options)
- [Microsoft Learn - Virtualized domain controller architecture](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/virtualized-domain-controller-architecture)

---

## Steps 01.2 and 01.4 - Installation media and Windows Server 2025 installation

**Completed:** 2026-12-01 (done independently by the learner)

- Installation media in Proxmox storage `iso-library`: Windows Server 2025 ISO
  (June 2025 update) and `virtio-win-0.1.302.iso`.
- New VM **116** (`WindowsSerwer`) on node `proxmox` with
  **Windows Server 2025 Standard (Desktop Experience), activated**.
- Device Manager: no missing drivers (all VirtIO drivers installed).

Initial state after installation: random computer name, `WORKGROUP`, time zone set to
Pacific Time, no updates installed, network profile **Public**. These are handled in
step 01.7 and Module 02.

---

## Step 01.3 - Reviewing and hardening the VM configuration in Proxmox

**Completed:** 2026-12-01

### Goal

Review a VM built by someone else against the design, and prepare it for 24/7
operation as a Domain Controller.

### Theory

| Setting | Value | Why |
|---------|-------|-----|
| OS Type | Microsoft Windows 11/2022/2025 (`ostype: win11`) | Windows defaults, e.g. RTC in local time |
| Machine | `pc-q35-11.1` | Modern chipset with PCIe |
| BIOS | OVMF (UEFI), EFI disk with pre-enrolled keys (Microsoft 2023 certificates) | UEFI boot with Secure Boot |
| TPM State | v2.0 | Security features (BitLocker, Credential Guard) |
| CPU | 1 socket, 8 cores, `x86-64-v2-AES` | Meets Windows Server 2025 CPU requirements; keeps the VM portable between hosts (shown in Windows as "QEMU Virtual CPU version 2.5+") |
| Memory | 12 GiB, `balloon: 0` | Fixed memory for a Domain Controller |
| SCSI controller | VirtIO SCSI single | Best disk performance |
| Hard disk | 150 GB on `local-zfs`, `iothread=1`, `ssd=1`, `discard=on` | `discard` returns freed space to the ZFS pool (TRIM) |
| Network | VirtIO, `vmbr0`, Proxmox firewall enabled | Best network performance |
| QEMU Guest Agent | Enabled, agent running in Windows | Proxmox shows the IP, shuts down cleanly, makes consistent backups |
| `vmgenid` | Present | VM-Generation ID lets Windows detect a snapshot restore and protect the AD database |

### Real-world application

Servers built by another person are reviewed before they go into production.
Settings for automatic start, start order and deletion protection make a Domain
Controller survive host reboots and human mistakes.

### GUI method (Proxmox web interface)

Changes applied:

1. **Hardware** -> **Hard Disk (scsi0)** -> **Edit** -> **Discard**.
2. **Options** -> **Start at boot**: Yes.
3. **Options** -> **Start/Shutdown order**: `order=1` (the DC starts first).
4. **Options** -> **Protection**: Yes (prevents accidental deletion).
5. Full shutdown from Windows, then **Start** in Proxmox (hardware changes need a
   full VM stop, not a guest restart).

#### GUI verification

- `discard=on` on `scsi0`, no pending (red) changes.
- **Summary** shows the Windows IP address, so the QEMU Guest Agent works.
- Memory usage close to 100% in **Summary** is expected with ballooning disabled;
  real usage is visible in Windows Task Manager.

### CLI method (Proxmox shell, `qm`)

```bash
qm list
qm config 116
qm guest cmd 116 get-osinfo
qm set 116 --tags "dc;windows-server"
qm set 116 --description "Primary Domain Controller (planned). Windows Server 2025 Standard."
```

| Command | Purpose |
|---------|---------|
| `qm list` | List all VMs with VMID, name and status. |
| `qm config <vmid>` | Show the VM configuration (`/etc/pve/qemu-server/<vmid>.conf`). |
| `qm guest cmd <vmid> get-osinfo` | Ask the guest OS for its version through the QEMU Guest Agent. |
| `qm set <vmid> --tags "<a>;<b>"` | Set tags (quoted, because `;` is special in the shell). |
| `qm set <vmid> --description "<text>"` | Set the notes shown in **Summary**. |
| `qm set <vmid> --delete tags,description` | Roll back the tags and description. |

#### CLI verification

- `qm config 116` shows `onboot: 1`, `startup: order=1`, `protection: 1`, `agent: 1`
  and `discard=on`.
- `get-osinfo` returns `"pretty-name": "Windows Server 2025 Standard"`.
- Tags and description are visible in the GUI.

### Troubleshooting

| Problem | Cause | Resolution |
|---------|-------|------------|
| `400 not enough arguments` from `qm set` | VMID missing. | Always pass the VMID: `qm set 116 ...`. Check the VMID before every change. |
| TigerVNC cannot connect (socket error) to a VM with `args: -vnc 127.0.0.1:77` | The extra VNC server listens only on `127.0.0.1` of the Proxmox host (port 5900 + 77 = 5977). There was no port conflict (other VM uses `:78`). | Use an SSH tunnel from the workstation: `ssh -L 5977:127.0.0.1:5977 root@<proxmox-ip>`, then connect TigerVNC to `localhost:5977`. Never bind this VNC to `0.0.0.0`: it has no password. |

Diagnostic commands used:

```bash
grep -H "^args" /etc/pve/qemu-server/*.conf   # which VMs have custom args
ss -tlnp | grep ':59'                         # which VNC ports are listening, and where
```

Note: the custom `args` VNC setting is not visible in the Proxmox GUI. It will be
reviewed again when Remote Desktop (RDP) is configured.

### References

- [Proxmox VE - QEMU/KVM virtual machines](https://pve.proxmox.com/pve-docs/chapter-qm.html)
- [Proxmox VE wiki - Windows 2025 guest best practices](https://pve.proxmox.com/wiki/Windows_2025_guest_best_practices)
- [Proxmox VE - qm manual page](https://pve.proxmox.com/pve-docs/qm.1.html)

---

## Step 01.5 - Post-installation and the first backup

**Completed:** 2026-12-01

### Post-installation

- VirtIO Guest Tools installed in Windows (QEMU Guest Agent running; the VM IP is
  visible in Proxmox).
- Installation ISO images detached from the VM.
- First Windows updates downloaded automatically and installed manually, followed by
  a restart (no services were running yet).

### Theory

| Term | Meaning |
|------|---------|
| Snapshot | A point in time stored on the same storage as the VM. Fast, but lost together with the storage. Not a backup. |
| Backup (`vzdump`) | A full copy of the VM stored separately, here on Proxmox Backup Server (PBS). |
| Snapshot mode | The VM keeps running. The QEMU Guest Agent asks Windows (VSS) to freeze file systems (`fs-freeze` / `fs-thaw`) for a consistent copy. |
| Deduplication | PBS stores each data chunk once; later backups only send changed chunks. |
| Protection | A protected backup is never removed by retention (prune) rules. |
| 3-2-1 rule | 3 copies, 2 different media, 1 off-site. |

Restoring this backup is safe because the server is not a Domain Controller yet.
Domain Controller restore rules are covered in Module 10.

### Real-world application

A backup is taken and verified before every major change. New VMs must be checked
against existing backup jobs: a job that selects specific VMs silently skips new ones.

### Lab backup infrastructure

- **Proxmox Backup Server** on the Dell PowerEdge R730 (separate physical server),
  Proxmox storage `PBS-Backup`.
- Automatic backup job includes VM 116 with all disks (`scsi0`, `efidisk0`,
  `tpmstate0`).
- PBS verify job runs twice a week.

### GUI method (Proxmox web interface)

1. **Datacenter** -> **Backup** -> job -> **Job Detail**: VM 116 included.
2. **VM 116** -> **Backup** -> **Backup now**: storage `PBS-Backup`, mode **Snapshot**,
   notes `Clean Install, activated.`
3. Select the backup -> **Change Protection** (only the manual "clean install" backup;
   automatic backups stay unprotected so retention can remove them).

### Verification

- Task log: `issuing guest-agent 'fs-freeze' command`, `'fs-thaw'`,
  `attaching TPM drive to QEMU for backup`, `Backup job finished successfully`,
  `TASK OK` (duration 4 min 15 s).
- `backup is sparse: 127.17 GiB (84%) total zero data` and
  `backup was done incrementally, reused 127.17 GiB (84%)` (deduplication).
- The backup is listed with its notes and the protection flag.

### CLI equivalent (for reference)

```bash
vzdump 116 --storage PBS-Backup --mode snapshot --notes-template "{{guestname}} Clean Install, activated."
```

### References

- [Proxmox VE - Backup and Restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html)
- [Proxmox Backup Server documentation](https://pbs.proxmox.com/docs/)

---

## Step 01.6 - Naming conventions

**Completed:** 2026-12-01

### Goal

Choose names that will be used for years: the AD domain name (practically impossible
to change later), server names and account formats.

### Theory

- An AD domain has a **DNS name** (used by DNS, Kerberos and UPN logons) and a
  **NetBIOS name** (max 15 characters, used in `DOMAIN\user` logons).
- Microsoft recommends a subdomain of a registered public domain (for example
  `ad.example.com`), not `.local` or invented top-level domains.
- Server names describe the role and instance (`DC01`), not hardware or nicknames.
- Separate standard and administrative accounts reduce the impact of phishing and
  malware: daily work never runs with Domain Admin rights.

### Decisions

- Domain: `ad.nodecrafts.org`, NetBIOS `HOMELAB`.
- First Domain Controller: `DC01`.
- Accounts: `<initial><surname>`, admin accounts with the `adm-` prefix.
- The Proxmox VM name stays `WindowsSerwer` (identified by VMID 116 and tags).

Full details: [`docs/lab/naming-conventions.md`](../lab/naming-conventions.md).

No GUI or PowerShell configuration in this step (planning only). The names are applied
in step 01.7 (computer name) and Module 03 (domain).

---

## Step 01.7 - Time zone, computer name and Windows Update

**Completed:** 2026-12-01

### Goal

Prepare the operating system before any role is installed: correct time, the final
computer name and all current updates.

### Theory

- **Time:** Kerberos (the AD authentication protocol) rejects logons when clocks differ
  by more than 5 minutes. The Windows Time service (W32Time) keeps the clock in sync via
  NTP. A stand-alone server uses `time.windows.com`; after promotion the first Domain
  Controller becomes the time source for the domain and gets a reliable external source.
- **Stratum:** distance from a reference clock (0 = atomic clock, 1 = server attached to
  it, and so on). Stratum 5 is normal for a client of a public NTP server.
- **Computer name:** always set before promotion to a Domain Controller. Renaming a DC
  later affects DNS, SRV records and replication.
- **Updates:** a server is fully patched before it gets a role. Active hours prevent
  automatic restarts while the server is in use; in companies the maintenance window is
  set centrally with Group Policy, WSUS or Intune.

### GUI method

1. **Settings** -> **Time & language** -> **Date & time**: time zone
   `(UTC+00:00) Dublin, Edinburgh, Lisbon, London`, set time automatically.
2. **Server Manager** -> **Local Server** -> **Computer name** -> **Change...** ->
   `DC01` (workgroup `WORKGROUP` unchanged) -> restart.
3. **Settings** -> **Windows Update** -> **Check for updates** until
   **You're up to date**. "Get the latest updates as soon as they're available" stays
   **Off** (no preview updates on a server).
4. **Advanced options** -> **Active hours** -> **Manually**: 06:00 to 00:00 (maximum
   18 hours), so automatic restarts can only happen between midnight and 06:00.
   Note the 12-hour clock: **12:00 AM** is midnight, **12:00 PM** is noon.

### PowerShell verification

```powershell
Get-TimeZone
Get-Date
w32tm /query /status
hostname
$env:COMPUTERNAME
Get-CimInstance Win32_ComputerSystem
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\WindowsUpdate\UX\Settings' |
    Select-Object ActiveHoursStart, ActiveHoursEnd
```

### Verification results

- Time zone `GMT Standard Time`, daylight saving supported, clock correct.
- `w32tm`: stratum 5, source `time.windows.com,0x8` (client mode), last successful sync
  a few minutes before the check, poll interval 1024 s.
- Computer name `DC01`, workgroup `WORKGROUP` (not domain-joined yet).
- Windows Server 2025 Standard, version 10.0.26100.
- Recent hotfixes installed on 2026-12-01 (security and cumulative updates);
  Microsoft Defender updates are installed separately and do not appear in `Get-HotFix`.
- Active hours: `ActiveHoursStart 6`, `ActiveHoursEnd 0`.

### Lessons learned

- `w32tm` parameters must be separated by spaces: `w32tm /query /status`.
- Typos in class or cmdlet names (`Win32_OperatindSystem`, `Select-Objecr`) give
  `Invalid class` or `CommandNotFoundException`: read the error, fix the name, run again.
- Check `hostname` before running commands to be sure you are on the right machine.

### References

- [Windows Time service tools and settings](https://learn.microsoft.com/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
- [Rename-Computer](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/rename-computer)
- [Get-HotFix](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-hotfix)

---

## Step 01.8 - Decommissioning the old Windows Server 2022 VM

**Completed:** 2026-12-01

### Goal

Remove the old Windows Server 2022 Datacenter Evaluation VM (inventoried in 01.1) now
that the new Windows Server 2025 VM (VM 116, `DC01`) is installed, updated and backed up,
and make sure nothing is left behind.

### Theory

- Keep the old system until the replacement works, then remove it so it does not use
  resources or confuse future work.
- When a VM is deleted in Proxmox, two options matter: **Purge from job configurations**
  (removes the VM from backup/replication jobs) and **Destroy unreferenced disks**
  (removes disks not attached in the VM config). Without them, orphaned disks or stale
  job entries can remain.
- Backups on Proxmox Backup Server are **not** deleted together with the VM.

### GUI method

1. The old VM was deleted from the Proxmox web interface by the learner.
2. Checks: **Datacenter** -> **Backup** -> **Job Detail** (no entry for the old VM),
   node -> **local-zfs** -> **VM Disks** (no disks with the old VMID),
   **PBS-Backup** -> **Backups** (no backups of the old VM existed).

### CLI verification (Proxmox shell)

```bash
qm list
pvesm list local-zfs --content images
zfs list -t volume
```

### Verification results

- `qm list`: the old VM is gone; VM 116 `WindowsSerwer` is running. VMs 114 and 115
  are unrelated (not part of this lab) and were left untouched.
- `pvesm list local-zfs`: every volume belongs to an existing VMID; no orphaned disks.
- VM 116 has three volumes: `disk-0` (EFI vars, 1 MiB), `disk-1` (system, 150 GiB),
  `disk-2` (TPM state, 4 MiB).
- Some VMs have no volumes on `local-zfs` because their disks are on another storage.

### Lessons learned

- `zfs list -t volum` fails (`invalid type`) and prints the full help: the type is
  `volume`.

Module 01 is completed.
