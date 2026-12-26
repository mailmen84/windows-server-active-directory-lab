# Progress

## Current Status

| Item | Value |
|------|-------|
| Current module | Module 05 - Computer and Domain Management |
| Current step | 05.4 - Joining physical Windows computers |
| Last completed task | 05.3 - Moving computer objects into OUs |
| Current task | Prepare Catalyst ports and Wi-Fi SSID for VLAN 80, then join physical computers |
| GUI configuration status | pfSense, Buffalo, Proxmox VM tag done; Catalyst and Wi-Fi pending |
| PowerShell configuration status | CLI: Nexus and Proxmox bridge done |
| Verification results | Test VM in VLAN 80: DHCP, DC01 DNS, SRV, LDAP OK; DNS bypass blocked |
| Documentation status | 05.0 infrastructure documented |
| Last updated | 2026-12-26 |

## Completed Tasks

| Date | Module / Step | Task | Notes |
|------|---------------|------|-------|
| 2026-11-26 | 00.1 | Repository, commit, branch and Pull Request basics | Initial documentation reviewed and merged by the learner via PR #1 (GitHub web GUI). Concepts confirmed as understood. |
| 2026-11-27 | 00.2 | Cloning the repository locally | GUI: GitHub Desktop clone to `D:\Repos`. PowerShell: `git clone` to a test folder, verified with `git status`, `git remote -v`, `git log`. See [module notes](docs/modules/00-github-and-project-organisation.md). |
| 2026-11-27 | 00.3 | Editing, committing and pushing a change | GUI: PR #4 (GitHub Desktop). PowerShell: PR #5 (`git switch`, `add`, `commit`, `push`). Resolved a GH007 email privacy error. See [module notes](docs/modules/00-github-and-project-organisation.md). |
| 2026-11-29 | 00.4 | `.gitignore` and keeping secrets out of the repository | GUI: ignored `.env` file not listed in GitHub Desktop. PowerShell: `git status --ignored`, `git check-ignore -v`. Test files removed. Module 00 completed. |
| 2026-11-30 | 01.1 | Inventory of the existing Windows Server VM | Windows Server 2022 Datacenter Evaluation, never updated. Decision: build a new Windows Server 2025 VM. See [module notes](docs/modules/01-windows-server-environment-preparation.md). |
| 2026-12-01 | 01.2, 01.4 | Installation media and Windows Server 2025 installation | Done independently: VM 116, Windows Server 2025 Standard, activated. |
| 2026-12-01 | 01.3 | Reviewing and hardening the VM configuration | GUI: discard, start at boot, start order, protection. CLI: `qm config`, `qm guest cmd`, `qm set`. Solved a VNC access problem with an SSH tunnel. |
| 2026-12-01 | 01.5 | Post-installation and the first backup | VirtIO Guest Tools installed, ISOs detached. Protected snapshot-mode backup of VM 116 on Proxmox Backup Server (fs-freeze OK). |
| 2026-12-01 | 01.6 | Naming conventions | Domain `ad.nodecrafts.org` (NetBIOS `HOMELAB`), server `DC01`, accounts `<initial><surname>` / `adm-`. See [naming conventions](docs/lab/naming-conventions.md). |
| 2026-12-01 | 01.7 | Time zone, computer name and Windows Update | GMT Standard Time, NTP sync verified (`w32tm`). Renamed to `DC01`. Fully updated, active hours 06:00-00:00. |
| 2026-12-01 | 01.8 | Decommissioning the old Windows Server 2022 VM | Old VM deleted in Proxmox. Verified with `qm list` and `pvesm list`: no orphaned disks, no backup job entries. Module 01 completed. |
| 2026-12-01 | 02.1 | IP addressing and VLAN plan | DC01 in VLAN 20; static address `192.168.20.20/24` outside the DHCP pool. See [IP plan](docs/lab/ip-plan.md). |
| 2026-12-01 | 02.2 | Static IP address on DC01 | Set in `ncpa.cpl`; verified with `Get-NetIPAddress` (Manual, /24), `Get-NetIPConfiguration`, ping and `Resolve-DnsName`. See [module notes](docs/modules/02-network-configuration.md). |
| 2026-12-02 | 02.3 | DNS client settings for a future Domain Controller | Theory: AD depends on DNS (SRV records), members use only DCs as DNS, forwarder to Pi-hole. DNS stays on Pi-hole until promotion. Verified with `Get-DnsClient`, `ipconfig /all`. |
| 2026-12-02 | 02.4 | pfSense firewall rules and connectivity tests | Found that DNS redirect/block rules would send VLAN 30 domain DNS queries to Pi-hole. Fix planned as step 03.5 (after promotion). DC01 -> Pi-hole port 53 OK. Module 02 completed. |
| 2026-12-13 | 03.1 | AD DS concepts | Forest, domain, DC, schema, GC, OU. Decision: dedicated VLAN 80 for domain computers. See [module notes](docs/modules/03-active-directory-fundamentals.md). |
| 2026-12-13 | 03.2 | Installing the AD DS role | Role and RSAT tools installed; `ADDSDeployment` cmdlets available. |
| 2026-12-13 | 03.3 | Promoting the first Domain Controller | New forest `ad.nodecrafts.org`, NetBIOS `HOMELAB`, Windows Server 2025 levels, DNS + GC. Protected backup taken before promotion. |
| 2026-12-14 | 03.4 | Post-promotion verification | DNS (SRV records, forwarder), SYSVOL/NETLOGON, `dcdiag` OK for AD. Remaining SystemLog event 1801 (Secure Boot certificate update) tracked separately. |
| 2026-12-17 | 04.1 | Organizational Unit (OU) design | `HOMELAB` OU tree created in ADUC, protected from deletion; verified with `Get-ADOrganizationalUnit`. See [module notes](docs/modules/04-user-and-group-management.md). |
| 2026-12-18 | 04.2 | User accounts | Standard and `adm-` account for the learner; `adm-` in Domain Admins; logon tested; UAC token explained. Built-in Administrator is now break-glass only. |
| 2026-12-18 | 04.3 | Groups: scope and type, AGDLP | `GG_Family` (Global) nested in `DL_Printer_HP-M234_Print` (Domain Local). Verified with `Get-ADGroup` and `Get-ADGroupMember -Recursive`. |
| 2026-12-18 | 04.4 | Bulk operations with PowerShell | Three `test-` accounts created from CSV with `Import-Csv | ForEach-Object { New-ADUser }`, `-WhatIf` first, then removed in bulk. Module 04 completed. |
| 2026-12-24 | 05.0 (part 1), 03.5 | VLAN 80 infrastructure and virtual test | pfSense CORP_V80, DHCP (DNS = DC01 only), alias `DOMAIN_CONTROLLERS`, DNS rules; Nexus and Buffalo trunks; Proxmox `bridge-vids` fix. Windows 11 test VM verified. See [module notes](docs/modules/05-computer-and-domain-management.md). |
| 2026-12-24 | 05.1 | Client prerequisites | Windows 11 Pro test VM renamed `TEST01`; DNS, time and `nltest /dsgetdc` OK. Workstation naming convention added. |
| 2026-12-24 | 05.2 | Joining the test VM to the domain | Joined with snapshot rollback point; domain logon, time source and local admins verified. Found and fixed DC01 free-running time source (external NTP pool). |
| 2026-12-26 | 05.3 | Moving computer objects into OUs | `TEST01` moved to `HOMELAB\Computers\Test`; verified with `Get-ADComputer`. |

## Outstanding Questions

- None.

## Planned Topics (requested by the learner)

- Extra practice of the Git workflow (branch, commit, push, Pull Request) later in the course.
- At the end of the course: how to keep a personal email address private on GitHub and elsewhere (commit email, account settings, history, screenshots).

## Unresolved Technical Issues

- Secure Boot 2023 certificate update not applied on VM 116 (event 1801, `UEFICA2023Status = NotStarted`). Plan a separate, backed-up change (Proxmox EFI disk / Microsoft guidance).

## Next Planned Task

Step 05.4 - Catalyst ports and Wi-Fi SSID for VLAN 80, then joining physical computers one at a time (laptop first, main PC last).
