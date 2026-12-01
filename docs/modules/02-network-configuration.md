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
