<div align="center">

# Small Office LAN: Router as DHCP Server with SSH

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-DHCP-2ea44f)

</div>

---

## Overview

The smallest useful network: one router, one switch and four PCs. The router gives out the addresses and is managed over SSH.

| Item | Detail |
|---|---|
| **Lab date** | 29 March 2026 |
| **LAN** | 192.168.1.0/24 |
| **Router** | 2911, G0/0 = 192.168.1.1, DHCP server |
| **Clients** | PC0 to PC3: 192.168.1.2 to 192.168.1.5 |
| **Management** | SSH |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
ip dhcp pool testing
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
!
ip domain-name khan.com
crypto key generate rsa
line vty 0 4
 login local
 transport input ssh
```

## Verification

### PC0 DHCP address

PC0 receives 192.168.1.2.

![PC0 DHCP address](01-pc0-dhcp-address.png)

### PC1 DHCP address

PC1 receives 192.168.1.3.

![PC1 DHCP address](02-pc1-dhcp-address.png)

### PC2 DHCP address

PC2 receives 192.168.1.4.

![PC2 DHCP address](03-pc2-dhcp-address.png)

### PC3 DHCP address

PC3 receives 192.168.1.5.

![PC3 DHCP address](04-pc3-dhcp-address.png)

### Ping all PCs

PC3 pings the other three PCs: 0% loss.

![Ping all PCs](05-ping-all-pcs.png)

## Key Takeaways

- Three lines make a router a DHCP server: network, default-router and dns-server.
- The router never gives out its own address, but exclude the range you use for servers and printers.
- SSH needs a hostname, a domain name, an RSA key and a local user.

## Files

| File | Description |
|---|---|
| `Router-as-DHCP-Server-with-SSH-Small-Office-LAN.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-pc0-dhcp-address.png` to `05-ping-all-pcs.png` | Verification screenshots |

*Lab completed on 29 March 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
