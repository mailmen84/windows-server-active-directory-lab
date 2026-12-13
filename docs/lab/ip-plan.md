# IP Addressing and VLAN Plan

Agreed in step 02.1 (2026-12-01). The router and firewall is pfSense; home DNS is Pi-hole.

## Networks

| Network | VLAN | Subnet | Gateway | DHCP pool | Purpose |
|---------|------|--------|---------|-----------|---------|
| LAN | untagged | `192.168.10.0/24` | `192.168.10.1` | `.100` - `.200` | Core network (Pi-hole DNS `192.168.10.2`) |
| SERVERS_V20 | 20 | `192.168.20.0/24` | `192.168.20.1` | `.150` - `.200` | Servers and virtual machines (Proxmox) |
| USERS_V30 | 30 | `192.168.30.0/24` | `192.168.30.1` | `.150` - `.200` | User computers |
| IOT_V40 | 40 | - | - | - | IoT devices (not part of the lab) |

DHCP in every network currently hands out Pi-hole (`192.168.10.2`) as the DNS server.
Gateways are assumed to be `.1` on each subnet (confirmed for VLAN 20).

## Rules

- Static addresses are chosen **outside** the DHCP pool of the network, so DHCP never
  hands them out.
- Before an address is used, check that it is free: pfSense **ARP Table**, DHCP
  **Static Mappings** and a ping test.
- Domain-joined computers will be in VLAN 20 and VLAN 30. Traffic from VLAN 30 to the
  Domain Controller must be allowed on pfSense (step 02.4).

## Static assignments (Active Directory lab)

| Host | Address | Mask | Gateway | DNS | Status |
|------|---------|------|---------|-----|--------|
| `DC01` | `192.168.20.20` | `/24` (`255.255.255.0`) | `192.168.20.1` | `192.168.10.2` (until step 02.3) | Configured in step 02.2 |
| `DC02` | to be decided | | | | Future (Module 11) |
