# Module 05 - Computer and Domain Management

Prepare the network for domain computers, then join computers to the domain.

---

## Step 05.0 - Dedicated VLAN 80 (CORP_V80) for domain computers

**Status:** infrastructure and virtual test completed 2026-12-24. Physical switch ports
(Catalyst access ports and AP trunks) and the Wi-Fi SSID follow when physical computers
are moved (step 05.4).

### Why a separate VLAN

Domain computers must use **only Domain Controllers** as DNS servers. Devices in
VLAN 30 use Pi-hole and a DNS redirect. A new VLAN keeps the existing network
unchanged and gives domain computers their own DHCP options and firewall rules.

### Approach on a live network

1. Inventory first (pfSense, switches, access points, Proxmox) - no changes.
2. Backups before each change (pfSense XML, switch running-config, Buffalo config,
   Proxmox `/etc/network/interfaces`).
3. **Additive changes only** - nothing existing is modified.
4. Test with a virtual machine before any physical device is moved.

### Path of VLAN 80

```
Test VM (tag 80) -> Proxmox vmbr0 -> Nexus Eth2/1 -> Nexus Eth1/1 -> Buffalo port 5
                 -> Buffalo port 1 -> pfSense bge0.80
```

VLAN 80 must be allowed on **every** hop. Missing it anywhere means DHCP silently fails.

### pfSense (GUI)

| Item | Value |
|------|-------|
| VLAN | 80 on `bge0`, interface `CORP_V80` |
| Address | `192.168.80.1/24`, upstream gateway **None** |
| DHCP pool | `192.168.80.150` - `192.168.80.200` |
| DHCP DNS | `192.168.20.20` (DC01) **only** - no Pi-hole as secondary |
| DHCP domain name | `ad.nodecrafts.org` |
| Alias | `DOMAIN_CONTROLLERS` = `192.168.20.20` |

Firewall rules on `CORP_V80` (top to bottom, first match wins):

| # | Action | Protocol | Source | Destination | Port | Description |
|---|--------|----------|--------|-------------|------|-------------|
| 1 | Pass | TCP/UDP | CORP_V80 subnets | DOMAIN_CONTROLLERS | 53 | Allow DNS to Domain Controllers |
| 2 | Block | TCP/UDP | CORP_V80 subnets | any | 53 | Block DNS bypass |
| 3 | Pass | any | CORP_V80 subnets | any | any | Allow CORP to any |

No NAT DNS redirect on VLAN 80: a redirect would send domain queries to Pi-hole.
This completes the DNS exception planned as step 03.5.

> Mistake made and fixed: source **CORP_V80 address** (only `192.168.80.1`, the
> firewall itself) instead of **CORP_V80 subnets** (the whole network).

### Cisco Nexus 5672UP (CLI)

```
copy running-config bootflash:backup-2026-12-24.cfg
configure terminal
vlan 80
  name CORP
interface Ethernet1/1
  switchport trunk allowed vlan add 80
interface Ethernet2/1
  switchport trunk allowed vlan add 80
end
show interface trunk
show spanning-tree vlan 80
copy running-config startup-config
```

- Always use `allowed vlan add`. Without `add` the list is **replaced**, which would
  cut off Proxmox and every VM, including DC01.
- A typo added VLAN 80 to the TrueNAS trunk; fixed with
  `switchport trunk allowed vlan remove 80`.

### Buffalo managed switch (GUI)

VLAN 80 `CORP` tagged on ports 1 (pfSense), 5 (Nexus) and 11 (Catalyst). PVIDs unchanged.

### Proxmox

The VLAN-aware bridge `vmbr0` had a VLAN whitelist (`bridge-vids 10 20 30 40 50 60 70 100`),
so tagged frames for VLAN 80 were dropped. Fixed without reloading the host network:

```
cp /etc/network/interfaces /etc/network/interfaces.bak-2026-12-24
sed -i 's/bridge-vids 10 20 30 40 50 60 70 100/bridge-vids 10 20 30 40 50 60 70 80 100/' /etc/network/interfaces
bridge vlan add dev ens1d1 vid 80
bridge vlan show dev ens1d1
```

The GUI **Apply Configuration** was avoided because it reloads the whole host network.
Every future VLAN must also be added to `bridge-vids`.

### Troubleshooting method used

1. `ipconfig /renew` failed (APIPA `169.254.x.x`).
2. pfSense **Status > System Logs > DHCP**: no requests from `bge0.80` - the request
   never reached pfSense, so the problem was on the path, not in DHCP.
3. Proxmox bridge configuration: VLAN 80 missing from `bridge-vids`.

### Verification (Windows 11 Pro test VM, VLAN tag 80)

| Test | Result |
|------|--------|
| `ipconfig /renew` | `192.168.80.150`, gateway `192.168.80.1`, suffix `ad.nodecrafts.org` |
| `Get-DnsClientServerAddress` | `192.168.20.20` only |
| `Resolve-DnsName _ldap._tcp.dc._msdcs.ad.nodecrafts.org -Type SRV` | `dc01.ad.nodecrafts.org`, port 389 |
| `Resolve-DnsName google.com` | Resolved (DC01 forwarder to Pi-hole) |
| `Resolve-DnsName google.com -Server 192.168.10.2 -DnsOnly` | Timeout - DNS bypass blocked |
| `Test-NetConnection 192.168.20.20 -Port 389` | `TcpTestSucceeded : True` |

### Remaining for physical computers (step 05.4)

- Catalyst: `vlan 80`, add VLAN 80 to trunk Gi0/17 (to Buffalo) and AP trunks; access
  ports for wired domain computers.
- Access points: a new SSID tagged with VLAN 80.
- pfSense alias for the administrator PC must be updated before that PC moves.

### References (05.0)

- [pfSense: VLAN configuration](https://docs.netgate.com/pfsense/en/latest/vlan/configuration.html)
- [Proxmox VE: Network configuration (VLAN-aware bridge)](https://pve.proxmox.com/wiki/Network_Configuration)
- [Cisco Nexus 5600: Configuring VLANs](https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus5600/sw/layer2/7x/b_5600_Layer2_Config_7x.html)

---

## Step 05.1 - Client prerequisites

**Completed:** 2026-12-24 (Windows 11 Pro test VM)

| Requirement | Check | Result |
|-------------|-------|--------|
| Edition Pro / Enterprise / Education (Home cannot join) | Settings > System > About | Windows 11 Pro 26H2 |
| DNS = Domain Controller only | `Get-DnsClientServerAddress` | `192.168.20.20` (step 05.0) |
| Time within 5 minutes of the DC (Kerberos) | `w32tm /stripchart /computer:192.168.20.20 /samples:3 /dataonly` | +2.6 s |
| DC can be located | `nltest /dsgetdc:ad.nodecrafts.org` | `\\DC01.ad.nodecrafts.org`, flags `PDC GC DS LDAP KDC TIMESERV ...` |
| Final computer name set before joining | Settings > System > About > Rename this PC | `TEST01` |

Note: `Get-ComputerInfo` reports `WindowsProductName` as "Windows 10 Pro" on Windows 11
(an old registry value). The build number (26xxx) and the About page are reliable.

---

## Step 05.2 - Joining the test VM to the domain

**Completed:** 2026-12-24

### GUI

1. Proxmox snapshot `before-domain-join` (rollback point).
2. Settings > System > About > **Domain or workgroup** > Change > Domain
   `ad.nodecrafts.org`, credentials `HOMELAB\adm-jkowalski`, restart.
3. The computer object appears in the default `Computers` container.
4. First domain logon with the **standard** account via **Other user**.

During the join the computer locates a DC, creates its computer object and sets a
secret computer account password (the **secure channel**).

### Verification

| Check | Result |
|-------|--------|
| `whoami` / `$env:LOGONSERVER` | `homelab\jkowalski`, `\\DC01` |
| `w32tm /query /source` (elevated) | `DC01.ad.nodecrafts.org` |
| `net localgroup Administrators` | `Administrator`, `HOMELAB\Domain Admins`, local account - standard user is **not** a local admin |

Lessons:

- A standard domain user gets "Access is denied" for `w32tm` - expected.
- An admin window must show **Administrator:** in the title bar (UAC split token).
- Run `hostname` first: one test ran on DC01 by mistake. A Domain Controller has no
  local groups, so `Get-LocalGroupMember` found nothing there.
- RDP "user account is not authorized for remote login": only members of the local
  **Administrators** or **Remote Desktop Users** groups may use RDP. Enterprise
  approach: a domain group added through Group Policy (Module 06).

### Issue found: DC01 time source

`w32tm /query /status` on DC01 showed `Source: Free-running System Clock`
(`LOCL`, Stratum 1). After promotion the forest root PDC Emulator (`Type: NT5DS`) has
no upstream source, so the whole domain would slowly drift. Fix on DC01:

```powershell
w32tm /config /manualpeerlist:"0.pool.ntp.org,0x8 1.pool.ntp.org,0x8 2.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
Restart-Service w32time
w32tm /resync /rediscover
w32tm /query /status
```

Result: `Source: 0.pool.ntp.org`, Stratum 2. Time chain: pool.ntp.org -> DC01 -> domain
members. Rollback: `w32tm /config /syncfromflags:domhier /reliable:no /update`.

---

## Step 05.3 - Moving computer objects into OUs

**Completed:** 2026-12-26

The default `Computers` container is not an OU, so Group Policy cannot be linked to
it. ADUC: right-click `TEST01` > **Move** > `HOMELAB\Computers\Test`.

```powershell
Get-ADComputer TEST01 -Properties OperatingSystem, IPv4Address |
    Select-Object Name, DistinguishedName, Enabled, OperatingSystem, IPv4Address
```

Result: `CN=TEST01,OU=Test,OU=Computers,OU=HOMELAB,DC=ad,DC=nodecrafts,DC=org`,
Enabled, Windows 11 Pro, `192.168.80.150` (registered in domain DNS).

### References

- [Microsoft Learn: Join a computer to a domain](https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/deployment/join-a-computer-to-a-domain)
- [Microsoft Learn: Configure an authoritative time server in Windows Server](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/configure-authoritative-time-server)
- [Microsoft Learn: Allow log on through Remote Desktop Services](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/allow-log-on-through-remote-desktop-services)
