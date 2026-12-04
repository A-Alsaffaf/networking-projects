# Defence in Depth (IT8505): layered security across four sites

## Overview

This project secures a four-country company network (Bahrain HQ, KSA, UAE, Qatar) with **defence in depth**: several independent security layers, so an attacker who gets past one still meets the next. The configs come from the decoded Packet Tracer file ([`packet-tracer/defence-in-depth.pkt`](packet-tracer/defence-in-depth.pkt)) and the subnetting workbook; most of the report is research (incident response, risk management, VPN types, Zero Trust), used here only as context.

**Per-site design (same in all four countries):**

1. **Edge router** (2911) connects to two of the four WAN routers (WR1-WR4) and terminates the **IPsec site-to-site VPNs**.
2. **Two ASA 5506-X firewalls** sit between edge and core: FW1 is configured (OUTSIDE / INSIDE, plus a **DMZ** in Bahrain); FW2 is cabled for redundancy but left unconfigured.
3. **Two core routers** do inter-VLAN routing with **HSRP**, and run **IOS IPS** on their uplink from the firewall.
4. **Two distribution switches** joined by an **LACP EtherChannel**, and **four access switches** with port security and BPDU guard (plus DHCP snooping and DAI on Bahrain AS1).

**HQ extras in Bahrain:** a DMZ with the public web and email servers, and an internal server VLAN with the **AAA (TACACS+)**, **Syslog** and **NTP** servers, plus a DHCP server for the HR VLAN.

Device count: 16 Cisco 2911 routers (4 WAN, 4 edge, 8 core), 8 ASA 5506-X, 34 Cisco 2960 switches, 6 servers.

## The layers at a glance

![Defence-in-depth layers](layers.png)

*Defence-in-depth layers · WAN to access port*

Each layer stops a different kind of attack, so a gap in one (for example the unconfigured FW2) is still covered by the layers behind it. The sections below go through them from the inside out.

## Addressing plan and VLANs

The WAN and the outside of every firewall use "public" documentation ranges (203.0.113.0/24 for WAN links, 203.0.114.0/24 for edge-to-firewall segments), while each site's inside uses its own private 192.168.x.0 block sized with VLSM to its head-count.

| VLAN | Purpose | Bahrain | UAE | KSA | Qatar |
| --- | --- | --- | --- | --- | --- |
| 10 | HR | 192.168.10.0/25 | 192.168.20.0/25 | 192.168.30.0/26 | 192.168.40.0/26 |
| 20 | Marketing | 192.168.10.128/25 | 192.168.20.128/25 | 192.168.30.64/26 | 192.168.40.64/26 |
| 30 | Sales | 192.168.11.0/25 | 192.168.21.0/25 | 192.168.30.128/26 | 192.168.40.128/26 |
| 40 | R&D | 192.168.11.128/25 | 192.168.21.128/25 | 192.168.30.192/26 | 192.168.40.192/26 |
| 50 | Internal servers (AAA, Syslog, NTP) | 192.168.12.32/28 | (none) | (none) | (none) |
| 99 | Native + switch management | 192.168.12.0/27 | 192.168.22.0/27 | 192.168.31.0/27 | 192.168.41.0/27 |

Host counts per department: Bahrain 100, UAE 75, KSA 60, Qatar 40, which is why Bahrain and UAE get /25s and KSA and Qatar /26s.

| Segment | Range |
| --- | --- |
| Bahrain DMZ (FW1 G1/3 = .49, Email .61, Web .62) | 192.168.12.48/28 |
| Firewall to core links | /30s, e.g. Bahrain FW1 .66 ↔ Core 1 .65 on 192.168.12.64/30 |
| WAN mesh WR1-WR4 and edge uplinks | /30s from 203.0.113.8 to 203.0.113.55 |
| Edge to FW1 outside segment | /29 per site: Bahrain 203.0.114.0, KSA .16, Qatar .32, UAE .48 |
| Public NAT for DMZ servers | 203.0.114.5 (Email), 203.0.114.6 (Web), inside Bahrain's /29 |

Gateways follow the same rule as Networking 2: first usable = HSRP virtual IP, second = Core 1, third = Core 2. Report typos (the .pkt is right): Bahrain Core R&D sub-interface is written as 192.**169**.11.130, and the second Bahrain ASA-to-core /30 is listed with network .64 instead of .68.

## Layer 2 security on the switches

The innermost layer protects the access ports, where an attacker would physically plug in: every access switch uses sticky port security and BPDU guard, and Bahrain AS1 adds DHCP snooping and Dynamic ARP Inspection for the HR VLAN that has its own DHCP server.

### Port security (sticky)

```
interface FastEthernet0/23
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security mac-address sticky
 spanning-tree portfast
```

**Sticky** learning records the first MAC address seen on the port and writes it into the running config (`mac-address sticky 000A.41AD.011C`), so you do not have to type MACs by hand. The default maximum is 1 MAC and the default violation action is `shutdown` (port goes err-disabled). Unused ports in the 20-22 range also have port security enabled ahead of use.

### PortFast and BPDU guard

- **PortFast** lets an access port skip the STP listening/learning states (about 30 s) and forward immediately when a PC connects.
- **BPDU guard** err-disables an access port that receives a BPDU, which means someone plugged a switch into a user port. It stops rogue switches from joining STP or becoming root. It is enabled on access ports of all 16 access switches and the Bahrain servers switch.

### DHCP snooping and Dynamic ARP Inspection (Bahrain AS1)

```
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,40,50,99
ip arp inspection vlan 10,20,30,40,50,99
ip arp inspection validate src-mac dst-mac ip
!
interface GigabitEthernet0/1          ! port to the HR DHCP server
 ip dhcp snooping trust
 ip dhcp snooping limit rate 20
 ip arp inspection trust
interface FastEthernet0/1             ! uplink trunk to DS1 (and Fa0/11 to DS2)
 ip arp inspection trust
```

- **DHCP snooping** splits ports into *trusted* (where the real DHCP server is) and *untrusted* (everything else). DHCP OFFER/ACK messages arriving on an untrusted port are dropped, which kills **rogue DHCP servers** (a classic man-in-the-middle setup). `limit rate 20` caps DHCP packets per second to blunt **DHCP starvation**. Snooping also builds a binding table (MAC, IP, VLAN, port) from the leases it sees.
- **DAI** checks every ARP packet on untrusted ports against that binding table and drops forged ones, which stops **ARP spoofing / poisoning**. `validate src-mac dst-mac ip` adds checks that the MACs inside the ARP body match the Ethernet header and that the IPs are valid. Uplinks and the DHCP server port are trusted.

The HR DHCP server (192.168.10.126) sits in VLAN 10, and HR PC 3 gets its address from it, which demonstrates both features.

### EtherChannel (LACP) and STP

```
interface range FastEthernet0/23 - 24
 channel-group 1 mode active          ! LACP
! Bahrain-DS1
spanning-tree vlan 10,20,30 priority 4096
spanning-tree vlan 40,50,99 priority 8192
```

The DS pair uses **LACP** (IEEE 802.3ad, `active`), the open-standard alternative to the PAgP `desirable` used in Networking 2. Root bridges are split between DS1 and DS2 for STP load balancing (in the other three sites DS1 is root for VLANs 10-20 and DS2 for 30-40). Trunks use native VLAN 99.

## Core routers: inter-VLAN routing, HSRP and IOS IPS

The core pair in each site routes between the department VLANs on 802.1Q sub-interfaces, shares each gateway with HSRP (Core 1 active), and inspects traffic arriving from the firewall with the IOS Intrusion Prevention System.

```
interface GigabitEthernet0/2.10
 encapsulation dot1Q 10
 ip address 192.168.10.2 255.255.255.128
 standby version 2
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
...
interface GigabitEthernet0/2.99
 encapsulation dot1Q 99 native
!
ip ips config location flash:IPS retries 1
ip ips name ipsbh
ip ips signature-category
 category all
  retired false
 category ios_ips basic
  retired false
!
interface GigabitEthernet0/0          ! link from the ASA
 ip ips ipsbh in
```

- **Router-on-a-stick + HSRP** work as in Networking 2: Core 1 has priority 110 and `preempt`, Core 2 stays at 100 as standby, PCs use the virtual IP (.1). The `securityk9` license is enabled on the cores because IPS needs it.
- **IPS vs IDS:** an IDS only watches a copy of traffic and alerts; an **IPS** sits inline and can drop or reset malicious packets as they pass. Here the router compares traffic entering G0/0 (from the firewall) against a database of **signatures** (patterns of known attacks).
- `ip ips config location flash:IPS` is where the router stores the compiled signatures; `ip ips name` creates the rule; `signature-category` chooses which signatures load. Retiring all and un-retiring `ios_ips basic` is the usual lab approach to save memory, though Bahrain un-retires `all` as well. Applying it `in` on the firewall link means anything that got through the ASA is inspected again before reaching the LANs, which is the defence-in-depth idea in practice.

IPS rule names per site: `ipsbh`, `ipsksa`, `ipsuae`, `ipsqatar`, applied on both cores.

## Perimeter: ASA firewalls, DMZ, NAT and ACLs

Each site's FW1 (ASA 5506-X, ASA 9.6) separates the untrusted outside from the trusted inside using security levels, allows only specific traffic in with an ACL, inspects common protocols statefully, and in Bahrain publishes the DMZ servers with static NAT.

### Interfaces and security levels (Bahrain FW1)

```
interface GigabitEthernet1/1
 nameif OUTSIDE
 security-level 0
 ip address 203.0.114.2 255.255.255.248
interface GigabitEthernet1/2
 nameif INSIDE
 security-level 100
 ip address 192.168.12.66 255.255.255.252
interface GigabitEthernet1/3
 nameif DMZ
 security-level 70
 ip address 192.168.12.49 255.255.255.240
```

**Concept:** on an ASA every interface gets a name and a **security level** from 0 (least trusted) to 100 (most trusted). By default traffic may flow from a higher level to a lower one (INSIDE → DMZ → OUTSIDE), and return traffic is allowed back automatically because the ASA is **stateful** (it tracks connections). Anything starting from a lower level toward a higher one is denied unless an ACL permits it. The **DMZ** is a middle zone for servers the public must reach: if a DMZ server is compromised, the attacker is still outside the trusted inside network.

### Static NAT for the DMZ servers (object NAT)

```
object network EMAIL-SERVER
 host 192.168.12.61
 nat (DMZ,OUTSIDE) static 203.0.114.5
object network WEB-SERVER
 host 192.168.12.62
 nat (DMZ,OUTSIDE) static 203.0.114.6
```

ASA 8.3+ uses **object NAT**: the translation is defined inside a network object. Each server gets a fixed public address so outside users can reach it. Qatar FW1 also does **dynamic PAT** for its HR subnet: `object network QTR-HR-NAT` / `subnet 192.168.40.0 255.255.255.192` / `nat (INSIDE,OUTSIDE) dynamic interface` (all HR hosts share the firewall's outside address).

### Inbound ACL (Bahrain FW1)

```
access-list OUTSIDE-TO-INSIDE extended permit icmp 192.168.20.0 255.255.255.0 192.168.10.0 255.255.255.0
...                                   ! ICMP from the other sites' LANs
access-list OUTSIDE-TO-INSIDE extended permit icmp any host 203.0.114.5
access-list OUTSIDE-TO-INSIDE extended permit tcp any host 203.0.114.5 eq smtp
access-list OUTSIDE-TO-INSIDE extended permit tcp any host 203.0.114.5 eq pop3
access-list OUTSIDE-TO-INSIDE extended permit icmp any host 203.0.114.6
access-list OUTSIDE-TO-INSIDE extended permit tcp any host 203.0.114.6 eq www
access-list OUTSIDE-TO-INSIDE extended permit tcp any host 203.0.114.6 eq 443
access-group OUTSIDE-TO-INSIDE in interface OUTSIDE
```

Applied inbound on OUTSIDE, it opens only: ping between the sites' LANs (for testing over the VPN), mail (SMTP, POP3) to the email server and web (HTTP, HTTPS) to the web server. Note that ASA ACLs use **subnet masks**, not IOS wildcard masks, and here they reference the public NAT addresses.

### Stateful inspection policy

```
policy-map global_policy
 class inspection_default
  inspect dns preset_dns_map
  inspect ftp
  inspect http
  inspect icmp
  inspect tftp
service-policy global_policy global
```

This is the **Modular Policy Framework**: a class-map selects traffic (the default inspection ports), a policy-map says what to do (inspect at application level), and `service-policy ... global` applies it to all interfaces. `inspect icmp` is what lets ping replies back in through the stateful firewall; `inspect ftp` follows FTP's separate data channel.

The KSA, UAE and Qatar FW1s have only OUTSIDE and INSIDE, with similar ICMP-between-sites ACLs. FW2 in every site has no configuration.

## Site-to-site IPsec VPNs on the edge routers

The edge routers build four policy-based IPsec tunnels in a ring (Bahrain–KSA, KSA–UAE, UAE–Qatar, Qatar–Bahrain), so traffic between neighbouring sites' private LANs is encrypted while it crosses the WR1-WR4 WAN.

| Tunnel | Crypto map | Interfaces | Peer address | IPsec transform set |
| --- | --- | --- | --- | --- |
| Bahrain ↔ KSA | KSA-BHR-CryptoMap (ACL 140) | BH S0/3/0 ↔ KSA S0/2/0 | 203.0.113.26 ↔ .34 | esp-aes (128) + esp-sha-hmac |
| Bahrain ↔ Qatar | BHR-QTR-CryptoMap (ACL 110) | BH S0/3/1 ↔ QTR S0/2/0 | 203.0.113.30 ↔ .42 | esp-aes 256 + esp-sha-hmac |
| KSA ↔ UAE | UAE-KSA-CryptoMap (ACL 130) | KSA S0/2/1 ↔ UAE S0/3/0 | 203.0.113.38 ↔ .50 | esp-aes (128) + esp-sha-hmac |
| UAE ↔ Qatar | QTR-UAE-CryptoMap (ACL 120) | UAE S0/3/1 ↔ QTR S0/2/1 | 203.0.113.54 ↔ .46 | esp-aes 256 + esp-sha-hmac |

```
! Bahrain_Edge, tunnel to KSA
license boot module c2900 technology-package securityk9
crypto isakmp policy 40                        ! Phase 1 (IKE)
 encr aes 256
 authentication pre-share
 group 5
crypto isakmp key <pre-shared-key> address 203.0.113.34
!
crypto ipsec transform-set KSA-BHR-TransformSet esp-aes esp-sha-hmac   ! Phase 2
access-list 140 permit ip 192.168.10.0 0.0.0.127 192.168.30.0 0.0.0.63   ! interesting traffic
...
crypto map KSA-BHR-CryptoMap 40 ipsec-isakmp
 set peer 203.0.113.34
 set transform-set KSA-BHR-TransformSet
 match address 140
!
interface Serial0/3/0
 crypto map KSA-BHR-CryptoMap
```

**How the pieces fit:**

1. **Interesting traffic:** the crypto ACL (here 140) lists which source/destination subnet pairs must be encrypted: every Bahrain LAN to every KSA LAN. Both peers must have mirror-image ACLs. Traffic that does not match is sent in clear.
2. **IKE Phase 1 (ISAKMP policy):** the two routers authenticate each other with a **pre-shared key**, agree on AES-256 encryption, and run **Diffie-Hellman group 5** (1536-bit) to create a shared secret over an untrusted network. The result is a secure management channel (the ISAKMP SA).
3. **IKE Phase 2 (transform set):** inside that channel they negotiate the **IPsec SAs** that protect the data: **ESP** with AES for confidentiality and **HMAC-SHA** for integrity and authentication.
4. **Crypto map** ties it together (peer + transform set + ACL) and is applied on the outgoing serial interface. Each interface can hold only one crypto map, which is why each tunnel sits on its own serial link.

The tunnel is built on demand: the first matching packet triggers IKE, so the first ping usually times out. Verification commands: `show crypto isakmp sa` (QM\_IDLE = Phase 1 up) and `show crypto ipsec sa` (encrypt/decrypt counters rising).

## Management plane: AAA, Syslog and NTP

Device logins go through AAA (centrally against a TACACS+ server in Bahrain, locally elsewhere), Bahrain devices send their logs to a Syslog server, and every device syncs its clock by NTP so that log timestamps line up across sites.

```
! Bahrain-Core1
aaa new-model
aaa authentication login default group tacacs+ local
username admin secret <password>
tacacs-server host 192.168.12.38
tacacs-server key <shared key>
logging 192.168.12.37
ntp server 192.168.12.36
ntp update-calendar
!
! KSA, UAE, Qatar Core 1
ntp master                    ! acts as the site's NTP source
! their other devices
ntp server 192.168.31.2       ! KSA (UAE .22.2, Qatar .41.2)
```

| Service | Server | Used by | Concept |
| --- | --- | --- | --- |
| **AAA / TACACS+** | 192.168.12.38 (VLAN 50) | Bahrain cores (TACACS+ then local); all 4 edges and other cores use `local` only | Authentication, Authorisation, Accounting. TACACS+ (Cisco, TCP 49) encrypts the whole packet and separates the three A's; RADIUS (UDP) encrypts only the password. `local` after the group is the fallback if the server is unreachable. |
| **Syslog** | 192.168.12.37 | Bahrain edge, cores and switches | Devices send event messages (link down, login failures, port-security violations) to one central place, so incidents can be investigated and correlated. |
| **NTP** | 192.168.12.36 in Bahrain; Core 1 is `ntp master` in each other site | Every core and switch | Synchronised clocks make logs from different devices comparable, and certificates and AAA accounting rely on correct time. `ntp update-calendar` also updates the hardware clock. |

`aaa new-model` switches the device to AAA, and `aaa authentication login default` applies the method list to every line (console and VTY) that has no other list.

## Routing: one OSPF area 0 end to end

Every router and FW1 firewall runs OSPF process 1 in area 0, from the WR1-WR4 WAN through the edges and firewalls to the cores, so all sites' private subnets are learned dynamically.

```
! WR1 (WAN): only its /30 links
router ospf 1
 network 203.0.113.8 0.0.0.3 area 0
 ...
! Bahrain_Edge
router ospf 1
 network 203.0.113.24 0.0.0.3 area 0
 network 203.0.113.28 0.0.0.3 area 0
 network 203.0.114.0 0.0.0.7 area 0
! Bahrain FW1 (ASA syntax: subnet mask, not wildcard)
router ospf 1
 network 192.168.12.64 255.255.255.252 area 0
 network 203.0.114.0 255.255.255.248 area 0
 network 192.168.12.48 255.255.255.240 area 0
```

- The four WAN routers form a square (WR1-WR2, WR2-WR4, WR4-WR3, WR3-WR1), and each edge router connects to two adjacent WRs (Bahrain WR1+WR2, KSA WR1+WR3, UAE WR3+WR4, Qatar WR2+WR4), so every site survives one WAN failure.
- The ASA takes part in OSPF so the inside and DMZ subnets are advertised outward and the other sites' subnets are learned inward without static routes. Unlike IOS, the ASA `network` command takes a **subnet mask**.
- Because the firewalls are in the routing path, OSPF Hellos and LSAs must cross them; that works here because OSPF runs *on* the ASA interfaces rather than through them.

## Gaps, improvements and what is guessed

The layers are all present; these are the weak points a reviewer would spot in the .pkt.

- **FW2 is unconfigured in all four sites**, so Core 2's uplink leads nowhere and the second edge-to-firewall path is dead. ASA failover (active/standby) between FW1 and FW2 would make the perimeter redundant.
- **Only neighbouring sites have tunnels** (ring of four). Bahrain↔UAE and KSA↔Qatar traffic has no crypto map that matches it, so it crosses the WAN unencrypted. *(Interpretation from the crypto ACLs.)* Two more tunnels, or a hub-and-spoke / DMVPN design, would cover every pair.
- **Private subnets are routed across the WAN** through OSPF, so sites can reach each other even outside the VPN. A real provider would not carry 192.168.x.x; normally only the tunnel endpoints are routed and the private traffic rides inside the tunnels.
- **Transform sets differ**: Bahrain–KSA and KSA–UAE use AES-128 while the Qatar tunnels use AES-256. Both work, but the policy is inconsistent.
- **ACL direction mistakes on KSA, UAE and Qatar FW1:** their web/email lines read `permit tcp host 203.0.114.6 any eq www` (server as *source*), the reverse of Bahrain's correct form. On UAE FW1 the list named `INSIDE-TO-OUTSIDE` is the one applied to OUTSIDE, and `OUTSIDE-TO-INSIDE` is not applied at all. Several ACL lines also reference subnets that do not exist (192.168.32.0, 192.168.42.0).
- **DHCP snooping and DAI exist only on Bahrain AS1;** the other 15 access switches rely on port security alone.
- **No SSH or VTY hardening** is configured on the routers or switches (no `ip ssh`, `transport input ssh`, banners or enable secret), and the TACACS+ key is weak.
- **Syslog and TACACS+ are used only by Bahrain devices**; the other sites authenticate locally and keep logs locally.
- The report's research tasks (incident response, risk management, threat detection, VPN comparison, Zero Trust) are not configured in the topology and are intentionally not covered here.

Anything marked *interpretation* is my reading of the configuration rather than something the report states.

Running configs for every device are in [`configs/`](configs/), with passwords and keys replaced by `<redacted>`.
