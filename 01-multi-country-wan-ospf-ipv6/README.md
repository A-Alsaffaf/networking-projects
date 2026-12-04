# Networking 1 (IT6003): Multi-country WAN with OSPF, IPv6 and services

## Overview

This project builds a dual-stack (IPv4 + IPv6) WAN for one company spread over four GCC countries, routed end to end with single-area OSPF and serving DNS, HTTP, FTP and email from two servers. Everything below comes from the decoded Packet Tracer file ([`packet-tracer/IT6003.pkt`](packet-tracer/IT6003.pkt), Packet Tracer 8.2) and is cross-checked against the group report.

**Topology in one line:** four "ISP" routers (KSA, Bahrain, UAE, Kuwait) form a serial ring, and each ISP router has two branch routers hanging off it over point-to-point serial links. Every branch router has one Gigabit LAN with a 2960 switch and two end devices.

| Country | Core ("ISP") router | Branches (LAN) | Router models |
| --- | --- | --- | --- |
| Saudi Arabia | KSA\_Router | Riyadh (PC0 + Riyadh Server), Dammam (PC1 + Dammam Server) | all 2911 |
| Bahrain | BH\_Router | Manama (PC4, PC5), Riffa (PC2, PC3) | 2901 core, 2911 branches |
| UAE | UAE\_Router | Abu Dhabi (PC6, PC7), Dubai (PC8, PC9) | 2901 core, 2911 branches |
| Kuwait | KW\_Router | Kuwait branch (PC10, PC11), Alahmadi (PC12, PC13) | 2901 core, 2911 branches |

Device count: 12 routers, 9 switches (2960-24TT, all left at factory defaults), 14 PCs, 2 servers. LAN cabling is copper straight-through (PC to switch, switch to router); all router-to-router links are serial.

![Network topology](topology.png)

*Networking 1 topology · 4 core routers, 8 branch LANs*

If any one ring link fails, traffic between countries goes the other way around the ring; each branch has a single serial uplink, so a branch link is a single point of failure.

## Addressing plan (VLSM + IPv6)

The IPv4 plan carves the block 140.140.0.0/16 with **VLSM** (Variable Length Subnet Masking): the biggest LANs are allocated first, each gets the smallest mask that fits its host count, and the leftover space is cut into /30s for the serial links. That is why the masks shrink as you go down the table and nothing overlaps.

**Concept: sizing a subnet.** Usable hosts = 2^(32 − prefix) − 2 (network + broadcast are reserved). A /24 gives 254, /25 gives 126, /26 gives 62, /27 gives 30, and a /30 gives exactly 2, which is perfect for a point-to-point link.

### IPv4 LAN subnets (as configured on the routers)

| Branch | Network | Mask | Prefix | Usable hosts | Gateway (router G0/0) |
| --- | --- | --- | --- | --- | --- |
| Riyadh | 140.140.0.0 | 255.255.255.0 | /24 | 254 | 140.140.0.1 |
| Manama | 140.140.1.0 | 255.255.255.0 | /24 | 254 | 140.140.1.1 |
| Dammam | 140.140.2.0 | 255.255.255.128 | /25 | 126 | 140.140.2.1 |
| Abu Dhabi | 140.140.2.128 | 255.255.255.128 | /25 | 126 | 140.140.2.129 |
| Dubai | 140.140.3.0 | 255.255.255.128 | /25 | 126 | 140.140.3.1 |
| Kuwait branch | 140.140.3.128 | 255.255.255.192 | /26 | 62 | 140.140.3.129 |
| Riffa | 140.140.3.192 | 255.255.255.192 | /26 | 62 | 140.140.3.193 |
| Alahmadi | 140.140.4.0 | 255.255.255.224 | /27 | 30 | 140.140.4.1 |

### IPv4 serial links (/30, mask 255.255.255.252)

| Link | Network | Side A | Side B |
| --- | --- | --- | --- |
| KSA to BH (ring) | 140.140.4.32 | KSA S0/0/1 .33 | BH S0/0/0 .34 |
| BH to UAE (ring) | 140.140.4.36 | BH S0/0/1 .37 | UAE S0/0/0 .38 |
| KW to KSA (ring) | 140.140.4.40 | KSA S0/0/0 .41 | KW S0/0/1 .42 |
| UAE to KW (ring) | 140.140.4.44 | UAE S0/0/1 .45 | KW S0/0/0 .46 |
| KSA to Riyadh | 140.140.4.48 | KSA S0/1/0 .49 | Riyadh S0/1/0 .50 |
| KSA to Dammam | 140.140.4.52 | KSA S0/1/1 .53 | Dammam S0/1/1 .54 |
| BH to Manama | 140.140.4.56 | BH S0/1/0 .57 | Manama S0/1/0 .58 |
| BH to Riffa | 140.140.4.60 | BH S0/1/1 .61 | Riffa S0/1/1 .62 |
| UAE to Abu Dhabi | 140.140.4.64 | UAE S0/1/0 .65 | Abu Dhabi S0/1/0 .66 |
| UAE to Dubai | 140.140.4.68 | UAE S0/1/1 .69 | Dubai S0/1/1 .70 |
| KW to Kuwait branch | 140.140.4.72 | KW S0/1/1 .73 | Kuwait branch S0/1/1 .74 |
| KW to Alahmadi | 140.140.4.76 | KW S0/1/0 .77 | Alahmadi S0/1/0 .78 |

### IPv6 plan

The IPv6 plan is hierarchical: the company prefix 2001:DB8:85A3::/48 (2001:DB8::/32 is the documentation range) is split per country into /52s, and each branch takes a /56 inside its country (Saudi 1000::/52 holds Riyadh 1100 and Dammam 1200; Bahrain 2000 holds Manama 2100 and Riffa 2200; UAE 3000 holds Abu Dhabi 3100 and Dubai 3200; Kuwait 4000 holds Kuwait 4100 and Alahmadi 4200). Serial links use 2001:DB8:85A3:0100:: through 0C00::.

On the devices every interface actually uses a **/64** taken from the start of that block (for example Riyadh G0/0 = 2001:DB8:85A3:1100::1/64). That is the correct choice: /64 is the standard size for any IPv6 subnet, and SLAAC only works on a /64. The /52 and /56 in the report are the *allocation* hierarchy (good for route summarisation per country), not the interface prefix.

Host addressing convention: router = ::1, server = ::10, PCs = ::11 and ::12, all set statically on the hosts. IPv4 on PCs comes from DHCP (next sections).

**Small errors in the report's table (the .pkt is right):** Dubai serial usable range should end at .70 (not .79), and the Kuwait B serial range should start at .73 (not .72).

## Router base configuration

Every router got the same small hardening baseline: a hostname, an MD5-hashed privileged password, and a password on the remote-access (VTY) lines. All branch routers except Abu Dhabi also turned CDP off.

```
hostname Riyadh_Router
enable secret <password>          ! stored as type-5 (MD5) hash
ipv6 unicast-routing              ! lets the router forward IPv6
!
line vty 0 4
 password <password>
 login
line vty 5 15
 password <password>
 login
!
no cdp run                        ! branch routers only
```

| Command | Concept |
| --- | --- |
| `hostname` | Names the device in the prompt and in CDP/logs; the names follow `<Site>_Router` (KSA\_Router, Dammam\_Router, KuwaitB\_Router…). |
| `enable secret` | Protects privileged EXEC mode. `secret` stores a one-way MD5 hash (type 5), unlike `enable password` which is plaintext or weak type 7. |
| `line vty 0 15` + `password` + `login` | Requires a password for Telnet/SSH sessions on all 16 virtual terminal lines. |
| `no cdp run` | Disables Cisco Discovery Protocol globally so neighbours cannot learn the device model, IOS version and addresses. A common hardening step on edge routers. |
| `ipv6 unicast-routing` | IPv6 forwarding is off by default on IOS; without it the router will not route IPv6 or send Router Advertisements. |

The switches were not configured (hostname still `Switch`, all ports in VLAN 1, default PVST spanning tree), so each LAN is a single flat broadcast domain.

## Serial WAN links

All 12 router-to-router links are serial point-to-point links, each addressed with an IPv4 /30 and an IPv6 /64, and each enabled for OSPFv3 directly on the interface.

```
interface Serial0/0/0
 ip address 140.140.4.41 255.255.255.252
 ipv6 address 2001:DB8:85A3:400::2/64
 ipv6 ospf 1 area 1
 clock rate 2000000
```

**Concept: DCE and DTE.** A serial cable has a DCE end and a DTE end. The DCE end supplies the clock signal that times every bit on the line, so `clock rate` (here 2,000,000 bps = 2 Mbps) must be set on whichever router holds the DCE end. On the DTE end the command is ignored. The project sets `clock rate 2000000` on many serial ports, including some unused ones, which is harmless.

**Encapsulation:** none was set, so the links use Cisco's default HDLC. That works because both ends are Cisco; PPP would be the choice for authentication (PAP/CHAP) or a multi-vendor link.

## Dynamic routing: OSPFv2 and OSPFv3

Routing is single-area OSPF for both stacks: OSPFv2 (process 1) carries IPv4 and OSPFv3 (process 1) carries IPv6, with every router in **area 1**. No static or default routes exist; every subnet is learned dynamically.

### OSPFv2 (IPv4)

```
router ospf 1
 network 140.140.0.0 0.0.255.255 area 1
```

- `network 140.140.0.0 0.0.255.255` uses a **wildcard mask** (the inverse of a subnet mask: 0 = must match, 1 = don't care). This one statement matches every interface whose IP starts with 140.140, so all LAN and serial interfaces join OSPF on every router.
- KSA\_Router also lists the four /30 links one by one (`network 140.140.4.32 0.0.0.3 area 1`, etc.). Those lines are redundant because the /16 statement already covers them, but they show the precise per-link form.
- No IPv4 `router-id` was set, so each router picks one automatically (highest loopback, else highest active interface IP).
- No `passive-interface` was set, so routers also send OSPF hellos out of their LAN ports toward the PCs. Making G0/0 passive is the usual improvement.

### OSPFv3 (IPv6)

```
ipv6 router ospf 1
 router-id 2.2.2.1
!
interface GigabitEthernet0/0
 ipv6 ospf 1 area 1
```

- OSPFv3 is enabled **per interface** (`ipv6 ospf 1 area 1`), not with `network` statements.
- OSPFv3 still needs a 32-bit router ID in dotted form. Because the routers have no IPv4 loopbacks the IDs were set by hand: core routers 1.1.1.1 (KSA), 1.1.1.2 (BH), 1.1.1.3 (UAE), 1.1.1.4 (KW); branches 2.2.2.1 Riyadh, 2.2.2.2 Dammam, 2.2.2.3 Riffa, 2.2.2.4 Manama, 2.2.2.5 Abu Dhabi, 2.2.2.6 Dubai, 2.2.2.7 Kuwait branch, 2.2.2.8 Alahmadi.
- Neighbours talk over link-local addresses (FE80::), which is why the router ID must be explicit.

### Concepts behind the choice

- **Link-state:** every OSPF router floods LSAs, builds the same map (LSDB) of the area, and runs Dijkstra's SPF algorithm to find the lowest-cost path. Cost = reference bandwidth / interface bandwidth.
- **Why OSPF (from the report):** it is an open standard (EIGRP was Cisco-only at the time), it has no 15-hop limit like RIP, and it converges quickly.
- **The ring gives redundancy:** each core router has two paths to every other country, so if one ring link fails SPF reroutes the other way around the ring.
- **Area number:** a single-area design works in any area number, but by convention a single area is area 0 (the backbone). If the network were later split into several areas, area 1 would need to connect to an area 0.

## DHCP: automatic IPv4 addressing (plus one DHCPv6 pool)

Each branch router is the DHCPv4 server for its own LAN, so every PC gets its IPv4 address, mask, gateway and DNS server automatically. All pools point clients at the Riyadh Server (140.140.0.10) for DNS, which is how a PC in Kuwait resolves `etn.com`.

```
ip dhcp excluded-address 140.140.0.10      ! Riyadh only: keep the server's static IP out of the pool
ip dhcp pool Riyadh
 network 140.140.0.0 255.255.255.0
 default-router 140.140.0.1
 dns-server 140.140.0.10
```

| Pool (router) | Network handed out | Default router | DNS |
| --- | --- | --- | --- |
| Riyadh | 140.140.0.0/24 | 140.140.0.1 | 140.140.0.10 |
| Manama | 140.140.1.0/24 | 140.140.1.1 | 140.140.0.10 |
| Dammam | 140.140.2.0/25 | 140.140.2.1 | 140.140.0.10 |
| AbuDhabi | 140.140.2.128/25 | 140.140.2.129 | 140.140.0.10 |
| Dubai | 140.140.3.0/25 | 140.140.3.1 | 140.140.0.10 |
| KuwaitB | 140.140.3.128/26 | 140.140.3.129 | 140.140.0.10 |
| Riffa | 140.140.3.192/26 | 140.140.3.193 | 140.140.0.10 |
| Alahmadi | 140.140.4.0/27 | 140.140.4.1 | 140.140.0.10 |

**Concept: DORA.** A client broadcasts *Discover*, the server answers with an *Offer*, the client broadcasts a *Request* for that offer, and the server confirms with an *Ack*. Because Discover is a broadcast, the DHCP server must be on the same LAN (here it is the router itself) or a relay (`ip helper-address`) is needed. The router never hands out its own interface address, and `ip dhcp excluded-address` reserves anything else that is statically assigned.

### DHCPv6 on Riyadh

```
ipv6 dhcp pool Riyadh
 address prefix 2001:DB8:85A3:1100::/64 lifetime 172800 86400
 dns-server 2001:DB8:85A3:1100::10
!
interface GigabitEthernet0/0
 ipv6 dhcp server Riyadh
```

This defines a **stateful DHCPv6** pool (valid lifetime 2 days, preferred lifetime 1 day) and IPv6 DNS server for the Riyadh LAN. Two notes: the interface does not set `ipv6 nd managed-config-flag`, which is what tells hosts (through the Router Advertisement M flag) to ask DHCPv6 for an address; and the PCs actually carry static IPv6 addresses (::11, ::12). So in practice IPv6 hosts are statically addressed and this pool is a demonstration of the commands. *(Interpretation, not stated in the report.)*

## Application-layer services on the servers

The brief asked for two services over IPv4 and two over IPv6: the Riyadh Server delivers DNS and HTTP over IPv4, and the Dammam Server delivers FTP and email (SMTP + POP3) reached over IPv6.

| Server | Addressing | Services enabled | Configuration |
| --- | --- | --- | --- |
| Riyadh Server | Static 140.140.0.10/24, gw 140.140.0.1; IPv6 2001:DB8:85A3:1100::10/64 | DNS, HTTP (also FTP, SMTP/POP3, NTP left at defaults) | DNS A record `etn.com → 140.140.0.10` (TTL 86400); default web page |
| Dammam Server | IPv4 by DHCP from Dammam pool; IPv6 static 2001:DB8:85A3:1200::10/64 | FTP, SMTP, POP3, HTTP, NTP | Mail domain `etn.com` with 5 user accounts; FTP accounts Admin, one user account and the default cisco, all with full RWDNL rights |

### What each service does

- **DNS (UDP 53):** turns a name into an address. A PC asks 140.140.0.10 (handed to it by DHCP) for `etn.com` and gets back the A record 140.140.0.10, then opens the website.
- **HTTP (TCP 80):** the web server on Riyadh Server; browsing to `etn.com` from any branch tests DNS, routing and HTTP in one go.
- **FTP (TCP 20/21):** file transfer with username/password login. Tested with `ftp 2001:DB8:85A3:1200::10` from a PC. Permissions RWDNL = Read, Write, Delete, reName, List.
- **SMTP (TCP 25) and POP3 (TCP 110):** SMTP pushes mail from a client to the server and between servers; POP3 lets a client download its mailbox. Users are addressed as `name@etn.com`, for example user1@etn.com sending to user2@etn.com.

### The report's OSI walkthrough, condensed

For a DNS lookup from a PC: the application builds a DNS query → transport wraps it in a **UDP segment** (port 53) → network adds an **IP packet** header (source = PC, destination 140.140.0.10) → data link wraps it in an **Ethernet frame** with source/destination MACs for the *next hop* (the PC's gateway, not the server, since the server is on another subnet) → physical sends bits over copper. Each router strips and rebuilds the frame (serial links use HDLC framing) while the IP packet stays the same. The receiver de-encapsulates in reverse order.

One correction to the report: it says the PC's frame carries the DNS server's MAC. Because PC4 (Manama) and the server (Riyadh) are on different subnets, the destination MAC on the first hop is actually the Manama router's G0/0 MAC.

## Gaps, improvements and what is guessed

The network works as designed; these are the points a reviewer or interviewer would raise.

- **Dammam Server gets its IPv4 address from DHCP.** Servers should be static (and excluded from the pool) so their address never changes. Its IPv6 is static, which is why FTP/email were tested over IPv6.
- **DNS has only an A record.** The report says `etn.com` resolves to both IPv4 and IPv6, but the server database holds only the A record; resolving to 2001:DB8:85A3:1100::10 would need an AAAA record.
- **Security is minimal:** VTY uses a plain shared, very short password with Telnet, there is no `service password-encryption`, and switches are unconfigured. SSH with local usernames is the standard fix.
- **No passive interfaces** on the LAN side of OSPF, and **area 1 instead of area 0** for a single-area design.
- The `Subnetting_Scheme.txt` file in the archive was truncated, so the addressing above is taken from the routers and the report, not from that file.

Anything marked *interpretation* in this doc is my reading of the configuration rather than something the files state.

Running configs for every device are in [`configs/`](configs/), with passwords and keys replaced by `<redacted>`.
