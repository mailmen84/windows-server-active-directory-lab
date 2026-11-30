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
