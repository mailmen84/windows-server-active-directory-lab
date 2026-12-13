# Module 02 - Network Configuration

Give the future Domain Controller a stable network configuration: a planned static IP
address, correct DNS client settings and the firewall rules that domain members need.

---

## Step 02.1 - IP addressing and VLAN plan

**Completed:** 2026-12-01

### Goal

Find out where DC01 sits in the network and choose a permanent address for it.

### Theory

- A Domain Controller needs a **static IP address**: clients find it through DNS
  records that point to this address. If DHCP gave it a different address, domain
  logons and DNS would break.
- Static addresses are taken from outside the DHCP pool to avoid address conflicts.
- VLANs separate traffic (servers, users, IoT); the firewall decides which traffic
  may pass between them.

### GUI method (information gathering, no changes)

1. **Proxmox** -> **VM 116** -> **Summary**: current address `192.168.20.165` (DHCP).
2. **pfSense** -> **Interfaces** -> **Assignments**: LAN, SERVERS_V20, USERS_V30, IOT_V40.
3. **pfSense** -> **Services** -> **DHCP Server**: subnets, pools and DNS per network.
4. **pfSense** -> **Diagnostics** -> **ARP Table** and DHCP **Static Mappings**:
   `192.168.20.20` is free.

### Result

DC01 gets `192.168.20.20/24`, gateway `192.168.20.1`.
Full plan: [`docs/lab/ip-plan.md`](../lab/ip-plan.md).

---

## Step 02.2 - Static IP address on DC01

**Completed:** 2026-12-01

### Goal

Replace the DHCP address of DC01 with the planned static address.

### Risk and rollback

A wrong value cuts the server off the network. The Proxmox console still works because
it does not depend on the guest network. Rollback: select
**Obtain an IP address automatically** again.

### GUI method

1. `Win + R` -> `ncpa.cpl` -> **Ethernet** -> **Properties**.
2. **Internet Protocol Version 4 (TCP/IPv4)** -> **Properties** ->
   **Use the following IP address**: `192.168.20.20`, `255.255.255.0`, gateway
   `192.168.20.1`.
3. **Use the following DNS server addresses**: `192.168.10.2` (Pi-hole, temporary until
   step 02.3).
4. IPv6 stays enabled (Microsoft recommends not disabling IPv6 on Domain Controllers).

### PowerShell verification

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Select-Object InterfaceAlias, IPAddress, PrefixLength, PrefixOrigin
Get-NetIPConfiguration
Test-Connection 192.168.20.1 -Count 2
Resolve-DnsName microsoft.com
```

PowerShell equivalent of the GUI change (for reference, not run in this step):

```powershell
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 192.168.20.20 -PrefixLength 24 -DefaultGateway 192.168.20.1
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 192.168.10.2
```

### Verification results

- `Ethernet`: `192.168.20.20`, `PrefixLength 24`, `PrefixOrigin Manual`.
- Gateway `192.168.20.1`, DNS server `192.168.10.2`.
- Ping to the gateway: replies, 0 ms.
- `Resolve-DnsName microsoft.com`: A and AAAA records returned.

### Lessons learned

- `Select-Object` with a misspelled property name (`PrefixLenght`) gives an **empty
  column without an error**. An empty column can mean a typo, not a missing value.

### References

- [Get-NetIPAddress](https://learn.microsoft.com/powershell/module/nettcpip/get-netipaddress)
- [Get-NetIPConfiguration](https://learn.microsoft.com/powershell/module/nettcpip/get-netipconfiguration)
- [Resolve-DnsName](https://learn.microsoft.com/powershell/module/dnsclient/resolve-dnsname)

---

## Step 02.3 - DNS client settings for a future Domain Controller

**Completed:** 2026-12-02

### Goal

Understand how Active Directory depends on DNS and plan the DNS client settings of DC01
before and after promotion.

### Theory

- Clients find Domain Controllers through DNS **SRV records** (for example
  `_ldap._tcp.dc._msdcs.ad.nodecrafts.org`) that the DC registers in its own DNS zone.
  A DNS server that does not host the AD zone (Pi-hole, the router, 8.8.8.8) answers
  "does not exist": domain join, logon and Group Policy fail.
- Domain members also register their own records dynamically in the AD DNS zone;
  Pi-hole does not accept these updates.
- Therefore **Domain Controllers and domain members use only Domain Controllers as DNS
  servers**. Internet names still work because the DC DNS server **forwards** unknown
  names to Pi-hole: client -> DC01 -> Pi-hole -> internet. Ad blocking is kept.
- On a DC the recommended order is another DC or its own address first and the loopback
  `127.0.0.1` last.

### Plan

| When | DNS servers on the DC01 network adapter |
|------|-----------------------------------------|
| Before promotion (now) | `192.168.10.2` (Pi-hole), because no DNS server runs on DC01 yet |
| After promotion (step 03.3) | `192.168.20.20`, `127.0.0.1`; DNS forwarder to `192.168.10.2` |

### GUI check (no changes)

`ncpa.cpl` -> **Ethernet** -> **Properties** -> **IPv4** -> **Properties** ->
**Advanced...** -> **DNS**:

- DNS server: `192.168.10.2`.
- **Register this connection's addresses in DNS**: enabled.
- **DNS suffix for this connection**: empty.
- **Append primary and connection specific DNS suffixes**: default, kept.

### PowerShell verification

```powershell
Get-DnsClient -InterfaceAlias Ethernet | Select-Object InterfaceAlias, ConnectionSpecificSuffix, RegisterThisConnectionsAddress
Get-DnsClientServerAddress -InterfaceAlias Ethernet -AddressFamily IPv4
ipconfig /all
```

### Verification results

- Connection-specific suffix empty, `RegisterThisConnectionsAddress` = `True`.
- DNS server `192.168.10.2`.
- `ipconfig /all`: host name `DC01`, primary DNS suffix empty (becomes
  `ad.nodecrafts.org` after promotion), DHCP disabled, IPv6 link-local address present,
  NetBIOS over TCP/IP enabled (left as default for now).
- Note: `ipconfig /all` shows the MAC address; such values are never copied to the
  repository.

### References

- [DNS requirements for AD DS](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/dns-and-ad-ds)
- [Get-DnsClient](https://learn.microsoft.com/powershell/module/dnsclient/get-dnsclient)

---

## Step 02.4 - pfSense firewall rules and connectivity tests

**Completed:** 2026-12-02

### Goal

Check whether domain members in VLAN 20 and VLAN 30 will be able to reach DC01, and
test connectivity from DC01 to the DNS server it will forward to.

### Theory

- pfSense evaluates rules on the interface where traffic **enters**, top to bottom,
  first match wins; unmatched traffic is blocked.
- **NAT port forwards are processed before firewall rules.** A redirect changes the
  destination before any pass rule is checked.
- Hosts in the same VLAN as DC01 (VLAN 20) talk to it directly; pfSense is not involved.

### GUI review (no changes)

| Interface | Relevant rules / NAT |
|-----------|----------------------|
| SERVERS_V20 | Block DNS to anything except `PIHOLE`; allow SERVERS_V20 to any; NAT: any DNS (destination `*`, port 53) redirected to `PIHOLE` |
| USERS_V30 | Block DNS to anything except `PIHOLE`; allow USERS_V30 to any; NAT: any DNS (destination `*`, port 53) redirected to `PIHOLE` |
| LAN | Same idea; NAT source `! PIHOLE` to avoid a loop |

Alias `PIHOLE` = the Pi-hole host.

### Findings

- VLAN 30 clients can reach DC01 on all non-DNS ports (Kerberos, LDAP, SMB, RPC) thanks
  to "Allow USERS_V30 to any".
- **DNS queries from VLAN 30 to DC01 would be redirected to Pi-hole** (and the block rule
  would drop them anyway). Pi-hole does not host `ad.nodecrafts.org`, so domain join and
  logon would fail even though the client is configured correctly.
- DC01 can reach Pi-hole on port 53, which the DNS forwarder will need.

### Planned change (after promotion, step 03.5)

1. Alias `DOMAIN_CONTROLLERS` (`192.168.20.20`, later DC02).
2. NAT redirect rules on USERS_V30 (UDP and TCP): destination `! DOMAIN_CONTROLLERS`
   instead of `*`.
3. Pass rule on USERS_V30 above "Block DNS bypass": USERS_V30 subnets ->
   `DOMAIN_CONTROLLERS`, TCP/UDP 53.
4. Test from a VLAN 30 client.

The change is postponed because DC01 has no DNS server yet, so the rules could not be
tested now.

### PowerShell verification (on DC01)

```powershell
Test-NetConnection 192.168.10.2 -Port 53
Resolve-DnsName doubleclick.net -Server 192.168.10.2
Resolve-DnsName doubleclick.net -Server 8.8.8.8
```

### Verification results

- `Test-NetConnection 192.168.10.2 -Port 53`: `TcpTestSucceeded : True`.
- Query to Pi-hole for an ad domain: `0.0.0.0` / `::` (blocked).
- Query "to 8.8.8.8": also `0.0.0.0` / `::`, which proves that pfSense silently
  redirected the query to Pi-hole.
- A mistyped address (`192.168.10.20`) also returned `TcpTestSucceeded : True` on
  port 53: the redirect answers for any destination.

### Lessons learned

- A successful port test does not prove which host answered when NAT redirects are in
  place.
- DNS hijacking rules that protect a home network must have an exception for Domain
  Controllers.

Module 02 is completed.

### References

- [pfSense - Firewall rule processing order](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html)
- [pfSense - Redirecting client DNS requests](https://docs.netgate.com/pfsense/en/latest/recipes/dns-redirect.html)
- [Test-NetConnection](https://learn.microsoft.com/powershell/module/nettcpip/test-netconnection)
