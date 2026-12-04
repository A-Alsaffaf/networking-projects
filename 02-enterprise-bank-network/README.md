# Networking 2 (IT7003): Gulf United Bank enterprise network

## Overview

This project designs the network for a bank, Gulf United Bank (GUB), with its HQ in Manama and branches in Riffa and Muharraq. It is a full enterprise campus + WAN: department VLANs, redundant gateways (HSRP), EtherChannel, OSPF over a three-router WAN mesh, a PPP/CHAP internet link with NAT/PAT, PPPoE for home workers, ACLs and a Wi-Fi network. All configs below come from the decoded Packet Tracer file ([`packet-tracer/gub-network.pkt`](packet-tracer/gub-network.pkt)) and are cross-checked against the report.

**Each branch uses the same three-tier design:**

1. **Border router** (Manama\_Border, Riffa\_Border, Muharraq\_Border) connects the branch to two WAN routers over serial links, and to both core routers over Gigabit links.
2. **Two core routers** (C1 and C2) do inter-VLAN routing on 802.1Q sub-interfaces and share the default gateways with HSRP.
3. **Two distribution switches** (DS1, DS2), joined by a 2-port EtherChannel, each uplinked to one core router and trunked to **four access switches** (AS1 to AS4), where the department PCs plug in.

**WAN and internet:** three routers (WAN1, WAN2, WAN3) form a full triangle, and every border router is dual-homed to two of them. Only Manama\_Border connects to the ISP (Batelco in the scenario); the ISP also serves two DSL home users through a cloud and DSL modems. The web and email servers sit in Manama behind their own switch.

Device count: 12 Cisco 2911 routers (3 WAN, 3 border, 6 core, 1 ISP), 19 Cisco 2960 switches, 2 servers, 24 department PCs, 1 Linksys WRT300N wireless router, 1 laptop, 2 DSL users.

![Network topology](topology.png)

*GUB topology · 3 branches, WAN triangle, internet edge in Manama*

Every branch has two WAN uplinks and two core routers, so no single router or link outside the access layer cuts a branch off; internet access, NAT and the public servers all sit at Manama.

## Addressing plan and VLAN map

Each branch gets its own private block (Manama 192.168.10-12.x, Muharraq 192.168.20-21.x, Riffa 192.168.30-31.x), carved with **VLSM** from the department head-counts plus growth: the largest department takes a /25, mid-size ones a /26, small ones a /27 or /28, and router-to-router links a /30. The VLAN IDs are the same in every branch, so a department always has the same VLAN number wherever it is.

| VLAN | Department | Manama | Muharraq | Riffa |
| --- | --- | --- | --- | --- |
| 10 | Management | 192.168.11.64/26 | 192.168.20.224/27 | 192.168.31.64/27 |
| 20 | Administration | 192.168.10.192/26 | 192.168.20.128/27 | 192.168.30.128/26 |
| 30 | Marketing | 192.168.10.128/26 | 192.168.21.0/27 | 192.168.31.96/27 |
| 40 | HR | 192.168.11.128/27 | 192.168.21.32/27 | 192.168.31.128/27 |
| 50 | Finance | 192.168.10.0/25 | 192.168.20.160/27 | 192.168.30.192/26 |
| 60 | IT | 192.168.11.0/26 | 192.168.20.192/27 | 192.168.31.0/27 |
| 70 | Loan Services | 192.168.11.192/27 | 192.168.20.0/25 | 192.168.30.0/25 |
| 80 | Legal | 192.168.11.160/27 | 192.168.21.96/28 | 192.168.31.32/27 |
| 90 | Wireless | (none) | (none) | 192.168.31.192/27 |
| 99 | Troubleshoot / native / switch management | 192.168.11.224/27 | 192.168.21.64/27 | 192.168.31.160/27 |

**Gateway convention in every VLAN:** first usable address = HSRP virtual gateway (what PCs use), second = Core 1's real address, third = Core 2's real address. Example, Manama Management: VIP 192.168.11.65, C1 .66, C2 .67. Switch management IPs live in VLAN 99.

**Other ranges:**

| Purpose | Range |
| --- | --- |
| Manama servers (Web 192.168.12.2, Email 192.168.12.12) | 192.168.12.0/28 |
| Border to core links (2 per branch) | /30s: 192.168.12.16 and .20, 192.168.21.112 and .116, 192.168.31.224 and .228 |
| WAN mesh and border-to-WAN links (9 links) | /30s from 192.168.0.0 to 192.168.0.35 |
| Public: PPPoE home users | 193.200.35.0/29 (ISP G0/0 = .1, pool .2 to .6) |
| Public: NAT for HQ | 193.200.35.8/29 (static .9 web, .10 email; PAT pool .11 to .14) |
| Public: ISP to Manama\_Border link | 193.200.35.16/30 (ISP .17, Border .18) |

Small report error (the .pkt is right): the report lists Manama C1 G0/1.99 as 192.168.11.224, which is the network address; the router actually uses .226.

## Device hardening baseline

Every router and switch carries the same management-plane baseline: encrypted passwords, an enable secret, SSH-only remote access, a login banner and CDP turned off.

```
service password-encryption
hostname Manama_Border
enable secret <password>                ! type 5 (MD5) hash
ip domain-name gub.com
ip ssh version 2
no ip domain-lookup
no cdp run
banner motd @This is Manama Border Router@
!
line con 0
 password <password>                    ! shown as type 7 after encryption
line vty 0 15
 password <password>
 login
 transport input ssh
```

| Command | Concept |
| --- | --- |
| `service password-encryption` | Obscures every plaintext password in the config (type 7). Weak, reversible encoding, but stops shoulder-surfing of `show run`. |
| `enable secret` | Hashed privileged-mode password; always preferred over `enable password`. |
| `ip domain-name` + `ip ssh version 2` | SSH needs a hostname and domain name to generate the RSA key (`crypto key generate rsa`, which never shows in the running config). Version 2 is the secure SSH version. |
| `transport input ssh` | VTY lines accept SSH only; Telnet (cleartext) is refused. |
| `no ip domain-lookup` | Stops the router treating a mistyped command as a hostname and waiting for DNS. |
| `banner motd` | Message shown before login, normally a legal "authorised access only" warning. |
| `no cdp run` | Hides device details from neighbours, as in Networking 1. |

The VTY lines use `login` (line password) rather than `login local` with a username. On real IOS, SSH needs a username, so `username admin secret ...` plus `login local` is the production form. *(Interpretation: Packet Tracer accepted it, and the report shows SSH working.)*

## Switching: VLANs, VTP, trunks, EtherChannel, STP, port security

The LAN in each branch is segmented into department VLANs, which are created once on DS1 and pushed to the other switches by VTP, carried between switches on 802.1Q trunks with native VLAN 99, and protected by STP, EtherChannel and port security.

### VLANs and VTP

| Switch | VTP mode | Domain | VTP password |
| --- | --- | --- | --- |
| Manama\_DS1 | Server | Manama\_Branch | <redacted> |
| Muharraq\_DS1 | Server | Muharraq\_Branch | <redacted> |
| Riffa DS1 | Server | Riffa\_Branch | <redacted> |
| DS2 and AS1 to AS4 in each branch | Client | same as their DS1 | same as their DS1 |

```
! on DS1 (server)
vtp mode server
vtp domain Manama_Branch
vtp password <redacted>
vlan 10
 name Manama_Management
! ... VLANs 20 to 80, and 99 Manama_TroubleShoot/Native
! on every other switch
vtp mode client
vtp domain Manama_Branch
vtp password <redacted>
```

**Concept:** a **VLAN** is a separate broadcast domain on the same physical switches, so departments cannot see each other's broadcasts and traffic between them must go through a router (where ACLs can filter it). **VTP** (VLAN Trunking Protocol) copies the VLAN database from the server to clients over trunks; clients cannot create VLANs, and a matching domain + password is required. VTP lines are stored in `vlan.dat`, not in the running config, which is why I read them from the .pkt's VTP data.

### Trunks and the native VLAN

```
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
```

Every switch-to-switch and switch-to-core link is a static 802.1Q trunk. **802.1Q** adds a 4-byte tag holding the VLAN ID to each frame. The **native VLAN** is the one VLAN sent *untagged*; moving it off VLAN 1 to an unused VLAN (99) is a defence against VLAN-hopping, and it must match on both ends of a trunk.

### Access ports and port security

```
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security mac-address 0001.97E7.B4EA
```

Access switches split their ports by department (for example Manama AS1: Fa0/2-12 in VLAN 10, Fa0/13-23 in VLAN 20). Each port with a PC is locked to that PC's MAC address. With the default violation mode `shutdown`, a different device (the report tests this with a laptop) puts the port into **err-disabled**; it is re-opened with `shutdown` then `no shutdown`. Riffa AS4's Wi-Fi uplink uses `mac-address sticky`, which learns the first MAC automatically and writes it into the config.

### EtherChannel between DS1 and DS2

```
interface range FastEthernet0/23 - 24
 channel-group 1 mode desirable
interface Port-channel1
 switchport mode trunk
 switchport trunk native vlan 99
```

**EtherChannel** bundles the two physical links into one logical link (Port-channel1). STP sees one link, so neither is blocked, the bandwidth adds up, and if one cable fails traffic continues on the other. `desirable` is **PAgP** (Cisco's negotiation protocol); the LACP equivalent would be `active`.

### Spanning tree: one root per VLAN group

```
! Manama_DS1
spanning-tree vlan 10,20,30,40 priority 4096
spanning-tree vlan 50,60,70,80,99 priority 8192
! Manama_DS2
spanning-tree vlan 50,60,70,80,99 priority 4096
spanning-tree vlan 10,20,30,40 priority 8192
```

The access switches connect to both DS1 and DS2, which creates loops; **STP** blocks one path per VLAN to prevent broadcast storms. Running **PVST+** (a separate tree per VLAN), the lowest bridge priority wins root: DS1 is root for VLANs 10-40 and DS2 for 50-99, with the other as backup (8192). This is **STP load balancing**: half of the VLANs use the DS1 uplinks and half use DS2, so no uplink sits idle. Riffa splits it as 10-50 on DS1 and 60-99 on DS2.

## Inter-VLAN routing (router-on-a-stick) and HSRP

Each core router routes between all department VLANs on one physical trunk port split into 802.1Q sub-interfaces, and the two cores share every VLAN's default gateway through HSRP, with Core 1 active.

```
! Manama_C1
interface GigabitEthernet0/1.10
 encapsulation dot1Q 10
 ip address 192.168.11.66 255.255.255.192
 ip access-group ALLOW_IT_SSH in
 standby version 2
 standby 10 ip 192.168.11.65
 standby 10 priority 150
 standby 10 preempt
!
interface GigabitEthernet0/1.99
 encapsulation dot1Q 99 native
 ip address 192.168.11.226 255.255.255.224
!
! Manama_C2: same sub-interfaces, own IP (.67), same VIP, default priority 100
interface GigabitEthernet0/1.10
 encapsulation dot1Q 10
 ip address 192.168.11.67 255.255.255.192
 standby version 2
 standby 10 ip 192.168.11.65
```

**Router-on-a-stick:** one physical link (G0/1 to the DS switch, configured as a trunk on the switch side) carries all VLANs. Each sub-interface `G0/1.X` accepts frames tagged with VLAN X (`encapsulation dot1Q X`) and acts as that VLAN's gateway. `native` on .99 tells the router that VLAN 99 frames arrive untagged, matching the switches' native VLAN.

**HSRP (Hot Standby Router Protocol):** two routers present one **virtual IP** (and virtual MAC) as the gateway. PCs are configured with the VIP (e.g. 192.168.11.65), never with a real router address.

- **Active router** = highest priority. Core 1 has priority 150, Core 2 the default 100, so Core 1 forwards and Core 2 waits in standby.
- Hellos run every 3 s; if Core 2 misses them for 10 s (hold time) it takes over the VIP, and PCs keep working without any change.
- **`preempt`** lets Core 1 take the active role back when it recovers. Without it, the router that took over would stay active.
- **`standby version 2`** allows group numbers up to 4095, which is why each group number simply equals its VLAN ID (10, 20, ... 99).

The same pattern is repeated in Muharraq (9 VLANs) and Riffa (10 VLANs, including wireless VLAN 90).

## OSPF routing and the default route

All internal routers (cores, borders, WAN1-3) run single-area OSPF in **area 0**, advertising each subnet with an exact wildcard, and Manama\_Border injects a default route so every branch can reach the internet through HQ.

```
! WAN1: one statement per /30 link
router ospf 1
 network 192.168.0.0  0.0.0.3 area 0
 network 192.168.0.8  0.0.0.3 area 0
 network 192.168.0.24 0.0.0.3 area 0
 network 192.168.0.28 0.0.0.3 area 0
!
! Manama_C1: every VLAN subnet + uplink
router ospf 1
 network 192.168.10.0 0.0.0.127 area 0
 network 192.168.11.64 0.0.0.63 area 0
 ...
 network 192.168.12.16 0.0.0.3 area 0
!
! Manama_Border: internet edge
ip route 0.0.0.0 0.0.0.0 Serial0/3/1
router ospf 1
 ...
 default-information originate
```

- **Exact wildcards:** unlike Networking 1's single /16 statement, each `network` line here matches one subnet (wildcard = inverted mask, e.g. /25 → 0.0.0.127, /30 → 0.0.0.3). Only those interfaces join OSPF, and the ISP link is deliberately left out.
- **Area 0** is the OSPF backbone, the correct choice for a single-area design.
- **Default route propagation:** Manama\_Border has a static default route out of its ISP link. `default-information originate` advertises it into OSPF as an external route (O\*E2 0.0.0.0/0), so every router learns "for anything unknown, go to Manama\_Border" without any per-router static routes.
- **WAN redundancy:** WAN1-3 form a triangle and each border router is connected to two of them, so any single WAN router or link can fail and OSPF recomputes another path. With equal costs OSPF can also load-share over both paths (ECMP, mentioned in the report).
- Both cores advertise the same VLAN subnets, so the border router has two equal-cost paths into each LAN.

## WAN edge: PPP with CHAP, PPPoE and NAT/PAT

The only internet link (Manama\_Border to ISP) runs PPP with CHAP authentication; the ISP terminates PPPoE sessions for two home workers; and Manama\_Border translates private addresses to the public 193.200.35.8/29 block with static NAT for the servers and PAT for everyone else.

### PPP with CHAP (Manama\_Border ↔ ISP)

```
! Manama_Border                          ! ISP
username ISP password <shared>          username Manama_Border password <shared>
interface Serial0/3/1                    interface Serial0/3/1
 encapsulation ppp                        encapsulation ppp
 ppp authentication chap                  ppp authentication chap
```

- **PPP** replaces Cisco's default HDLC on a serial link and adds link negotiation (LCP) and authentication.
- **CHAP** is a three-way handshake: the authenticator sends a random challenge, the peer replies with an MD5 hash of (challenge + shared password), and the authenticator compares it with its own hash. The password never crosses the link, and the challenge repeats during the session. **PAP** sends the password in cleartext, which is why CHAP was chosen.
- Each router's `username` must equal the **other** router's hostname, and both passwords must match.
- The internal WAN mesh (WAN1-3 to the borders) still uses the default HDLC; CHAP is applied only on the internet link. *(Observation from the config; the report reads as if CHAP covers all serial links.)*

### PPPoE for telecommuters (on the ISP router)

```
username U1 password <U1 password>
username U2 password <U2 password>
ip local pool ISPPool 193.200.35.2 193.200.35.6
bba-group pppoe ISPGroup
 virtual-template 1
interface Virtual-Template1
 ip unnumbered GigabitEthernet0/0
 peer default ip address pool ISPPool
 encapsulation ppp
 ppp authentication chap
interface GigabitEthernet0/0
 ip address 193.200.35.1 255.255.255.248
 pppoe enable group ISPGroup
```

**PPPoE** carries PPP sessions over Ethernet, which is how DSL broadband logs users in. The ISP is the PPPoE server: each home PC dials in through a DSL modem, authenticates with CHAP (U1 or U2), and gets a public address from `ISPPool`. The **virtual template** is a blueprint cloned into a virtual-access interface for every session; `ip unnumbered` borrows G0/0's address so each session does not need its own subnet. The home users then reach the bank's public web and email servers.

### NAT and PAT on Manama\_Border

```
interface GigabitEthernet0/2          ! servers
 ip nat inside
interface GigabitEthernet0/0 / 0/1    ! links to the two cores
 ip nat inside
interface Serial0/1/0 / 0/2/0         ! links to WAN1 and WAN2 (branch traffic)
 ip nat inside
interface Serial0/3/1                 ! ISP
 ip nat outside
!
ip nat inside source static 192.168.12.2  193.200.35.9     ! Web server
ip nat inside source static 192.168.12.12 193.200.35.10    ! Email server
!
ip nat pool PAT_Pool 193.200.35.11 193.200.35.14 netmask 255.255.255.248
ip access-list standard PAT
 permit 192.168.10.128 0.0.0.63      ! every department subnet in all 3 branches...
 ...                                 ! ...except HR and Finance
 deny any
ip nat inside source list PAT pool PAT_Pool overload
```

| Type | What it does here | Why |
| --- | --- | --- |
| **Static NAT** | One-to-one, permanent: web server 192.168.12.2 ↔ 193.200.35.9, email server 192.168.12.12 ↔ 193.200.35.10 | Outside users need a fixed public address to reach a server. |
| **PAT (NAT overload)** | Many-to-few: all permitted private hosts share 193.200.35.11-14, told apart by source port number | Saves public addresses; one address can carry thousands of sessions. |
| **Dynamic NAT** (explained in the report, not used) | Many-to-many from a pool, one public address per active host | Runs out when the pool is exhausted. |

The `PAT` ACL decides **who is translated**. HR and Finance subnets are left out, so their traffic is never translated and cannot reach the internet. That is how the "no internet for HR and Finance" rule is enforced. Inside/outside marks the direction: packets crossing from an `inside` to the `outside` interface get translated. The ISP has a static route back to 193.200.35.8/29 via 193.200.35.18 so replies reach the bank.

## Access control lists

Four policies are enforced with ACLs: only IT may SSH to network devices, nobody may ping the servers, the internet may reach only the servers' web and mail ports, and HR and Finance get no internet (done through the NAT ACL above).

**ACL basics used here:** standard ACLs match only the source address and belong close to the destination; extended ACLs match protocol, source, destination and port and belong close to the source. Entries are read top-down, first match wins, and every ACL ends with an invisible `deny any`. An interface takes one ACL per direction (`in` or `out`).

### 1. SSH only from IT (all six core routers)

```
ip access-list extended ALLOW_IT_SSH
 permit tcp 192.168.11.0 0.0.0.63 any eq 22     ! Manama IT
 permit tcp 192.168.20.192 0.0.0.31 any eq 22   ! Muharraq IT
 permit tcp 192.168.31.0 0.0.0.31 any eq 22     ! Riffa IT
 deny   tcp any any eq 22
 permit ip any any
!
interface GigabitEthernet0/1.10   ! applied on every VLAN sub-interface
 ip access-group ALLOW_IT_SSH in
```

Applied inbound on every gateway sub-interface, it checks traffic as it leaves each VLAN: TCP port 22 is allowed only from the three IT subnets, other SSH is dropped, and all other traffic passes. Because the routers are the only path between VLANs, this covers SSH to the routers and to every switch's VLAN 99 address.

### 2. Block ping to the servers (Manama\_Border)

```
ip access-list extended Block_ICMP
 deny icmp any host 192.168.12.2 echo
 deny icmp any host 192.168.12.12 echo
 permit ip any any
interface GigabitEthernet0/2
 ip access-group Block_ICMP out
```

Applied **outbound** toward the server LAN, after NAT has translated the destination back to the private address, so it matches the private IPs. Echo requests (ping) to both servers are dropped from anywhere; web and mail still pass. Hiding servers from ping makes reconnaissance harder.

### 3. Internet may reach only web and email (Manama\_Border)

```
ip access-list extended INTERNET-EMAIL-WEB-ONLY
 permit tcp any host 193.200.35.10 eq smtp    ! 25
 permit tcp any host 193.200.35.10 eq 587     ! SMTP submission
 permit tcp any host 193.200.35.10 eq 465     ! SMTPS
 permit tcp any host 193.200.35.10 eq pop3    ! 110
 permit tcp any host 193.200.35.10 eq 995     ! POP3S
 permit tcp any host 193.200.35.10 eq 143     ! IMAP
 permit tcp any host 193.200.35.10 eq 993     ! IMAPS
 permit tcp any host 193.200.35.9  eq www     ! 80
 permit tcp any host 193.200.35.9  eq 443     ! HTTPS
 permit tcp any any established               ! replies to sessions started inside
 permit ip  any 193.200.35.8 0.0.0.7          ! replies to PAT'd hosts
 deny   ip  any any
interface Serial0/3/1
 ip access-group INTERNET-EMAIL-WEB-ONLY in
```

Applied **inbound on the ISP link**, before NAT, so it matches the **public** server addresses. New connections from outside are allowed only to mail ports on the email server and web ports on the web server. `established` lets TCP replies back in (it matches packets with ACK or RST set), so inside users can still browse.

### 4. No internet for HR and Finance

No separate ACL: HR and Finance subnets are simply not in the `PAT` standard ACL used by NAT (previous section), so their packets are never translated and cannot be routed on the internet.

## Wireless in Riffa

Riffa gets Wi-Fi from a Linksys WRT300N plugged into Riffa AS4, with its internet (WAN) side in wireless VLAN 90 and its own NAT'd 10.0.0.0/24 LAN for wireless clients.

| Setting | Value |
| --- | --- |
| Uplink port on Riffa AS4 | G0/1, access VLAN 90, port security with sticky MAC |
| Router WAN ("Internet") side | Static 192.168.31.196/27 in VLAN 90 (HSRP gateway 192.168.31.193) |
| Router LAN side | 10.0.0.1/24, DHCP pool 10.0.0.2 to 10.0.0.51 (50 clients) |
| SSID | GUB Riffa Wireless |
| Security | WPA2-Personal, AES, pre-shared passphrase |

**Concepts:**

- A home/SOHO wireless router is a router + switch + access point + DHCP server + NAT in one box. Wireless clients get 10.0.0.x addresses, and the WRT300N translates them to its single VLAN 90 address before they enter the bank's network. The rest of the network therefore sees all Wi-Fi users as one host, 192.168.31.196.
- **WPA2-Personal (PSK)** authenticates every client with the same passphrase; **AES-CCMP** is the strong cipher (TKIP is the weak legacy option). An enterprise network would use WPA2/WPA3-Enterprise with 802.1X and a RADIUS server so each user has their own credentials.
- Putting Wi-Fi in its own VLAN (90) lets the core routers and ACLs treat wireless traffic separately from wired departments.

## Gaps, improvements and what is guessed

The design is complete and the main features are configured as the report describes. These are the differences and weak spots I found in the .pkt:

- **Unused switch ports are not shut down** in the saved file, although the report says they were. `interface range` + `shutdown` (and putting them in an unused VLAN) would close that gap.
- **HSRP and STP roots are not aligned.** DS2 is STP root for VLANs 50-99, but Core 1 (connected to DS1) is HSRP active for every VLAN, so those VLANs cross the EtherChannel to reach their gateway. Making Core 2 HSRP-active for 50-99 would match the STP split. *(Design interpretation.)*
- **The internet ACL is wider than intended:** `permit ip any 193.200.35.8 0.0.0.7` also allows any protocol from the internet to the two static-NAT server addresses (.9 and .10), so the per-port lines above it no longer restrict them. Limiting that line to the PAT range (.11-.14) would fix it.
- **Muharraq AS1-AS4 have no VTP password set** (DS1 and DS2 do), unlike Manama and Riffa.
- **Servers Switch management** uses 192.168.11.234 with gateway .225 (Manama VLAN 99), but the switch sits on the 192.168.12.0/28 server LAN, so it cannot be reached for management.
- **SSH uses line passwords** instead of `login local` with usernames (see the hardening section).
- **CHAP covers only the ISP link;** the internal WAN serial links run HDLC without authentication.

Anything marked *interpretation* or *observation* is my reading of the configuration rather than something the report states.

Running configs for every device are in [`configs/`](configs/), with passwords and keys replaced by `<redacted>`.
