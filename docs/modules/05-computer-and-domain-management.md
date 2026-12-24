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

### References

- [pfSense: VLAN configuration](https://docs.netgate.com/pfsense/en/latest/vlan/configuration.html)
- [Proxmox VE: Network configuration (VLAN-aware bridge)](https://pve.proxmox.com/wiki/Network_Configuration)
- [Cisco Nexus 5600: Configuring VLANs](https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus5600/sw/layer2/7x/b_5600_Layer2_Config_7x.html)
