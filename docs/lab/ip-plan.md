# IP Addressing and VLAN Plan

Agreed in step 02.1 (2026-12-01). The router and firewall is pfSense; home DNS is Pi-hole.

## Networks

| Network | VLAN | Subnet | Gateway | DHCP pool | Purpose |
|---------|------|--------|---------|-----------|---------|
| LAN | untagged | `192.168.10.0/24` | `192.168.10.1` | `.100` - `.200` | Core network (Pi-hole DNS `192.168.10.2`) |
| SERVERS_V20 | 20 | `192.168.20.0/24` | `192.168.20.1` | `.150` - `.200` | Servers and virtual machines (Proxmox) |
| USERS_V30 | 30 | `192.168.30.0/24` | `192.168.30.1` | `.150` - `.200` | User computers |
| IOT_V40 | 40 | - | - | - | IoT devices (not part of the lab) |
| VMS_V50 | 50 | - | - | - | Virtual machines (not part of the lab) |
| CAMERAS_V60 | 60 | - | - | - | Cameras (not part of the lab) |
| GUEST_V70 | 70 | - | - | - | Guest Wi-Fi, internet only |
| CORP_V80 | 80 | `192.168.80.0/24` | `192.168.80.1` | `.150` - `.200` | Domain-joined computers; DHCP hands out DC01 (`192.168.20.20`) as the only DNS server (step 05.0) |
| STORAGE | 100 | isolated | none | none | Isolated Layer 2 storage link, no gateway |

DHCP in every network except CORP_V80 hands out Pi-hole (`192.168.10.2`) as the DNS server.
Gateways are assumed to be `.1` on each subnet (confirmed for VLAN 20).

## Rules

- Static addresses are chosen **outside** the DHCP pool of the network, so DHCP never
  hands them out.
- Before an address is used, check that it is free: pfSense **ARP Table**, DHCP
  **Static Mappings** and a ping test.
- Domain-joined computers get their own VLAN 80 (decided 2026-12-13), so the DNS
  settings of other devices in VLAN 30 do not change. DNS from VLAN 80 to the Domain
  Controllers is allowed on pfSense; any other DNS server is blocked (done in step 05.0).

## Static assignments (Active Directory lab)

| Host | Address | Mask | Gateway | DNS | Status |
|------|---------|------|---------|-----|--------|
| `DC01` | `192.168.20.20` | `/24` (`255.255.255.0`) | `192.168.20.1` | `192.168.20.20`, `127.0.0.1` (forwarder `192.168.10.2`) | Domain Controller since step 03.3 |
| `DC02` | to be decided | | | | Future (Module 11) |
