# 🌐 Computer Networking: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Networking* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: OSI, TCP/IP · TCP vs UDP · IPv4, IPv6, Subnetting, CIDR, VLSM · DNS, DHCP, NAT, ARP, ICMP · Routing, Switching, VLAN · 3-Way Handshake · HTTP/HTTPS, FTP, SMTP, POP3, IMAP · Network Security
> (Reference texts: Behrouz A. Forouzan *Data Communications and Networking*; Kurose & Ross *Computer Networking: A Top-Down Approach*; Tanenbaum *Computer Networks*)
>
> **How to use:** Part A is the core bank carried over from the topic notes; Part B is a newer practice set. Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. Fundamentals, Topology, OSI & TCP/IP](#a1-fundamentals-topology-osi--tcpip)
  - [A2. Physical Layer: Media, Encoding, Multiplexing](#a2-physical-layer-media-encoding-multiplexing)
  - [A3. Data Link Layer: Framing, Error & Flow Control](#a3-data-link-layer-framing-error--flow-control)
  - [A4. MAC Sublayer, Ethernet, Wireless, Devices](#a4-mac-sublayer-ethernet-wireless-devices)
  - [A5. Network Layer: IPv4, Subnetting, IPv6, ARP/ICMP/NAT](#a5-network-layer-ipv4-subnetting-ipv6-arpicmpnat)
  - [A6. Routing](#a6-routing)
  - [A7. Transport Layer: TCP & UDP](#a7-transport-layer-tcp--udp)
  - [A8. Application Layer & Port Numbers](#a8-application-layer--port-numbers)
  - [A9. Network Security & Modern Networking](#a9-network-security--modern-networking)
  - [A10. Classes, Binary & Special Addresses](#a10-classes-binary--special-addresses)
  - [A11. Masks, Prefixes & Host Counts](#a11-masks-prefixes--host-counts)
  - [A12. Network, Broadcast & Valid Hosts](#a12-network-broadcast--valid-hosts)
  - [A13. Supernetting & IPv6](#a13-supernetting--ipv6)
- [Part B: Practice Set](#part-b-practice-set)
  - [B1. Network Models and Devices](#b1-network-models-and-devices)
  - [B2. Data Link, Ethernet, Wireless and VLANs](#b2-data-link-ethernet-wireless-and-vlans)
  - [B3. IPv4 and IPv6 Addressing](#b3-ipv4-and-ipv6-addressing)
  - [B4. Network Layer Protocols and Routing](#b4-network-layer-protocols-and-routing)
  - [B5. Transport Layer](#b5-transport-layer)
  - [B6. Application Layer and Services](#b6-application-layer-and-services)
  - [B7. Network Tools and Modern Networking](#b7-network-tools-and-modern-networking)
  - [B8. Previous-Exam Questions](#b8-previous-exam-questions)

---

# Part A: Core MCQs

## A1. Fundamentals, Topology, OSI & TCP/IP

**1.** ⭐ How many layers are in the OSI reference model?
- (a) 4
- (b) 5
- (c) 7
- (d) 8

<details><summary>Answer</summary>

**(c) 7:** Physical, Data Link, Network, Transport, Session, Presentation, Application.
Mnemonic (bottom → top): **"Please Do Not Throw Sausage Pizza Away"**
</details>

**2.** ⭐ Which OSI layer is responsible for **end-to-end (process-to-process)** delivery?
- (a) Network
- (b) Data Link
- (c) Transport
- (d) Session

<details><summary>Answer</summary>

**(c) Transport.** Network = host-to-host (source to destination). Data Link = hop-to-hop (node-to-node).
</details>

**3.** ⭐ Encryption, compression and translation are functions of the:
- (a) Application layer
- (b) Presentation layer
- (c) Session layer
- (d) Transport layer

<details><summary>Answer</summary>

**(b) Presentation layer**
</details>

**4.** Dialog control and synchronization (checkpoints) are handled by:
- (a) Session layer
- (b) Transport layer
- (c) Presentation layer
- (d) Network layer

<details><summary>Answer</summary>

**(a) Session layer**
</details>

**5.** ⭐ The PDU (Protocol Data Unit) at the **Data Link** layer is called a:
- (a) Bit
- (b) Packet
- (c) Frame
- (d) Segment

<details><summary>Answer</summary>

**(c) Frame.** Physical = bits, Network = packet/datagram, Transport = segment (TCP) / user datagram (UDP), Application = message.
</details>

**6.** Which address is used at the Transport layer?
- (a) MAC address
- (b) IP address
- (c) Port address
- (d) URL

<details><summary>Answer</summary>

**(c) Port address.** Data Link uses the physical (MAC) address. Network uses the logical (IP) address.
</details>

**7.** ⭐ In a **full mesh** topology with *n* devices, the number of links is:
- (a) n
- (b) n − 1
- (c) n(n − 1)/2
- (d) n²

<details><summary>Answer</summary>

**(c) n(n − 1)/2.** Each device needs **n − 1** I/O ports. Example: 10 devices need 45 links.
</details>

**8.** In which topology does failure of the **central device** bring down the whole network?
- (a) Mesh
- (b) Star
- (c) Ring
- (d) Bus

<details><summary>Answer</summary>

**(b) Star.** In a bus, a backbone cable break brings down the network.
</details>

**9.** Walkie-talkie communication is an example of:
- (a) Simplex
- (b) Half-duplex
- (c) Full-duplex
- (d) Multiplex

<details><summary>Answer</summary>

**(b) Half-duplex.** Keyboard/monitor and TV broadcast are simplex. Telephone is full-duplex.
</details>

**10.** A network covering a city is a:
- (a) PAN
- (b) LAN
- (c) MAN
- (d) WAN

<details><summary>Answer</summary>

**(c) MAN**
</details>

**11.** ⭐ The TCP/IP (Internet) model's layer that corresponds to the OSI Session + Presentation + Application layers is:
- (a) Transport
- (b) Application
- (c) Internet
- (d) Network Access

<details><summary>Answer</summary>

**(b) Application**
</details>

**12.** Which switching technique **reserves a dedicated path** before data transfer?
- (a) Packet switching
- (b) Message switching
- (c) Circuit switching
- (d) Cell switching

<details><summary>Answer</summary>

**(c) Circuit switching** (e.g., traditional telephone network)
</details>

**13.** The Internet uses which switching technique?
- (a) Circuit switching
- (b) Datagram packet switching
- (c) Message switching
- (d) Virtual circuit only

<details><summary>Answer</summary>

**(b) Datagram packet switching.** Virtual-circuit packet switching is used by ATM, Frame Relay and MPLS.
</details>

---

## A2. Physical Layer: Media, Encoding, Multiplexing

**14.** ⭐ Which transmission medium is **immune to electromagnetic interference**?
- (a) Twisted pair
- (b) Coaxial cable
- (c) Optical fiber
- (d) Microwave

<details><summary>Answer</summary>

**(c) Optical fiber.** It works by **total internal reflection** and carries light, not electricity.
</details>

**15.** Why are the wires in twisted-pair cable twisted?
- (a) To increase speed
- (b) To reduce crosstalk / electromagnetic interference
- (c) To make it flexible
- (d) To save cost

<details><summary>Answer</summary>

**(b)** Twisting cancels induced noise (crosstalk).
</details>

**16.** The connector commonly used with UTP Ethernet cable is:
- (a) BNC
- (b) RJ-11
- (c) RJ-45
- (d) ST

<details><summary>Answer</summary>

**(c) RJ-45.** RJ-11 is for telephone lines. BNC is for coaxial cable. ST/SC/LC are fiber connectors.
</details>

**17.** ⭐ To connect two **similar** devices (PC to PC, switch to switch) directly without auto-MDIX, you use a:
- (a) Straight-through cable
- (b) Crossover cable
- (c) Rollover cable
- (d) Coaxial cable

<details><summary>Answer</summary>

**(b) Crossover.** Straight-through connects dissimilar devices (PC to switch). Rollover is the console cable for a router or switch.
</details>

**18.** ⭐ The **Nyquist** formula gives the maximum bit rate of a:
- (a) Noisy channel
- (b) Noiseless channel
- (c) Wireless channel
- (d) Optical channel

<details><summary>Answer</summary>

**(b) Noiseless channel:** BitRate = **2 × B × log₂L**. For a noisy channel use **Shannon:** C = **B × log₂(1 + SNR)**.
</details>

**19.** 🧮 A noiseless channel with bandwidth 3000 Hz transmits a signal with 2 levels. Maximum bit rate?
- (a) 3000 bps
- (b) 6000 bps
- (c) 12000 bps
- (d) 1500 bps

<details><summary>Answer</summary>

**(b) 6000 bps:** 2 × 3000 × log₂2 = 6000.
</details>

**20.** 🧮 SNR = 10,000. What is SNR in dB?
- (a) 10 dB
- (b) 20 dB
- (c) 40 dB
- (d) 100 dB

<details><summary>Answer</summary>

**(c) 40 dB:** SNR_dB = 10 log₁₀(10⁴) = 40.
</details>

**21.** ⭐ In **Manchester encoding**, a transition occurs:
- (a) Only at the start of a bit
- (b) In the middle of every bit
- (c) Only for bit 1
- (d) Never

<details><summary>Answer</summary>

**(b) In the middle of every bit.** This makes it self-clocking. The baud rate is **twice** the bit rate. It is used in classic 10 Mbps Ethernet. Differential Manchester was used in Token Ring.
</details>

**22.** Which modulation technique varies **both amplitude and phase**?
- (a) ASK
- (b) FSK
- (c) PSK
- (d) QAM

<details><summary>Answer</summary>

**(d) QAM (Quadrature Amplitude Modulation)**
</details>

**23.** ⭐ The multiplexing technique used in **optical fiber** is:
- (a) FDM
- (b) TDM
- (c) WDM
- (d) CDM

<details><summary>Answer</summary>

**(c) WDM (Wavelength Division Multiplexing).** It is conceptually FDM for light.
</details>

**24.** Converting digital data to an analog signal is done by a:
- (a) Router
- (b) Modem
- (c) Repeater
- (d) Hub

<details><summary>Answer</summary>

**(b) Modem (MOdulator–DEModulator)**
</details>

**25.** Attenuation means:
- (a) Loss of signal strength over distance
- (b) Change of signal shape
- (c) Addition of unwanted signal
- (d) Delay of signal

<details><summary>Answer</summary>

**(a).** Distortion is a change of shape. Noise is an unwanted signal. Attenuation is fixed using repeaters or amplifiers.
</details>

---

## A3. Data Link Layer: Framing, Error & Flow Control

**26.** ⭐ The two sublayers of the Data Link layer (IEEE 802) are:
- (a) LLC and MAC
- (b) TCP and IP
- (c) PPP and HDLC
- (d) ARP and RARP

<details><summary>Answer</summary>

**(a) LLC (Logical Link Control, 802.2) and MAC (Media Access Control)**
</details>

**27.** ⭐ In HDLC bit stuffing, a 0 is inserted after:
- (a) Four consecutive 1's
- (b) Five consecutive 1's
- (c) Six consecutive 1's
- (d) Eight consecutive 1's

<details><summary>Answer</summary>

**(b) Five consecutive 1's.** This stops the data from looking like the flag **01111110**.
</details>

**28.** ⭐ Simple (single) parity check can detect:
- (a) All errors
- (b) All burst errors
- (c) Only an odd number of bit errors
- (d) Only an even number of errors

<details><summary>Answer</summary>

**(c) Odd number of errors.** It cannot detect 2, 4, … bit errors.
</details>

**29.** ⭐ To **detect** up to *d* errors, the minimum Hamming distance must be:
- (a) d
- (b) d + 1
- (c) 2d
- (d) 2d + 1

<details><summary>Answer</summary>

**(b) d + 1.** To **correct** t errors, d_min = **2t + 1**.
</details>

**30.** The Hamming distance between 10101 and 11110 is:
- (a) 1
- (b) 2
- (c) 3
- (d) 4

<details><summary>Answer</summary>

**(c) 3:** 10101 XOR 11110 = 01011, which has three 1's.
</details>

**31.** ⭐ Number of redundant bits *r* needed for *m* data bits in a Hamming code satisfies:
- (a) 2ʳ ≥ m + r + 1
- (b) 2ʳ ≥ m
- (c) r = m/2
- (d) 2ᵐ ≥ r

<details><summary>Answer</summary>

**(a) 2ʳ ≥ m + r + 1.** For m = 4, r = 3 (Hamming 7,4). For m = 7, r = 4.
</details>

**32.** ⭐ CRC (Cyclic Redundancy Check) is based on:
- (a) Addition
- (b) Binary (modulo-2) division
- (c) Multiplication
- (d) Parity

<details><summary>Answer</summary>

**(b) Modulo-2 (XOR) division.** A generator of degree r appends **r** check bits.
</details>

**33.** The error detection method used by IP, TCP and UDP headers is:
- (a) CRC
- (b) Parity
- (c) Checksum (one's complement)
- (d) Hamming code

<details><summary>Answer</summary>

**(c) Internet checksum.** Ethernet uses **CRC-32**.
</details>

**34.** ⭐ In **Go-Back-N ARQ** with *m*-bit sequence numbers, the maximum sender window size is:
- (a) 2ᵐ
- (b) 2ᵐ − 1
- (c) 2ᵐ⁻¹
- (d) m

<details><summary>Answer</summary>

**(b) 2ᵐ − 1.** For **Selective Repeat** it is **2ᵐ⁻¹** (sender = receiver window). For Stop-and-Wait, window = 1 and m = 1.
</details>

**35.** In **Go-Back-N**, the receiver window size is:
- (a) 1
- (b) 2ᵐ − 1
- (c) 2ᵐ⁻¹
- (d) Same as sender

<details><summary>Answer</summary>

**(a) 1.** The receiver accepts frames only in order. Out-of-order frames are discarded.
</details>

**36.** Which ARQ retransmits **only the damaged/lost frame**?
- (a) Stop-and-Wait
- (b) Go-Back-N
- (c) Selective Repeat
- (d) None

<details><summary>Answer</summary>

**(c) Selective Repeat.** It needs buffering at the receiver.
</details>

**37.** PPP (Point-to-Point Protocol) uses which protocols for link setup and authentication?
- (a) LCP, PAP/CHAP
- (b) ARP, RARP
- (c) TCP, UDP
- (d) OSPF, BGP

<details><summary>Answer</summary>

**(a) LCP** (Link Control Protocol), **PAP/CHAP** for authentication, and **NCP** (e.g., IPCP) for network-layer setup.
</details>

---

## A4. MAC Sublayer, Ethernet, Wireless, Devices

**38.** ⭐ Maximum throughput of **Pure ALOHA** is:
- (a) 18.4%
- (b) 36.8%
- (c) 50%
- (d) 100%

<details><summary>Answer</summary>

**(a) 18.4%** (= 1/2e, at G = 0.5). **Slotted ALOHA** reaches **36.8%** (= 1/e, at G = 1).
</details>

**39.** ⭐ Classic wired Ethernet (IEEE 802.3) uses:
- (a) CSMA/CA
- (b) CSMA/CD
- (c) Token passing
- (d) Polling

<details><summary>Answer</summary>

**(b) CSMA/CD** (Collision **Detection**). Wi-Fi (802.11) uses **CSMA/CA** (Collision **Avoidance**) because wireless stations cannot detect collisions while transmitting.
</details>

**40.** ⭐ Minimum Ethernet frame size is:
- (a) 46 bytes
- (b) 64 bytes
- (c) 512 bytes
- (d) 1518 bytes

<details><summary>Answer</summary>

**(b) 64 bytes** (512 bits). The maximum is **1518 bytes**. The payload is **46–1500 bytes** (MTU = 1500).
</details>

**41.** ⭐ A MAC address is:
- (a) 32 bits
- (b) 48 bits
- (c) 64 bits
- (d) 128 bits

<details><summary>Answer</summary>

**(b) 48 bits** (6 bytes, e.g., 00:1A:2B:3C:4D:5E). The first 24 bits are the **OUI** (manufacturer ID).
</details>

**42.** The broadcast MAC address is:
- (a) 00:00:00:00:00:00
- (b) FF:FF:FF:FF:FF:FF
- (c) 01:00:5E:00:00:00
- (d) 127.0.0.1

<details><summary>Answer</summary>

**(b) FF:FF:FF:FF:FF:FF**
</details>

**43.** ⭐ Match the IEEE standard: **802.11** is:
- (a) Ethernet
- (b) Wireless LAN (Wi-Fi)
- (c) Bluetooth
- (d) Token Ring

<details><summary>Answer</summary>

**(b) Wi-Fi.** 802.3 = Ethernet, 802.15 = WPAN/Bluetooth, 802.16 = WiMAX, 802.5 = Token Ring, 802.1Q = VLAN, 802.1D = STP, 802.2 = LLC.
</details>

**44.** The **hidden terminal problem** in wireless LAN is solved using:
- (a) CSMA/CD
- (b) RTS/CTS
- (c) ALOHA
- (d) Token passing

<details><summary>Answer</summary>

**(b) RTS/CTS** (Request To Send / Clear To Send)
</details>

**45.** ⭐ Which device works at the **Network layer**?
- (a) Hub
- (b) Switch
- (c) Router
- (d) Repeater

<details><summary>Answer</summary>

**(c) Router (L3).** Hub and repeater work at L1. Switch and bridge work at L2. A gateway can work at all layers.
</details>

**46.** ⭐ A 24-port **switch** has how many collision domains and broadcast domains (no VLANs)?
- (a) 1 and 1
- (b) 24 and 1
- (c) 24 and 24
- (d) 1 and 24

<details><summary>Answer</summary>

**(b) 24 collision domains, 1 broadcast domain.** A **hub** gives 1 and 1. A **router** separates broadcast domains (one per interface).
</details>

**47.** A switch learns MAC addresses by examining the:
- (a) Destination MAC of incoming frames
- (b) Source MAC of incoming frames
- (c) IP address
- (d) Port number

<details><summary>Answer</summary>

**(b) Source MAC.** It forwards using the destination MAC. Unknown destinations are **flooded**.
</details>

**48.** ⭐ The protocol that prevents **loops** in a switched network is:
- (a) RIP
- (b) STP (Spanning Tree Protocol)
- (c) VTP
- (d) ARP

<details><summary>Answer</summary>

**(b) STP (IEEE 802.1D).** It elects a **root bridge** and blocks redundant ports.
</details>

**49.** A **VLAN** logically divides a switch into multiple:
- (a) Collision domains
- (b) Broadcast domains
- (c) Routing tables
- (d) Subnets of MAC

<details><summary>Answer</summary>

**(b) Broadcast domains.** Inter-VLAN communication needs a router or Layer-3 switch. Trunk links carry many VLANs using **802.1Q tagging**.
</details>

**50.** Wi-Fi 6 corresponds to:
- (a) 802.11n
- (b) 802.11ac
- (c) 802.11ax
- (d) 802.11g

<details><summary>Answer</summary>

**(c) 802.11ax.** Wi-Fi 4 = 802.11n, Wi-Fi 5 = 802.11ac, Wi-Fi 6 = 802.11ax, Wi-Fi 7 = 802.11be.
</details>

---

## A5. Network Layer: IPv4, Subnetting, IPv6, ARP/ICMP/NAT

**51.** ⭐ An IPv4 address is ___ bits and an IPv6 address is ___ bits.
- (a) 32, 64
- (b) 32, 128
- (c) 64, 128
- (d) 48, 128

<details><summary>Answer</summary>

**(b) 32 and 128.** IPv6 gives 2¹²⁸ addresses.
</details>

**52.** ⭐ The IP address **172.20.5.10** belongs to which class?
- (a) A
- (b) B
- (c) C
- (d) D

<details><summary>Answer</summary>

**(b) Class B** (first octet 128–191). A = 1–126, C = 192–223, D (multicast) = 224–239, E (reserved) = 240–255. 127.x.x.x is loopback.
</details>

**53.** ⭐ Which is a **private** IP address?
- (a) 172.32.1.1
- (b) 192.169.1.1
- (c) 10.255.1.1
- (d) 11.0.0.1

<details><summary>Answer</summary>

**(c) 10.255.1.1.** Private ranges (RFC 1918): **10.0.0.0/8, 172.16.0.0/12 (172.16–172.31), 192.168.0.0/16.** Option (a) 172.32 is just outside the range.
</details>

**54.** ⭐ How many usable hosts are in a **/26** subnet?
- (a) 64
- (b) 62
- (c) 30
- (d) 126

<details><summary>Answer</summary>

**(b) 62:** 2⁽³²⁻²⁶⁾ − 2 = 64 − 2 = 62. Subtract 2 for the network and broadcast addresses.
</details>

**55.** ⭐ The subnet mask of **/27** is:
- (a) 255.255.255.192
- (b) 255.255.255.224
- (c) 255.255.255.240
- (d) 255.255.255.248

<details><summary>Answer</summary>

**(b) 255.255.255.224.** /25 = .128, /26 = .192, /27 = .224, /28 = .240, /29 = .248, /30 = .252
</details>

**56.** 🧮 What is the network address of host **192.168.10.77/28**?
- (a) 192.168.10.64
- (b) 192.168.10.72
- (c) 192.168.10.48
- (d) 192.168.10.80

<details><summary>Answer</summary>

**(a) 192.168.10.64.** The block size is 16 (64, 80, …), and 77 falls in 64–79. The broadcast address is .79.
</details>

**57.** Which subnet mask is used on **point-to-point** WAN links to save addresses?
- (a) /24
- (b) /28
- (c) /30
- (d) /32

<details><summary>Answer</summary>

**(c) /30.** It gives exactly 2 usable hosts. (/31 is also allowed by RFC 3021.)
</details>

**58.** ⭐ **APIPA** (automatic private IP, used when DHCP fails) range is:
- (a) 10.0.0.0/8
- (b) 169.254.0.0/16
- (c) 127.0.0.0/8
- (d) 192.0.2.0/24

<details><summary>Answer</summary>

**(b) 169.254.0.0/16**
</details>

**59.** ⭐ **ARP** is used to find:
- (a) IP from MAC
- (b) MAC from IP
- (c) IP from domain name
- (d) Port from IP

<details><summary>Answer</summary>

**(b) MAC from a known IP.** An ARP request is a **broadcast**. The ARP reply is **unicast**. RARP did the reverse (MAC → IP). In IPv6, ARP is replaced by **NDP**.
</details>

**60.** ⭐ The `ping` command uses which protocol?
- (a) TCP
- (b) UDP
- (c) ICMP
- (d) ARP

<details><summary>Answer</summary>

**(c) ICMP:** Echo Request (type 8) and Echo Reply (type 0). `traceroute` uses the **TTL** field with ICMP *Time Exceeded* (type 11) messages.
</details>

**61.** ⭐ The IPv4 header length is:
- (a) Fixed 20 bytes
- (b) 20 to 60 bytes
- (c) Fixed 40 bytes
- (d) 8 bytes

<details><summary>Answer</summary>

**(b) 20–60 bytes.** The **IPv6** base header is **fixed at 40 bytes**. The UDP header is 8 bytes. The TCP header is 20–60 bytes.
</details>

**62.** The **TTL** field in the IPv4 header is used to:
- (a) Measure time in seconds
- (b) Prevent packets from looping forever
- (c) Identify fragments
- (d) Indicate priority

<details><summary>Answer</summary>

**(b).** Each router decrements TTL by 1. At 0 the packet is discarded and an ICMP Time Exceeded message is sent.
</details>

**63.** The fragmentation **offset** in IPv4 is measured in units of:
- (a) 1 byte
- (b) 4 bytes
- (c) 8 bytes
- (d) 16 bytes

<details><summary>Answer</summary>

**(c) 8 bytes.** So every fragment's data size (except the last) must be a multiple of 8.
</details>

**64.** ⭐ The IPv4 header **Protocol** field values for TCP and UDP are:
- (a) 1 and 2
- (b) 6 and 17
- (c) 17 and 6
- (d) 80 and 53

<details><summary>Answer</summary>

**(b) TCP = 6, UDP = 17.** ICMP = 1, OSPF = 89.
</details>

**65.** ⭐ Which feature was **removed** from the IPv6 base header?
- (a) Source address
- (b) Hop limit
- (c) Header checksum
- (d) Flow label

<details><summary>Answer</summary>

**(c) Header checksum.** IPv6 also has **no fragmentation by routers** (only the source fragments) and **no broadcast** (it uses multicast and anycast instead).
</details>

**66.** The IPv6 loopback address is:
- (a) ::
- (b) ::1
- (c) FE80::1
- (d) FF02::1

<details><summary>Answer</summary>

**(b) ::1.** `::` = unspecified address, `FE80::/10` = link-local, `FF00::/8` = multicast, `2000::/3` = global unicast.
</details>

**67.** ⭐ The compressed form of **2001:0DB8:0000:0000:0000:FF00:0042:8329** is:
- (a) 2001:DB8::FF00:42:8329
- (b) 2001:DB8:0:0:FF00:42:8329
- (c) 2001:DB8::FF00::42:8329
- (d) 2001::DB8:FF00:42:8329

<details><summary>Answer</summary>

**(a).** Drop leading zeros in each group and replace **one** run of all-zero groups with `::`. `::` may be used only once, so (c) is invalid.
</details>

**68.** ⭐ **NAT** (Network Address Translation) is mainly used to:
- (a) Translate domain names
- (b) Let many private hosts share a public IP address
- (c) Encrypt traffic
- (d) Assign IPs automatically

<details><summary>Answer</summary>

**(b).** **PAT / NAT overload** maps many private hosts to one public IP using port numbers.
</details>

**69.** Supernetting / route summarization of **192.168.0.0/24 – 192.168.3.0/24** gives:
- (a) 192.168.0.0/22
- (b) 192.168.0.0/23
- (c) 192.168.0.0/21
- (d) 192.168.0.0/16

<details><summary>Answer</summary>

**(a) 192.168.0.0/22.** Four /24 networks = 2² blocks, so the prefix is 24 − 2 = 22.
</details>

**70.** A router forwards a packet to the route with the:
- (a) Shortest prefix
- (b) Longest prefix match
- (c) First entry
- (d) Lowest IP

<details><summary>Answer</summary>

**(b) Longest prefix match** (the most specific route)
</details>

---

## A6. Routing

**71.** ⭐ **RIP** is a ___ routing protocol and uses ___ as its metric.
- (a) Link state, bandwidth
- (b) Distance vector, hop count
- (c) Path vector, AS path
- (d) Link state, delay

<details><summary>Answer</summary>

**(b) Distance vector, hop count.** The maximum is **15 hops (16 = infinity)**. It sends updates every **30 s** and uses **UDP port 520**.
</details>

**72.** ⭐ **OSPF** uses which algorithm?
- (a) Bellman-Ford
- (b) Dijkstra (Shortest Path First)
- (c) Kruskal
- (d) Floyd-Warshall

<details><summary>Answer</summary>

**(b) Dijkstra.** OSPF is link state, uses cost (based on bandwidth), has areas with **Area 0 as the backbone**, and runs directly over IP (**protocol 89**).
</details>

**73.** ⭐ **BGP** is a:
- (a) Interior gateway protocol, distance vector
- (b) Exterior gateway protocol, path vector
- (c) Link-state IGP
- (d) Layer 2 protocol

<details><summary>Answer</summary>

**(b) EGP, path vector.** It routes between autonomous systems (the Internet backbone) and uses **TCP port 179**.
</details>

**74.** ⭐ The **count-to-infinity** problem occurs in:
- (a) Link-state routing
- (b) Distance-vector routing
- (c) Static routing
- (d) Flooding

<details><summary>Answer</summary>

**(b) Distance vector.** Fixes include **split horizon, poison reverse, hold-down timers** and a maximum hop count.
</details>

**75.** Cisco default **administrative distance** order (most to least trusted):
- (a) RIP < OSPF < Static
- (b) Connected (0) < Static (1) < EIGRP (90) < OSPF (110) < RIP (120)
- (c) OSPF < Static < Connected
- (d) All equal

<details><summary>Answer</summary>

**(b).** Lower AD = more trusted. eBGP = 20, iBGP = 200.
</details>

**76.** An **Autonomous System (AS)** is:
- (a) A single router
- (b) A group of networks and routers under one administrative authority
- (c) A wireless network
- (d) A DNS zone

<details><summary>Answer</summary>

**(b)** Routing inside an AS uses an IGP (RIP, OSPF, EIGRP). Routing between ASes uses an EGP (BGP).
</details>

---

## A7. Transport Layer: TCP & UDP

**77.** ⭐ Which is **connection-oriented and reliable**?
- (a) UDP
- (b) IP
- (c) TCP
- (d) ICMP

<details><summary>Answer</summary>

**(c) TCP**
</details>

**78.** ⭐ The TCP connection establishment uses a:
- (a) 2-way handshake
- (b) 3-way handshake (SYN, SYN+ACK, ACK)
- (c) 4-way handshake
- (d) No handshake

<details><summary>Answer</summary>

**(b) 3-way handshake.** Connection **termination** normally uses 4 segments (FIN, ACK, FIN, ACK).
</details>

**79.** ⭐ UDP is preferred over TCP for:
- (a) File transfer
- (b) Email
- (c) Live video streaming / VoIP / DNS queries / online gaming
- (d) Web browsing

<details><summary>Answer</summary>

**(c).** These are time-sensitive applications that tolerate some loss. UDP has low overhead (8-byte header) and no handshake.
</details>

**80.** TCP **flow control** is achieved using the:
- (a) Congestion window
- (b) Receiver's advertised window (rwnd)
- (c) TTL
- (d) Checksum

<details><summary>Answer</summary>

**(b) rwnd (sliding window).** **Congestion control** uses **cwnd**. The effective window = min(rwnd, cwnd).
</details>

**81.** ⭐ In TCP **slow start**, the congestion window grows:
- (a) Linearly
- (b) Exponentially (doubles every RTT)
- (c) Logarithmically
- (d) Not at all

<details><summary>Answer</summary>

**(b) Exponentially** until **ssthresh** is reached. After that, **congestion avoidance** grows it linearly (+1 MSS per RTT). This scheme is **AIMD** (Additive Increase, Multiplicative Decrease).
</details>

**82.** In TCP **Reno**, on receiving **3 duplicate ACKs**, the sender:
- (a) Sets cwnd = 1 MSS
- (b) Performs fast retransmit and fast recovery (cwnd ≈ cwnd/2)
- (c) Closes the connection
- (d) Ignores them

<details><summary>Answer</summary>

**(b).** On a **timeout**, both Tahoe and Reno set cwnd = 1 MSS and ssthresh = cwnd/2.
</details>

**83.** Which TCP flag **abruptly resets** a connection?
- (a) FIN
- (b) SYN
- (c) RST
- (d) PSH

<details><summary>Answer</summary>

**(c) RST**
</details>

**84.** The range of **well-known** port numbers is:
- (a) 0–1023
- (b) 1024–49151
- (c) 49152–65535
- (d) 0–65535

<details><summary>Answer</summary>

**(a) 0–1023.** Registered ports = 1024–49151. Dynamic/ephemeral ports = 49152–65535. A port number is 16 bits.
</details>

**85.** A **socket** is the combination of:
- (a) MAC + IP
- (b) IP address + port number
- (c) Port + protocol
- (d) URL + IP

<details><summary>Answer</summary>

**(b) IP + port.** A TCP connection is identified by the 4-tuple (src IP, src port, dst IP, dst port).
</details>

**86.** Which TCP state lasts for **2 × MSL** after active close?
- (a) CLOSE_WAIT
- (b) TIME_WAIT
- (c) SYN_SENT
- (d) LISTEN

<details><summary>Answer</summary>

**(b) TIME_WAIT**
</details>

---

## A8. Application Layer & Port Numbers

**87.** ⭐⭐ Match the port numbers (very common in BB exams):

| Protocol | Port |
|---|---|
| FTP | ? |
| SSH | ? |
| Telnet | ? |
| SMTP | ? |
| DNS | ? |
| HTTP | ? |
| HTTPS | ? |

<details><summary>Answer</summary>

| Protocol | Port | Transport |
|---|---|---|
| FTP | **20 (data), 21 (control)** | TCP |
| SSH / SFTP / SCP | **22** | TCP |
| Telnet | **23** | TCP |
| SMTP | **25** (587 submission, 465 SMTPS) | TCP |
| DNS | **53** | UDP (TCP for zone transfer) |
| DHCP | **67 server / 68 client** | UDP |
| TFTP | **69** | UDP |
| HTTP | **80** | TCP |
| POP3 | **110** (995 secure) | TCP |
| NTP | **123** | UDP |
| IMAP | **143** (993 secure) | TCP |
| SNMP | **161 / 162 (trap)** | UDP |
| BGP | **179** | TCP |
| LDAP | **389** | TCP |
| HTTPS | **443** | TCP |
| MySQL | **3306** | TCP |
| RDP | **3389** | TCP |
</details>

**88.** ⭐ **DNS** translates:
- (a) IP to MAC
- (b) Domain name to IP address
- (c) MAC to IP
- (d) Private IP to public IP

<details><summary>Answer</summary>

**(b)**
</details>

**89.** ⭐ Which DNS record maps a domain name to an **IPv6** address?
- (a) A
- (b) AAAA
- (c) MX
- (d) PTR

<details><summary>Answer</summary>

**(b) AAAA.** A = IPv4, MX = mail server, CNAME = alias, NS = name server, PTR = reverse lookup (IP → name), SOA = start of authority, TXT = text (SPF, DKIM).
</details>

**90.** ⭐ Which protocol is used to **send** email, and which to **retrieve** it?
- (a) POP3 to send, SMTP to retrieve
- (b) SMTP to send, POP3/IMAP to retrieve
- (c) HTTP to send, FTP to retrieve
- (d) IMAP for both

<details><summary>Answer</summary>

**(b)** SMTP is a **push** protocol. POP3 and IMAP are **pull** protocols. IMAP keeps mail on the server and syncs folders. POP3 usually downloads and deletes.
</details>

**91.** ⭐ **FTP** uses ___ TCP connections.
- (a) One
- (b) Two (control and data)
- (c) Three
- (d) None (it uses UDP)

<details><summary>Answer</summary>

**(b) Two.** The control connection (port 21) stays open for the whole session. A data connection (port 20 in active mode) is opened for each transfer. FTP sends control information **out-of-band**.
</details>

**92.** ⭐ **DHCP** assigns IP addresses using which message sequence?
- (a) SYN-ACK
- (b) DORA: Discover, Offer, Request, Acknowledge
- (c) Request-Reply
- (d) Hello-Update

<details><summary>Answer</summary>

**(b) DORA.** It runs over UDP 67/68. Discover is sent as a broadcast.
</details>

**93.** HTTP is a ___ protocol.
- (a) Stateful
- (b) Stateless
- (c) Connectionless at the transport layer
- (d) Layer 3

<details><summary>Answer</summary>

**(b) Stateless.** State is kept using **cookies** and sessions. HTTP runs over TCP (HTTP/3 runs over **QUIC/UDP**).
</details>

**94.** ⭐ HTTP status code **404** means:
- (a) OK
- (b) Moved Permanently
- (c) Not Found
- (d) Internal Server Error

<details><summary>Answer</summary>

**(c) Not Found.** 200 = OK, 301 = Moved Permanently, 304 = Not Modified, 400 = Bad Request, 401 = Unauthorized, 403 = Forbidden, 500 = Internal Server Error, 503 = Service Unavailable. Classes: 1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error.
</details>

**95.** Which protocol is used to **manage and monitor** network devices?
- (a) SMTP
- (b) SNMP
- (c) NTP
- (d) LDAP

<details><summary>Answer</summary>

**(b) SNMP.** Its components are the manager, agents and the MIB.
</details>

**96.** Which replaced **Telnet** because Telnet sends passwords in plain text?
- (a) FTP
- (b) SSH
- (c) HTTP
- (d) RDP

<details><summary>Answer</summary>

**(b) SSH (port 22)**
</details>

---

## A9. Network Security & Modern Networking

**97.** ⭐ A firewall that tracks the **state of connections** is a:
- (a) Packet-filter firewall
- (b) Stateful inspection firewall
- (c) Proxy firewall
- (d) Hub

<details><summary>Answer</summary>

**(b) Stateful.** A packet filter checks only headers, without state. An application gateway or proxy inspects at Layer 7. A **NGFW** adds deep packet inspection and IPS.
</details>

**98.** ⭐ **IPsec** works at which layer?
- (a) Data Link
- (b) Network
- (c) Transport
- (d) Application

<details><summary>Answer</summary>

**(b) Network.** **AH** provides integrity and authentication with no encryption. **ESP** adds encryption. It has two modes: **transport** (payload only) and **tunnel** (whole packet, used for site-to-site VPNs).
</details>

**99.** SSL/TLS operates between the:
- (a) Physical and Data Link layers
- (b) Transport and Application layers
- (c) Network and Transport layers
- (d) Data Link and Network layers

<details><summary>Answer</summary>

**(b)** It runs on top of TCP and secures HTTP (HTTPS), SMTP and other protocols.
</details>

**100.** A **DMZ** in a network is:
- (a) A zone with no computers
- (b) A separate network segment hosting public-facing servers (web, mail), isolated from the internal LAN
- (c) A wireless zone
- (d) A VLAN for printers

<details><summary>Answer</summary>

**(b)**
</details>

**101.** **SDN (Software-Defined Networking)** separates the:
- (a) Physical and data link layers
- (b) Control plane and data (forwarding) plane
- (c) LAN and WAN
- (d) TCP and UDP

<details><summary>Answer</summary>

**(b).** A centralized controller programs the switches, for example using **OpenFlow**.
</details>

**102.** Which attack floods a server with half-open TCP connections?
- (a) ARP spoofing
- (b) SYN flood (a DoS attack)
- (c) Phishing
- (d) DNS poisoning

<details><summary>Answer</summary>

**(b) SYN flood.** Mitigations include **SYN cookies**, firewalls and rate limiting.
</details>

## A10. Classes, Binary & Special Addresses

**103.** ⭐ 🧮 The binary address `11000000.10101000.00001010.00000001` in dotted decimal is:
- (a) 192.168.1.10
- (b) 192.168.10.1
- (c) 196.168.10.1
- (d) 192.164.10.1

<details><summary>Answer</summary>

**(b) 192.168.10.1:** 11000000 = 128 + 64 = 192, 10101000 = 128 + 32 + 8 = 168, 00001010 = 10, 00000001 = 1.
</details>

**104.** ⭐ The address **191.255.1.1** belongs to class:
- (a) A
- (b) B
- (c) C
- (d) D

<details><summary>Answer</summary>

**(b) Class B:** Class B is 128–191 in the first octet. The trap is to think "close to 192, so Class C". Class C starts exactly at 192.
</details>

**105.** ⭐ Which address range is **Class D** (multicast)?
- (a) 192–223
- (b) 224–239
- (c) 240–255
- (d) 128–191

<details><summary>Answer</summary>

**(b) 224–239:** first bits `1110`. Class E (`1111`) is 240–255 and is reserved/experimental.
</details>

**106.** The address **255.255.255.255** is a:
- (a) Directed broadcast
- (b) Limited broadcast
- (c) Loopback address
- (d) Multicast address

<details><summary>Answer</summary>

**(b) Limited broadcast:** it reaches every host on the *local* network only and is never forwarded by routers. A **directed** broadcast has a real network ID with all host bits 1 (e.g. 200.1.1.255 for 200.1.1.0/24) and can be routed to that remote network.
</details>

**107.** ⭐ A Windows PC shows the address **169.254.33.7**. The most likely reason is:
- (a) It is the loopback address
- (b) It received a public IP from the ISP
- (c) It could not reach a DHCP server
- (d) It is a multicast member

<details><summary>Answer</summary>

**(c) DHCP failed:** 169.254.0.0/16 is **APIPA / link-local**. The OS self-assigns it when no DHCP server answers.
</details>

**108.** Which address **cannot** be assigned to a host on network 200.1.1.0/24?
- (a) 200.1.1.1
- (b) 200.1.1.127
- (c) 200.1.1.254
- (d) 200.1.1.255

<details><summary>Answer</summary>

**(d) 200.1.1.255:** host bits all 1 = directed broadcast. 200.1.1.0 (host bits all 0) is also unusable. In a /24, .127 is an ordinary host.
</details>

**109.** Which of these is a correctly written IPv4 address?
- (a) 75.45.301.14
- (b) 221.34.7.8.20
- (c) 111.56.45.78
- (d) 11100010.23.14.67

<details><summary>Answer</summary>

**(c) 111.56.45.78:** (a) has 301 > 255; (b) has 5 octets; (d) mixes binary and decimal notation. Leading zeros such as `045` are also not allowed in dotted decimal.
</details>

**110.** ⭐ How many **usable Class A networks** exist?
- (a) 128
- (b) 127
- (c) 126
- (d) 256

<details><summary>Answer</summary>

**(c) 126:** 2⁷ = 128 values of the first octet, minus 0 (reserved, "this network") and 127 (loopback).
</details>

## A11. Masks, Prefixes & Host Counts

**111.** ⭐ The mask **255.255.255.240** in CIDR notation is:
- (a) /26
- (b) /27
- (c) /28
- (d) /29

<details><summary>Answer</summary>

**(c) /28:** 24 + 4 (240 = `11110000` has four 1s) = 28.
</details>

**112.** ⭐ 🧮 Number of **usable hosts** in a **/23** network:
- (a) 254
- (b) 510
- (c) 512
- (d) 1022

<details><summary>Answer</summary>

**(b) 510:** host bits = 32 − 23 = 9, so 2⁹ − 2 = 512 − 2 = 510. (c) 512 is the total number of *addresses*, the common trap.
</details>

**113.** ⭐ 🧮 A Class C network must be split into **at least 10 subnets** with as many hosts as possible. The mask is:
- (a) 255.255.255.224
- (b) 255.255.255.240
- (c) 255.255.255.248
- (d) 255.255.255.192

<details><summary>Answer</summary>

**(b) 255.255.255.240 (/28):** 2³ = 8 < 10, so borrow **4** bits (2⁴ = 16 ≥ 10). The 4 remaining host bits give 14 hosts per subnet.
</details>

**114.** ⭐ 🧮 Each subnet must hold **1000 hosts**. The longest prefix that works is:
- (a) /21
- (b) /22
- (c) /23
- (d) /24

<details><summary>Answer</summary>

**(b) /22:** 2¹⁰ − 2 = 1022 ≥ 1000, so 10 host bits → prefix 32 − 10 = 22. /23 gives only 510.
</details>

**115.** ⭐ The most address-efficient mask for a router-to-router **point-to-point link** (classic exam answer) is:
- (a) /24
- (b) /28
- (c) /30
- (d) /32

<details><summary>Answer</summary>

**(c) /30:** 4 addresses = network + 2 hosts + broadcast. (RFC 3021 also allows /31 on point-to-point links, but exams expect /30.) /32 is a single host route.
</details>

**116.** 🧮 Total number of **addresses** in a /20 block:
- (a) 1024
- (b) 2048
- (c) 4094
- (d) 4096

<details><summary>Answer</summary>

**(d) 4096:** 2³²⁻²⁰ = 2¹² = 4096 addresses (4094 usable hosts).
</details>

**117.** 🧮 The **wildcard mask** (used in ACLs/OSPF) of 255.255.248.0 is:
- (a) 0.0.7.255
- (b) 0.0.8.255
- (c) 0.0.3.255
- (d) 255.255.7.0

<details><summary>Answer</summary>

**(a) 0.0.7.255:** wildcard = 255.255.255.255 − mask, octet by octet: 255 − 248 = 7.
</details>

**118.** 🧮 A Class B network uses mask **255.255.255.192**. How many subnets does it create?
- (a) 64
- (b) 256
- (c) 1024
- (d) 512

<details><summary>Answer</summary>

**(c) 1024:** default /16 → new /26, so 10 bits are borrowed: 2¹⁰ = 1024 subnets, each with 2⁶ − 2 = 62 hosts.
</details>

## A12. Network, Broadcast & Valid Hosts

**119.** ⭐ 🧮 Network address of **192.168.1.130/25**:
- (a) 192.168.1.0
- (b) 192.168.1.128
- (c) 192.168.1.129
- (d) 192.168.1.130

<details><summary>Answer</summary>

**(b) 192.168.1.128:** block size 128 → subnets .0 and .128. 130 falls in .128–.255.
</details>

**120.** ⭐ 🧮 Broadcast address of **10.20.30.40/28**:
- (a) 10.20.30.47
- (b) 10.20.30.63
- (c) 10.20.30.255
- (d) 10.20.30.48

<details><summary>Answer</summary>

**(a) 10.20.30.47:** block size 16 → 32–47 contains 40. Broadcast = next network (48) − 1 = 47.
</details>

**121.** 🧮 The **last usable host** of 172.16.8.0/21 is:
- (a) 172.16.8.254
- (b) 172.16.15.255
- (c) 172.16.15.254
- (d) 172.16.16.254

<details><summary>Answer</summary>

**(c) 172.16.15.254:** /21 → mask 255.255.248.0, block 8 in the 3rd octet → 8–15. Broadcast 172.16.15.255, so the last host is .15.254.
</details>

**122.** ⭐ 🧮 Which address is a **valid host** on 192.168.10.32/27?
- (a) 192.168.10.32
- (b) 192.168.10.45
- (c) 192.168.10.63
- (d) 192.168.10.64

<details><summary>Answer</summary>

**(b) 192.168.10.45:** the subnet is .32–.63. .32 is the network address, .63 the broadcast, and .64 starts the next subnet.
</details>

**123.** 🧮 Which host is in the **same subnet** as 10.1.1.70/27 and can be assigned to a PC?
- (a) 10.1.1.60
- (b) 10.1.1.95
- (c) 10.1.1.90
- (d) 10.1.1.100

<details><summary>Answer</summary>

**(c) 10.1.1.90:** block 32 → 70 lies in .64–.95. .95 is in that subnet but is its broadcast; .60 and .100 are in other subnets.
</details>

**124.** ⭐ 🧮 A PC is configured as **192.168.1.67/26** with default gateway **192.168.1.129**. It can ping local hosts but not the Internet. Why?
- (a) /26 is not a valid mask
- (b) The gateway is in a different subnet
- (c) .67 is a broadcast address
- (d) The gateway must always be the first address

<details><summary>Answer</summary>

**(b) Gateway in a different subnet:** the PC is in .64–.127, the gateway in .128–.191. A gateway must be reachable directly on the host's own subnet. (d) is a convention, not a rule.
</details>

## A13. Supernetting & IPv6

**125.** ⭐ 🧮 The summary route for **172.16.0.0/24 through 172.16.7.0/24** is:
- (a) 172.16.0.0/16
- (b) 172.16.0.0/21
- (c) 172.16.0.0/22
- (d) 172.16.0.0/23

<details><summary>Answer</summary>

**(b) 172.16.0.0/21:** 8 contiguous /24s = 2³, so the prefix shrinks by 3: 24 − 3 = 21. The 3rd octet 0–7 shares its first 5 bits `00000`.
</details>

**126.** 🧮 The smallest single summary for 10.1.4.0/24 and 10.1.5.0/24 is:
- (a) 10.1.4.0/23
- (b) 10.1.4.0/22
- (c) 10.1.0.0/21
- (d) 10.1.5.0/23

<details><summary>Answer</summary>

**(a) 10.1.4.0/23:** 4 = `00000100`, 5 = `00000101` share 7 bits → 16 + 7 = /23. 4 is even, so .4.0 is a valid /23 start. (d) is not a valid block start (5 is odd).
</details>

**127.** ⭐ The compressed form of `2001:0db8:0000:0000:0000:0000:1428:57ab` is:
- (a) `2001:db8:0:1428:57ab`
- (b) `2001:db8::1428:57ab`
- (c) `2001:db8::0::1428:57ab`
- (d) `21:db8::1428:57ab`

<details><summary>Answer</summary>

**(b) `2001:db8::1428:57ab`:** drop leading zeros in each group (`0db8` → `db8`) and replace one run of all-zero groups with `::`. (d) wrongly drops *inner* zeros of `2001`.
</details>

**128.** ⭐ Which IPv6 address is **invalid**?
- (a) `::1`
- (b) `fe80::1`
- (c) `2001:db8::1::2`
- (d) `ff02::2`

<details><summary>Answer</summary>

**(c):** `::` can appear only **once**, otherwise the number of zero groups it stands for is ambiguous.
</details>

**129.** The IPv6 **link-local** prefix is:
- (a) `FE80::/10`
- (b) `FC00::/7`
- (c) `FF00::/8`
- (d) `2000::/3`

<details><summary>Answer</summary>

**(a) `FE80::/10`:** `FC00::/7` = unique local (like private IPv4), `FF00::/8` = multicast, `2000::/3` = global unicast.
</details>

**130.** 🧮 How many **/64** subnets fit in an IPv6 **/56** allocation?
- (a) 8
- (b) 64
- (c) 256
- (d) 65,536

<details><summary>Answer</summary>

**(c) 256:** 2⁶⁴⁻⁵⁶ = 2⁸ = 256. A /48 would give 2¹⁶ = 65,536.
</details>

---

# Part B: Practice Set

## B1. Network Models and Devices

**131.** The OSI reference model was developed by:
- (a) IEEE
- (b) ISO
- (c) IETF
- (d) ITU-T only

<details><summary>Answer</summary>

**(b) ISO:** ISO published it in 1984. TCP/IP came from DARPA research and is standardised by the IETF as RFCs.
</details>

**132.** ⭐ The correct order of encapsulation from the Application layer downward is:
- (a) Packet → Segment → Frame → Bits
- (b) Data → Segment → Packet → Frame → Bits
- (c) Frame → Packet → Segment → Data
- (d) Data → Frame → Packet → Bits

<details><summary>Answer</summary>

**(b) Data → Segment → Packet → Frame → Bits:** Transport adds a header (segment), Network adds the IP header (packet), Data Link adds header and trailer (frame), and Physical sends bits.
</details>

**133.** ⭐ A **repeater** works at which OSI layer?
- (a) Physical
- (b) Data Link
- (c) Network
- (d) Transport

<details><summary>Answer</summary>

**(a) Physical:** It only regenerates the signal. A hub is a multiport repeater (layer 1); bridges and switches are layer 2; routers are layer 3.
</details>

**134.** A **bridge** connects two LAN segments and forwards frames based on:
- (a) IP addresses
- (b) MAC addresses
- (c) Port numbers
- (d) Domain names

<details><summary>Answer</summary>

**(b) MAC addresses:** It filters traffic so that local frames stay on their own segment, which splits collision domains.
</details>

**135.** ⭐ 🧮 A router has 4 active interfaces, each on a different network. How many broadcast domains does it create?
- (a) 1
- (b) 2
- (c) 4
- (d) 8

<details><summary>Answer</summary>

**(c) 4:** Routers do not forward broadcasts, so each interface is its own broadcast domain (and collision domain).
</details>

**136.** ⭐ 🧮 A switch has 5 ports, and each port connects to a separate hub with several PCs. The number of collision domains and broadcast domains is:
- (a) 5 and 5
- (b) 5 and 1
- (c) 1 and 1
- (d) 1 and 5

<details><summary>Answer</summary>

**(b) 5 and 1:** Each switch port is one collision domain (each hub shares its own), and without VLANs a switch forms a single broadcast domain.
</details>

**137.** The three key elements of a protocol are:
- (a) Speed, cost, size
- (b) Syntax, semantics, timing
- (c) Header, trailer, payload
- (d) Client, server, peer

<details><summary>Answer</summary>

**(b) Syntax, semantics, timing:** Syntax = format; semantics = meaning of each field; timing = when and how fast to send.
</details>

**138.** A **gateway** (in the classic sense) is a device that:
- (a) Only repeats signals
- (b) Converts between different protocols or architectures, possibly working at all layers
- (c) Is the same as a hub
- (d) Only switches frames

<details><summary>Answer</summary>

**(b) Converts between different protocols or architectures, possibly working at all layers:** Today "default gateway" usually just means the router that leads off the local subnet.
</details>

**139.** A network connecting a person's phone, smartwatch and earbuds via Bluetooth is a:
- (a) LAN
- (b) PAN
- (c) MAN
- (d) WAN

<details><summary>Answer</summary>

**(b) PAN:** A PAN covers about 10 m.
</details>

**140.** In a **bus** topology:
- (a) Every node connects to a central hub
- (b) All nodes share a single backbone cable with terminators at both ends; a cable break brings the network down
- (c) Each node connects to every other node
- (d) Nodes form a closed loop

<details><summary>Answer</summary>

**(b) All nodes share a single backbone cable with terminators at both ends; a cable break brings the network down:** It is cheap and simple, but hard to troubleshoot. Early Ethernet (10Base2/10Base5) used it.
</details>

**141.** At which layer is **routing** (path selection between networks) performed?
- (a) Data Link
- (b) Network
- (c) Transport
- (d) Session

<details><summary>Answer</summary>

**(b) Network:** Network layer duties are logical addressing (IP) and routing. The Data Link layer handles hop-to-hop delivery using MAC addresses.
</details>

## B2. Data Link, Ethernet, Wireless and VLANs

**142.** ⭐ The standard Ethernet **MTU** (maximum payload) is:
- (a) 64 bytes
- (b) 1500 bytes
- (c) 1518 bytes
- (d) 9000 bytes

<details><summary>Answer</summary>

**(b) 1500 bytes:** The maximum frame is 1518 bytes (1500 + 14 header + 4 FCS). Jumbo frames (~9000 bytes) are optional.
</details>

**143.** ⭐ Wi-Fi uses ______, while classic Ethernet uses ______.
- (a) CSMA/CD; CSMA/CA
- (b) CSMA/CA; CSMA/CD
- (c) Token passing; ALOHA
- (d) TDMA; FDMA

<details><summary>Answer</summary>

**(b) CSMA/CA; CSMA/CD:** Wireless nodes cannot listen while transmitting, so they **avoid** collisions (backoff, RTS/CTS, ACKs) rather than detect them.
</details>

**144.** 🧮 The maximum throughput of **slotted ALOHA** is about:
- (a) 18.4%
- (b) 36.8%
- (c) 50%
- (d) 100%

<details><summary>Answer</summary>

**(b) 36.8%:** S = G·e⁻ᴳ, which peaks at 1/e ≈ 0.368 when G = 1. Pure ALOHA's maximum is 1/(2e) ≈ 18.4%.
</details>

**145.** The first 24 bits of a MAC address identify the:
- (a) Network
- (b) Manufacturer (OUI)
- (c) Host serial number
- (d) VLAN

<details><summary>Answer</summary>

**(b) Manufacturer (OUI):** OUI = Organisationally Unique Identifier, assigned by IEEE. The remaining 24 bits are assigned by the vendor.
</details>

**146.** An Ethernet frame begins with a 7-byte ______ followed by a 1-byte SFD.
- (a) CRC
- (b) Preamble (alternating 1s and 0s for clock synchronisation)
- (c) MAC address
- (d) Type field

<details><summary>Answer</summary>

**(b) Preamble (alternating 1s and 0s for clock synchronisation):** SFD (10101011) marks the start of the destination MAC address.
</details>

**147.** On a **full-duplex** switched Ethernet link:
- (a) Collisions occur frequently
- (b) There are no collisions, so CSMA/CD is not needed
- (c) Only one direction works at a time
- (d) Hubs are required

<details><summary>Answer</summary>

**(b) There are no collisions, so CSMA/CD is not needed:** Each direction has its own pair of wires, and the switch buffers frames.
</details>

**148.** ⭐ **IEEE 802.1Q** VLAN tagging inserts a 4-byte tag with a 12-bit VLAN ID, which allows:
- (a) 256 VLANs
- (b) 1024 VLANs
- (c) 4094 usable VLANs
- (d) 65,536 VLANs

<details><summary>Answer</summary>

**(c) 4094 usable VLANs:** 2¹² = 4096 values, with 0 and 4095 reserved.
</details>

**149.** ⭐ A switch port that carries traffic for **multiple VLANs** to another switch is a(n):
- (a) Access port
- (b) Trunk port
- (c) Console port
- (d) Mirror port

<details><summary>Answer</summary>

**(b) Trunk port:** An access port belongs to a single VLAN and connects end devices.
</details>

**150.** Hosts in different VLANs on the same switch can communicate only through:
- (a) The switch alone
- (b) A router or a Layer-3 switch (inter-VLAN routing)
- (c) A hub
- (d) A repeater

<details><summary>Answer</summary>

**(b) A router or a Layer-3 switch (inter-VLAN routing):** VLANs are separate broadcast domains, that is, separate IP subnets. "Router-on-a-stick" uses one trunk with sub-interfaces.
</details>

**151.** In STP, the **root bridge** is the switch with the:
- (a) Highest MAC address
- (b) Lowest Bridge ID (priority, default 32768, then MAC address)
- (c) Most ports
- (d) Fastest CPU

<details><summary>Answer</summary>

**(b) Lowest Bridge ID (priority, default 32768, then MAC address):** Admins usually lower the priority on the core switch so that it becomes the root. RSTP (802.1w) converges much faster.
</details>

**152.** ⭐ **IEEE 802.11ac** is marketed as:
- (a) Wi-Fi 4
- (b) Wi-Fi 5
- (c) Wi-Fi 6
- (d) Wi-Fi 7

<details><summary>Answer</summary>

**(b) Wi-Fi 5:** 802.11n = Wi-Fi 4 (2.4 and 5 GHz); 802.11ac = Wi-Fi 5 (5 GHz); 802.11ax = Wi-Fi 6/6E; 802.11be = Wi-Fi 7.
</details>

**153.** **Zigbee**, used in low-power IoT sensors, is based on:
- (a) IEEE 802.3
- (b) IEEE 802.15.4
- (c) IEEE 802.16
- (d) IEEE 802.11

<details><summary>Answer</summary>

**(b) IEEE 802.15.4:** 802.15.1 = Bluetooth; 802.16 = WiMAX.
</details>

**154.** Combining several physical links between two switches into one logical link (e.g. with LACP) is:
- (a) Spanning tree
- (b) Link aggregation (EtherChannel / 802.3ad)
- (c) VLAN trunking
- (d) Port mirroring

<details><summary>Answer</summary>

**(b) Link aggregation (EtherChannel / 802.3ad):** It provides more bandwidth and redundancy. STP treats the bundle as a single link.
</details>

**155.** A **cut-through** switch, compared with a **store-and-forward** switch:
- (a) Checks the CRC before forwarding
- (b) Starts forwarding as soon as it reads the destination MAC address, giving lower latency but no error checking
- (c) Is slower
- (d) Works at layer 3

<details><summary>Answer</summary>

**(b) Starts forwarding as soon as it reads the destination MAC address, giving lower latency but no error checking:** Store-and-forward receives the whole frame and verifies the FCS first.
</details>

**156.** **PoE (Power over Ethernet)** is used to:
- (a) Increase data rate
- (b) Supply electrical power to devices such as IP phones, access points and cameras over the Ethernet cable
- (c) Encrypt frames
- (d) Extend cable length to 1 km

<details><summary>Answer</summary>

**(b) Supply electrical power to devices such as IP phones, access points and cameras over the Ethernet cable:** Standards: 802.3af (15.4 W), 802.3at (PoE+, 30 W), 802.3bt (up to ~90 W).
</details>

## B3. IPv4 and IPv6 Addressing

**157.** ⭐ 🧮 The network and broadcast addresses for host **172.16.45.14/22** are:
- (a) 172.16.45.0 and 172.16.45.255
- (b) 172.16.44.0 and 172.16.47.255
- (c) 172.16.40.0 and 172.16.47.255
- (d) 172.16.44.0 and 172.16.45.255

<details><summary>Answer</summary>

**(b) 172.16.44.0 and 172.16.47.255:** A /22 mask is 255.255.252.0, so the block size is 4 in the third octet. 45 lies in the 44–47 block.
</details>

**158.** ⭐ 🧮 Usable hosts in a **/29** subnet:
- (a) 8
- (b) 6
- (c) 14
- (d) 4

<details><summary>Answer</summary>

**(b) 6:** 2³ − 2 = 6. A /30 gives 2 hosts; a /28 gives 14.
</details>

**159.** 🧮 The most efficient mask for a subnet that needs **500 hosts** is:
- (a) 255.255.255.0
- (b) 255.255.254.0
- (c) 255.255.252.0
- (d) 255.255.248.0

<details><summary>Answer</summary>

**(b) 255.255.254.0:** /23 gives 2⁹ − 2 = 510 hosts. A /24 (254 hosts) is too small; a /22 (1022) wastes addresses.
</details>

**160.** ⭐ 🧮 192.168.5.0/24 is divided into 8 equal subnets. The network address of the **third** subnet is:
- (a) 192.168.5.32
- (b) 192.168.5.64
- (c) 192.168.5.96
- (d) 192.168.5.48

<details><summary>Answer</summary>

**(b) 192.168.5.64:** 8 subnets need 3 more bits, giving /27 with block size 32: .0, .32, .64, …
</details>

**161.** 🧮 Which is a **valid host** address in 192.168.0.0/23?
- (a) 192.168.0.0
- (b) 192.168.0.255
- (c) 192.168.1.255
- (d) 192.168.2.1

<details><summary>Answer</summary>

**(b) 192.168.0.255:** The /23 spans 192.168.0.0–192.168.1.255. Address .0.255 sits in the middle of the range, so it is usable. 192.168.1.255 is the broadcast address.
</details>

**162.** 🧮 Which address is **not** in a private (RFC 1918) range?
- (a) 10.200.1.1
- (b) 172.31.255.1
- (c) 172.32.1.1
- (d) 192.168.100.1

<details><summary>Answer</summary>

**(c) 172.32.1.1:** The Class B private range is only 172.16.0.0–172.31.255.255.
</details>

**163.** The block **100.64.0.0/10** is reserved for:
- (a) Multicast
- (b) Carrier-grade NAT (shared address space used between ISPs and customers)
- (c) Loopback
- (d) Documentation

<details><summary>Answer</summary>

**(b) Carrier-grade NAT (shared address space used between ISPs and customers):** ISPs facing IPv4 shortage use it behind CGNAT. 127.0.0.0/8 is loopback; 192.0.2.0/24 is for documentation.
</details>

**164.** ⭐ 🧮 Using VLSM on 192.168.1.0/24 for subnets needing 100, 50 and 20 hosts, the prefixes are:
- (a) /25, /26, /27
- (b) /24, /25, /26
- (c) /26, /26, /26
- (d) /25, /25, /27

<details><summary>Answer</summary>

**(a) /25, /26, /27:** 100 hosts → /25 (126); 50 hosts → /26 (62); 20 hosts → /27 (30). Allocate the largest first.
</details>

**165.** 🧮 The first usable host of 10.10.10.64/26 is:
- (a) 10.10.10.64
- (b) 10.10.10.65
- (c) 10.10.10.1
- (d) 10.10.10.127

<details><summary>Answer</summary>

**(b) 10.10.10.65:** Network = .64, broadcast = .127, usable hosts = .65 to .126.
</details>

**166.** 🧮 The /20 mask in dotted decimal is:
- (a) 255.255.255.240
- (b) 255.255.240.0
- (c) 255.255.248.0
- (d) 255.240.0.0

<details><summary>Answer</summary>

**(b) 255.255.240.0:** 20 bits = 8 + 8 + 4; 11110000₂ = 240 in the third octet.
</details>

**167.** 🧮 How many /28 subnets can be created from one /24?
- (a) 4
- (b) 8
- (c) 16
- (d) 32

<details><summary>Answer</summary>

**(c) 16:** 2⁽²⁸⁻²⁴⁾ = 16 subnets, each with 14 hosts.
</details>

**168.** ⭐ IPv6 supports which three address types?
- (a) Unicast, broadcast, multicast
- (b) Unicast, multicast, anycast
- (c) Broadcast, anycast, multicast
- (d) Public, private, broadcast

<details><summary>Answer</summary>

**(b) Unicast, multicast, anycast:** IPv6 has **no broadcast**; multicast (e.g. ff02::1 for all nodes) replaces it.
</details>

**169.** The IPv6 **global unicast** address space currently allocated is:
- (a) fe80::/10
- (b) 2000::/3
- (c) ff00::/8
- (d) fc00::/7

<details><summary>Answer</summary>

**(b) 2000::/3:** fe80::/10 = link-local; ff00::/8 = multicast; fc00::/7 = unique local (similar to private IPv4).
</details>

**170.** ⭐ The fixed size of the IPv6 base header is:
- (a) 20 bytes
- (b) 32 bytes
- (c) 40 bytes
- (d) 60 bytes

<details><summary>Answer</summary>

**(c) 40 bytes:** IPv4's header is 20–60 bytes. IPv6 moves options into extension headers and drops the header checksum.
</details>

**171.** Running IPv4 and IPv6 side by side on the same devices is the transition method called:
- (a) Tunnelling
- (b) Dual stack
- (c) NAT64
- (d) Anycast

<details><summary>Answer</summary>

**(b) Dual stack:** Tunnelling (e.g. 6to4) carries IPv6 inside IPv4; NAT64 translates between the two.
</details>

**172.** **SLAAC** in IPv6 allows a host to:
- (a) Get an address only from DHCPv6
- (b) Configure its own global address from the router's advertised prefix and its own interface ID
- (c) Disable IPv6
- (d) Translate to IPv4

<details><summary>Answer</summary>

**(b) Configure its own global address from the router's advertised prefix and its own interface ID:** SLAAC = Stateless Address Autoconfiguration, using Router Advertisements (ICMPv6). EUI-64 can build the interface ID from the MAC by inserting FFFE.
</details>

## B4. Network Layer Protocols and Routing

**173.** ⭐ `traceroute`/`tracert` discovers the path by:
- (a) Sending DNS queries
- (b) Sending packets with increasing TTL and collecting the ICMP "Time Exceeded" messages from each router
- (c) Using ARP
- (d) Reading routing tables directly

<details><summary>Answer</summary>

**(b) Sending packets with increasing TTL and collecting the ICMP "Time Exceeded" messages from each router:** ICMP types: 0 = echo reply, 3 = destination unreachable, 8 = echo request, 11 = time exceeded.
</details>

**174.** 🧮 A packet leaves the source with TTL = 64 and passes through 10 routers. Its TTL on arrival is:
- (a) 64
- (b) 54
- (c) 74
- (d) 10

<details><summary>Answer</summary>

**(b) 54:** Each router decrements the TTL by 1. At 0 the packet is dropped, which prevents endless loops.
</details>

**175.** ⭐ The **default route** in IPv4 is written as:
- (a) 127.0.0.1/32
- (b) 0.0.0.0/0
- (c) 255.255.255.255/32
- (d) 192.168.0.1/24

<details><summary>Answer</summary>

**(b) 0.0.0.0/0:** It matches every destination with the shortest possible prefix, so it is used only when no more specific route exists.
</details>

**176.** ⭐ In **link-state** routing (OSPF, IS-IS), each router:
- (a) Shares its whole routing table with neighbours periodically
- (b) Floods link-state advertisements, so every router builds a full topology map and runs Dijkstra
- (c) Uses hop count only
- (d) Never converges

<details><summary>Answer</summary>

**(b) Floods link-state advertisements, so every router builds a full topology map and runs Dijkstra:** Distance-vector protocols (RIP) share distance tables with neighbours and are prone to count-to-infinity.
</details>

**177.** RIP considers a destination **unreachable** at a hop count of:
- (a) 15
- (b) 16
- (c) 255
- (d) 100

<details><summary>Answer</summary>

**(b) 16:** The maximum usable hop count is 15, so RIP suits only small networks. RIPv1/v2 send updates every 30 seconds.
</details>

**178.** 🧮 With an OSPF reference bandwidth of 100 Mbps, the cost of a 10 Mbps link is:
- (a) 1
- (b) 10
- (c) 100
- (d) 1000

<details><summary>Answer</summary>

**(b) 10:** Cost = reference bandwidth / interface bandwidth = 100/10. All links of 100 Mbps or faster get cost 1 unless the reference is raised.
</details>

**179.** The OSPF backbone area that all other areas must connect to is:
- (a) Area 1
- (b) Area 0
- (c) Area 255
- (d) Area 100

<details><summary>Answer</summary>

**(b) Area 0:** The hierarchy limits LSA flooding and the size of each router's SPF calculation.
</details>

**180.** **EIGRP** is best described as:
- (a) A pure link-state protocol
- (b) An advanced distance-vector (hybrid) protocol using the DUAL algorithm, originally Cisco-proprietary
- (c) An EGP
- (d) A layer-2 protocol

<details><summary>Answer</summary>

**(b) An advanced distance-vector (hybrid) protocol using the DUAL algorithm, originally Cisco-proprietary:** Its default administrative distance is 90 (internal). OSPF's is 110, RIP's is 120, eBGP's is 20.
</details>

**181.** ⭐ BGP runs over:
- (a) UDP port 520
- (b) TCP port 179
- (c) IP protocol 89
- (d) ICMP

<details><summary>Answer</summary>

**(b) TCP port 179:** RIP uses UDP 520; OSPF runs directly on IP (protocol 89). BGP is a path-vector protocol between autonomous systems.
</details>

**182.** The **split horizon** rule in distance-vector routing says:
- (a) Never send updates
- (b) Do not advertise a route back out of the interface on which it was learned
- (c) Split the network into two halves
- (d) Use two routing tables

<details><summary>Answer</summary>

**(b) Do not advertise a route back out of the interface on which it was learned:** It prevents simple two-node routing loops. Poison reverse instead advertises such routes with an infinite metric.
</details>

**183.** ⭐ 🧮 A router has routes 10.0.0.0/8, 10.1.0.0/16 and 10.1.1.0/24. A packet for **10.1.1.5** uses:
- (a) 10.0.0.0/8
- (b) 10.1.0.0/16
- (c) 10.1.1.0/24
- (d) The default route

<details><summary>Answer</summary>

**(c) 10.1.1.0/24:** Longest prefix match: the most specific route that matches wins.
</details>

**184.** Hosts join multicast groups by telling the local router through:
- (a) ICMP echo
- (b) IGMP
- (c) ARP
- (d) DHCP

<details><summary>Answer</summary>

**(b) IGMP:** IPv6 uses MLD for the same job. PIM is the multicast routing protocol between routers.
</details>

**185.** **MPLS**, used for bank branch WANs and carrier VPNs, forwards packets based on:
- (a) Destination MAC addresses
- (b) Short labels rather than full IP lookups at each hop
- (c) Port numbers
- (d) DNS names

<details><summary>Answer</summary>

**(b) Short labels rather than full IP lookups at each hop:** It supports traffic engineering, QoS and layer-3 VPNs (MPLS-VPN).
</details>

**186.** **PAT (NAT overload)** allows:
- (a) One public IP per private host only
- (b) Many private hosts to share one public IP, distinguished by port numbers
- (c) Translating MAC addresses
- (d) IPv6-only communication

<details><summary>Answer</summary>

**(b) Many private hosts to share one public IP, distinguished by port numbers:** Static NAT is a fixed one-to-one mapping (e.g. for a published server); dynamic NAT maps hosts to a pool of public addresses.
</details>

**187.** In IPv6, packet **fragmentation** is performed by:
- (a) Every router on the path
- (b) Only the source host (routers never fragment)
- (c) The destination only
- (d) The switch

<details><summary>Answer</summary>

**(b) Only the source host (routers never fragment):** Sources use Path MTU Discovery (ICMPv6 "Packet Too Big") to find the right size. In IPv4, routers may fragment.
</details>

**188.** A **DHCP relay agent** is needed when:
- (a) Hosts use static IPs
- (b) The DHCP server is on a different subnet from the clients (DHCP Discover is a broadcast that routers do not forward)
- (c) DNS fails
- (d) IPv6 is used

<details><summary>Answer</summary>

**(b) The DHCP server is on a different subnet from the clients (DHCP Discover is a broadcast that routers do not forward):** On Cisco routers it is configured with the `ip helper-address` command.
</details>

## B5. Transport Layer

**189.** ⭐ The minimum header sizes of TCP and UDP are:
- (a) 20 and 8 bytes
- (b) 8 and 20 bytes
- (c) 20 and 20 bytes
- (d) 40 and 8 bytes

<details><summary>Answer</summary>

**(a) 20 and 8 bytes:** UDP's 8 bytes hold source port, destination port, length and checksum, which is why it is lightweight.
</details>

**190.** ⭐ TCP connection termination normally uses:
- (a) A three-way handshake (SYN, SYN-ACK, ACK)
- (b) A four-way exchange (FIN, ACK, FIN, ACK)
- (c) A single RST
- (d) No messages

<details><summary>Answer</summary>

**(b) A four-way exchange (FIN, ACK, FIN, ACK):** Each direction is closed separately (half-close). RST aborts a connection immediately.
</details>

**191.** ⭐ 🧮 A TCP segment has sequence number 1000 and carries 500 bytes of data. The acknowledgment number the receiver sends back is:
- (a) 1000
- (b) 1001
- (c) 1500
- (d) 1501

<details><summary>Answer</summary>

**(c) 1500:** TCP numbers **bytes**: this segment covers 1000–1499, so the receiver ACKs the next byte it expects, 1500.
</details>

**192.** 🧮 The receiver advertises rwnd = 16 KB and the sender's congestion window is cwnd = 8 KB. The sender may have how much unacknowledged data in flight?
- (a) 16 KB
- (b) 8 KB
- (c) 24 KB
- (d) 4 KB

<details><summary>Answer</summary>

**(b) 8 KB:** Effective window = min(rwnd, cwnd), honouring both the receiver (flow control) and the network (congestion control).
</details>

**193.** 🧮 A connection with a 64 KB window and a 100 ms RTT can reach at most about:
- (a) 640 kbps
- (b) 5.2 Mbps
- (c) 64 Mbps
- (d) 100 Mbps

<details><summary>Answer</summary>

**(b) 5.2 Mbps:** Throughput ≤ window / RTT = 65,535 × 8 bits / 0.1 s ≈ 5.24 Mbps, whatever the link speed. The window scaling option allows larger windows.
</details>

**194.** 🧮 In TCP slow start, cwnd begins at 1 MSS and doubles each RTT. After 3 RTTs (below ssthresh), cwnd is:
- (a) 3 MSS
- (b) 4 MSS
- (c) 8 MSS
- (d) 6 MSS

<details><summary>Answer</summary>

**(c) 8 MSS:** 1 → 2 → 4 → 8. Above ssthresh, congestion avoidance grows it by 1 MSS per RTT (additive increase).
</details>

**195.** In TCP **Tahoe**, a **timeout** causes:
- (a) cwnd to halve
- (b) cwnd to reset to 1 MSS and ssthresh to drop to half the old cwnd
- (c) The connection to close
- (d) No change

<details><summary>Answer</summary>

**(b) cwnd to reset to 1 MSS and ssthresh to drop to half the old cwnd:** Reno's fast recovery (on 3 duplicate ACKs) only halves cwnd, because duplicate ACKs show the network is still delivering.
</details>

**196.** 🧮 On a standard Ethernet link (MTU 1500), the typical TCP **MSS** is:
- (a) 1500 bytes
- (b) 1480 bytes
- (c) 1460 bytes
- (d) 1518 bytes

<details><summary>Answer</summary>

**(c) 1460 bytes:** 1500 − 20 (IPv4 header) − 20 (TCP header) = 1460 bytes.
</details>

**197.** Which protocol runs over **UDP**?
- (a) HTTP/1.1
- (b) SMTP
- (c) TFTP
- (d) FTP

<details><summary>Answer</summary>

**(c) TFTP:** TFTP uses UDP 69. DNS queries, DHCP, SNMP, NTP, syslog, RTP and QUIC also use UDP.
</details>

**198.** ⭐ **QUIC**, the transport under HTTP/3:
- (a) Runs over TCP
- (b) Runs over UDP, with built-in TLS 1.3 encryption, stream multiplexing and fast connection setup
- (c) Is a layer-2 protocol
- (d) Replaces IP

<details><summary>Answer</summary>

**(b) Runs over UDP, with built-in TLS 1.3 encryption, stream multiplexing and fast connection setup:** It avoids TCP head-of-line blocking across streams and supports connection migration (e.g. Wi-Fi to 4G).
</details>

**199.** **SCTP** offers which feature that TCP lacks?
- (a) Reliability
- (b) Multi-streaming and multi-homing
- (c) Ports
- (d) Checksums

<details><summary>Answer</summary>

**(b) Multi-streaming and multi-homing:** It is used in telecom signalling (e.g. LTE S1-MME), where multi-homing gives resilience.
</details>

**200.** The **ephemeral** (dynamic/private) port range defined by IANA is:
- (a) 0–1023
- (b) 1024–49151
- (c) 49152–65535
- (d) 1–255

<details><summary>Answer</summary>

**(c) 49152–65535:** 0–1023 = well-known; 1024–49151 = registered. Clients pick an ephemeral port as their source port.
</details>

**201.** **Nagle's algorithm** in TCP:
- (a) Encrypts segments
- (b) Combines small outgoing writes into larger segments to reduce tiny-packet overhead
- (c) Controls congestion only
- (d) Opens connections faster

<details><summary>Answer</summary>

**(b) Combines small outgoing writes into larger segments to reduce tiny-packet overhead:** Interactive apps sometimes disable it (`TCP_NODELAY`) for lower latency.
</details>

## B6. Application Layer and Services

**202.** ⭐ The default port of **RDP (Remote Desktop)** is:
- (a) 22
- (b) 23
- (c) 3389
- (d) 5900

<details><summary>Answer</summary>

**(c) 3389:** 22 = SSH, 23 = Telnet, 5900 = VNC. Exposing RDP to the Internet is a common ransomware entry point.
</details>

**203.** The secure (TLS) versions of IMAP and POP3 use ports:
- (a) 143 and 110
- (b) 993 and 995
- (c) 465 and 587
- (d) 989 and 990

<details><summary>Answer</summary>

**(b) 993 and 995:** 143/110 are the plain versions. SMTP submission uses 587 (STARTTLS) or 465 (implicit TLS).
</details>

**204.** **LDAP** (used by directory services such as Active Directory) uses port:
- (a) 389 (636 for LDAPS)
- (b) 53
- (c) 161
- (d) 443

<details><summary>Answer</summary>

**(a) 389 (636 for LDAPS):** Port 161 = SNMP; 53 = DNS.
</details>

**205.** ⭐ DNS normally uses UDP port 53 for queries, but uses **TCP** port 53 for:
- (a) Nothing
- (b) Zone transfers and responses too large for UDP
- (c) Email
- (d) Reverse lookups only

<details><summary>Answer</summary>

**(b) Zone transfers and responses too large for UDP:** Zone transfers (AXFR) copy zone data from primary to secondary servers.
</details>

**206.** ⭐ The DNS record that specifies the **mail server** for a domain is:
- (a) A
- (b) CNAME
- (c) MX
- (d) PTR

<details><summary>Answer</summary>

**(c) MX:** CNAME = alias; PTR = reverse lookup (IP to name); NS = authoritative name server; TXT holds SPF/DKIM/DMARC data.
</details>

**207.** The DNS root zone is served by how many named root server identities (a.root-servers.net through m)?
- (a) 7
- (b) 13
- (c) 26
- (d) 100

<details><summary>Answer</summary>

**(b) 13:** Each of the 13 identities is replicated worldwide by anycast across hundreds of sites.
</details>

**208.** In a **recursive** DNS query:
- (a) The client contacts root, TLD and authoritative servers itself
- (b) The resolver does all the work and returns the final answer to the client
- (c) No caching is possible
- (d) Only IP addresses are returned

<details><summary>Answer</summary>

**(b) The resolver does all the work and returns the final answer to the client:** In an iterative query, each server answers with a referral to the next server.
</details>

**209.** DHCP servers and clients use UDP ports:
- (a) 53 and 54
- (b) 67 (server) and 68 (client)
- (c) 69 and 70
- (d) 80 and 443

<details><summary>Answer</summary>

**(b) 67 (server) and 68 (client):** DHCP is the successor of BOOTP and uses the same ports.
</details>

**210.** ⭐ SPF, DKIM and DMARC are used to:
- (a) Compress email
- (b) Authenticate email senders and reduce spoofing and phishing
- (c) Encrypt mailboxes
- (d) Speed up SMTP

<details><summary>Answer</summary>

**(b) Authenticate email senders and reduce spoofing and phishing:** SPF lists authorised sending servers; DKIM signs messages; DMARC sets the policy and reporting.
</details>

**211.** **MIME** extends email to support:
- (a) Routing
- (b) Non-ASCII text, attachments, images and multiple parts
- (c) Encryption by default
- (d) Spam filtering

<details><summary>Answer</summary>

**(b) Non-ASCII text, attachments, images and multiple parts:** Example: `Content-Type: multipart/mixed`. S/MIME adds signing and encryption.
</details>

**212.** **SFTP** differs from FTPS in that SFTP:
- (a) Is FTP over TLS
- (b) Is a file-transfer protocol that runs over SSH (port 22)
- (c) Uses UDP
- (d) Has no encryption

<details><summary>Answer</summary>

**(b) Is a file-transfer protocol that runs over SSH (port 22):** FTPS adds TLS to classic FTP (ports 21/990). Plain FTP sends passwords in clear text.
</details>

**213.** **NTP** (time synchronisation) uses:
- (a) TCP 123
- (b) UDP 123
- (c) UDP 161
- (d) TCP 25

<details><summary>Answer</summary>

**(b) UDP 123:** Accurate time matters for logs, Kerberos tickets, certificates and transaction timestamps.
</details>

**214.** In **SNMP**, unsolicited alerts sent from a device (agent) to the manager are called:
- (a) Gets
- (b) Traps
- (c) Sets
- (d) Walks

<details><summary>Answer</summary>

**(b) Traps:** Managers poll agents on UDP 161; traps go to UDP 162. The MIB defines the managed objects. SNMPv3 adds security.
</details>

**215.** In VoIP, call setup is done by ______ and voice media is carried by ______.
- (a) RTP; SIP
- (b) SIP; RTP
- (c) HTTP; FTP
- (d) SMTP; POP3

<details><summary>Answer</summary>

**(b) SIP; RTP:** SIP (port 5060) signals the call; RTP over UDP carries the audio.
</details>

**216.** **Syslog** is used to:
- (a) Synchronise clocks
- (b) Send log messages from devices and servers to a central collector (classically UDP 514)
- (c) Transfer files
- (d) Resolve names

<details><summary>Answer</summary>

**(b) Send log messages from devices and servers to a central collector (classically UDP 514):** A SIEM collects syslog for correlation and alerting.
</details>

## B7. Network Tools and Modern Networking

**217.** ⭐ Which command shows a Windows PC's IP address, mask, gateway and DNS servers?
- (a) `ping`
- (b) `ipconfig /all`
- (c) `tracert`
- (d) `netstat -r`

<details><summary>Answer</summary>

**(b) `ipconfig /all`:** On Linux use `ip addr` (or the older `ifconfig`). `nslookup` and `dig` query DNS; `netstat` shows connections and ports.
</details>

**218.** Successfully pinging **127.0.0.1** proves that:
- (a) The Internet connection works
- (b) The local TCP/IP stack is working
- (c) The default gateway is reachable
- (d) DNS works

<details><summary>Answer</summary>

**(b) The local TCP/IP stack is working:** Troubleshoot outward: loopback → own IP → gateway → remote IP → remote name.
</details>

**219.** ⭐ **SD-WAN** is used by organisations with many branches to:
- (a) Replace all routers with hubs
- (b) Centrally manage WAN links, steering traffic across MPLS, broadband and 4G/5G according to policy and application
- (c) Remove the need for IP
- (d) Build Wi-Fi networks

<details><summary>Answer</summary>

**(b) Centrally manage WAN links, steering traffic across MPLS, broadband and 4G/5G according to policy and application:** It cuts cost and improves resilience; branches can fail over between links automatically.
</details>

**220.** **NFV (Network Function Virtualisation)** means:
- (a) Running network functions (firewalls, load balancers, routers) as software on standard servers instead of dedicated appliances
- (b) Separating the control and data planes
- (c) Making cables virtual
- (d) Using VLANs only

<details><summary>Answer</summary>

**(a) Running network functions (firewalls, load balancers, routers) as software on standard servers instead of dedicated appliances:** SDN separates the control plane (centralised controller) from the data plane; the two are often used together.
</details>

**221.** For good-quality VoIP, the one-way delay should generally be below:
- (a) 1 ms
- (b) 150 ms
- (c) 1 second
- (d) 5 seconds

<details><summary>Answer</summary>

**(b) 150 ms:** ITU-T G.114 recommends 150 ms or less. QoS (e.g. DSCP EF marking) prioritises voice packets.
</details>

**222.** **HSRP/VRRP** provide:
- (a) Wireless roaming
- (b) Default-gateway redundancy: several routers share one virtual IP, so hosts keep their gateway if one router fails
- (c) DNS load balancing
- (d) Link encryption

<details><summary>Answer</summary>

**(b) Default-gateway redundancy: several routers share one virtual IP, so hosts keep their gateway if one router fails:** HSRP is Cisco-proprietary; VRRP is the open standard.
</details>

**223.** **MQTT**, popular for IoT, is a:
- (a) Request-response protocol over UDP
- (b) Lightweight publish/subscribe messaging protocol (usually over TCP 1883, or 8883 with TLS) using a broker
- (c) Routing protocol
- (d) File-transfer protocol

<details><summary>Answer</summary>

**(b) Lightweight publish/subscribe messaging protocol (usually over TCP 1883, or 8883 with TLS) using a broker:** CoAP is a lighter alternative over UDP for constrained devices.
</details>

## B8. Previous-Exam Questions

Questions from the **BB AD (ICT) 2025**, **BB Assistant Programmer 2023** and **49th BCS Computer Science (2025)** papers. Already in this bank: SMTP sends and POP3/IMAP retrieve email (Q90), addresses in a /20 block (Q116), the layer that performs routing (Q141), SFTP vs FTPS (Q212).

**224.** 📜 Which statement about a VLAN is **false**? *(49th BCS CS 2025)*
- (a) It logically separates Layer-2 traffic
- (b) It improves security
- (c) A VLAN tag identifies its traffic
- (d) It increases network-management complexity

<details><summary>Answer</summary>

**(d) It increases network-management complexity:** VLANs simplify management: hosts can be regrouped without rewiring. The 802.1Q tag carries the VLAN ID.
</details>

**225.** ⭐ 🧮 📜 A router sends at 1 Gbps. Ten 1,200-byte packets arrive together. The queuing delay of the **10th** packet is: *(49th BCS CS 2025)*
- (a) 96 µs
- (b) 86.4 µs
- (c) 115.2 µs
- (d) 120 µs

<details><summary>Answer</summary>

**(b) 86.4 µs:** One packet takes 1200 × 8 / 10⁹ = 9.6 µs to transmit; the 10th waits for 9 others: 9 × 9.6 = 86.4 µs.
</details>

**226.** 📜 ______ works at the network layer and connects different networks. *(49th BCS CS 2025)*
- (a) Hub
- (b) Switch
- (c) Router
- (d) Repeater

<details><summary>Answer</summary>

**(c) Router:** Routers forward packets between networks using IP addresses. Hubs/repeaters are Layer 1; switches Layer 2.
</details>

**227.** 🧮 📜 The address block 192.168.16.0/20 contains how many IP addresses? *(49th BCS CS 2025; also BB Asst. Programmer 2023)*
- (a) 1024
- (b) 4096
- (c) 2048
- (d) 65536

<details><summary>Answer</summary>

**(b) 4096:** 32 − 20 = 12 host bits → 2¹² = 4096 addresses (4094 usable hosts). The 2023 paper asked the same for 200.10.10.10/20.
</details>

**228.** 📜 Which TCP/IP layer is responsible for **port** numbers? *(49th BCS CS 2025)*
- (a) Application
- (b) Internet
- (c) Transport
- (d) Network access

<details><summary>Answer</summary>

**(c) Transport:** TCP and UDP use ports to deliver data to the right process.
</details>

**229.** 📜 Which OSI layer establishes, manages and terminates sessions between applications? *(49th BCS CS 2025)*
- (a) Transport
- (b) Network
- (c) Session
- (d) Data link

<details><summary>Answer</summary>

**(c) Session:** Layer 5 handles dialog control and synchronisation checkpoints.
</details>

**230.** 📜 The primary function of the OSI **data link** layer is: *(49th BCS CS 2025)*
- (a) Packet routing
- (b) Framing and error detection/correction on a link
- (c) End-to-end delivery
- (d) Data encryption

<details><summary>Answer</summary>

**(b) Framing and error detection/correction on a link:** It frames packets, uses MAC addresses and detects errors (CRC) hop by hop. Routing is Layer 3; end-to-end delivery is Layer 4.
</details>

**231.** 📜 UDP is a ______ protocol. *(49th BCS CS 2025)*
- (a) Connectionless
- (b) Connection-oriented
- (c) Application-layer
- (d) Network-access-layer

<details><summary>Answer</summary>

**(a) Connectionless:** UDP has no handshake, acknowledgement or ordering; TCP is connection-oriented.
</details>

**232.** ⭐ 📜 Which protocol is mainly used to transfer files **securely** over the Internet? *(BB AD ICT 2025)*
- (a) FTP
- (b) HTTP
- (c) SFTP
- (d) SMTP

<details><summary>Answer</summary>

**(c) SFTP:** SFTP runs over SSH (port 22) and encrypts both credentials and data. Plain FTP sends passwords in clear text.
</details>

**233.** ⭐ 🧮 📜 Network 192.168.3.0 needs 254 usable hosts. The prefix and mask are: *(BB AD ICT 2025)*
- (a) /24 and 255.255.255.0
- (b) /25 and 255.255.255.128
- (c) /26 and 255.255.255.192
- (d) /23 and 255.255.254.0

<details><summary>Answer</summary>

**(a) /24 and 255.255.255.0:** 2ʰ − 2 ≥ 254 → h = 8 host bits → /24 (255.255.255.0) gives exactly 254 usable hosts.
</details>

**234.** 🧮 📜 Which subnet mask suits a network of **200 hosts**? *(BB Asst. Programmer 2023)*
- (a) 255.255.0.200
- (b) 255.255.255.0
- (c) 255.0.0.0
- (d) 255.255.200.0

<details><summary>Answer</summary>

**(b) 255.255.255.0:** 200 hosts need 8 host bits (254 usable) → /24. 255.255.0.200 and 255.255.200.0 are not valid masks.
</details>

**235.** 📜 Carrying IPv6 packets inside IPv4 packets (or the reverse) to cross a network of the other version is called: *(BB Asst. Programmer 2023)*
- (a) Tunnelling
- (b) Hashing
- (c) NAT
- (d) Traversing

<details><summary>Answer</summary>

**(a) Tunnelling:** Tunnelling (6to4, Teredo) is one of the three IPv4/IPv6 transition methods, with dual stack and translation.
</details>

**236.** ⭐ 📜 An email is sent from a mail application. Which protocols work at the application and transport layers? *(BB AD ICT 2025 written)*
- (a) HTTP and UDP
- (b) SMTP and TCP
- (c) POP3 and UDP
- (d) SNMP and TCP

<details><summary>Answer</summary>

**(b) SMTP and TCP:** SMTP (port 25/587) runs over TCP. The receiver later fetches mail with POP3 or IMAP, also over TCP.
</details>
