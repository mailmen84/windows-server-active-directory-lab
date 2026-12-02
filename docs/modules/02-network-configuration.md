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
