# Networking concepts guide

Every concept used across the three university projects (Networking 1, Networking 2 and Defence in Depth), each with what it is, why it is used, and a simple example. The column "Used in" says which project configures it: N1 = Networking 1 (IT6003), N2 = Networking 2 (IT7003, Gulf United Bank), DiD = Defence in Depth (IT8505).

## 1. Addressing

| Concept | What it is and why it is used | Simple example | Used in |
| --- | --- | --- | --- |
| **IPv4 address** | A 32-bit logical address written as four octets. It identifies a device on a network so packets can be delivered to it, like a postal address for a house. | 192.168.10.10 is the Finance PC in Manama. | All |
| **Subnet mask / prefix** | Splits an address into a network part and a host part. It tells a device which addresses are local (send directly) and which need the gateway. | /24 = 255.255.255.0: 192.168.1.5 and 192.168.1.9 are neighbours; 192.168.2.9 is not. | All |
| **Subnetting** | Dividing one big network into smaller ones. It keeps broadcasts small, separates groups and wastes fewer addresses. Usable hosts = 2^(host bits) − 2. | A /24 cut into two /25s gives two LANs of 126 hosts each. | All |
| **VLSM** | Subnetting with different mask sizes for different needs: biggest subnet first, smallest mask that fits. It avoids giving a 2-device link 254 addresses. | Riyadh LAN /24 (254 hosts), Alahmadi /27 (30 hosts), router links /30 (2 hosts). | All |
| **/30 point-to-point subnet** | The smallest useful IPv4 subnet: exactly 2 usable addresses, one per router on a link. | 140.140.4.32/30: KSA router .33, BH router .34. | All |
| **Wildcard mask** | The inverse of a subnet mask, used by OSPF and IOS ACLs: 0 means "must match", 1 means "don't care". | /26 mask 255.255.255.192 → wildcard 0.0.0.63. | All |
| **Private vs public addresses** | Private ranges (10/8, 172.16/12, 192.168/16) are free to use inside but not routed on the internet. Public addresses are unique worldwide. NAT links the two. | Inside PCs use 192.168.x.x; the bank's servers appear online as 193.200.35.9 and .10. | N2, DiD |
| **Default gateway** | The router address a host sends traffic to when the destination is not on its own subnet. | A PC with gateway 140.140.0.1 sends anything outside 140.140.0.0/24 to the Riyadh router. | All |
| **IPv6 address** | A 128-bit address written in hex groups, created because IPv4 ran out. Leading zeros and one run of zero groups can be shortened with `::`. | 2001:0DB8:85A3:1100:0000:0000:0000:0001 = 2001:DB8:85A3:1100::1. | N1 |
| **IPv6 hierarchical plan and /64** | Allocate big blocks per region and smaller per site so routes can be summarised; every LAN itself uses a /64 (required for SLAAC). | Company /48 → Saudi /52 → Riyadh /56 → Riyadh LAN 2001:DB8:85A3:1100::/64. | N1 |
| **Dual stack** | Running IPv4 and IPv6 side by side on the same interfaces, so both kinds of host keep working during migration. | Riyadh G0/0 has 140.140.0.1 and 2001:DB8:85A3:1100::1. | N1 |

## 2. Models and LAN basics

| Concept | What it is and why it is used | Simple example | Used in |
| --- | --- | --- | --- |
| **OSI model** | Seven layers (Physical, Data Link, Network, Transport, Session, Presentation, Application) that split networking into jobs, so each protocol has one role and problems can be located layer by layer. | A ping that fails because the cable is unplugged is a Layer 1 problem; a wrong gateway is Layer 3. | N1 |
| **TCP/IP model** | The practical 4-layer model the internet runs on (Network access, Internet, Transport, Application). | HTTP (application) over TCP (transport) over IP (internet) over Ethernet. | All |
| **Encapsulation** | Each layer wraps the data with its own header on the way down (segment → packet → frame → bits) and removes it on the way up. | A DNS query becomes a UDP segment, then an IP packet, then an Ethernet frame. | N1 |
| **TCP vs UDP** | TCP is connection-based and reliable (handshake, acknowledgements, retransmission). UDP is connectionless and fast, with no guarantee. | Web and email use TCP; DNS lookups use UDP. | All |
| **Port numbers** | Identify which application on a host the traffic is for. | 80 HTTP, 443 HTTPS, 25 SMTP, 110 POP3, 53 DNS, 22 SSH, 21 FTP. | All |
| **MAC address** | 48-bit hardware address burned into a NIC, used to deliver frames on the local link. IP gets you to the right network; MAC gets you to the right device on it. | 0007.EC6D.4CBC is PC4's MAC. | All |
| **ARP** | Finds the MAC address that belongs to an IP on the local subnet. | A PC asks "who has 140.140.1.1?" and the router replies with its MAC. | All |
| **Ethernet and CSMA/CD** | Ethernet is the standard for wired LANs. CSMA/CD was its old collision handling on shared media; modern full-duplex switched links have no collisions. | PCs to 2960 switches over copper. | All |
| **Straight-through vs crossover cable** | Straight-through joins different device types (PC–switch, switch–router); crossover joins similar ones (switch–switch, PC–PC). Modern ports auto-detect (Auto-MDIX). | N2 uses crossover between distribution and access switches. | All |
| **Serial link, DCE and DTE** | A WAN point-to-point link. The DCE end provides the clock that times the bits, so `clock rate` is set only on that end. | `clock rate 2000000` = 2 Mbps on the DCE side. | All |

## 3. Switching

| Concept | What it is and why it is used | Simple example | Used in |
| --- | --- | --- | --- |
| **VLAN** | A separate broadcast domain created in software on the same switches. It groups users by role rather than location, limits broadcasts and lets you filter traffic between groups at the router. | HR in VLAN 40 and Finance in VLAN 50 share a switch but cannot talk without a router. | N2, DiD |
| **Access port** | A switch port that belongs to one VLAN and carries untagged frames for an end device. | `switchport mode access` + `switchport access vlan 10` for a Management PC. | N2, DiD |
| **Trunk and 802.1Q tagging** | A link that carries many VLANs; each frame gets a 4-byte tag with its VLAN ID so the other switch knows where it belongs. | DS1 to AS1 carries VLANs 10-99 on one cable. | N2, DiD |
| **Native VLAN** | The one VLAN sent untagged on a trunk. Moving it from VLAN 1 to an unused VLAN reduces VLAN-hopping risk; it must match on both ends. | `switchport trunk native vlan 99`. | N2, DiD |
| **Management VLAN / SVI** | A virtual interface (`interface Vlan99`) that gives a Layer 2 switch an IP so you can manage it remotely. | Manama\_DS1 = 192.168.11.228 in VLAN 99, gateway .225. | N2, DiD |
| **VTP** | Copies VLAN definitions from a server switch to client switches, so VLANs are created once. Needs matching domain and password. | Create VLAN 60 on Riffa DS1 (server); all Riffa AS switches (clients) learn it. | N2 |
| **STP / PVST+** | Blocks redundant switch paths to prevent loops and broadcast storms, and unblocks them if the active path fails. PVST+ runs one tree per VLAN. | AS1 connects to DS1 and DS2; one uplink is blocked until the other fails. | N2, DiD |
| **Root bridge and STP load balancing** | The switch with the lowest priority becomes root. Making different switches root for different VLANs uses both uplinks. | DS1 priority 4096 for VLANs 10-40, DS2 for 50-99. | N2, DiD |
| **PortFast** | Makes an access port forward immediately instead of waiting about 30 s for STP. Only for ports with end devices. | A PC gets its DHCP address straight after boot. | DiD |
| **EtherChannel (PAgP / LACP)** | Bundles several physical links into one logical link: more bandwidth, no STP blocking, and survives a cable failure. PAgP (`desirable`) is Cisco; LACP (`active`) is the open standard. | Fa0/23 + Fa0/24 between DS1 and DS2 = Port-channel1. | N2, DiD |
| **Three-tier design (core / distribution / access)** | Access connects users, distribution aggregates access switches and applies policy, core routes fast between them. It scales and is easy to troubleshoot. | Core routers → DS1/DS2 → AS1-AS4 in every branch. | N2, DiD |

## 4. Routing

| Concept | What it is and why it is used | Simple example | Used in |
| --- | --- | --- | --- |
| **Routing table** | The router's list of known networks and where to send packets for each. It picks the most specific match. | 192.168.10.0/25 via Core 1; everything else via the default route. | All |
| **Static route** | A route typed in by hand. Simple and predictable, but it does not adapt when links fail. | `ip route 193.200.35.8 255.255.255.248 193.200.35.18` on the ISP. | N2 |
| **Default route** | The "gateway of last resort" (0.0.0.0/0): where to send anything with no better match, normally toward the internet. | `ip route 0.0.0.0 0.0.0.0 Serial0/3/1` on Manama\_Border. | N2 |
| **Dynamic routing** | Routers exchange routes automatically and recalculate when the topology changes. | Pull a WAN cable and OSPF finds another path in seconds. | All |
| **Distance vector vs link state** | Distance vector (RIP) shares its table with neighbours and counts hops (max 15). Link state (OSPF) floods a map of the whole area and each router computes the best path itself. | RIP sees 3 hops; OSPF sees each link's bandwidth. | N1 |
| **OSPF** | Open-standard link-state protocol. Uses Dijkstra's SPF algorithm and cost = reference bandwidth / link bandwidth; converges fast and works on any vendor. | `router ospf 1` / `network 140.140.0.0 0.0.255.255 area 1`. | All |
| **OSPF areas and area 0** | Areas split a big OSPF network to limit flooding; area 0 is the backbone every other area must touch. A single-area design should use area 0. | N2 and DiD run everything in area 0; N1 used area 1. | All |
| **Router ID** | A 32-bit name for each OSPF router, used to identify it in the map. Set manually or taken from the highest loopback/interface IP. | `router-id 2.2.2.1` on Riyadh. | N1 |
| **OSPFv3** | OSPF for IPv6, enabled per interface instead of with `network` statements; neighbours talk over link-local addresses. | `ipv6 ospf 1 area 1` on each interface. | N1 |
| **Default route propagation** | Tells OSPF to advertise the edge router's default route to everyone, so no other router needs a static one. | `default-information originate` on Manama\_Border. | N2 |
| **Inter-VLAN routing (router-on-a-stick)** | One router port split into sub-interfaces, one per VLAN, each acting as that VLAN's gateway. Lets VLANs talk through a router where traffic can be filtered. | `interface G0/1.10` / `encapsulation dot1Q 10` / `ip address 192.168.11.66 ...`. | N2, DiD |

## 5. Redundancy

| Concept | What it is and why it is used | Simple example | Used in |
| --- | --- | --- | --- |
| **Redundancy / no single point of failure** | Duplicating links and devices so one failure does not cut users off. | Every N2 branch has two WAN uplinks, two cores and two distribution switches. | All |
| **HSRP (first-hop redundancy)** | Two routers share one virtual gateway IP and MAC. The active router forwards; if it dies the standby takes over in about 10 s and PCs notice nothing. | PCs use 192.168.11.65; Core 1 (priority 150) is active, Core 2 is standby. | N2, DiD |
| **HSRP priority and preempt** | Higher priority wins the active role; `preempt` lets the preferred router take it back once it recovers. | Core 1 fails and Core 2 takes over; when Core 1 returns it becomes active again. | N2, DiD |
| **Ring / mesh WAN** | Connecting routers so there are at least two paths between any two sites. | N1's four ISP routers in a ring; N2's WAN1-WAN3 triangle. | All |
| **ECMP (equal-cost multipath)** | When two routes have the same cost, OSPF uses both and shares the load. | A border router with equal-cost paths through two WAN routers. | N2 |
| **Firewall failover** | A second firewall standing by to take over if the first fails (active/standby). | DiD cabled FW2 at each site for this, but left it unconfigured. | DiD |

## 6. Network services

| Concept | What it is and why it is used | Simple example | Used in |
| --- | --- | --- | --- |
| **DHCP** | Hands out IP address, mask, gateway and DNS automatically through Discover → Offer → Request → Ack (DORA). Saves manual work and avoids duplicate IPs. | Router pool `Riyadh` gives a new PC 140.140.0.2 with gateway .1 and DNS .10. | N1, N2, DiD |
| **DHCP excluded addresses** | Keeps static addresses (servers, printers) out of the pool so they are never handed to someone else. | `ip dhcp excluded-address 140.140.0.10` for the Riyadh Server. | N1 |
| **DHCPv6 (stateful) and SLAAC** | Stateful DHCPv6 assigns and tracks IPv6 addresses like DHCPv4. SLAAC lets hosts build their own address from the router's /64 prefix. | `ipv6 dhcp pool Riyadh` with prefix 2001:DB8:85A3:1100::/64. | N1 |
| **DNS** | Translates names to IP addresses so people use names instead of numbers. An A record maps to IPv4, an AAAA record to IPv6. | Browsing to `etn.com` resolves to 140.140.0.10. | N1 |
| **HTTP / HTTPS** | Protocol for web pages (TCP 80); HTTPS is the encrypted version (TCP 443). | The bank's public web server 193.200.35.9. | All |
| **FTP** | Transfers files with a username and password (TCP 21 control, 20 data). Not encrypted; SFTP or FTPS are the secure options. | `ftp 2001:DB8:85A3:1200::10`, login Admin. | N1 |
| **SMTP and POP3** | SMTP (TCP 25) sends mail to and between servers; POP3 (TCP 110) lets a client download its mailbox. IMAP (143) keeps mail on the server. | user1@etn.com sends to user2@etn.com through the Dammam Server. | N1, N2, DiD |
| **NTP** | Synchronises device clocks to a reference server, so logs and certificates have correct times. | Every DiD device uses `ntp server 192.168.12.36`. | N1, DiD |
| **Syslog** | Devices send their event messages to one central server for storage and investigation. | Bahrain routers and switches send logs to 192.168.12.37. | DiD |

## 7. WAN and internet edge

| Concept | What it is and why it is used | Simple example | Used in |
| --- | --- | --- | --- |
| **HDLC** | Cisco's default Layer 2 encapsulation on serial links. Simple, but Cisco-only and has no authentication. | Every serial link in N1 and the N2 WAN mesh. | All |
| **PPP** | Standard serial encapsulation that adds link negotiation, multi-vendor support and optional authentication. | `encapsulation ppp` between Manama\_Border and the ISP. | N2 |
| **PAP vs CHAP** | Both authenticate the other end of a PPP link. PAP sends the password in clear text; CHAP sends a hash of a random challenge, so the password never crosses the wire. | Each router has `username <other router's hostname> password <shared>`. | N2 |
| **PPPoE** | PPP sessions carried over Ethernet, which is how DSL customers log in to an ISP and get an address. | Home user U1 dials in through a DSL modem and gets 193.200.35.3. | N2 |
| **NAT** | Translates private inside addresses to public ones at the edge, because private addresses cannot be routed on the internet. Also hides the internal layout. | 192.168.12.2 leaves the bank as 193.200.35.9. | N2, DiD |
| **Inside and outside interfaces** | Mark which side of the router is private (`ip nat inside`) and which faces the internet (`ip nat outside`); translation happens when traffic crosses between them. | LAN links inside, Serial0/3/1 to the ISP outside. | N2 |
| **Static NAT** | A permanent one-to-one mapping, so a server is always reachable at the same public address. | Web server ↔ 193.200.35.9, Email server ↔ 193.200.35.10. | N2, DiD |
| **Dynamic NAT** | Maps inside hosts to addresses from a public pool, one each, first come first served. Fails when the pool runs out. | 4 public addresses for 4 simultaneous users. | (explained in N2) |
| **PAT (NAT overload)** | Many inside hosts share one or a few public addresses, told apart by port numbers. This is how almost every home and office reaches the internet. | Hundreds of bank PCs share 193.200.35.11-14. | N2, DiD |

## 8. Security

| Concept | What it is and why it is used | Simple example | Used in |
| --- | --- | --- | --- |
| **Defence in depth** | Several independent security layers, so an attacker who beats one still faces the next. | Firewall, then IPS, then VLAN ACLs, then port security on the access port. | DiD |
| **CIA triad** | The three goals of security: Confidentiality (only authorised people read data), Integrity (data is not altered), Availability (systems stay up). | VPN encryption protects confidentiality; HSRP protects availability. | DiD |
| **Device hardening** | Basic protection of the device itself: hashed enable secret, encrypted passwords, banner, CDP off, unused ports shut down. | `enable secret`, `service password-encryption`, `no cdp run`. | All |
| **SSH vs Telnet** | Both give remote command-line access; Telnet is clear text, SSH is encrypted. SSH needs a domain name and RSA keys. | `ip ssh version 2` + `transport input ssh` on the VTY lines. | N2 |
| **AAA** | Authentication (who are you), Authorisation (what may you do), Accounting (what did you do), ideally against a central server. | `aaa authentication login default group tacacs+ local`. | DiD |
| **TACACS+ vs RADIUS** | Central AAA protocols. TACACS+ (Cisco, TCP 49) encrypts the whole packet and is used for device admin; RADIUS (UDP) encrypts only the password and is used for network access. | Bahrain cores check logins against 192.168.12.38. | DiD |
| **Standard ACL** | Filters by source address only. Place it close to the destination. | The `PAT` list deciding which subnets get NAT (HR and Finance left out). | N2 |
| **Extended ACL** | Filters by protocol, source, destination and port. Place it close to the source. First match wins; implicit `deny any` at the end. | `permit tcp 192.168.11.0 0.0.0.63 any eq 22` so only IT can SSH. | N2, DiD |
| **Port security** | Limits which MAC addresses may use a switch port; a stranger's device shuts the port down (err-disabled). Sticky learning saves the first MAC automatically. | A laptop plugged into the Management PC's port disables it. | N2, DiD |
| **BPDU guard** | Shuts an access port that receives spanning-tree messages, stopping someone from plugging in a rogue switch. | A user brings a small switch to the desk; the port goes err-disabled. | DiD |
| **DHCP snooping** | Only trusted ports may send DHCP offers, which blocks rogue DHCP servers; also rate-limits DHCP and builds a table of who has which IP. | Only the port to the HR DHCP server is trusted. | DiD |
| **Dynamic ARP Inspection (DAI)** | Checks ARP replies against the DHCP snooping table and drops fakes, preventing ARP spoofing / man-in-the-middle. | An attacker claiming to be the gateway's IP is blocked. | DiD |
| **Firewall and security levels** | A stateful firewall tracks connections and only lets in replies or explicitly allowed traffic. ASA interfaces have levels 0-100; traffic flows freely from high to low only. | INSIDE 100, DMZ 70, OUTSIDE 0. | DiD |
| **DMZ** | A separate zone for public-facing servers, so if one is hacked the attacker is still outside the internal network. | Web and email servers on 192.168.12.48/28. | DiD |
| **IDS vs IPS** | An IDS watches a copy of traffic and alerts; an IPS sits inline and drops malicious packets that match attack signatures. | `ip ips ipsbh in` on each core's uplink. | DiD |
| **IPsec site-to-site VPN** | An encrypted tunnel between two sites over an untrusted network. Phase 1 (IKE) authenticates the peers and agrees keys (pre-shared key, Diffie-Hellman); Phase 2 protects the data with ESP (AES encryption, SHA integrity). | Bahrain and KSA LAN traffic is encrypted between their edge routers. | DiD |
| **SSL VPN** | Remote-access VPN through a web browser (TLS), good for individual remote users. | An employee working from a hotel. | (DiD report) |
| **Wireless security (WPA2-PSK, AES)** | WPA2 encrypts Wi-Fi traffic; Personal mode uses one shared passphrase, Enterprise mode (802.1X) gives each user their own login. | SSID "GUB Riffa Wireless", WPA2-Personal with AES. | N2 |
