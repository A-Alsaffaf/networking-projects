# Networking Projects

Cisco networking projects from my university degree, built and tested in Cisco Packet Tracer. Each project folder has the original Packet Tracer file, the running configuration of every device, a topology diagram, and a write-up that explains the configuration and the concept behind each feature.

| # | Project | What it covers | Devices |
| --- | --- | --- | --- |
| 01 | [Multi-country WAN with OSPF and IPv6](01-multi-country-wan-ospf-ipv6/) (IT6003) | VLSM addressing, dual-stack IPv4/IPv6, OSPFv2 and OSPFv3, DHCP and DHCPv6, DNS, FTP, HTTP and email services | 12 routers, 8 switches |
| 02 | [Gulf United Bank enterprise network](02-enterprise-bank-network/) (IT7003) | Department VLANs, VTP, PVST+ load balancing, EtherChannel, router-on-a-stick, HSRP, OSPF, PPP with CHAP, PPPoE, static NAT and PAT, ACLs, port security, Wi-Fi | 13 routers, 19 switches |
| 03 | [Defence in Depth](03-defence-in-depth/) (IT8505) | ASA firewalls with DMZ and object NAT, IPsec site-to-site VPNs, IOS IPS, AAA with TACACS+, Syslog, NTP, DHCP snooping, Dynamic ARP Inspection, BPDU guard | 16 routers, 8 ASA firewalls, 26 switches |

The [networking concepts guide](concepts/networking-concepts.md) explains every concept used across the three projects, with its purpose and a simple example.

## Repository layout

```
<project>/
  README.md          write-up: design, configs explained, concepts, known gaps
  topology.png       diagram of the network (layers.png for project 03)
  configs/           running config of every router, switch and firewall
  packet-tracer/     original .pkt file (open with Cisco Packet Tracer 8.2+)
concepts/
  networking-concepts.md
```

## Notes

- Passwords, secrets and pre-shared keys in `configs/` and in the write-ups are replaced with `<redacted>`. The `.pkt` files are the original lab files.
- All addresses exist only inside Packet Tracer. Some projects use public-looking ranges (140.140.0.0/16, 193.200.35.0/24, 203.0.114.0/24) because the course brief specified them; they do not refer to any real network. The rest are private ranges or the 203.0.113.0/24 documentation range.
- Each write-up ends with a "Gaps, improvements and what is guessed" section listing weak spots in the original design and anything that is my interpretation rather than stated in the project report.
