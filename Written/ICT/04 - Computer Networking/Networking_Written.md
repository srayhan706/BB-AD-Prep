# 🌐 Computer Networks: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Standard undergraduate CSE *Data Communication & Computer Networks* course
> (Forouzan: *Data Communications and Networking*; Kurose & Ross: *Computer Networking: A Top-Down Approach*; Tanenbaum: *Computer Networks*)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/09 - Computer Networking/Networking_MCQ.md`.
>
> ⭐ = very frequently asked  |  🧮 = numerical problem (written exam favourite)  |  📜 = asked in a previous exam (source in brackets)

---

## 📑 Table of Contents

- [Part B: Written & Numerical Questions](#part-b--written--numerical-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c--last-minute-cheat-sheet)

---

# Part B: Written & Numerical Questions

> 💡 **Written exam tip:** For "differentiate" questions, use a **table with at least 5 points**. For numerical problems, **write the formula first**, then substitute values and give units.

---

### Q1. ⭐⭐⭐ Describe the OSI reference model. Compare it with the TCP/IP model.

| # | OSI Layer | Function | PDU | Protocols / Devices |
|---|---|---|---|---|
| 7 | **Application** | User interface to network services | Message/Data | HTTP, FTP, SMTP, DNS, SNMP |
| 6 | **Presentation** | Translation, encryption, compression | Data | SSL/TLS, JPEG, MPEG, ASCII |
| 5 | **Session** | Dialog control, synchronization (checkpoints) | Data | NetBIOS, RPC |
| 4 | **Transport** | Process-to-process delivery, segmentation, flow and error control | Segment | TCP, UDP |
| 3 | **Network** | Logical addressing, routing (host-to-host) | Packet | IP, ICMP, OSPF, **Router** |
| 2 | **Data Link** | Framing, physical addressing, hop-to-hop error and flow control, media access | Frame | Ethernet, PPP, **Switch, Bridge** |
| 1 | **Physical** | Transmission of raw bits, encoding, media, data rate | Bits | **Hub, Repeater**, cables |

**TCP/IP vs OSI:**

```
     OSI                  TCP/IP
 ┌──────────────┐
 │ Application  │     ┌──────────────┐
 ├──────────────┤     │              │
 │ Presentation │ ──► │ Application  │
 ├──────────────┤     │              │
 │   Session    │     └──────────────┘
 ├──────────────┤     ┌──────────────┐
 │  Transport   │ ──► │  Transport   │
 ├──────────────┤     ├──────────────┤
 │   Network    │ ──► │   Internet   │
 ├──────────────┤     ├──────────────┤
 │  Data Link   │ ──► │ Network      │
 ├──────────────┤     │ Access /     │
 │   Physical   │ ──► │ Link         │
 └──────────────┘     └──────────────┘
```

| Basis | OSI | TCP/IP |
|---|---|---|
| Layers | 7 | 4 (or 5 in the hybrid model) |
| Developed by | ISO | US DoD (ARPANET) |
| Nature | Theoretical reference model | Practical, used by the Internet |
| Approach | Model first, then protocols | Protocols first, then model |
| Network layer | Connection-oriented and connectionless | Connectionless (IP) only |
| Transport layer | Connection-oriented | Both (TCP and UDP) |
| Separation | Clear distinction between service, interface and protocol | Less clear |

---

### Q2. ⭐⭐ Differentiate between TCP and UDP.

| Basis | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (3-way handshake) | Connectionless |
| Reliability | Reliable (ACK, retransmission) | Unreliable (best-effort) |
| Ordering | In-order delivery (sequence numbers) | No ordering |
| Flow / congestion control | Yes (sliding window, cwnd) | No |
| Header size | 20–60 bytes | **8 bytes** |
| Speed | Slower (more overhead) | Faster |
| Data unit | Byte stream (segments) | Message (user datagram) |
| Broadcast / multicast | Not supported | Supported |
| Applications | HTTP, HTTPS, FTP, SMTP, SSH | DNS, DHCP, VoIP, streaming, gaming, SNMP, TFTP |

---

### Q3. ⭐⭐ Explain TCP 3-way handshake and connection termination with a diagram.

```
   Client                                   Server
     │ (CLOSED)                       (LISTEN) │
     │──── SYN, seq = x ──────────────────────►│   SYN_SENT
     │                                         │   SYN_RCVD
     │◄─── SYN + ACK, seq = y, ack = x+1 ──────│
     │──── ACK, seq = x+1, ack = y+1 ─────────►│
     │ (ESTABLISHED)               (ESTABLISHED)│
     │                                         │
     │════════════ Data transfer ══════════════│
     │                                         │
     │──── FIN, seq = u ──────────────────────►│  FIN_WAIT_1 → CLOSE_WAIT
     │◄─── ACK, ack = u+1 ─────────────────────│  FIN_WAIT_2
     │◄─── FIN, seq = w ───────────────────────│  LAST_ACK
     │──── ACK, ack = w+1 ────────────────────►│  TIME_WAIT (2·MSL) → CLOSED
```

- **SYN** consumes one sequence number (so does FIN), even though it carries no data.
- Why not 2-way? A delayed, duplicate old SYN could open a false connection. The 3rd step confirms that both sides agree on both initial sequence numbers.
- **TIME_WAIT** lasts 2·MSL. It makes sure the last ACK arrives and lets old duplicate segments die out.

---

### Q4. ⭐⭐ Explain TCP congestion control (Slow Start, Congestion Avoidance, Fast Retransmit/Recovery).

🧮 **Example:** Initial cwnd = 1 MSS, ssthresh = 8 MSS. A timeout occurs when cwnd = 12.

| RTT | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | ← timeout | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cwnd | 1 | 2 | 4 | 8 | 9 | 10 | 11 | 12 | ssthresh = 12/2 = **6** | 1 | 2 | 4 | 6 → 7 … |
| Phase | SS | SS | SS | CA | CA | CA | CA | CA | | SS | SS | SS | CA |

1. **Slow Start (SS):** cwnd starts at 1 MSS and **doubles every RTT** (exponential) until it reaches ssthresh.
2. **Congestion Avoidance (CA):** after ssthresh, cwnd grows **by 1 MSS per RTT** (additive increase).
3. **On timeout** (severe congestion): ssthresh = cwnd/2 and **cwnd = 1**, then slow start again (Tahoe and Reno).
4. **On 3 duplicate ACKs** (mild congestion, Reno): **fast retransmit** the missing segment. Then ssthresh = cwnd/2 and cwnd = ssthresh (+3), and continue in CA. This is **fast recovery**.

This behaviour is called **AIMD**: Additive Increase, Multiplicative Decrease.

---

### Q5. ⭐⭐⭐ 🧮 Subnetting: Divide 192.168.10.0/24 into 4 equal subnets.

Borrow 2 bits (2² = 4 subnets). The new prefix is **/26**, the mask is **255.255.255.192**, and the block size is **64**. Each subnet has **62** usable hosts.

| Subnet | Network ID | First Host | Last Host | Broadcast |
|---|---|---|---|---|
| 1 | 192.168.10.0 | .1 | .62 | .63 |
| 2 | 192.168.10.64 | .65 | .126 | .127 |
| 3 | 192.168.10.128 | .129 | .190 | .191 |
| 4 | 192.168.10.192 | .193 | .254 | .255 |

**Formulas:**
- Number of subnets = 2^(borrowed bits)
- Hosts per subnet = 2^(host bits) − 2
- Block size = 256 − (value of the mask's interesting octet)

---

### Q6. ⭐⭐ 🧮 Given IP **172.16.45.14/20**, find network address, broadcast address, valid host range and number of hosts.

- /20 gives mask **255.255.240.0**. The interesting octet is the 3rd, with block size 256 − 240 = **16**.
- Multiples of 16 in the 3rd octet: 0, 16, 32, **48**. 45 falls in **32–47**.

| Item | Value |
|---|---|
| Network address | **172.16.32.0** |
| Broadcast address | **172.16.47.255** |
| First host | 172.16.32.1 |
| Last host | 172.16.47.254 |
| Usable hosts | 2¹² − 2 = **4094** |

---

### Q7. ⭐⭐ 🧮 VLSM: Using 192.168.1.0/24, design subnets for LAN-A (100 hosts), LAN-B (50 hosts), LAN-C (20 hosts) and one WAN link (2 hosts).

**Rule:** allocate the **largest requirement first**.

| Network | Hosts needed | Prefix (hosts) | Network ID | Usable Range | Broadcast |
|---|---|---|---|---|---|
| LAN-A | 100 | /25 (126) | 192.168.1.0 | .1 – .126 | .127 |
| LAN-B | 50 | /26 (62) | 192.168.1.128 | .129 – .190 | .191 |
| LAN-C | 20 | /27 (30) | 192.168.1.192 | .193 – .222 | .223 |
| WAN | 2 | /30 (2) | 192.168.1.224 | .225 – .226 | .227 |

The remaining space, 192.168.1.228 – .255, is free for future use.

---

### Q8. ⭐⭐ Explain IPv4 classful addressing. Why was CIDR introduced?

| Class | First bits | 1st Octet | Default mask | Networks | Hosts / network |
|---|---|---|---|---|---|
| A | 0 | 1 – 126 | /8 | 126 (2⁷ − 2) | 16,777,214 |
| B | 10 | 128 – 191 | /16 | 16,384 | 65,534 |
| C | 110 | 192 – 223 | /24 | 2,097,152 | 254 |
| D | 1110 | 224 – 239 | — | Multicast | — |
| E | 1111 | 240 – 255 | — | Reserved / experimental | — |

**Problems with classful addressing:** wasted addresses. A company needing 300 hosts had to take a Class B (65,534 addresses). Routing tables also grew very large.

**CIDR (Classless Inter-Domain Routing):** uses any prefix length (a.b.c.d/n).
- Efficient allocation of addresses
- **Route aggregation (supernetting)** reduces routing table size
- Together with NAT and private addressing, it slowed IPv4 exhaustion

---

### Q9. ⭐⭐ Differentiate IPv4 and IPv6. What are the IPv4 → IPv6 transition methods?

| Basis | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits (~4.3 billion) | 128 bits (3.4 × 10³⁸) |
| Notation | Dotted decimal (192.168.1.1) | Hexadecimal with colons (2001:db8::1) |
| Header | 20–60 bytes, variable | 40 bytes, fixed (plus extension headers) |
| Checksum | Yes | **No** |
| Fragmentation | Sender and routers | **Sender only** (Path MTU discovery) |
| Broadcast | Yes | **No** (multicast, anycast) |
| Configuration | Manual / DHCP | **SLAAC** (auto-config) / DHCPv6 |
| Address resolution | ARP | **NDP** (ICMPv6) |
| Security | IPsec optional | IPsec designed in |
| QoS | ToS / DSCP | Traffic class + **Flow label** |

**Transition methods:**
1. **Dual stack:** devices run IPv4 and IPv6 at the same time.
2. **Tunneling:** IPv6 packets are encapsulated inside IPv4 (6to4, Teredo, ISATAP).
3. **Header translation:** NAT64 / DNS64 for IPv6-only hosts talking to IPv4-only hosts.

---

### Q10. ⭐⭐ 🧮 IP Fragmentation: A 4000-byte datagram (20-byte header) arrives at a router whose outgoing link MTU is 1500 bytes. Show the fragments.

- Data = 4000 − 20 = **3980 bytes**
- Max data per fragment = 1500 − 20 = 1480 (a multiple of 8 ✔)

| Fragment | Data bytes | Total length | Offset (data ÷ 8) | MF flag |
|---|---|---|---|---|
| 1 | 1480 | 1500 | 0 | 1 |
| 2 | 1480 | 1500 | 1480/8 = **185** | 1 |
| 3 | 3980 − 2960 = **1020** | 1040 | 2960/8 = **370** | 0 |

All fragments carry the **same Identification** number. Reassembly happens **only at the destination**.

---

### Q11. ⭐⭐ Explain ARP operation. What is ARP spoofing?

1. Host A (IP₁) wants to send to B (IP₂) on the same LAN but does not know B's MAC.
2. A checks its **ARP cache**. If B is not there, A **broadcasts** an ARP Request: "Who has IP₂? Tell IP₁" (destination MAC FF:FF:FF:FF:FF:FF).
3. Every host receives it. Only **B** replies with a **unicast** ARP Reply containing its MAC.
4. A stores the IP-to-MAC mapping in its cache (with a timeout) and sends the frame.
5. If the destination is on another network, A ARPs for the **default gateway's** MAC instead.

**ARP spoofing / poisoning:** an attacker sends fake ARP replies, linking its own MAC to the gateway's IP. This enables a **man-in-the-middle** attack. Defenses: Dynamic ARP Inspection (DAI), static ARP entries, port security.

---

### Q12. ⭐⭐ Compare Distance Vector and Link State routing. 🧮 Find shortest paths from A using Dijkstra.

| Basis | Distance Vector | Link State |
|---|---|---|
| Knowledge | Only neighbors' views ("routing by rumor") | Full topology map |
| Shares | Whole routing table, with neighbors only | Link-state advertisements (LSAs), flooded to all routers |
| Algorithm | **Bellman-Ford** | **Dijkstra** |
| Convergence | Slow; **count-to-infinity** problem | Fast |
| Resources | Less CPU and memory | More CPU and memory |
| Updates | Periodic (e.g., every 30 s) | Triggered by change |
| Examples | **RIP**, IGRP | **OSPF**, IS-IS |

Bellman-Ford equation: **Dₓ(y) = minᵥ { c(x,v) + Dᵥ(y) }**

🧮 **Dijkstra example.** Edges: A–B = 2, A–C = 5, B–C = 1, B–D = 3, C–D = 1, C–E = 4, D–E = 2

| Step | Confirmed set N' | D(B), p | D(C), p | D(D), p | D(E), p |
|---|---|---|---|---|---|
| 0 | {A} | 2, A | 5, A | ∞ | ∞ |
| 1 | {A, B} | **2, A** | 3, B | 5, B | ∞ |
| 2 | {A, B, C} | | **3, B** | 4, C | 7, C |
| 3 | {A, B, C, D} | | | **4, C** | 6, D |
| 4 | {A, B, C, D, E} | | | | **6, D** |

**Shortest paths from A:**

| Destination | Cost | Path |
|---|---|---|
| B | 2 | A → B |
| C | 3 | A → B → C |
| D | 4 | A → B → C → D |
| E | 6 | A → B → C → D → E |

---

### Q13. ⭐⭐ Explain the count-to-infinity problem and its solutions.

**Problem:** in distance-vector routing, when a link fails, routers can keep advertising stale routes to each other. Each round adds 1 to the distance, so the metric slowly counts up toward infinity. This causes **slow convergence and routing loops**.

**Example:** A — B — C. If the C–B link fails, B hears A advertising "C at distance 2" (which actually goes through B). B updates C to 3, then A updates C to 4, and so on.

**Solutions:**
1. **Define infinity as a small number.** RIP uses 16.
2. **Split horizon:** do not advertise a route back out of the interface it was learned from.
3. **Poison reverse:** advertise the route back with metric = ∞.
4. **Hold-down timers:** ignore updates about a recently failed route for some time.
5. **Triggered updates:** send an update immediately when something changes.

---

### Q14. ⭐⭐ Explain CSMA/CD and CSMA/CA. 🧮 Calculate minimum frame size.

**CSMA/CD (Ethernet 802.3):**
1. Sense the channel (carrier sense). If it is idle, transmit. If busy, wait (1-persistent).
2. While transmitting, monitor for a collision.
3. If a collision occurs: stop, send a **jam signal**, and wait a random time using **binary exponential backoff** (choose K from 0 to 2ⁿ − 1 and wait K × slot time). Retry up to 16 times.

**CSMA/CA (Wi-Fi 802.11):** a wireless station cannot detect a collision while it is sending. So it **avoids** collisions instead:
- Wait **DIFS**, then a random backoff, then send. The receiver ACKs after **SIFS**.
- **RTS/CTS** solves the **hidden terminal** problem. **NAV** is a virtual carrier sense.

🧮 **Minimum frame size (CSMA/CD):** the sender must still be transmitting when news of a collision returns, so **Tₜ ≥ 2 × Tₚ**.

L_min = 2 × Tₚ × R. For 10 Mbps Ethernet, slot time 2Tₚ = 51.2 µs:
L_min = 51.2 × 10⁻⁶ × 10 × 10⁶ = **512 bits = 64 bytes**

🧮 **Example 2:** R = 1 Gbps, distance = 2 km, propagation speed = 2 × 10⁸ m/s
Tₚ = 2000 / (2 × 10⁸) = 10 µs, so L_min = 2 × 10 × 10⁻⁶ × 10⁹ = **20,000 bits = 2500 bytes**

---

### Q15. ⭐ 🧮 ALOHA throughput.

| | Pure ALOHA | Slotted ALOHA |
|---|---|---|
| Throughput | S = G·e⁻²ᴳ | S = G·e⁻ᴳ |
| Max at | G = 0.5 | G = 1 |
| S_max | 1/(2e) = **0.184 (18.4%)** | 1/e = **0.368 (36.8%)** |
| Vulnerable time | 2 × T_fr | T_fr |

🧮 **Example:** A 200 kbps channel carries 200-bit frames, so T_fr = 1 ms.
- Pure ALOHA at its best: 0.184 × 1000 frames/s ≈ **184 frames/s**
- Slotted ALOHA: ≈ **368 frames/s**

---

### Q16. ⭐⭐⭐ 🧮 CRC: Data = 1001, Generator = 1011. Find the transmitted codeword and verify.

The generator has degree 3, so append **3 zeros**: 1001**000**

```
            1010          ← quotient
       ┌─────────
  1011 │ 1001000
         1011
         ────
          0100
          0000
          ────
           1000
           1011
           ────
            0110
            0000
            ────
             110   ← Remainder (CRC)
```

**Transmitted codeword = 1001 110 = 1001110**

**Receiver check:** 1001110 ÷ 1011 gives remainder **000**, so there is no error ✅

🧮 **Second example (Tanenbaum):** Data = 1101011011, G(x) = x⁴ + x + 1 = 10011
Remainder = **1110** → Transmitted = **11010110111110**

---

### Q17. ⭐⭐ 🧮 Hamming Code: Encode data 1011 using Hamming (7,4) with even parity. Show error correction if bit 5 is flipped.

Positions: `1:P1  2:P2  3:D1  4:P4  5:D2  6:D3  7:D4`. Data 1011 gives D1 = 1, D2 = 0, D3 = 1, D4 = 1.

| Parity bit | Checks positions | Calculation | Value |
|---|---|---|---|
| P1 | 1, 3, 5, 7 | 1 ⊕ 0 ⊕ 1 | **0** |
| P2 | 2, 3, 6, 7 | 1 ⊕ 1 ⊕ 1 | **1** |
| P4 | 4, 5, 6, 7 | 0 ⊕ 1 ⊕ 1 | **0** |

**Codeword (positions 1 to 7) = 0 1 1 0 0 1 1 → 0110011**

**Error at bit 5:** received **0110111**
- C1 (1, 3, 5, 7) = 0 ⊕ 1 ⊕ 1 ⊕ 1 = **1**
- C2 (2, 3, 6, 7) = 1 ⊕ 1 ⊕ 1 ⊕ 1 = **0**
- C4 (4, 5, 6, 7) = 0 ⊕ 1 ⊕ 1 ⊕ 1 = **1**
- Syndrome = C4 C2 C1 = **101 = 5**, so **bit 5 is wrong**. Flip it to get 0110011 ✅

---

### Q18. ⭐⭐ 🧮 Internet Checksum: Compute the checksum for 16-bit words 4F6E, 6574, 776F.

```
   4F6E
 + 6574
 + 776F
 ───────
  12C51   → carry out 1 → wrap around: 2C51 + 1 = 2C52
 Sum     = 2C52
 Checksum = one's complement = FFFF − 2C52 = D3AD
```

**Checksum = 0xD3AD.** The receiver adds all words plus the checksum. If the result is **FFFF**, there is no error, because its complement is 0.

(The classic IPv4 header example 4500 0073 0000 4000 4011 c0a8 0001 c0a8 00c7 gives checksum **0xB861**.)

---

### Q19. ⭐⭐ Explain framing. 🧮 Perform bit stuffing on 011011111111111111110010.

**Framing methods:**
1. **Character count:** a header field holds the frame length. One corrupted count breaks every frame after it.
2. **Byte (character) stuffing:** frames are delimited by a FLAG byte. An ESC byte is inserted before any FLAG or ESC byte in the data (used by PPP).
3. **Bit stuffing:** the flag is **01111110**. The sender inserts a 0 after every **five consecutive 1's** in the data (used by HDLC).
4. **Physical layer coding violations:** invalid code patterns mark frame boundaries (e.g., 4B/5B).

🧮 **Bit stuffing:**
- Original: `011011111111111111110010`
- Stuffed: `011011111`**0**`11111`**0**`11111`**0**`10010` = **011011111011111011111010010**

The receiver removes any 0 that follows five consecutive 1's.

---

### Q20. ⭐⭐ Compare Stop-and-Wait, Go-Back-N and Selective Repeat ARQ. 🧮 Calculate efficiency.

| Basis | Stop-and-Wait | Go-Back-N | Selective Repeat |
|---|---|---|---|
| Sender window | 1 | 2ᵐ − 1 | 2ᵐ⁻¹ |
| Receiver window | 1 | 1 | 2ᵐ⁻¹ |
| On error retransmits | That frame | That frame **and all after it** | **Only** the lost frame |
| ACK type | Individual | Cumulative | Individual / NAK |
| Receiver buffer | None | None | Needed |
| Efficiency | Low | Medium | High |
| Complexity | Simple | Moderate | Complex |

🧮 **Stop-and-Wait efficiency:** η = 1 / (1 + 2a), where **a = Tₚ / Tₜ**

**Example:** 1 Mbps link, 1000-bit frame, propagation delay 2 ms
- Tₜ = 1000 / 10⁶ = 1 ms, so a = 2/1 = 2
- η = 1 / (1 + 4) = **20%**, throughput = 0.2 Mbps

**Sliding window efficiency:** η = **min(1, W / (1 + 2a))**. To reach 100%, you need W ≥ 1 + 2a = **5 frames**.
Sequence-number bits needed: GBN: 2ᵐ − 1 ≥ 5 gives **m = 3**. SR: 2ᵐ⁻¹ ≥ 5 gives **m = 4**.

---

### Q21. ⭐⭐ 🧮 Network performance: delays, throughput, bandwidth-delay product.

**Total (nodal) delay = Transmission + Propagation + Queuing + Processing**

| Delay | Formula | Depends on |
|---|---|---|
| Transmission (Tₜ) | L / R (packet length ÷ bandwidth) | Packet size, link rate |
| Propagation (Tₚ) | d / s (distance ÷ signal speed) | Distance, medium |

🧮 **Example:** A 1000-byte packet is sent over a 1 Mbps link 2000 km long (s = 2 × 10⁸ m/s).
- Tₜ = 8000 bits / 10⁶ = **8 ms**
- Tₚ = 2 × 10⁶ m / 2 × 10⁸ = **10 ms**
- Total (ignoring queuing) = **18 ms**

🧮 **Bandwidth-delay product:** the number of bits "in the pipe". For 1 Mbps and Tₚ = 10 ms: 10⁶ × 0.01 = **10,000 bits**.

🧮 **Max TCP throughput with window W:** Throughput = W / RTT.
With a 64 KB window (65,535 bytes) and RTT = 100 ms: 65,535 × 8 / 0.1 ≈ **5.24 Mbps**. This is why the TCP **window scale** option exists.

---

### Q22. ⭐⭐ 🧮 Nyquist and Shannon capacity.

- **Nyquist (noiseless):** BitRate = 2 · B · log₂L
- **Shannon (noisy):** C = B · log₂(1 + SNR), with SNR as a ratio, not dB. SNR_dB = 10 log₁₀ SNR.

🧮 **Classic problem:** a channel has B = 1 MHz and SNR = 63. Find the appropriate bit rate and number of signal levels.
1. Shannon upper limit: C = 10⁶ × log₂(64) = **6 Mbps**
2. For safety, choose 4 Mbps (any value below the limit works)
3. Nyquist: 4 × 10⁶ = 2 × 10⁶ × log₂L, so log₂L = 2 and **L = 4 levels**
 (If you use the full 6 Mbps: log₂L = 3, so L = 8.)

🧮 A telephone line has B = 3000 Hz and SNR = 3162 (≈ 35 dB):
C = 3000 × log₂(3163) ≈ 3000 × 11.63 ≈ **34.9 kbps**

---

### Q23. ⭐⭐ Differentiate Hub, Switch, Router, Bridge, Gateway, Repeater.

| Device | OSI Layer | Function | Address used | Collision domain | Broadcast domain |
|---|---|---|---|---|---|
| Repeater | 1 | Regenerates a weak signal | None | Does not separate | Does not separate |
| Hub | 1 | Multiport repeater; sends to all ports | None | 1 for all ports | 1 |
| Bridge | 2 | Connects/filters LAN segments | MAC | Separates | Does not separate |
| Switch | 2 | Multiport bridge; forwards using a MAC table | MAC | **One per port** | 1 (per VLAN) |
| Router | 3 | Routes between networks | IP | Separates | **Separates** |
| Gateway | All (up to 7) | Protocol conversion between different networks | All | Separates | Separates |

**Switching methods:** store-and-forward (checks CRC), cut-through (reads the destination MAC only, fastest), fragment-free (first 64 bytes).

---

### Q24. ⭐⭐ Explain how DNS works. Differentiate recursive and iterative queries.

**DNS hierarchy:** Root servers (13 logical, "." ) → TLD servers (.com, .org, .bd) → Authoritative servers (bb.org.bd) → Local resolver (ISP).

**Resolution of `www.bb.org.bd`:**
1. The browser checks its cache, the OS cache and the hosts file.
2. It asks the **local DNS resolver** (a **recursive** query: "give me the final answer").
3. The resolver asks a **root** server, which refers it to the **.bd TLD** server.
4. The .bd TLD server refers it to the **org.bd** / **bb.org.bd authoritative** server.
5. The authoritative server returns the **A record** (IP). The resolver caches it for its **TTL** and replies to the client.

| Recursive | Iterative |
|---|---|
| The server does the full lookup and returns the final answer | The server returns the best referral ("ask that server") |
| Puts load on the resolver | Puts load on the client/resolver |
| Client → local resolver | Resolver → root/TLD/authoritative |

DNS uses **UDP 53**. It uses **TCP 53** for zone transfers and responses larger than 512 bytes. **DNSSEC** adds integrity using signatures.

---

### Q25. ⭐⭐ Explain DHCP operation (DORA).

```
  Client (0.0.0.0:68)                    DHCP Server (:67)
      │── DHCPDISCOVER (broadcast) ─────────►│
      │◄─ DHCPOFFER  (IP, mask, lease) ──────│
      │── DHCPREQUEST (broadcast) ──────────►│   (accepts one offer)
      │◄─ DHCPACK ───────────────────────────│   (lease confirmed)
```

DHCP provides the **IP address, subnet mask, default gateway, DNS server and lease time**.
- The client tries to renew at **50% of the lease (T1)** and again at **87.5% (T2)**.
- A **DHCP relay agent** (`ip helper-address`) forwards broadcasts to a server on another subnet.
- **Security risk:** a rogue DHCP server. Defense: **DHCP snooping**.

---

### Q26. ⭐⭐ Explain how a web page is loaded when you type a URL (complete flow).

1. **DHCP** gave the PC its IP, gateway and DNS server earlier.
2. **DNS** resolves the domain to an IP. **ARP** finds the gateway's MAC.
3. A **TCP 3-way handshake** connects to port 443 (HTTPS).
4. A **TLS handshake** happens: certificate verification and key exchange give a session key.
5. The browser sends an **HTTP GET** request. The server replies **200 OK** with the HTML.
6. Packets are **routed** hop by hop using routing tables. **NAT** at the home router translates the private IP.
7. The browser parses the HTML, fetches CSS, JS and images (over persistent connections or HTTP/2 multiplexing) and renders the page.
8. The TCP connection closes with FIN / ACK.

---

### Q27. ⭐ Persistent vs Non-persistent HTTP. 🧮 Response time.

| Non-persistent (HTTP/1.0) | Persistent (HTTP/1.1 default) |
|---|---|
| A new TCP connection for every object | One TCP connection reused for many objects |
| **2 RTT + transmission time** per object | ≈ 1 RTT per object after the first |
| Higher OS overhead | Less overhead; pipelining possible |

🧮 A page has 1 HTML file + 10 images, RTT = 100 ms, transmission time ignored:
- Non-persistent, serial: 11 × 2 RTT = **2.2 s**
- Persistent with pipelining: 2 RTT (HTML) + 1 RTT (all images) = **300 ms**

---

### Q28. ⭐⭐ Explain NAT and its types. What are its advantages and disadvantages?

**NAT:** a router changes the private source IP (and port) of outgoing packets to a public IP. It records each mapping in a **NAT translation table** and reverses the change for replies.

| Type | Mapping | Use |
|---|---|---|
| Static NAT | 1 private ↔ 1 public (fixed) | Hosting a server inside the network |
| Dynamic NAT | Private → a pool of public IPs | Limited public pool |
| **PAT / NAT Overload** | Many private → 1 public, distinguished by **port** | Home and office routers |

**Advantages:** conserves IPv4 addresses, hides the internal topology (some security benefit), allows changing ISP easily.
**Disadvantages:** breaks end-to-end connectivity, causes problems for P2P / VoIP / IPsec (needs NAT traversal), adds processing delay.

---

### Q29. ⭐⭐ Explain email architecture: SMTP, POP3, IMAP, MIME.

```
 Sender UA ──SMTP──► Sender Mail Server ──SMTP──► Receiver Mail Server ──POP3/IMAP──► Receiver UA
```

| Protocol | Role | Port | Notes |
|---|---|---|---|
| **SMTP** | Send / relay (push) | 25 / 587 | 7-bit ASCII only; commands HELO, MAIL FROM, RCPT TO, DATA, QUIT |
| **POP3** | Retrieve (pull) | 110 / 995 | Download-and-delete; offline; single device |
| **IMAP** | Retrieve (pull) | 143 / 993 | Mail stays on the server; folders; syncs across devices |
| **MIME** | Extension | — | Lets SMTP carry non-ASCII data (attachments, images) using Base64 encoding |

Web mail (Gmail) uses **HTTP(S)** between the browser and the server.

---

### Q30. ⭐⭐ Explain Firewalls, VPN and IPsec.

**Firewall types:**
1. **Packet filter (stateless):** checks IP, port and protocol against ACL rules. Fast but basic.
2. **Stateful inspection:** keeps a state table and allows only replies that belong to known sessions.
3. **Application gateway / proxy:** works at Layer 7 and inspects content (e.g., an HTTP proxy).
4. **Next-Generation Firewall (NGFW):** adds DPI, IPS, application awareness and SSL inspection.

**VPN:** creates an encrypted **tunnel** over a public network.
- **Site-to-site VPN** connects branch offices. This is common in banks.
- **Remote-access VPN** connects individual users (SSL VPN / IPsec client).

**IPsec:**
- **AH (Authentication Header):** integrity and authentication, **no encryption**
- **ESP (Encapsulating Security Payload):** encryption, integrity and authentication
- **IKE:** key exchange
- **Transport mode:** encrypts only the payload (host-to-host)
- **Tunnel mode:** encrypts the whole original packet and adds a new IP header (gateway-to-gateway VPN)

---

### Q31. ⭐ Explain Spanning Tree Protocol (STP).

**Problem:** redundant switch links cause **broadcast storms**, **MAC table instability** and **duplicate frames**.

**STP (802.1D) steps:**
1. **Elect the root bridge:** the switch with the lowest Bridge ID (priority + MAC).
2. **Choose a root port** on each non-root switch: the port with the lowest path cost to the root.
3. **Choose a designated port** on each segment: the port with the lowest cost to the root.
4. All other ports are **blocked**.

Port states: Blocking → Listening → Learning → Forwarding (about 30–50 s convergence). **RSTP (802.1w)** converges in a few seconds.

---

### Q32. ⭐ Explain VLAN and its benefits.

A **VLAN** groups switch ports into separate logical broadcast domains, regardless of where the devices are physically.

**Benefits:**
- Security: isolates departments, e.g., Finance vs Guest
- Smaller broadcast domains give better performance
- Flexible management: move users without rewiring
- Lower cost: fewer physical switches and routers

**Access port:** carries a single VLAN. **Trunk port:** carries many VLANs using **802.1Q tags** (a 4-byte tag with a 12-bit VLAN ID, so up to 4094 VLANs). Inter-VLAN routing needs a **router-on-a-stick** or a **Layer-3 switch**.

---

### Q33. ⭐ Explain multiplexing techniques: FDM, TDM, WDM, CDMA.

| Technique | Shares | Signal | Example |
|---|---|---|---|
| **FDM** | Frequency bands (with guard bands) | Analog | Radio, cable TV |
| **TDM** (synchronous / statistical) | Time slots | Digital | T1/E1 lines, GSM |
| **WDM** | Light wavelengths | Optical | Fiber backbones (DWDM) |
| **CDMA** | Unique orthogonal codes; all users share the same time and frequency | Digital | 3G, GPS |

🧮 **TDM example:** 4 sources at 250 kbps each, 1 bit per slot, so the frame rate is 250,000 frames/s. The link rate = 4 × 250 = **1 Mbps**, and the frame duration = **4 µs**.

---

### Q34. ⭐ Explain Wireless LAN (802.11) architecture and standards.

**Architecture:**
- **BSS** (Basic Service Set): one access point (AP) and its stations, identified by an **SSID**
- **ESS** (Extended Service Set): several BSSs connected through a distribution system (roaming)
- **Ad-hoc (IBSS):** stations connect directly without an AP

| Standard | Band | Max rate |
|---|---|---|
| 802.11b | 2.4 GHz | 11 Mbps |
| 802.11a | 5 GHz | 54 Mbps |
| 802.11g | 2.4 GHz | 54 Mbps |
| 802.11n (Wi-Fi 4) | 2.4 / 5 GHz | 600 Mbps (MIMO) |
| 802.11ac (Wi-Fi 5) | 5 GHz | ~6.9 Gbps |
| 802.11ax (Wi-Fi 6/6E) | 2.4 / 5 / 6 GHz | ~9.6 Gbps (OFDMA) |

**Security:** WEP (broken) → WPA (TKIP) → **WPA2 (AES-CCMP)** → **WPA3 (SAE)**

---

### Q35. ⭐⭐⭐ 📜 Synthia sends an email to a friend from her mail application. (a) Name the application-layer and transport-layer protocols used. (b) Draw a diagram of the scenario. *(BB AD ICT 2025 written)*

**(a) Protocols**

| Stage | Application layer | Transport layer | Port |
|---|---|---|---|
| Synthia's client → her mail server (submission) | **SMTP** (with STARTTLS) | **TCP** | 587 (25 between servers; 465 for SMTPS) |
| Her mail server → friend's mail server (relay) | **SMTP** | **TCP** | 25 |
| Friend's server → friend's client (retrieval) | **POP3** or **IMAP** | **TCP** | 110 / 143 (995 / 993 with TLS) |
| Finding the friend's mail server | **DNS** (MX record lookup) | UDP | 53 |
| Webmail instead of an app | **HTTPS** | TCP | 443 |

Email uses **TCP** because a message must arrive complete and in order (reliable, connection-oriented). **TLS** encrypts each hop.

**(b) Diagram**

```
  Synthia's PC                                                     Friend's PC
  (mail client: MUA)                                               (mail client: MUA)
        |  SMTP / TCP 587                                                ^
        v                                                                | POP3 (TCP 110)
  +----------------+  MX record for friend's domain?  +------------+     | or IMAP (TCP 143)
  | Sender's mail  | -------------------------------> | DNS server |     |
  | server (MTA)   | <------ MX = mail.friend.com --- +------------+     |
  |                |                                                     |
  |                | ------ SMTP / TCP 25 ------> +-----------------+    |
  +----------------+                              | Receiver's mail | ---+
                                                  | server (MTA +   |
                                                  | mailbox, MDA)   |
                                                  +-----------------+

  Each host: Application (SMTP/POP3/IMAP) -> Transport (TCP) -> Network (IP) -> Link -> Physical
```

**Key points:** SMTP is a **push** protocol (sending/relaying); POP3 and IMAP are **pull** protocols (retrieval). POP3 downloads and usually deletes from the server; IMAP keeps mail on the server and synchronises devices. **MIME** carries attachments. Full comparison in Q29.

---

### Q36. ⭐⭐ 🧮 📜 The Dhaka and Rangpur offices are linked by a WAN: distance 30 km, propagation speed 2 × 10⁸ m/s, link rate 1 Gbps, packet size 15,000 bytes, and two network devices (router/switch) on the path, each adding 5 ms processing delay. Calculate the total one-way latency. *(BB AD ICT 2025 written)*

**Formulas:**\
Propagation delay = distance / propagation speed\
Transmission delay = packet size (bits) / link rate\
Total latency = transmission + propagation + processing (+ queuing, assumed 0)

**Solution:**\
Propagation = 30,000 m / (2 × 10⁸ m/s) = 1.5 × 10⁻⁴ s = **0.15 ms**\
Transmission = (15,000 × 8) bits / 10⁹ bps = 1.2 × 10⁻⁴ s = **0.12 ms**\
Processing = 2 devices × 5 ms = **10 ms**\
**Total one-way latency = 0.15 + 0.12 + 10 = 10.27 ms**

**Comments that earn extra marks:**
- Processing at the devices dominates; the link itself adds only 0.27 ms.
- If the question gives an RTT of 50 ms, it is larger than 2 × 10.27 ≈ 20.5 ms, which means there is extra **queuing** and server delay (about 29.5 ms) on the round trip.
- With store-and-forward devices, the packet is retransmitted on every hop, so for k links add k × 0.12 ms transmission delay.
- The real Dhaka–Rangpur distance is about 300 km: propagation would be 1.5 ms, still small compared with device delays.
- **Bandwidth-delay product** = 10⁹ × 0.15 × 10⁻³ = 150,000 bits ≈ 18.75 KB "in flight" on the link.

---

# Part C: Last-Minute Cheat Sheet

### 🧱 Layers, PDUs and devices
| Layer | PDU | Address | Device |
|---|---|---|---|
| Application | Message | URL / Port | Gateway, Firewall (L7) |
| Transport | Segment / Datagram | Port (16-bit) | — |
| Network | Packet | IP (32/128-bit) | Router, L3 switch |
| Data Link | Frame | MAC (48-bit) | Switch, Bridge, NIC |
| Physical | Bits | — | Hub, Repeater, Cable |

### 📏 Sizes to remember
| Item | Size |
|---|---|
| IPv4 / IPv6 address | 32 / 128 bits |
| MAC address | 48 bits |
| Port number | 16 bits (0–65535) |
| IPv4 header | 20–60 bytes |
| IPv6 header | 40 bytes (fixed) |
| TCP header | 20–60 bytes |
| UDP header | 8 bytes |
| Ethernet frame | 64–1518 bytes (payload 46–1500, MTU 1500) |
| VLAN ID | 12 bits (1–4094) |

### 🔢 Subnet quick table
| CIDR | Mask | Block | Usable hosts |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | .128 | 128 | 126 |
| /26 | .192 | 64 | 62 |
| /27 | .224 | 32 | 30 |
| /28 | .240 | 16 | 14 |
| /29 | .248 | 8 | 6 |
| /30 | .252 | 4 | 2 |

**Private:** 10/8 · 172.16/12 · 192.168/16 | **Loopback:** 127/8 | **APIPA:** 169.254/16 | **Multicast:** 224–239

### 🧮 Formulas
| What | Formula |
|---|---|
| Mesh links | n(n − 1)/2 |
| Nyquist | 2B log₂L |
| Shannon | B log₂(1 + SNR) |
| dB | 10 log₁₀(SNR) |
| Transmission delay | L / R |
| Propagation delay | d / s |
| Stop-and-Wait efficiency | 1 / (1 + 2a), a = Tₚ/Tₜ |
| Sliding window efficiency | min(1, W/(1 + 2a)) |
| GBN / SR window | 2ᵐ − 1 / 2ᵐ⁻¹ |
| CSMA/CD min frame | 2 × Tₚ × R |
| Pure / Slotted ALOHA max | 18.4% / 36.8% |
| Hamming parity bits | 2ʳ ≥ m + r + 1 |
| Detect d / correct t errors | d_min = d + 1 / 2t + 1 |
| TCP throughput | Window / RTT |
| Hosts per subnet | 2ʰ − 2 |

### 🔌 Top ports
FTP **20/21** · SSH **22** · Telnet **23** · SMTP **25** · DNS **53** · DHCP **67/68** · TFTP **69** · HTTP **80** · POP3 **110** · NTP **123** · IMAP **143** · SNMP **161** · BGP **179** · HTTPS **443** · RDP **3389**

### 🛣️ Routing protocols
| Protocol | Type | Algorithm | Metric | Transport | AD |
|---|---|---|---|---|---|
| RIP | Distance vector, IGP | Bellman-Ford | Hop count (max 15) | UDP 520 | 120 |
| OSPF | Link state, IGP | Dijkstra | Cost (bandwidth) | IP proto 89 | 110 |
| EIGRP | Advanced DV (Cisco) | DUAL | Bandwidth + delay | IP proto 88 | 90 |
| BGP | Path vector, EGP | Path selection | AS-path / attributes | TCP 179 | 20 / 200 |

### 📡 IEEE 802 family
802.1Q VLAN · 802.1D STP · 802.1X port authentication · 802.2 LLC · **802.3 Ethernet** · 802.5 Token Ring · **802.11 Wi-Fi** · 802.15 Bluetooth/PAN · 802.16 WiMAX

### ⚠️ Common exam traps
- ARP request = **broadcast**, ARP reply = **unicast**
- `ping` = **ICMP**, not TCP or UDP
- IPv6 has **no broadcast** and **no header checksum**
- Fragmentation offset is in **8-byte** units
- A switch **separates collision domains**; a router **separates broadcast domains**
- DNS uses **UDP** for normal queries and **TCP** for zone transfers
- Shannon uses the SNR **ratio**, not dB. Convert first: SNR = 10^(dB/10)
- Slow start grows cwnd **exponentially**, not linearly

---

> 🍀 **Best of luck!** Practice by hand until you're fast: **subnetting (Q5–Q7)**, **CRC (Q16)**, **Hamming (Q17)**, **Dijkstra (Q12)**, **fragmentation (Q10)** and **Stop-and-Wait efficiency (Q20)**. These are the most likely numerical problems in the written exam.
