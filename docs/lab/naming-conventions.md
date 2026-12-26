# Naming Conventions

Agreed in step 01.6 (2026-12-01). These names are used across the whole lab.

## Active Directory domain

| Item | Value | Notes |
|------|-------|-------|
| Domain DNS name | `ad.nodecrafts.org` | Internal subdomain of a registered domain (Microsoft recommendation). |
| Domain NetBIOS name | `HOMELAB` | Max 15 characters; shown in upper case. |
| Public domain | `nodecrafts.org` | Stays on Cloudflare for public services. No records for `ad.` are published in Cloudflare. |

Rejected options and why:

- `.local` (e.g. `lab.local`): reserved for mDNS (Apple Bonjour, Avahi), causes name
  resolution problems and cannot get public certificates.
- Invented top-level domains (e.g. `.lab`, `.corp`): may become real public domains.
- The public domain itself (`nodecrafts.org`): requires split-brain DNS.

## Servers

Format: **role + two-digit number**, max 15 characters, no spaces, underscores or
national characters. Fully qualified name: `<name>.ad.nodecrafts.org`.

| Name | Role | Status |
|------|------|--------|
| `DC01` | First Domain Controller (Proxmox VM 116) | Active since 2026-12-13 |
| `DC02` | Second Domain Controller (Module 11) | Future |
| `FS01` | File server (Module 08) | Future |

The Proxmox VM name (`WindowsSerwer`) does not have to match the Windows computer name;
the VM is identified by VMID 116 and the tags `dc` and `windows-server`.

## Accounts

Format: **first letter of the first name + surname**, lower case, no national
characters (e.g. Jan Kowalski -> `jkowalski`). If the name is already taken, a digit is
added (`jkowalski2`). The logon name (sAMAccountName) is limited to 20 characters.

| Type | Convention | Example | Purpose |
|------|------------|---------|---------|
| Standard user | `<initial><surname>` | `jkowalski` | Daily work (email, browser, PC logon) |
| Administrative account | `adm-<initial><surname>` | `adm-jkowalski` | Domain administration only; never used for browsing or email |
| Service account | `svc-<service>` | `svc-backup` | Applications and services |
| Test account | `test-<name>` | `test-user01` | Exercises; easy to find and remove |
| Built-in `Administrator` | unchanged | - | Emergency (break-glass) account; strong password stored in a password manager |

Logon formats: `jkowalski@ad.nodecrafts.org` (UPN) or `HOMELAB\jkowalski`.

Real account names of the learner are not stored in this public repository; examples
use `jkowalski`.

## Workstations

Decided in step 05.1 (2026-12-24). Short names by device type (NetBIOS limit: 15
characters). Names do not reveal the owner.

| Device type | Pattern | Example | OU |
|-------------|---------|---------|----|
| Desktop | `PC<nn>` | `PC01`, `PC02` | `HOMELAB\Computers\Desktops` |
| Laptop | `LT<nn>` | `LT01` | `HOMELAB\Computers\Laptops` |
| Test VM | `TEST<nn>` | `TEST01` | `HOMELAB\Computers\Test` |

Rename a computer **before** joining it to the domain: the name becomes the AD object name.

## Organizational Units

Top-level OU `HOMELAB` with `Users`, `Admins`, `Groups`, `Service Accounts`,
`Computers` (`Desktops`, `Laptops`, `Test`), `Servers`, `Disabled`. See
[Module 04 notes](../modules/04-user-and-group-management.md).

## Groups

| Kind | Format | Example | Contains |
|------|--------|---------|----------|
| Role group (Global, Security) | `GG_<role>` | `GG_Family` | User accounts |
| Resource group (Domain Local, Security) | `DL_<resource>_<permission>` | `DL_Printer_HP-M234_Print`, `DL_Share_Family_RW` | Global groups |

The suffix states the permission (`_Print`, `_Manage`, `_RW`, `_RO`). When renaming a
group, also change the **Group name (pre-Windows 2000)** (`SamAccountName`).

## References

- [Microsoft Learn - Selecting the forest root domain](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/selecting-the-forest-root-domain)
- [Microsoft Learn - Naming conventions in Active Directory](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/naming-conventions-for-computer-domain-site-ou)
- [RFC 6762 - Multicast DNS (.local)](https://www.rfc-editor.org/rfc/rfc6762)
