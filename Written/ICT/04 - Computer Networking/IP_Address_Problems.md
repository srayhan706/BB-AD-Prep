# 🔢 IP Addressing: Written Problem Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Computer Networking → *IPv4, IPv6 · Subnetting, CIDR, VLSM* (topic 04 of `wholesyllabus.png`)
> (Forouzan: *Data Communications and Networking*, ch. "Network Layer: Logical Addressing"; Kurose & Ross: *Computer Networking*, §4.3; Cisco CCNA subnetting method)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/09 - Computer Networking/Networking_MCQ.md`. This file complements `Networking_Written.md` (Q5–Q10 there: 4 equal subnets, /20 host range, VLSM, classful vs CIDR, IPv4 vs IPv6, fragmentation), so those exact problems are not repeated here.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem

---

## 📑 Table of Contents

- [Part B: Written & Numerical Problems](#part-b-written--numerical-problems)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part B: Written & Numerical Problems

> **The "magic number" method** used throughout:
> 1. Find the **interesting octet**: the one where the mask is neither 255 nor 0.
> 2. **Block size** = 256 − mask value in that octet.
> 3. Network = largest multiple of the block size ≤ the address's value in that octet; host bits after it become 0.
> 4. Broadcast = next network − 1 (host bits all 1). First host = network + 1, last host = broadcast − 1.

### P1. ⭐⭐ 🧮 Address notation conversions

**(a)** Convert `10000001.00001011.00001011.11101111` and `11000000.10101000.00000001.00001010` to dotted decimal.\
**(b)** Convert **172.16.254.1** to binary.\
**(c)** Find the error in: 111.56.045.78 · 221.34.7.8.20 · 75.45.301.14 · 11100010.23.14.67

**Place values:** `128 64 32 16 8 4 2 1`

```
(a) 10000001 = 128+1           = 129     11000000 = 128+64      = 192
    00001011 = 8+2+1           = 11      10101000 = 128+32+8    = 168
    00001011 = 8+2+1           = 11      00000001 = 1           = 1
    11101111 = 128+64+32+8+4+2+1 = 239   00001010 = 8+2         = 10
    → 129.11.11.239                      → 192.168.1.10

(b) 172 = 128+32+8+4 = 10101100
     16 = 16         = 00010000
    254 = 255-1      = 11111110
      1 = 1          = 00000001
    → 10101100.00010000.11111110.00000001
```

**(c)**

| Address | Error |
|---|---|
| 111.56.045.78 | Leading zero (`045`) is not allowed |
| 221.34.7.8.20 | 5 octets; IPv4 has exactly 4 |
| 75.45.301.14 | 301 > 255; an octet is 8 bits (0–255) |
| 11100010.23.14.67 | Mixes binary and dotted-decimal notation |

---

### P2. ⭐⭐ 🧮 Identify the class, default mask, network ID and type of each address.

**Rule (first octet / leading bits):** A `0` 1–126 · B `10` 128–191 · C `110` 192–223 · D `1110` 224–239 · E `1111` 240–255

| Address | Class | Default mask | Network ID | Type / remark |
|---|---|---|---|---|
| 10.15.2.3 | A | 255.0.0.0 (/8) | 10.0.0.0 | Private (10/8) |
| 130.45.67.8 | B | 255.255.0.0 (/16) | 130.45.0.0 | Public unicast |
| 172.31.200.9 | B | 255.255.0.0 (/16) | 172.31.0.0 | Private (172.16–172.31) |
| 172.32.1.1 | B | 255.255.0.0 (/16) | 172.32.0.0 | **Public**: just outside 172.16/12 (trap) |
| 200.10.5.255 | C | 255.255.255.0 (/24) | 200.10.5.0 | Directed broadcast: not a host |
| 127.0.0.1 | A (reserved) | n/a | n/a | Loopback |
| 169.254.10.5 | B | 255.255.0.0 (/16) | 169.254.0.0 | APIPA / link-local |
| 230.1.1.1 | D | none | none | Multicast group |
| 245.6.7.8 | E | none | none | Reserved / experimental |

---

### P3. ⭐⭐⭐ 🧮 Given **167.199.170.82/27**, find the first address, last address and number of addresses using the binary AND/OR method.

**Method:** first address = IP **AND** mask; last address = IP **OR** (NOT mask); count = 2³²⁻ⁿ.

```
IP address      167.199.170.82  = 10100111.11000111.10101010.010 10010
Mask /27        255.255.255.224 = 11111111.11111111.11111111.111 00000
                                                             ─── ─────
                                                             net  host
IP AND mask     (host bits → 0) = 10100111.11000111.10101010.010 00000 = 167.199.170.64
NOT mask                        = 00000000.00000000.00000000.000 11111 = 0.0.0.31
IP OR NOT mask  (host bits → 1) = 10100111.11000111.10101010.010 11111 = 167.199.170.95
```

| Item | Value |
|---|---|
| First address (network) | **167.199.170.64** |
| Last address (broadcast) | **167.199.170.95** |
| Number of addresses | 2⁵ = **32** (30 usable hosts) |

**Check with the magic number:** block = 256 − 224 = 32 → 64 ≤ 82 < 96 → network .64, broadcast .95. ✓

---

### P4. ⭐⭐ 🧮 Find network, broadcast, host range and host count for **192.168.5.77/27** and **10.45.130.200/13**.

**(a) 192.168.5.77/27**\
Mask 255.255.255.224 → interesting octet = 4th, block = 256 − 224 = 32.\
Multiples of 32: 0, 32, **64**, 96 … → 77 lies in 64–95.

**(b) 10.45.130.200/13**\
/13 = 8 + 5 → mask **255.248.0.0** → interesting octet = 2nd, block = 256 − 248 = 8.\
Multiples of 8: 0, 8 … 32, **40**, 48 → 45 lies in 40–47. Octets after the interesting one become 0 (network) or 255 (broadcast).

| Item | 192.168.5.77/27 | 10.45.130.200/13 |
|---|---|---|
| Subnet mask | 255.255.255.224 | 255.248.0.0 |
| Network address | **192.168.5.64** | **10.40.0.0** |
| Broadcast address | **192.168.5.95** | **10.47.255.255** |
| First host | 192.168.5.65 | 10.40.0.1 |
| Last host | 192.168.5.94 | 10.47.255.254 |
| Usable hosts | 2⁵ − 2 = **30** | 2¹⁹ − 2 = **524,286** |

---

### P5. ⭐⭐⭐ 🧮 An organisation has **201.70.64.0/24** and needs **6 subnets**. Design the subnets. Which subnet does **201.70.64.170** belong to?

- 2² = 4 < 6, so borrow **3 bits** (2³ = 8 ≥ 6). New prefix **/27**, mask **255.255.255.224**.
- Block size = 32; hosts per subnet = 2⁵ − 2 = **30**. Two subnets are spare for growth.

| # | Network ID | First host | Last host | Broadcast |
|---|---|---|---|---|
| 1 | 201.70.64.0 | .1 | .30 | .31 |
| 2 | 201.70.64.32 | .33 | .62 | .63 |
| 3 | 201.70.64.64 | .65 | .94 | .95 |
| 4 | 201.70.64.96 | .97 | .126 | .127 |
| 5 | 201.70.64.128 | .129 | .158 | .159 |
| 6 | 201.70.64.160 | .161 | .190 | .191 |
| 7 | 201.70.64.192 | .193 | .222 | .223 |
| 8 | 201.70.64.224 | .225 | .254 | .255 |

**201.70.64.170:** 160 ≤ 170 < 192 → subnet **6 (201.70.64.160/27)**, broadcast 201.70.64.191.

**Shortcut for the n-th subnet:** network = (n − 1) × block. E.g. the **10th** subnet of 192.168.1.0/28 is 9 × 16 = 144 → **192.168.1.144/28**, hosts .145–.158, broadcast .159.

---

### P6. ⭐⭐ 🧮 Subnet **172.16.0.0/16** so that every subnet supports **at least 500 hosts**. Give the mask, number of subnets, and the first two and last subnets.

- Host bits h: 2⁸ − 2 = 254 (too few), 2⁹ − 2 = **510** ≥ 500 → h = 9.
- Prefix = 32 − 9 = **/23**, mask **255.255.254.0**, block = 2 in the 3rd octet.
- Borrowed bits = 23 − 16 = 7 → **2⁷ = 128 subnets**, 510 hosts each.

| Subnet | Network ID | Host range | Broadcast |
|---|---|---|---|
| 1st | 172.16.0.0/23 | 172.16.0.1 – 172.16.1.254 | 172.16.1.255 |
| 2nd | 172.16.2.0/23 | 172.16.2.1 – 172.16.3.254 | 172.16.3.255 |
| ⋮ | ⋮ | ⋮ | ⋮ |
| 128th | 172.16.254.0/23 | 172.16.254.1 – 172.16.255.254 | 172.16.255.255 |

**Note:** in a /23, an address like **172.16.1.0** or **172.16.0.255** is a perfectly valid host (it is in the middle of the block). Only the very first and very last addresses are reserved.

---

### P7. ⭐⭐ 🧮 Count subnets and hosts for classful networks with custom masks.

**Formula:** borrowed bits s = new prefix − default prefix; subnets = 2ˢ; hosts = 2³²⁻ⁿ − 2.

| Network | Custom mask | Prefix | Borrowed bits | Subnets | Hosts / subnet |
|---|---|---|---|---|---|
| Class C 200.1.1.0 | 255.255.255.248 | /29 | 29 − 24 = 5 | 2⁵ = **32** | 2³ − 2 = **6** |
| Class B 150.10.0.0 | 255.255.255.192 | /26 | 26 − 16 = 10 | 2¹⁰ = **1024** | 2⁶ − 2 = **62** |
| Class B 150.10.0.0 | 255.255.224.0 | /19 | 19 − 16 = 3 | 2³ = **8** | 2¹³ − 2 = **8190** |
| Class A 10.0.0.0 | 255.255.240.0 | /20 | 20 − 8 = 12 | 2¹² = **4096** | 2¹² − 2 = **4094** |
| Class A 10.0.0.0 | 255.255.0.0 | /16 | 16 − 8 = 8 | 2⁸ = **256** | 2¹⁶ − 2 = **65,534** |

**Note:** older textbooks (and old Cisco `no ip subnet-zero`) use 2ˢ − 2 subnets. Modern answer is 2ˢ; mention the older rule if the question says "excluding the all-zeros and all-ones subnets".

---

### P8. ⭐⭐⭐ 🧮 Are these hosts on the same subnet? Do they need a router to communicate?

**Rule:** compute the network address of each; equal network → same subnet.

| Host 1 | Host 2 | Mask / block | Network 1 | Network 2 | Same subnet? |
|---|---|---|---|---|---|
| 192.168.10.100/26 | 192.168.10.130/26 | 4th octet, 64 | 192.168.10.64 | 192.168.10.128 | ❌ No, router needed |
| 172.16.17.30/20 | 172.16.28.4/20 | 3rd octet, 16 | 172.16.16.0 | 172.16.16.0 | ✅ Yes |
| 10.1.1.10 | 10.1.2.20 | 255.255.254.0, 3rd octet, 2 | 10.1.0.0 | 10.1.2.0 | ❌ No |
| 192.168.1.5/24 | 192.168.1.250/24 | 4th octet, 256 | 192.168.1.0 | 192.168.1.0 | ✅ Yes |

**Troubleshooting follow-up:** PC 192.168.1.67/26 with gateway 192.168.1.129 fails to reach other networks because the PC's subnet is **.64–.127** and the gateway (.129) is outside it. **Fix:** give the router interface an address in .65–.126 (commonly .65 or .126) and use that as the gateway, or move the PC into .128/26.

---

### P9. ⭐⭐ 🧮 Which of these can be assigned to a host when the mask is **/28** (192.168.1.x)?

192.168.1.15 · 192.168.1.16 · 192.168.1.30 · 192.168.1.47 · 192.168.1.50

Block size = 16 → subnets start at 0, 16, 32, 48, …

| Address | Subnet (block) | Role | Assignable? |
|---|---|---|---|
| .15 | .0 – .15 | Broadcast | ❌ |
| .16 | .16 – .31 | Network ID | ❌ |
| .30 | .16 – .31 | Host | ✅ |
| .47 | .32 – .47 | Broadcast | ❌ |
| .50 | .48 – .63 | Host | ✅ |

**Quick test:** with block size b, an address is a network ID if `value mod b = 0` and a broadcast if `value mod b = b − 1`.

---

### P10. ⭐⭐ 🧮 Reverse problems: find the mask / prefix.

**(a)** Network 192.168.1.0, broadcast 192.168.1.63.\
Addresses = 63 − 0 + 1 = 64 = 2⁶ → 6 host bits → **/26 (255.255.255.192)**.

**(b)** A block runs from 10.0.0.0 to 10.0.3.255. How many addresses, and what prefix?\
Treat the last two octets as a base-256 number: (3 × 256 + 255) − (0 × 256 + 0) + 1 = **1024** = 2¹⁰ → **/22 (255.255.252.0)**.

**(c)** The wildcard mask is 0.0.0.31. What is the subnet mask?\
Mask = 255.255.255.255 − 0.0.0.31 = **255.255.255.224 (/27)**.

**(d)** Write the wildcard mask for 172.16.0.0/22.\
Mask 255.255.252.0 → wildcard = **0.0.3.255**.

**(e)** Is **205.16.37.32/28** a valid block start? List its range.\
Block 16, and 32 mod 16 = 0 → **yes**. Range 205.16.37.32 – 205.16.37.47 (16 addresses). By contrast 205.16.37.40/28 is **not** a valid block start (40 mod 16 = 8): it is a host inside 205.16.37.32/28.

---

### P11. ⭐⭐⭐ 🧮 Route summarization (supernetting)

**Method:** write the varying octet in binary, count the common leading bits, prefix = (bits in fixed octets) + common bits. The summary network = first address with the non-common bits set to 0.

**(a)** Summarize 192.168.16.0/24, 192.168.17.0/24, 192.168.18.0/24, 192.168.19.0/24.

```
16 = 000100 00
17 = 000100 01
18 = 000100 10
19 = 000100 11
     ──────
     6 common bits → prefix = 16 + 6 = /22
```
Summary: **192.168.16.0/22** (mask 255.255.252.0), exactly covering .16.0 – .19.255.

**(b)** Summarize 10.1.32.0/24 through 10.1.39.0/24 (8 networks).\
32 = `00100 000`, 39 = `00100 111` → 5 common bits → 16 + 5 = **10.1.32.0/21**.

**(c) Trap:** summarize 192.168.1.0/24 and 192.168.2.0/24.

```
1 = 000000 01
2 = 000000 10
    ──────
    6 common bits → 192.168.0.0/22  (covers .0, .1, .2, .3)
```
The summary **192.168.0.0/22** also covers 192.168.0.0/24 and 192.168.3.0/24, which may not belong to this router. A /23 is impossible: 192.168.1.0 is not a valid /23 start (1 is odd), and 192.168.0.0/23 covers only .0 and .1. **Lesson:** contiguous networks summarize exactly only when their count is a power of 2 **and** the first one is a multiple of that count.

**Conditions for exact aggregation:** (1) blocks are contiguous, (2) count is a power of 2, (3) first network address is divisible by the total block size.

---

### P12. ⭐⭐⭐ 🧮 CIDR allocation by an ISP (Forouzan classic)

An ISP holds **190.100.0.0/16** (65,536 addresses) and must allocate:
- Group 1: **64** customers, each needing **256** addresses
- Group 2: **128** customers, each needing **128** addresses
- Group 3: **128** customers, each needing **64** addresses

Design the sub-blocks and find how many addresses remain.

**Prefix for each customer:** 256 = 2⁸ → /24; 128 = 2⁷ → /25; 64 = 2⁶ → /26. Allocate the **largest blocks first** so every block starts on a valid boundary.

| Group | Per customer | Group total | 1st customer | Last customer | Group range |
|---|---|---|---|---|---|
| 1 | /24 (256) | 64 × 256 = 16,384 | 190.100.0.0/24 | 190.100.63.0/24 | 190.100.0.0 – 190.100.63.255 |
| 2 | /25 (128) | 128 × 128 = 16,384 | 190.100.64.0/25 | 190.100.127.128/25 | 190.100.64.0 – 190.100.127.255 |
| 3 | /26 (64) | 128 × 64 = 8,192 | 190.100.128.0/26 | 190.100.159.192/26 | 190.100.128.0 – 190.100.159.255 |

Customer 2 of Group 2 is 190.100.64.128/25; customer 2 of Group 3 is 190.100.128.64/26.\
**Allocated:** 16,384 + 16,384 + 8,192 = 40,960.\
**Remaining:** 65,536 − 40,960 = **24,576** addresses (190.100.160.0 – 190.100.255.255, i.e. 96 × 256).

---

### P13. ⭐⭐⭐ 🧮 VLSM: Using **192.168.100.0/24**, allocate subnets for Sales (60 hosts), HR (28 hosts), IT (12 hosts) and **three** point-to-point WAN links.

**Step 1: choose the prefix for each need** (smallest 2ʰ − 2 ≥ hosts):

| Need | Hosts | h | Prefix | Usable |
|---|---|---|---|---|
| Sales | 60 | 6 | /26 | 62 |
| HR | 28 | 5 | /27 | 30 |
| IT | 12 | 4 | /28 | 14 |
| WAN × 3 | 2 | 2 | /30 | 2 |

**Step 2: allocate largest first, each starting right after the previous broadcast:**

| Network | Network ID | Mask | Usable range | Broadcast |
|---|---|---|---|---|
| Sales | 192.168.100.0/26 | 255.255.255.192 | .1 – .62 | .63 |
| HR | 192.168.100.64/27 | 255.255.255.224 | .65 – .94 | .95 |
| IT | 192.168.100.96/28 | 255.255.255.240 | .97 – .110 | .111 |
| WAN-1 | 192.168.100.112/30 | 255.255.255.252 | .113 – .114 | .115 |
| WAN-2 | 192.168.100.116/30 | 255.255.255.252 | .117 – .118 | .119 |
| WAN-3 | 192.168.100.120/30 | 255.255.255.252 | .121 – .122 | .123 |

**Free for growth:** 192.168.100.124 – 192.168.100.255 (132 addresses, e.g. .128/25 is still whole).

```
192.168.100.0   ┌──────────────────┐
                │ Sales /26  (64)  │  .0   – .63
192.168.100.64  ├──────────────────┤
                │ HR /27     (32)  │  .64  – .95
192.168.100.96  ├──────────────────┤
                │ IT /28     (16)  │  .96  – .111
192.168.100.112 ├──────────────────┤
                │ WAN-1 /30  (4)   │  .112 – .115
                │ WAN-2 /30  (4)   │  .116 – .119
                │ WAN-3 /30  (4)   │  .120 – .123
192.168.100.124 ├──────────────────┤
                │ free       (132) │  .124 – .255
                └──────────────────┘
```

**Why largest first?** Smaller blocks placed first can leave gaps that are not aligned for a larger block (a /26 must start at a multiple of 64).

**Trap:** if HR needs **30 hosts plus a router interface** (31 addresses), /27 (30 usable) is no longer enough: use /26.

---

### P14. ⭐⭐ 🧮 IPv6 address compression and expansion

**Rules:** (1) drop **leading** zeros in each 16-bit group; (2) replace **one** longest run of consecutive all-zero groups with `::`; (3) an address has exactly 8 groups when expanded.

**(a) Compress:**

| Full address | Compressed |
|---|---|
| 2001:0DB8:0000:0000:0000:FF00:0042:8329 | **2001:DB8::FF00:42:8329** |
| FE80:0000:0000:0000:0202:B3FF:FE1E:8329 | **FE80::202:B3FF:FE1E:8329** |
| 2001:0000:0000:ABCD:0000:0000:0000:0001 | **2001:0:0:ABCD::1** (the run of 3 zeros is compressed, not the run of 2) |
| 0000:0000:0000:0000:0000:0000:0000:0001 | **::1** (loopback) |

**(b) Expand:** count the groups present, and `::` fills the rest with zero groups.

| Compressed | Groups present | `::` stands for | Expanded |
|---|---|---|---|
| 2001:DB8::1 | 3 | 5 groups | 2001:0DB8:0000:0000:0000:0000:0000:0001 |
| FF02::1:2 | 4 | 4 groups | FF02:0000:0000:0000:0000:0000:0001:0002 |

**(c) Invalid:** `2001::25DE::CADE` (two `::`), `2001:DB8:G::1` (G is not hex), `1:2:3:4:5:6:7:8:9` (9 groups).

---

### P15. ⭐⭐ 🧮 Build the **Modified EUI-64** interface ID and link-local address for MAC **00:1A:2B:3C:4D:5E**.

```
Step 1  Split MAC in half          00:1A:2B | 3C:4D:5E
Step 2  Insert FF:FE in the middle 00:1A:2B:FF:FE:3C:4D:5E
Step 3  Flip the 7th bit (U/L bit) of the first byte
        00 = 0000 0000  →  0000 0010 = 02
Step 4  Group into 16-bit blocks   021A:2BFF:FE3C:4D5E
Step 5  Prepend FE80::/64          FE80::21A:2BFF:FE3C:4D5E
```

**Answer:** interface ID **021A:2BFF:FE3C:4D5E**; link-local address **FE80::21A:2BFF:FE3C:4D5E**. With global prefix 2001:DB8:1:1::/64 the SLAAC address is **2001:DB8:1:1:21A:2BFF:FE3C:4D5E**.

---

### P16. ⭐⭐ 🧮 IPv6 subnetting: an ISP assigns **2001:DB8:ACAD::/48** to a bank branch.

**(a) How many /64 subnets?** Subnet bits = 64 − 48 = 16 → 2¹⁶ = **65,536** subnets.\
**(b) Addresses per /64?** 2⁶⁴ ≈ **1.8 × 10¹⁹**.\
**(c) List the first, the 5th and the last subnet.** The 4th group is the subnet ID (0000 to FFFF):

```
2001:0DB8:ACAD : 0000 : 0000:0000:0000:0000
└─ /48 global ─┘ └ID┘   └──── interface ID (64 bits) ────┘
   routing prefix  16 bits
```

| Subnet | Prefix |
|---|---|
| 1st | 2001:DB8:ACAD::/64 (subnet ID 0) |
| 5th | 2001:DB8:ACAD:4::/64 (subnet ID 4) |
| Last | 2001:DB8:ACAD:FFFF::/64 |

**(d)** A /56 would give 2⁸ = 256 /64 subnets; a /60 gives 2⁴ = 16.

---

# Part C: Last-Minute Cheat Sheet

### 🧮 Core formulas
| What | Formula |
|---|---|
| Total addresses in /n | 2³²⁻ⁿ |
| Usable hosts | 2³²⁻ⁿ − 2 (except /31, /32) |
| Subnets created | 2^(borrowed bits) |
| Block size | 256 − mask value in interesting octet |
| Network address | IP AND mask |
| Broadcast address | IP OR wildcard |
| Wildcard | 255.255.255.255 − mask |
| n-th subnet | (n − 1) × block size |
| Addresses in a range | last − first + 1 (treat octets as base 256) |
| IPv6 subnets from /a to /b | 2ᵇ⁻ᵃ |

### 🔢 Mask octet values (memorize)
| Bits on | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Octet value | 128 | 192 | 224 | 240 | 248 | 252 | 254 | 255 |
| Block size | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

### 📏 Prefix → hosts
| Prefix | /30 | /29 | /28 | /27 | /26 | /25 | /24 | /23 | /22 | /21 | /20 | /16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Hosts | 2 | 6 | 14 | 30 | 62 | 126 | 254 | 510 | 1022 | 2046 | 4094 | 65,534 |

### 🏷️ Special IPv4 addresses
- **Private (RFC 1918):** 10.0.0.0/8 · 172.16.0.0/12 (172.16–172.31) · 192.168.0.0/16
- **Loopback** 127.0.0.0/8 · **APIPA** 169.254.0.0/16 · **"This host"** 0.0.0.0 · **Limited broadcast** 255.255.255.255
- **CGNAT shared** 100.64.0.0/10 · **Documentation** 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24
- **Classes:** A 1–126 (/8) · B 128–191 (/16) · C 192–223 (/24) · D 224–239 multicast · E 240–255 reserved

### 🌐 IPv6 essentials
- 128 bits = 8 groups × 16 bits, hex; `::` only once; drop **leading** zeros only
- `::1` loopback · `::` unspecified · `FE80::/10` link-local · `FC00::/7` unique local · `FF00::/8` multicast · `2000::/3` global unicast
- No broadcast in IPv6 (multicast `FF02::1` = all nodes) · standard LAN subnet = /64
- EUI-64: split MAC, insert `FFFE`, flip 7th bit of first byte (`00` → `02`)

### ⚠️ Common exam traps
- "Total addresses" vs "usable hosts": subtract 2 only for hosts
- 172.32.x.x and 192.169.x.x are **public**; 127.x is **not** Class A usable
- In /23 and larger blocks, addresses ending in .0 or .255 can be valid hosts
- Gateway must be in the **same subnet** as the host
- VLSM: allocate **largest first**; check "hosts + router interface"
- Summarization: exact only if count is a power of 2 and the first network is aligned
- Network ID must be a multiple of the block size: 10.1.5.0/23 is not a valid network
- Old rule 2ˢ − 2 subnets (subnet-zero excluded); modern rule 2ˢ
