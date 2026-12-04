# 🌐 Computer Networking: Detailed Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **1 of 12** · 🔴 **P1** · about **8–10 of 70** Preliminary MCQs, plus subnetting, routing and protocol questions in the 150-mark written paper.\
> **Syllabus sub-topics:** OSI and TCP/IP models · TCP vs UDP · IPv4, IPv6 · Subnetting, CIDR, VLSM · DNS, DHCP, NAT, ARP, ICMP · Routing, switching, VLAN · TCP three-way handshake · HTTP vs HTTPS, FTP · SMTP, POP3, IMAP · Network security.\
> **Practice after reading:** `Preliminary/ICT/09 - Computer Networking/Networking_MCQ` · **Written model answers:** `Written/ICT/04 - Computer Networking/Networking_Written` and `IP_Address_Problems`\
> **Priority key:** 🔴 P1 = must know, asked almost every year · 🟠 P2 = know well · 🟢 P3 = read once. **📝** marks a point that is often asked as an MCQ.

---

## 📑 Contents

1. 🔴 Network basics: types, topologies, devices
2. 🔴 OSI reference model
3. 🔴 TCP/IP model and encapsulation
4. 🔴 IPv4 addressing
5. 🔴 Subnetting, CIDR, VLSM and summarisation
6. 🟠 IPv6
7. 🔴 Transport layer: TCP and UDP
8. 🔴 Application-layer protocols: DNS, DHCP, HTTP, FTP, email
9. 🔴 ARP, ICMP and NAT
10. 🟠 Routing
11. 🟠 Switching, VLAN and STP
12. 🟠 Ethernet and wireless LAN
13. 🟠 Network security basics
14. 🟢 Network commands and modern trends
15. ⚠️ Exam traps and quick revision

---

## 🔴 1. Network basics: types, topologies, devices

### 1.1 What a computer network is

A **computer network** is two or more devices (nodes) connected by a transmission medium so they can share data and resources such as files, printers and an internet connection. Every network needs:

- **Nodes:** computers, servers, phones, printers.
- **Medium:** cable (twisted pair, coaxial, fibre) or wireless (radio, microwave).
- **Protocols:** agreed rules for communication (format, timing, error handling), e.g. TCP/IP.
- **Network devices:** switches, routers and similar equipment that move data.

**Goals:** resource sharing, communication (email, video), reliability (backup paths), central management, and lower cost.

### 1.2 Types of network by area

| Type | Full form | Coverage | Example | Typical owner |
|---|---|---|---|---|
| **PAN** | Personal Area Network | ~10 m | Bluetooth headset with a phone | One person |
| **LAN** | Local Area Network | Room, building, campus | Office network of a bank branch | One organisation |
| **MAN** | Metropolitan Area Network | City | Cable-TV/fibre network across Dhaka | Company or city body |
| **WAN** | Wide Area Network | Country, world | Bank head office connected to all branches; the Internet | Telecom carriers |

📝 The **Internet** is the largest WAN. A LAN usually has high speed and low error rate; a WAN has lower speed and higher delay.

**By architecture:**
- **Client-server:** dedicated servers provide services; clients request them. Centralised control and security (banks use this).
- **Peer-to-peer (P2P):** every computer is both client and server; cheap but hard to secure (BitTorrent, small home networks).

### 1.3 Topologies

Topology is the physical or logical layout of the nodes and links.

```
 BUS                      STAR                      RING
 A   B   C   D              A   B                   A ---- B
 |   |   |   |               \ /                    |      |
 ===============  backbone   HUB/SWITCH             D ---- C
                             / \
                            C   D
 MESH (full)              TREE                      HYBRID
   A ----- B              Root hub                  combination,
   | \   / |             /       \                  e.g. star-bus
   |  \ /  |          Hub1       Hub2
   |  / \  |          / \        / \
   C ----- D         A   B      C   D
```

| Topology | How it works | Advantages | Disadvantages |
|---|---|---|---|
| **Bus** | All nodes share one backbone cable with terminators at both ends | Cheap, little cable | One cable break stops the whole network; collisions; hard to troubleshoot |
| **Star** | Every node connects to a central hub/switch | Easy to add nodes; one cable failure affects only that node | **Central device is a single point of failure**; more cable |
| **Ring** | Each node connects to two neighbours; data travels in one direction (token passing) | No collisions; fair access | One break can stop the ring (dual ring fixes this) |
| **Mesh** | Every node connects to every other node | Most reliable, redundant paths, secure | Very costly; many cables and ports |
| **Tree** | Hierarchy of stars | Scalable, easy to expand | Root failure affects branches |
| **Hybrid** | Mix of two or more | Flexible | Complex design |

**Mesh formulas (📝 frequently asked):**\
Number of links in a full mesh of n devices = **n(n − 1) / 2**\
Number of I/O ports per device = **n − 1**\
Example: 10 devices → 10 × 9 / 2 = **45 links**, each device needs 9 ports.

### 1.4 Transmission modes

- **Simplex:** one direction only (keyboard → computer, TV broadcast).
- **Half duplex:** both directions, but one at a time (walkie-talkie, hub-based Ethernet).
- **Full duplex:** both directions at the same time (telephone, switched Ethernet).

### 1.5 Network devices

| Device | OSI layer | What it does | Domains |
|---|---|---|---|
| **Repeater** | 1 Physical | Regenerates (amplifies) a weak signal to extend distance | Does not divide anything |
| **Hub** | 1 Physical | Multi-port repeater; sends every incoming bit out of **all** ports | 1 collision domain, 1 broadcast domain |
| **Bridge** | 2 Data Link | Connects two LAN segments; filters by MAC address | Divides collision domains |
| **Switch** | 2 Data Link | Multi-port bridge; learns MAC addresses and forwards frames only to the right port | **Each port = own collision domain**; one broadcast domain (unless VLANs) |
| **Router** | 3 Network | Connects different networks; forwards packets using IP addresses and a routing table | **Each port = own broadcast domain** |
| **Layer-3 switch** | 2 + 3 | Switch that can also route (inter-VLAN routing) | |
| **Gateway** | Up to 7 | Connects networks using **different protocols** (protocol converter) | |
| **Modem** | 1 | MOdulator-DEModulator: converts digital ↔ analog (DSL, cable) | |
| **Access point** | 2 | Connects wireless devices to a wired LAN | |
| **NIC** | 1–2 | Network interface card; has the burned-in **MAC address** | |

📝 **Collision domain:** an area where two simultaneous transmissions collide. **Broadcast domain:** the area that a broadcast frame reaches. **Switches break collision domains; routers break broadcast domains.**

---

## 🔴 2. OSI reference model

### 2.1 Why layering

The **OSI (Open Systems Interconnection) model** was developed by **ISO** (published 1984). It splits communication into **7 layers**, each with a clear job and a standard interface to the layers above and below. Benefits: easier design and troubleshooting, interoperability between vendors, and one layer can change without affecting the others.

**Mnemonics:**\
Layer 1 → 7: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way (Physical, Data Link, Network, Transport, Session, Presentation, Application)\
Layer 7 → 1: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

### 2.2 The seven layers in detail

**Layer 7: Application layer**
- Gives network services directly to user applications (it is not the application itself).
- Functions: file transfer, email, web browsing, remote login, directory services, name resolution.
- Protocols: **HTTP, HTTPS, FTP, SMTP, POP3, IMAP, DNS, DHCP, Telnet, SSH, SNMP**.

**Layer 6: Presentation layer** ("translator of the network")
- **Translation:** converts data formats (e.g. EBCDIC ↔ ASCII).
- **Encryption/decryption** and **compression/decompression**.
- Examples: JPEG, GIF, MPEG, ASCII, SSL/TLS (commonly placed here in MCQs).

**Layer 5: Session layer** ("dialog controller")
- Establishes, maintains and terminates **sessions** between applications.
- **Dialog control:** decides whether communication is simplex, half or full duplex.
- **Synchronisation:** inserts **checkpoints** so a long transfer can resume from the last checkpoint after a failure.
- Examples: NetBIOS, RPC, PPTP.

**Layer 4: Transport layer** (end-to-end / process-to-process delivery)
- **Port addressing** (service-point addressing) to deliver data to the right process.
- **Segmentation and reassembly** with sequence numbers.
- **Connection control:** connection-oriented (TCP) or connectionless (UDP).
- **End-to-end flow control** and **error control** (retransmission).
- PDU: **segment** (TCP) or **datagram** (UDP).

**Layer 3: Network layer** (source-to-destination / host-to-host delivery)
- **Logical addressing** (IP address).
- **Routing:** finds the best path across multiple networks.
- Fragmentation of packets when needed.
- Protocols: **IP, ICMP, IGMP**, routing protocols (RIP, OSPF). Device: **router**. PDU: **packet**.

**Layer 2: Data Link layer** (node-to-node / hop-to-hop delivery)
- **Framing:** puts packets into frames with a header and trailer.
- **Physical addressing (MAC address)**.
- **Error detection** (CRC in the trailer), **flow control** and **access control** (who may use the shared medium: CSMA/CD).
- Two sub-layers: **LLC** (Logical Link Control, IEEE 802.2) and **MAC** (Media Access Control).
- Devices: **switch, bridge**. PDU: **frame**.

**Layer 1: Physical layer**
- Transmits raw **bits** over the medium: voltage levels, pin layouts, cable types, data rate, line coding, synchronisation of bits.
- Devices: **hub, repeater, cables, connectors (RJ-45)**. PDU: **bits**.

### 2.3 Summary table

| # | Layer | Key function | PDU | Address | Devices | Example protocols |
|---|---|---|---|---|---|---|
| 7 | Application | Services to applications | Data | | Gateway | HTTP, FTP, SMTP, DNS |
| 6 | Presentation | Translate, encrypt, compress | Data | | | JPEG, ASCII, TLS |
| 5 | Session | Sessions, checkpoints | Data | | | NetBIOS, RPC |
| 4 | Transport | Process-to-process, reliability | Segment / Datagram | **Port** | | TCP, UDP |
| 3 | Network | Routing, logical addressing | **Packet** | **IP** | Router | IP, ICMP |
| 2 | Data Link | Framing, MAC, error detection | **Frame** | **MAC** | Switch, bridge | Ethernet, PPP |
| 1 | Physical | Bits on the medium | **Bit** | | Hub, repeater | RS-232, 10BASE-T |

📝 Delivery types: Data Link = **hop-to-hop (node-to-node)** · Network = **host-to-host (source-to-destination)** · Transport = **process-to-process (end-to-end)**.

---

## 🔴 3. TCP/IP model and encapsulation

### 3.1 TCP/IP (Internet) model

The TCP/IP model was developed by the US Department of Defense (DARPA) and is what the Internet actually uses. ARPANET switched to TCP/IP on **1 January 1983**.

```
      OSI model                 TCP/IP model (4 layers)
 +------------------+       +----------------------------+
 | 7 Application    |       |                            |
 | 6 Presentation   |  -->  | Application                |  HTTP, DNS, SMTP, FTP
 | 5 Session        |       |                            |
 +------------------+       +----------------------------+
 | 4 Transport      |  -->  | Transport (Host-to-Host)   |  TCP, UDP
 +------------------+       +----------------------------+
 | 3 Network        |  -->  | Internet                   |  IP, ICMP, ARP
 +------------------+       +----------------------------+
 | 2 Data Link      |  -->  | Network Access (Link)      |  Ethernet, Wi-Fi
 | 1 Physical       |       |                            |
 +------------------+       +----------------------------+
```

Some books use a **5-layer hybrid model** (Application, Transport, Network, Data Link, Physical).

| Basis | OSI | TCP/IP |
|---|---|---|
| Layers | 7 | 4 |
| Developed by | ISO | US DoD (DARPA) |
| Nature | Reference/theoretical model | Practical, implemented model |
| Approach | Model first, protocols later | Protocols first, model later |
| Session and Presentation | Separate layers | Merged into Application |
| Transport | Connection-oriented only (in theory) | Both TCP and UDP |
| Network layer | Connectionless and connection-oriented | Connectionless (IP) only |

### 3.2 Encapsulation and decapsulation

When data goes **down** the sender's stack, each layer adds its own header (the Data Link layer also adds a trailer). This is **encapsulation**. The receiver removes the headers going **up**: **decapsulation**.

```
Application   [            DATA             ]
Transport     [TCP hdr][      DATA          ]             = Segment
Network       [IP hdr][TCP hdr][   DATA     ]             = Packet
Data Link     [Eth hdr][IP hdr][TCP hdr][DATA][FCS/CRC]   = Frame
Physical      0101100101011010101...                      = Bits
```

📝 Only the **Data Link layer adds a trailer** (the FCS, which carries the CRC).

---

## 🔴 4. IPv4 addressing

### 4.1 Address structure

An IPv4 address is **32 bits** long, written as four decimal **octets** separated by dots (dotted-decimal), each 0–255.\
Example: `192.168.10.5` = `11000000.10101000.00001010.00000101`\
Total possible addresses = 2³² ≈ **4.3 billion**. Every address has a **network part** (which network) and a **host part** (which device on that network). The **subnet mask** tells which bits are which: 1s = network, 0s = host.

### 4.2 Classful addressing

| Class | First bits | First octet | Default mask | Network / host bits | No. of networks | Hosts per network | Use |
|---|---|---|---|---|---|---|---|
| **A** | 0 | **1–126** | 255.0.0.0 (/8) | 8 / 24 | 2⁷ − 2 = **126** | 2²⁴ − 2 = **16,777,214** | Very large networks |
| **B** | 10 | **128–191** | 255.255.0.0 (/16) | 16 / 16 | 2¹⁴ = **16,384** | 2¹⁶ − 2 = **65,534** | Medium networks |
| **C** | 110 | **192–223** | 255.255.255.0 (/24) | 24 / 8 | 2²¹ = **2,097,152** | 2⁸ − 2 = **254** | Small networks |
| **D** | 1110 | **224–239** | none | | | | **Multicast** |
| **E** | 1111 | **240–255** | none | | | | Experimental/reserved |

📝 **127** is not in class A use: 127.0.0.0/8 is reserved for **loopback** (127.0.0.1 = localhost).

**Why "− 2" for hosts?** In every network, the address with **all host bits 0** is the **network address**, and the one with **all host bits 1** is the **broadcast address**. Neither can be given to a host.

### 4.3 Private and special addresses

| Range | Purpose |
|---|---|
| **10.0.0.0 – 10.255.255.255** (10.0.0.0/8) | Private, class A |
| **172.16.0.0 – 172.31.255.255** (172.16.0.0/12) | Private, class B |
| **192.168.0.0 – 192.168.255.255** (192.168.0.0/16) | Private, class C |
| 127.0.0.0/8 | Loopback (testing own TCP/IP stack) |
| **169.254.0.0/16** | **APIPA** (link-local): Windows assigns itself one when DHCP fails |
| 0.0.0.0 | "This host" / default route (0.0.0.0/0) |
| 255.255.255.255 | Limited broadcast (stays in the local network) |
| 100.64.0.0/10 | Carrier-grade NAT (shared address space for ISPs) |

**Private addresses** (RFC 1918) are not routed on the Internet; they reach the Internet only through **NAT**. They let organisations reuse the same ranges and save public addresses.

### 4.4 Types of IPv4 communication

- **Unicast:** one to one.
- **Broadcast:** one to all in the network. **Directed broadcast** (e.g. 192.168.1.255) targets all hosts of a specific network; **limited broadcast** (255.255.255.255) targets the local network only.
- **Multicast:** one to a group (class D, e.g. 224.0.0.5 for OSPF routers).
- **Anycast:** one to the nearest member of a group (mainly IPv6).

### 4.5 IPv4 header (main fields)

Header size **20–60 bytes** (20 without options).

| Field | Purpose |
|---|---|
| Version | 4 for IPv4 |
| IHL | Header length in 32-bit words |
| Type of Service / DSCP | QoS priority |
| Total Length | Header + data, up to 65,535 bytes |
| Identification, Flags, Fragment Offset | Used for **fragmentation** (offset in units of **8 bytes**; DF = don't fragment, MF = more fragments) |
| **TTL (Time To Live)** | Decremented by 1 at each router; packet discarded at 0 → prevents endless loops |
| Protocol | Upper-layer protocol: **1 = ICMP, 6 = TCP, 17 = UDP** |
| Header Checksum | Checks the header only |
| Source / Destination IP | 32 bits each |

---

## 🔴 5. Subnetting, CIDR, VLSM and summarisation

### 5.1 Why subnet

**Subnetting** divides one large network into smaller networks (subnets) by **borrowing bits from the host part**. Benefits: less broadcast traffic, better security (separate departments), efficient use of addresses, and easier management.

### 5.2 CIDR

**CIDR (Classless Inter-Domain Routing, 1993)** removed the fixed class boundaries. An address is written with a **prefix length**: `192.168.10.0/26` means the first 26 bits are the network part. CIDR allows any mask length, which saves addresses and allows route summarisation.

### 5.3 Key formulas

| What | Formula |
|---|---|
| Number of subnets | **2ˢ** (s = borrowed bits) |
| Usable hosts per subnet | **2ʰ − 2** (h = remaining host bits) |
| Block size (subnet increment) | **256 − value of the "interesting" mask octet** |
| Network address | First address of the block |
| Broadcast address | Next network address − 1 |
| Usable range | Network + 1 to broadcast − 1 |

### 5.4 Subnet mask table (memorise)

| Prefix | Mask | Block size | Total addresses | Usable hosts |
|---|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 4 | 2 |
| /16 | 255.255.0.0 | | 65,536 | 65,534 |
| /20 | 255.255.240.0 | 16 (third octet) | 4,096 | 4,094 |
| /22 | 255.255.252.0 | 4 (third octet) | 1,024 | 1,022 |

Mask octet values: 128, 192, 224, 240, 248, 252, 254, 255 (adding one more 1-bit each time).

### 5.5 Worked example 1: find network, broadcast and range

**Q.** Find the network address, broadcast address and usable range of `192.168.10.77/27`.\
**Step 1:** /27 → mask 255.255.255.**224** → interesting octet is the 4th.\
**Step 2:** Block size = 256 − 224 = **32** → subnets start at 0, 32, 64, 96, 128 …\
**Step 3:** 77 falls between 64 and 95.\
**Answer:** Network = **192.168.10.64**, Broadcast = **192.168.10.95**, Usable = **192.168.10.65 – 192.168.10.94** (30 hosts).

### 5.6 Worked example 2: divide a network into equal subnets

**Q.** Divide `192.168.1.0/24` into 4 equal subnets.\
Subnets needed = 4 = 2² → borrow **2 bits** → new prefix **/26** (mask 255.255.255.192), block size 64, hosts = 2⁶ − 2 = 62.

| Subnet | Network | Usable range | Broadcast |
|---|---|---|---|
| 1 | 192.168.1.0/26 | .1 – .62 | .63 |
| 2 | 192.168.1.64/26 | .65 – .126 | .127 |
| 3 | 192.168.1.128/26 | .129 – .190 | .191 |
| 4 | 192.168.1.192/26 | .193 – .254 | .255 |

### 5.7 Worked example 3: choose a mask from a host requirement

**Q.** A branch needs at least 50 hosts per subnet. Which mask?\
2ʰ − 2 ≥ 50 → h = 6 (62 hosts) → prefix = 32 − 6 = **/26 (255.255.255.192)**.

### 5.8 VLSM (Variable Length Subnet Mask)

**VLSM** gives each subnet a different mask according to its needs, so fewer addresses are wasted. **Rule:** allocate the **largest** requirement first.

**Q.** Using `192.168.10.0/24`, allocate LAN A = 100 hosts, LAN B = 50 hosts, LAN C = 25 hosts, and one point-to-point WAN link (2 hosts).

| Need | Hosts needed | Prefix (usable) | Allocated subnet | Range |
|---|---|---|---|---|
| LAN A | 100 | /25 (126) | 192.168.10.0/25 | .0 – .127 |
| LAN B | 50 | /26 (62) | 192.168.10.128/26 | .128 – .191 |
| LAN C | 25 | /27 (30) | 192.168.10.192/27 | .192 – .223 |
| WAN link | 2 | /30 (2) | 192.168.10.224/30 | .224 – .227 |

Addresses .228 – .255 remain free for future use. With a fixed /26 mask, LAN A would not even fit.

### 5.9 Route summarisation (supernetting)

**Summarisation** combines several contiguous networks into one shorter-prefix route, which makes routing tables smaller.

**Q.** Summarise 172.16.0.0/24, 172.16.1.0/24, 172.16.2.0/24 and 172.16.3.0/24.\
Third octets in binary: 0 = 000000**00**, 1 = 000000**01**, 2 = 000000**10**, 3 = 000000**11** → the first 6 bits are common.\
Common bits = 16 + 6 = 22 → summary = **172.16.0.0/22**.

---

## 🟠 6. IPv6

### 6.1 Why IPv6

IPv4's 4.3 billion addresses ran out (IANA handed out its last blocks in 2011). **IPv6** uses **128-bit** addresses: 2¹²⁸ ≈ 3.4 × 10³⁸ addresses. It also simplifies the header, removes the need for NAT, and builds in auto-configuration and IPsec support.

### 6.2 Address format and compression

Written as **8 groups of 4 hexadecimal digits** (each group 16 bits), separated by colons.

Full: `2001:0db8:0000:0000:0000:ff00:0042:8329`\
**Rule 1:** drop leading zeros in each group → `2001:db8:0:0:0:ff00:42:8329`\
**Rule 2:** replace **one** run of consecutive all-zero groups with `::` → `2001:db8::ff00:42:8329`

📝 `::` may be used **only once** in an address; otherwise the number of missing groups would be ambiguous.

### 6.3 Address types

| Type | Prefix | Notes |
|---|---|---|
| **Global unicast** | 2000::/3 | Public, routable (like public IPv4) |
| **Link-local** | **fe80::/10** | Auto-configured on every interface; works only on the local link |
| **Unique local** | fc00::/7 | Private (like 10.x / 192.168.x) |
| **Multicast** | **ff00::/8** | Replaces broadcast |
| Loopback | **::1** | Like 127.0.0.1 |
| Unspecified | :: | Like 0.0.0.0 |
| Anycast | (from unicast space) | Delivered to the nearest of a group |

📝 IPv6 has **no broadcast**: it uses multicast and anycast instead.

### 6.4 IPv4 vs IPv6

| Basis | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | **128 bits** |
| Notation | Dotted decimal | Hexadecimal, colon-separated |
| Header | 20–60 bytes, variable | **40 bytes, fixed** |
| Header checksum | Yes | **No** (left to other layers) |
| Fragmentation | By sender and routers | **Only by the sender** |
| Broadcast | Yes | **No** |
| Configuration | Manual or DHCP | SLAAC (auto) or DHCPv6 |
| IPsec | Optional | Built-in support |
| ARP | ARP | Replaced by **NDP** (Neighbor Discovery, uses ICMPv6) |
| TTL field | TTL | Called **Hop Limit** |

### 6.5 Transition from IPv4 to IPv6

- **Dual stack:** devices run IPv4 and IPv6 together (most common).
- **Tunnelling:** IPv6 packets carried inside IPv4 packets across an IPv4 network (6to4, Teredo).
- **Translation:** NAT64/DNS64 lets IPv6-only hosts talk to IPv4 servers.

---

## 🔴 7. Transport layer: TCP and UDP

### 7.1 Port numbers

A **port number** (16 bits, 0–65535) identifies a process/service on a host. **Socket** = IP address + port number (e.g. 192.168.1.10:443). A connection is identified by the source and destination sockets plus the protocol.

| Range | Name | Examples |
|---|---|---|
| 0–1023 | Well-known (system) ports | 80, 443, 22 |
| 1024–49151 | Registered ports | 3306 MySQL, 3389 RDP |
| 49152–65535 | Dynamic / ephemeral (client side) | Chosen by the client OS |

| Port | Protocol | Transport | Port | Protocol | Transport |
|---|---|---|---|---|---|
| 20 / 21 | FTP data / control | TCP | 123 | NTP | UDP |
| 22 | SSH, SCP, SFTP | TCP | 143 | IMAP | TCP |
| 23 | Telnet | TCP | 161 / 162 | SNMP / SNMP trap | UDP |
| 25 | SMTP | TCP | 179 | BGP | TCP |
| 53 | DNS | UDP (and TCP) | 389 | LDAP | TCP |
| 67 / 68 | DHCP server / client | UDP | 443 | HTTPS | TCP |
| 69 | TFTP | UDP | 465 / 587 | SMTP secure / submission | TCP |
| 80 | HTTP | TCP | 993 / 995 | IMAPS / POP3S | TCP |
| 110 | POP3 | TCP | 3389 | RDP | TCP |

### 7.2 TCP (Transmission Control Protocol)

TCP gives **reliable, ordered, connection-oriented, byte-stream** delivery. Its features:

- **Connection establishment** with the three-way handshake before any data flows.
- **Sequence numbers** on every byte, so the receiver can reorder segments and detect missing ones.
- **Acknowledgements (ACK)** and **retransmission** on timeout or duplicate ACKs.
- **Flow control** with a **sliding window**: the receiver advertises how much it can accept (receive window), so a fast sender does not overflow a slow receiver.
- **Congestion control:** the sender limits itself to avoid overloading the network.
- **Full duplex** and **error detection** with a checksum.

**TCP header:** 20–60 bytes. Main fields: source port, destination port, sequence number, acknowledgement number, header length, flags, window size, checksum, urgent pointer.

**TCP flags:**

| Flag | Meaning |
|---|---|
| **SYN** | Synchronise sequence numbers (start a connection) |
| **ACK** | Acknowledgement field is valid |
| **FIN** | Sender has finished sending (graceful close) |
| **RST** | Reset: abort the connection immediately |
| **PSH** | Push data to the application now |
| **URG** | Urgent pointer is valid |

### 7.3 Three-way handshake (connection setup)

```
   Client                                   Server
     |  1. SYN  (seq = x)                     |
     |--------------------------------------->|   Client: SYN-SENT
     |  2. SYN + ACK (seq = y, ack = x + 1)   |
     |<---------------------------------------|   Server: SYN-RECEIVED
     |  3. ACK (ack = y + 1)                  |
     |--------------------------------------->|   Both: ESTABLISHED
     |          data transfer begins          |
```

**Purpose:** both sides agree on initial sequence numbers and confirm that each can send and receive.\
📝 A **SYN flood** attack sends many SYNs without completing step 3, filling the server's half-open connection table (defence: SYN cookies, firewalls).

### 7.4 Connection termination (four-way)

```
   Client                       Server
     |---- FIN ------------------->|   client done sending
     |<--- ACK --------------------|
     |<--- FIN --------------------|   server done sending
     |---- ACK ------------------->|   client waits in TIME_WAIT (2 × MSL), then closes
```

### 7.5 TCP congestion control

- **Slow start:** the congestion window (cwnd) starts small (1 MSS) and **doubles every RTT** (exponential growth) until it reaches the threshold (ssthresh).
- **Congestion avoidance:** after ssthresh, cwnd grows by **1 MSS per RTT** (linear, additive increase).
- **On timeout:** ssthresh = cwnd / 2, cwnd back to 1, slow start again (TCP Tahoe).
- **On 3 duplicate ACKs:** fast retransmit and fast recovery: cwnd halves (multiplicative decrease) instead of falling to 1 (TCP Reno).

This pattern is called **AIMD** (Additive Increase, Multiplicative Decrease).

### 7.6 UDP (User Datagram Protocol)

UDP is **connectionless and unreliable**: no handshake, no ACK, no retransmission, no ordering, no flow or congestion control. Its header is only **8 bytes** (source port, destination port, length, checksum). Because of this low overhead it is **fast**, and it suits:
- **Real-time** traffic where a late packet is useless: VoIP, video calls, live streaming, online games.
- **Short request/response** exchanges: DNS queries, DHCP, SNMP, NTP, TFTP.
- **Broadcast and multicast**, which TCP cannot do.

### 7.7 TCP vs UDP

| Basis | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable: ACK + retransmission | Unreliable, best effort |
| Ordering | Guaranteed | Not guaranteed |
| Header size | 20–60 bytes | **8 bytes** |
| Flow / congestion control | Yes | No |
| Speed | Slower | Faster |
| Data unit | Segment (byte stream) | Datagram (message) |
| Broadcast/multicast | No | Yes |
| Applications | HTTP(S), FTP, SMTP, SSH, Telnet | DNS, DHCP, VoIP, streaming, SNMP, TFTP |

---

## 🔴 8. Application-layer protocols

### 8.1 DNS (Domain Name System)

DNS translates human-readable **domain names** into **IP addresses** (e.g. `www.bb.org.bd` → an IP). Without DNS, users would have to remember numbers. It is a **distributed, hierarchical** database.

**Hierarchy:**
```
                      . (root)                 13 root server identities (a–m)
          /           |            \
        .com         .org          .bd          Top-Level Domains (TLD)
         |            |             |
      google        wikipedia      .org.bd      Second level
                                    |
                                    bb          Authoritative name server for bb.org.bd
                                    |
                                   www          Host
```

**Resolution steps (`www.bb.org.bd`):**
1. The browser checks its own cache, then the OS cache and the `hosts` file.
2. The query goes to the configured **recursive resolver** (usually the ISP's DNS server).
3. The resolver asks a **root server**, which refers it to the `.bd` TLD server.
4. The `.bd` server refers it to the authoritative server for `bb.org.bd`.
5. The **authoritative server** returns the IP address.
6. The resolver caches the answer (for its **TTL**) and returns it to the client.

- **Recursive query:** the client asks the resolver to find the full answer.
- **Iterative query:** each server returns the best referral it has; the resolver follows them (resolver ↔ root/TLD).

**DNS record types:**

| Record | Purpose |
|---|---|
| **A** | Name → IPv4 address |
| **AAAA** | Name → IPv6 address |
| **CNAME** | Alias of another name (`www` → `bb.org.bd`) |
| **MX** | Mail server for the domain (with priority) |
| **NS** | Authoritative name server of the zone |
| **PTR** | **Reverse lookup:** IP → name |
| **SOA** | Start of authority: zone's primary server, serial number, timers |
| **TXT** | Text, e.g. SPF/DKIM email security records |

📝 DNS uses **UDP port 53** for normal queries and **TCP port 53** for **zone transfers** (primary → secondary server) and large responses. **DNS spoofing/cache poisoning** inserts false records; **DNSSEC** adds digital signatures to prevent it.

### 8.2 DHCP (Dynamic Host Configuration Protocol)

DHCP **automatically assigns** IP configuration to hosts: **IP address, subnet mask, default gateway, DNS server**, and a **lease time**. It removes manual configuration errors and reuses addresses efficiently. Server port **67**, client port **68** (UDP).

**DORA process:**
```
   Client (no IP yet)                         DHCP Server
     | 1. DHCPDISCOVER (broadcast)               |
     |------------------------------------------>|
     | 2. DHCPOFFER  (offers an IP)              |
     |<------------------------------------------|
     | 3. DHCPREQUEST (broadcast: "I take it")   |
     |------------------------------------------>|
     | 4. DHCPACK   (confirms the lease)         |
     |<------------------------------------------|
```

- The REQUEST is broadcast so that other DHCP servers know their offers were declined.
- A **DHCP relay agent** (ip helper) forwards DHCP broadcasts to a server on another subnet, since routers block broadcasts.
- If no server answers, Windows gives itself an **APIPA** address (169.254.x.x).
- **Static** (manual) vs **dynamic** (lease from a pool) vs **reserved** (DHCP always gives a device the same IP based on its MAC).

### 8.3 HTTP vs HTTPS

**HTTP (HyperText Transfer Protocol)** transfers web pages using a **request-response** model over TCP port **80**. It is **stateless**: each request is independent (state is kept with cookies or sessions).

**HTTPS** = HTTP over **TLS** (formerly SSL), port **443**. TLS gives:
- **Confidentiality:** data is encrypted.
- **Integrity:** data cannot be changed in transit unnoticed.
- **Authentication:** the server proves its identity with a **digital certificate** issued by a Certificate Authority.

**How HTTPS starts (simplified TLS handshake):** client hello (supported ciphers) → server hello + certificate → client verifies the certificate and both sides agree a session key using **asymmetric** cryptography → the rest of the session uses fast **symmetric** encryption (e.g. AES).

| Basis | HTTP | HTTPS |
|---|---|---|
| Port | 80 | 443 |
| Security | Plain text | Encrypted with TLS |
| Certificate | Not needed | Needs an SSL/TLS certificate |
| URL | `http://` | `https://` (padlock) |
| Speed | Slightly faster | Small handshake overhead |
| Protects against | Nothing | Eavesdropping, tampering, many MITM attacks |

HTTP methods (GET, POST, PUT, DELETE) and status codes are covered in `10_Web_Notes`.

### 8.4 FTP, TFTP and SFTP

**FTP (File Transfer Protocol)** transfers files between client and server over TCP. It uses **two connections**:
- **Control connection: port 21**, stays open for the whole session (commands such as USER, PASS, LIST, RETR).
- **Data connection: port 20** (in active mode), opened for each file transfer.

| Mode | Who opens the data connection |
|---|---|
| **Active** | The **server** connects back from port 20 to the client (often blocked by client firewalls) |
| **Passive** | The **client** opens the data connection to a port given by the server (firewall-friendly) |

📝 FTP sends passwords in **plain text**. Secure alternatives: **SFTP** (file transfer over SSH, port 22) and **FTPS** (FTP over TLS). **TFTP** (Trivial FTP) uses **UDP port 69**, has no authentication and is used for booting diskless devices and loading router configurations.

### 8.5 Email: SMTP, POP3 and IMAP

```
 Sender's       SMTP        Sender's        SMTP        Receiver's     POP3/IMAP     Receiver's
 mail client  -------->   mail server   -------->     mail server   ------------>   mail client
 (MUA)          (25/587)    (MTA)          (25)          (mailbox)       (110/143)     (MUA)
```

- **SMTP (Simple Mail Transfer Protocol):** a **push** protocol that **sends** mail from client to server and between servers (port 25; 587 for client submission). It cannot retrieve mail.
- **POP3 (Post Office Protocol v3):** a **pull** protocol that **downloads** mail to one device and by default **deletes** it from the server (port 110; 995 with SSL).
- **IMAP (Internet Message Access Protocol):** a **pull** protocol that keeps mail **on the server** and **synchronises** folders and read/unread status across many devices (port 143; 993 with SSL).
- **MIME** extends email to carry attachments, images and non-ASCII text.

| Basis | POP3 | IMAP |
|---|---|---|
| Port (plain / secure) | 110 / 995 | 143 / 993 |
| Mail storage | Downloaded to the device, usually removed from server | Stays on server |
| Multiple devices | Poor | Excellent (synchronised) |
| Folders on server | No | Yes |
| Offline access | Full, after download | Cached copies |
| Server storage needed | Low | High |

📝 **Webmail** (Gmail in a browser) uses **HTTP(S)** between the browser and the mail server.

### 8.6 Other application protocols

| Protocol | Port | Use |
|---|---|---|
| **Telnet** | 23 (TCP) | Remote terminal login; **plain text**, insecure |
| **SSH** | 22 (TCP) | Secure, encrypted remote login and command execution; replaces Telnet |
| **SNMP** | 161/162 (UDP) | Monitor and manage network devices (manager, agent, MIB); traps are alerts sent by agents |
| **NTP** | 123 (UDP) | Synchronise clocks (vital for logs and banking transactions) |
| **LDAP** | 389 | Directory services (Active Directory) |
| **RDP** | 3389 | Windows remote desktop |

---

## 🔴 9. ARP, ICMP and NAT

### 9.1 ARP (Address Resolution Protocol)

To send a frame on a LAN, a host needs the destination's **MAC address**, but it usually knows only the **IP address**. ARP resolves **IP → MAC**.

**How it works:**
1. Host A checks its **ARP cache** for the IP of B.
2. If missing, A sends an **ARP request** as a **broadcast** (destination MAC FF:FF:FF:FF:FF:FF): "Who has 192.168.1.20? Tell 192.168.1.10."
3. Only B replies with an **ARP reply** as a **unicast**: "192.168.1.20 is at AA:BB:CC:11:22:33."
4. A stores the mapping in its ARP cache (for a limited time) and sends the frame.

If the destination is on **another network**, A sends an ARP request for the **default gateway's** MAC instead, and the router forwards the packet.

- **RARP:** MAC → IP (old; replaced by BOOTP and DHCP).
- **Gratuitous ARP:** a host announces its own IP-MAC mapping (detects duplicate IPs).
- **Proxy ARP:** a router answers ARP requests on behalf of hosts in another network.
- 📝 **ARP spoofing/poisoning:** an attacker sends fake ARP replies to link its MAC with the gateway's IP and becomes a **man-in-the-middle**. Defence: Dynamic ARP Inspection, static ARP entries.

### 9.2 ICMP (Internet Control Message Protocol)

IP itself has no way to report problems. **ICMP** carries **error and diagnostic messages** for IP. It is carried inside IP packets (protocol number **1**) and has no ports.

| ICMP type | Message | Used by |
|---|---|---|
| 0 | Echo Reply | `ping` |
| 8 | Echo Request | `ping` |
| 3 | Destination Unreachable (network, host, port unreachable) | Errors |
| 5 | Redirect | Router tells host about a better route |
| 11 | **Time Exceeded** (TTL reached 0) | **`traceroute`** |

- **ping** sends Echo Requests and measures the round-trip time to test reachability.
- **traceroute/tracert** sends packets with TTL = 1, 2, 3 … Each router that drops a packet with TTL = 0 returns "Time Exceeded", revealing every hop on the path.
- 📝 Ping of death (oversized ICMP) and ICMP floods (Smurf attack) are classic DoS attacks; many firewalls block ICMP from outside.

### 9.3 NAT (Network Address Translation)

NAT, usually on the router/firewall, **translates private IP addresses to public IP addresses** (and back) as packets leave and enter the organisation.

**Why NAT:** saves scarce public IPv4 addresses; hides the internal network structure (some security benefit); lets an organisation change ISP without renumbering inside.

| Type | Mapping | Use |
|---|---|---|
| **Static NAT** | One private ↔ one public, permanent | Internal server that must be reachable from the Internet |
| **Dynamic NAT** | Private → public from a **pool**, first come first served | Limited public addresses shared over time |
| **PAT / NAT overload** | **Many private → one public**, distinguished by **port numbers** | Home routers and most offices |

**PAT example:**

| Inside (private) | Translated (public) |
|---|---|
| 192.168.1.10:50001 | 203.0.113.5:40001 |
| 192.168.1.11:50001 | 203.0.113.5:40002 |
| 192.168.1.12:50320 | 203.0.113.5:40003 |

**Terms:** inside local (private address of the inside host) · inside global (public address representing it) · outside global (the Internet server's address).\
**Drawbacks:** breaks true end-to-end connectivity, complicates some protocols (VoIP, IPsec, P2P), adds processing delay.

---

## 🟠 10. Routing

### 10.1 Routing basics

**Routing** is choosing a path for packets from the source network to the destination network. A router keeps a **routing table** (destination network, next hop, outgoing interface, metric). For each packet it:
1. Reads the destination IP.
2. Finds the **longest prefix match** in its table.
3. Forwards the packet to the next hop, decrementing the TTL.
4. Uses the **default route (0.0.0.0/0)** if nothing else matches ("gateway of last resort").

**Longest prefix match example:** routing table has 10.0.0.0/8 → R1, 10.1.0.0/16 → R2, 10.1.1.0/24 → R3.\
Destination 10.1.1.5 → **R3** (/24 most specific) · 10.1.2.5 → **R2** · 10.2.0.1 → **R1**.

### 10.2 Static vs dynamic routing

| Basis | Static routing | Dynamic routing |
|---|---|---|
| Configuration | Manually by the administrator | Routers learn routes using routing protocols |
| Adapts to failures | No (needs manual change) | Yes, automatically |
| Overhead | No CPU or bandwidth overhead | Uses CPU, memory, bandwidth |
| Security | More secure (no advertisements) | Advertisements can be attacked |
| Best for | Small/stub networks, default routes | Large, changing networks |

### 10.3 Distance vector vs link state

| Basis | Distance vector | Link state |
|---|---|---|
| Idea | "Routing by rumour": each router tells its **neighbours** its whole table | Each router floods **link-state advertisements (LSAs)** to **all** routers and builds a full map |
| Algorithm | **Bellman-Ford** | **Dijkstra** (Shortest Path First) |
| View of network | Only neighbours' views | Complete topology |
| Updates | Periodic, whole table (RIP: every 30 s) | Triggered, only on change |
| Convergence | Slow; **count-to-infinity** problem | Fast |
| Resources | Low CPU/memory | Higher CPU/memory |
| Examples | **RIP**, IGRP | **OSPF**, IS-IS |

**Count-to-infinity fixes (distance vector):** maximum hop count (RIP: 16 = unreachable), **split horizon** (don't advertise a route back out the interface it was learned on), route poisoning, poison reverse, hold-down timers.

**Path vector** (BGP) advertises the full list of autonomous systems (AS path) to each destination, which prevents loops between organisations.

### 10.4 Main routing protocols

| Protocol | Type | Algorithm | Metric | Transport | Admin distance | Notes |
|---|---|---|---|---|---|---|
| **RIP** (v1/v2) | Distance vector, IGP | Bellman-Ford | **Hop count** (max 15) | UDP 520 | 120 | RIPv1 classful/broadcast; RIPv2 classless/multicast 224.0.0.9 |
| **OSPF** | Link state, IGP | Dijkstra | **Cost** (based on bandwidth) | IP protocol 89 | 110 | Areas, Area 0 = backbone; open standard |
| **EIGRP** | Advanced distance vector (hybrid), IGP | DUAL | Bandwidth + delay | IP protocol 88 | 90 (internal) | Cisco (now partly open) |
| **IS-IS** | Link state, IGP | Dijkstra | Cost | Runs directly on Layer 2 | 115 | ISP backbones |
| **BGP** | **Path vector, EGP** | Best-path selection | AS path and attributes | **TCP 179** | 20 (eBGP) / 200 (iBGP) | **The routing protocol of the Internet** |

- **IGP (Interior Gateway Protocol):** routing **within** one autonomous system (RIP, OSPF, EIGRP).
- **EGP (Exterior Gateway Protocol):** routing **between** autonomous systems (BGP).
- **Autonomous System (AS):** networks under one administration, identified by an AS number (ASN).

### 10.5 Administrative distance (AD)

When a router learns the same destination from different sources, it trusts the one with the **lowest AD**.

| Source | AD |
|---|---|
| Directly connected | 0 |
| Static route | 1 |
| eBGP | 20 |
| EIGRP (internal) | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| iBGP | 200 |
| Unknown / unreachable | 255 |

📝 Order of decision: **longest prefix** first, then **lowest AD**, then **lowest metric**.

---

## 🟠 11. Switching, VLAN and STP

### 11.1 How a switch works

A switch keeps a **MAC address table** (CAM table) that maps MAC addresses to ports.
1. **Learning:** when a frame arrives, the switch records its **source MAC** and the incoming port.
2. **Forwarding/filtering:** it looks up the **destination MAC**. If known, it sends the frame **only to that port**.
3. **Flooding:** if the destination is unknown, or it is a broadcast/multicast, it sends the frame out of **all ports except the incoming one**.
4. **Ageing:** entries not used for a while (default 300 s) are removed.

**Switching methods:**

| Method | How | Speed | Errors |
|---|---|---|---|
| **Store-and-forward** | Receives the whole frame, checks the CRC, then forwards | Slowest | Drops bad frames |
| **Cut-through** | Forwards after reading the destination MAC (first 6 bytes) | Fastest | Forwards bad frames |
| **Fragment-free** | Forwards after the first **64 bytes** (where collisions show up) | Middle | Filters collision fragments |

### 11.2 VLAN (Virtual LAN)

A **VLAN** logically divides one physical switch (or many switches) into separate **broadcast domains**, regardless of physical location. For example, a bank can put Accounts, HR and ATM-monitoring PCs into different VLANs on the same switches.

**Benefits:** smaller broadcast domains (better performance), **security** (departments isolated), flexibility (move users without re-cabling), and easier management.

- **Access port:** belongs to one VLAN; connects end devices.
- **Trunk port:** carries **many VLANs** between switches; frames get a VLAN tag.
- **IEEE 802.1Q** inserts a **4-byte tag** containing a **12-bit VLAN ID** (1–4094). The **native VLAN** is sent untagged.
- **Inter-VLAN routing:** VLANs cannot talk directly; traffic between them needs a **router** ("router-on-a-stick" with sub-interfaces) or a **Layer-3 switch** (SVIs).
- **VLAN hopping** attacks are prevented by disabling unused ports and not using VLAN 1 as the native VLAN.

### 11.3 STP (Spanning Tree Protocol)

Redundant links between switches improve reliability but create **Layer-2 loops**, causing **broadcast storms**, duplicate frames and unstable MAC tables (Ethernet frames have no TTL). **STP (IEEE 802.1D)** prevents loops by **logically blocking** redundant ports, leaving a loop-free tree, and reactivating them if an active link fails.

**Steps:** elect a **root bridge** (lowest Bridge ID = priority + MAC) → each other switch picks a **root port** (lowest cost path to root) → each segment gets a **designated port** → all remaining ports are **blocked**.\
**Port states (802.1D):** blocking → listening → learning → forwarding (disabled is separate). Convergence takes 30–50 s; **RSTP (802.1w)** converges in a few seconds.

---

## 🟠 12. Ethernet and wireless LAN

### 12.1 Ethernet (IEEE 802.3)

Ethernet is the dominant wired LAN technology.

- **MAC address:** **48 bits** (6 bytes), written in hex (e.g. 00:1A:2B:3C:4D:5E). The first 24 bits are the **OUI** (manufacturer); the last 24 bits identify the card. FF:FF:FF:FF:FF:FF = broadcast.
- **Frame:** Preamble (7 B) + SFD (1 B) + Destination MAC (6) + Source MAC (6) + Type/Length (2) + **Data (46–1500)** + **FCS/CRC (4)**. Frame size 64–1518 bytes; **MTU = 1500 bytes**.
- **CSMA/CD (Carrier Sense Multiple Access with Collision Detection):** listen before sending; if the medium is free, send; if a collision is detected, send a jam signal, wait a random **backoff** time (binary exponential backoff), and retry. Used in **half-duplex** (hub) Ethernet only; modern full-duplex switched Ethernet has no collisions.

| Standard | Speed | Medium | Max length |
|---|---|---|---|
| 10BASE-T | 10 Mbps | Cat3 twisted pair | 100 m |
| 100BASE-TX (Fast Ethernet) | 100 Mbps | Cat5 | 100 m |
| 1000BASE-T (Gigabit) | 1 Gbps | Cat5e/Cat6 | 100 m |
| 10GBASE-T | 10 Gbps | Cat6a | 100 m |
| 1000BASE-SX/LX | 1 Gbps | Multimode / single-mode fibre | ~550 m / 5 km+ |

📝 In "10BASE-T", **10** = speed in Mbps, **BASE** = baseband, **T** = twisted pair. Twisted-pair Ethernet segments are limited to **100 m**.

### 12.2 Wireless LAN (IEEE 802.11, Wi-Fi)

| Standard | Wi-Fi name | Band | Max speed (theoretical) |
|---|---|---|---|
| 802.11b | | 2.4 GHz | 11 Mbps |
| 802.11a | | 5 GHz | 54 Mbps |
| 802.11g | | 2.4 GHz | 54 Mbps |
| **802.11n** | **Wi-Fi 4** | 2.4 / 5 GHz | 600 Mbps (MIMO) |
| **802.11ac** | **Wi-Fi 5** | 5 GHz | ~3.5–6.9 Gbps |
| **802.11ax** | **Wi-Fi 6 / 6E** | 2.4 / 5 / 6 GHz | ~9.6 Gbps (OFDMA) |
| 802.11be | Wi-Fi 7 | 2.4 / 5 / 6 GHz | ~46 Gbps |

- **CSMA/CA (Collision Avoidance):** wireless devices cannot detect collisions while sending, so they **avoid** them: wait for the channel to be idle, wait a random backoff, optionally use **RTS/CTS** (Request To Send / Clear To Send), and expect an **ACK** for each frame.
- **Hidden terminal problem:** two stations cannot hear each other but both reach the access point, so their frames collide there. **RTS/CTS** solves it.
- **SSID** = network name. **BSS** = one AP with its clients; **ESS** = several APs with the same SSID (roaming). **Ad hoc** = devices connect directly without an AP.

**Wi-Fi security:**

| Protocol | Encryption | Status |
|---|---|---|
| WEP | RC4 | Broken: never use |
| WPA | TKIP (RC4) | Weak, deprecated |
| **WPA2** | **AES-CCMP** | Widely used |
| **WPA3** | AES with **SAE** (protects against offline password guessing) | Current, strongest |

**Personal** mode uses a pre-shared key (password); **Enterprise** mode uses **802.1X** with a RADIUS server (individual logins), which banks should use.

---

## 🟠 13. Network security basics

This section links networking to security; details are in `06_Security_Notes`.

- **Firewall:** controls traffic between networks using rules (allow/deny by IP, port, protocol, application). Types: **packet-filtering** (stateless, Layer 3/4), **stateful inspection** (tracks connections), **proxy/application-level** (Layer 7), **next-generation firewall** (adds IPS and application awareness).
- **IDS vs IPS:** an IDS **detects** suspicious traffic and alerts (passive, copy of traffic); an IPS sits **inline** and **blocks** it.
- **DMZ (demilitarised zone):** a separate network segment for public-facing servers (web, mail, DNS) so the internal LAN stays protected if they are compromised.
- **VPN (Virtual Private Network):** an encrypted tunnel over a public network. **Site-to-site** VPN connects branch offices; **remote-access** VPN connects individual users. Technologies: **IPsec** (Layer 3; AH for integrity/authentication, ESP for encryption), **SSL/TLS VPN** (through a browser or client).
- **NAC and 802.1X:** only authenticated, compliant devices may connect to switch ports or Wi-Fi.
- **Common network attacks:** DoS/DDoS, **SYN flood**, **ARP spoofing**, **DNS spoofing**, **MAC flooding** (fills the switch's MAC table so it floods traffic like a hub), IP spoofing, packet sniffing, **MITM**, rogue access points. Defences include port security, Dynamic ARP Inspection, DHCP snooping, DNSSEC, encryption and network segmentation.

---

## 🟢 14. Network commands and modern trends

### 14.1 Troubleshooting commands

| Command (Windows / Linux) | Purpose |
|---|---|
| `ipconfig` / `ifconfig`, `ip addr` | Show IP, mask, gateway; `ipconfig /all` shows MAC and DNS; `/release`, `/renew` for DHCP; `/flushdns` |
| `ping` | Test reachability (ICMP echo) |
| `tracert` / `traceroute` | Show the path (hops) to a destination |
| `nslookup`, `dig` | Query DNS |
| `netstat` (`ss` on Linux) | Show active connections and listening ports |
| `arp -a` | Show the ARP cache |
| `route print` / `ip route` | Show the routing table |
| `pathping`, `mtr` | Combined ping + traceroute statistics |

**Systematic troubleshooting:** go **bottom-up** through the OSI layers: cable and link light (L1) → IP configuration (L3: `ipconfig`) → ping the gateway → ping an external IP → test DNS (`nslookup`) → test the application.

### 14.2 Modern networking terms

- **SDN (Software-Defined Networking):** separates the **control plane** (decisions, in a central controller) from the **data plane** (forwarding, in switches). Managed by software through APIs (e.g. OpenFlow).
- **NFV (Network Functions Virtualisation):** runs firewalls, routers and load balancers as software on standard servers instead of dedicated hardware.
- **SD-WAN:** software-controlled WAN that uses several links (MPLS, broadband, 4G/5G) intelligently; popular for connecting bank branches.
- **MPLS:** forwards packets using short **labels** instead of IP lookups; used by carriers for fast, QoS-aware private WANs.
- **QoS:** prioritises delay-sensitive traffic (voice, video, payment systems) over bulk traffic.
- **Zero Trust:** "never trust, always verify": every user and device is authenticated and authorised for every access, even inside the network.

---

## ⚠️ 15. Exam traps and quick revision

### Exam traps

1. `ping` uses **ICMP**, which has **no port number** and is not TCP or UDP.
2. DNS uses **UDP 53** for normal queries but **TCP 53** for zone transfers.
3. **ARP request = broadcast**, **ARP reply = unicast**.
4. A **switch** separates collision domains; only a **router** (or VLAN) separates broadcast domains.
5. **172.32.0.0 is not private**: the private class B range ends at 172.31.255.255.
6. Class A ranges 1–126; **127** is reserved for loopback.
7. Usable hosts = 2ʰ − **2**; /30 gives only **2** usable hosts (point-to-point links).
8. In IPv6, `::` may be used **only once**, and there is **no broadcast**.
9. IPv6 header is a **fixed 40 bytes** and has **no checksum**.
10. **Only the Data Link layer adds a trailer** (FCS).
11. TCP slow start grows **exponentially**; congestion avoidance grows **linearly**.
12. BGP runs over **TCP** (179); RIP runs over **UDP** (520); OSPF runs directly over **IP** (protocol 89).
13. SMTP **sends** mail; POP3 and IMAP **retrieve** it.
14. FTP control = **21**, data = **20**; TFTP = **UDP 69**.
15. Lower **administrative distance** is more trusted; the **longest prefix** is checked before AD.

### Quick revision table

| Topic | Remember |
|---|---|
| OSI order | Physical, Data Link, Network, Transport, Session, Presentation, Application |
| PDUs | Bits → Frame → Packet → Segment → Data |
| Address sizes | MAC 48 bits · IPv4 32 · IPv6 128 · Port 16 |
| Header sizes | IPv4 20–60 B · IPv6 40 B · TCP 20–60 B · UDP 8 B |
| Private IPv4 | 10/8 · 172.16/12 · 192.168/16 |
| Handshake | SYN → SYN-ACK → ACK |
| DHCP | Discover → Offer → Request → Acknowledge (UDP 67/68) |
| Mesh links | n(n − 1)/2 |
| Subnet formulas | Hosts 2ʰ − 2 · Subnets 2ˢ · Block = 256 − mask octet |
| Routing algorithms | RIP = Bellman-Ford · OSPF = Dijkstra · BGP = path vector |
