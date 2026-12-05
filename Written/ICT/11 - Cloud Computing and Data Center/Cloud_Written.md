# ☁️ Cloud Computing & Data Center: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 11):** IaaS, PaaS, SaaS · Public, Private, Hybrid Cloud · Virtualization, Virtual Machine · Container, Hypervisor, Docker · RAID, Storage Technologies · Load Balancing, High Availability · Fault Tolerance, Backup · Disaster Recovery · Data Center Architecture · Business Continuity Planning
> (Reference texts: Buyya, Vecchiola & Selvi *Mastering Cloud Computing*; Erl *Cloud Computing: Concepts, Technology & Architecture*; NIST SP 800-145; Uptime Institute Tier Standard; TIA-942)
>
> **How to use:** Written-exam bank: Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs (old Part A) now live in `Preliminary/ICT/13 - Data Centre, Cloud Computing and Virtualization/Cloud_MCQ.md`.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)  |  📜 = asked in a previous exam (source in brackets)

---

## 📑 Table of Contents

- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part B: Written & Problem-Solving Questions

> 💡 **Written exam tip:** Draw the **responsibility stack** for IaaS/PaaS/SaaS and the **RAID layout** with disks and parity blocks. For DR questions, always define RTO and RPO with a numeric example.

---

### Q1. ⭐⭐⭐ Explain cloud service models (IaaS, PaaS, SaaS) with the responsibility stack.

```
              On-Premises    IaaS          PaaS          SaaS
Applications   [Customer]   [Customer]    [Customer]    [Provider]
Data           [Customer]   [Customer]    [Customer]    [Customer*]
Runtime        [Customer]   [Customer]    [Provider]    [Provider]
Middleware     [Customer]   [Customer]    [Provider]    [Provider]
OS             [Customer]   [Customer]    [Provider]    [Provider]
Virtualization [Customer]   [Provider]    [Provider]    [Provider]
Servers        [Customer]   [Provider]    [Provider]    [Provider]
Storage        [Customer]   [Provider]    [Provider]    [Provider]
Networking     [Customer]   [Provider]    [Provider]    [Provider]
                       * customer still owns its data, users and configuration
```

| Point | IaaS | PaaS | SaaS |
|---|---|---|---|
| Provides | Virtual machines, storage, networks | Platform to develop/deploy apps | Ready-to-use application |
| User | System administrators | Developers | End users |
| Control | High | Medium | Low |
| Examples | AWS EC2, Azure VMs, Google Compute Engine, DigitalOcean | Google App Engine, Heroku, Azure App Service | Gmail, Microsoft 365, Salesforce, Zoom |
| Banking use | Hosting core-banking DR servers | Building a mobile-banking API | Email, HR, CRM |

Others: FaaS/serverless (AWS Lambda), DBaaS (Amazon RDS), DaaS (desktop), STaaS (storage), XaaS.

---

### Q2. ⭐⭐⭐ Explain cloud deployment models. Which would you recommend for a central bank?

| Model | Owner/user | Pros | Cons | Example |
|---|---|---|---|---|
| **Public** | Provider, shared by many tenants | Low cost, elastic, no capex | Less control, data-residency/compliance concerns | AWS, Azure, GCP |
| **Private** | Single organization (on-premises or hosted) | Control, security, compliance | Expensive, limited elasticity | OpenStack, VMware in own DC |
| **Community** | Group of organizations with shared concerns | Shared cost, common compliance | Limited to members | Government cloud for ministries, shared bank cloud |
| **Hybrid** | Mix of two or more | Sensitive data private, burst to public | Complex integration and security | Core banking private + public cloud for analytics |
| **Multi-cloud** | Several public providers | Avoid lock-in, resilience | Management complexity | — |

**Recommendation for Bangladesh Bank:** a **private cloud** (or government community cloud in a national data center) for core banking, RTGS, payment systems and customer data, because of data sovereignty, regulatory control and security; **hybrid** use of public SaaS for non-sensitive workloads (email filtering, collaboration, training) after a risk assessment.

---

### Q3. ⭐⭐⭐ What is virtualization? Explain Type 1 and Type 2 hypervisors.

**Virtualization:** creating virtual versions of hardware (servers, storage, network) so multiple isolated **virtual machines** run on one physical machine.

```
   Type 1 (bare-metal)                 Type 2 (hosted)
 ┌──────┐ ┌──────┐ ┌──────┐         ┌──────┐ ┌──────┐
 │ VM 1 │ │ VM 2 │ │ VM 3 │         │ VM 1 │ │ VM 2 │
 └──────┘ └──────┘ └──────┘         └──────┘ └──────┘
 ┌──────────────────────────┐       ┌──────────────────┐
 │       Hypervisor         │       │    Hypervisor    │
 └──────────────────────────┘       ├──────────────────┤
 ┌──────────────────────────┐       │     Host OS      │
 │        Hardware          │       ├──────────────────┤
 └──────────────────────────┘       │     Hardware     │
                                    └──────────────────┘
```

| Point | Type 1 | Type 2 |
|---|---|---|
| Runs on | Directly on hardware | On a host OS |
| Performance | High | Lower (extra OS layer) |
| Security | Stronger (small attack surface) | Depends on host OS |
| Use | Data centers, enterprise servers | Desktops, testing, learning |
| Examples | VMware ESXi, Hyper-V, Xen, KVM | VirtualBox, VMware Workstation, Parallels |

**Types of virtualization:** server, storage (SAN virtualization), network (SDN, VLAN, NFV), desktop (VDI), application, OS-level (containers).

**Benefits:** server consolidation (higher utilization, lower power/space), isolation, fast provisioning, snapshots, live migration, easier DR.

---

### Q4. ⭐⭐⭐ Differentiate Virtual Machines and Containers. What is Docker?

```
   Virtual Machines                      Containers
 ┌───────┐┌───────┐┌───────┐          ┌───────┐┌───────┐┌───────┐
 │ App A ││ App B ││ App C │          │ App A ││ App B ││ App C │
 │ Bins/ ││ Bins/ ││ Bins/ │          │ Bins/ ││ Bins/ ││ Bins/ │
 │ Libs  ││ Libs  ││ Libs  │          │ Libs  ││ Libs  ││ Libs  │
 │Guest OS││Guest OS││Guest OS│        └───────┘└───────┘└───────┘
 └───────┘└───────┘└───────┘          ┌──────────────────────────┐
 ┌──────────────────────────┐          │  Container engine (Docker)│
 │        Hypervisor        │          ├──────────────────────────┤
 ├──────────────────────────┤          │  Host OS (shared kernel) │
 │  Host OS / Hardware      │          ├──────────────────────────┤
 └──────────────────────────┘          │        Hardware          │
                                       └──────────────────────────┘
```

| Point | Virtual Machine | Container |
|---|---|---|
| Virtualizes | Hardware | Operating system |
| OS | Full guest OS per VM | Shares host kernel |
| Size | GBs | MBs |
| Boot time | Minutes | Seconds / milliseconds |
| Isolation | Strong (hardware-level) | Process-level (namespaces, cgroups) |
| Density | Tens per host | Hundreds per host |
| Portability | Less portable | "Build once, run anywhere" |
| Use | Different OSes, strong isolation, legacy apps | Microservices, CI/CD, cloud-native apps |

**Docker:** an open-source platform to build, ship and run applications in containers.

```dockerfile
# Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```
```bash
docker build -t bank-api:1.0 .
docker run -d -p 8000:8000 bank-api:1.0
docker ps
docker push registry.example.com/bank-api:1.0
```

**Components:** Docker Engine (daemon), client (CLI), images, containers, registry (Docker Hub), volumes, networks, Docker Compose (multi-container apps). **Kubernetes** orchestrates containers at scale (pods, deployments, services, auto-scaling, self-healing).

---

### Q5. ⭐⭐⭐ 🧮 Explain RAID levels 0, 1, 5, 6 and 10 with diagrams.

```
RAID 0 (striping)          RAID 1 (mirroring)
 Disk1   Disk2              Disk1   Disk2
 [A1]    [A2]               [A1]    [A1]
 [A3]    [A4]               [A2]    [A2]

RAID 5 (distributed parity, min 3)
 Disk1   Disk2   Disk3
 [A1]    [A2]    [Ap]
 [B1]    [Bp]    [B2]
 [Cp]    [C1]    [C2]           Ap = A1 ⊕ A2

RAID 6 (dual parity, min 4)
 Disk1   Disk2   Disk3   Disk4
 [A1]    [A2]    [Ap]    [Aq]
 [B1]    [Bp]    [Bq]    [B2]

RAID 10 (mirror, then stripe, min 4)
 ┌─ Mirror 1 ─┐  ┌─ Mirror 2 ─┐
 Disk1  Disk2    Disk3  Disk4
 [A1]   [A1]     [A2]   [A2]
```

| Level | Technique | Min disks | Usable capacity | Fault tolerance | Read / Write | Use |
|---|---|---|---|---|---|---|
| 0 | Striping | 2 | n × D | None | Excellent / Excellent | Temporary, video editing |
| 1 | Mirroring | 2 | D (50%) | 1 disk | Good / Moderate | OS disks, small DBs |
| 5 | Striping + distributed parity | 3 | (n − 1) × D | 1 disk | Good / Slower (parity) | File servers |
| 6 | Striping + double parity | 4 | (n − 2) × D | 2 disks | Good / Slowest | Archives, large arrays |
| 10 | Mirror + stripe | 4 | n × D / 2 | 1 per mirror (up to n/2) | Excellent / Good | Databases, core banking |

🧮 **Problem:** eight 4 TB disks. Usable capacity: RAID 0 = 32 TB; RAID 1 (four mirrored pairs) = 16 TB; RAID 5 = 28 TB; RAID 6 = 24 TB; RAID 10 = 16 TB.

🧮 **Parity recovery (RAID 5):** A1 = 1011, A2 = 0110 → Ap = 1101. If Disk 2 fails: A2 = A1 ⊕ Ap = 1011 ⊕ 1101 = **0110** ✔

**Remember:** RAID is **not a backup** (it doesn't protect against deletion, corruption, ransomware or site loss).

---

### Q6. ⭐⭐ Differentiate DAS, NAS and SAN.

| Point | DAS | NAS | SAN |
|---|---|---|---|
| Connection | Directly attached (SATA, SAS, USB) | Ethernet LAN | Dedicated network (Fibre Channel, iSCSI, FCoE) |
| Access level | Block | **File** (NFS, SMB/CIFS) | **Block** |
| Sharing | Single server | Many clients | Many servers |
| Performance | High for one host | Moderate | Very high, low latency |
| Cost / complexity | Low | Medium | High |
| Scalability | Low | Medium | High |
| Use | Small servers | File sharing, home directories | Databases, virtualization, core banking |

**Object storage** (Amazon S3, Ceph): flat namespace, objects + metadata + unique ID via REST API, highly scalable and durable; used for backups, archives, media, data lakes.

---

### Q7. ⭐⭐⭐ Explain load balancing. Describe common algorithms.

**Load balancer:** distributes incoming traffic across multiple servers to improve performance, availability and scalability; performs health checks and removes failed servers.

```
                    ┌────────────► Server 1 ✔
 Clients ──► Load ──┼────────────► Server 2 ✔
            Balancer└────────────► Server 3 ✘ (health check failed → removed)
```

| Algorithm | How | Best when |
|---|---|---|
| Round robin | Each server in turn | Identical servers, similar requests |
| Weighted round robin | Proportional to weights (capacity) | Servers of different capacity |
| Least connections | Fewest active connections | Long-lived/variable sessions |
| Least response time | Fastest response + fewest connections | Performance-sensitive |
| IP hash | Hash of client IP → server | Session persistence ("sticky") |
| Random | Random choice | Simple, large pools |

**Types:** hardware (F5, Citrix ADC) vs software (NGINX, HAProxy); L4 (TCP/UDP) vs L7 (HTTP: URL, headers, cookies); **Global Server Load Balancing (GSLB)** via DNS across data centers (e.g. primary DC and DR site).

**Extra functions:** SSL/TLS offloading, health monitoring, DDoS mitigation, caching, compression.

---

### Q8. ⭐⭐⭐ 🧮 Differentiate High Availability and Fault Tolerance. Calculate availability.

| Point | High Availability | Fault Tolerance |
|---|---|---|
| Goal | Minimize downtime | Zero downtime, zero data loss |
| On failure | Brief interruption during failover | Seamless, no interruption |
| Technique | Clustering, failover, load balancing, replication | Full hardware/software redundancy, lock-step execution |
| Cost | Moderate | High |
| Example | Active-passive DB cluster with automatic failover in 30 s | Redundant mainframe CPUs, VMware FT |

🧮 **Availability calculations:**

**(a)** MTBF = 2000 h, MTTR = 4 h → A = 2000 / 2004 = **99.80%**

**(b) Downtime for 99.95% per year:** 0.0005 × 8760 h = 4.38 h ≈ **4 h 23 min**

**(c) Series system** (web server 99.9% → app server 99.9% → DB 99.5%; all required):\
A = 0.999 × 0.999 × 0.995 = **99.30%** (weaker than the weakest component)

**(d) Parallel system** (two DB servers at 99.5% each, either sufficient):\
A = 1 − (1 − 0.995)² = 1 − 0.000025 = **99.9975%**

| Availability | Downtime / year |
|---|---|
| 99% | 3.65 days |
| 99.9% | 8.76 hours |
| 99.99% | 52.56 minutes |
| 99.999% | 5.26 minutes |

---

### Q9. ⭐⭐⭐ Explain backup types and strategies.

| Type | What is copied | Backup time / space | Restore |
|---|---|---|---|
| **Full** | All data | Longest, most space | Fastest (one set) |
| **Incremental** | Changes since **last backup of any type** | Fastest, least space | Slowest (full + every incremental) |
| **Differential** | Changes since **last full** | Grows daily | Full + latest differential |
| **Mirror** | Exact real-time copy | — | Fast, but deletions replicate too |
| **Snapshot** | Point-in-time image (copy-on-write) | Very fast | Fast, usually same storage |

🧮 **Example:** full backup on Sunday; failure on Thursday morning.
- Incremental strategy: restore Sunday full + Mon + Tue + Wed incrementals (4 sets).
- Differential strategy: restore Sunday full + Wednesday differential (2 sets).

**Best practices:** 3-2-1 rule (3 copies, 2 media, 1 off-site) plus one **offline/immutable** copy against ransomware; encrypt backups; test restores regularly; define retention (GFS: grandfather-father-son); document RPO/RTO.

---

### Q10. ⭐⭐⭐ Explain Disaster Recovery: RTO, RPO, DR sites. Differentiate BCP and DRP.

```
     Last good backup        Disaster           Service restored
           │◄──── RPO ──────►│◄────── RTO ──────►│
  ─────────┴─────────────────┴───────────────────┴──────────► time
           (data lost in this window)  (downtime)
```

- **RPO (Recovery Point Objective):** maximum tolerable data loss. RPO = 0 needs synchronous replication.
- **RTO (Recovery Time Objective):** maximum tolerable downtime.
- **MTD (Maximum Tolerable Downtime):** RTO must be less than MTD.

| DR site | Equipment | Data | Activation time | Cost |
|---|---|---|---|---|
| **Hot** | Fully equipped, running | Real-time/near-real-time replication | Minutes | Highest |
| **Warm** | Hardware & network installed | Restored from recent backup | Hours to a day | Medium |
| **Cold** | Space, power, cooling only | Must bring hardware and data | Days to weeks | Lowest |
| **Cloud DR (DRaaS)** | On-demand cloud resources | Replicated to cloud | Minutes to hours | Pay-as-you-go |

**Replication:** synchronous (zero data loss, needs low latency, short distance) vs asynchronous (small data loss, long distance).

| Point | BCP | DRP |
|---|---|---|
| Scope | Whole business (people, processes, facilities, IT, communication) | IT systems, data, infrastructure |
| Goal | Keep critical business functions running | Restore IT after a disaster |
| Relationship | Umbrella plan | Subset of BCP |
| Starts with | Business Impact Analysis (BIA), risk assessment | RTO/RPO from BIA |
| Example | Alternate branch, manual processing, staff relocation, crisis communication | Fail over core banking to the DR data center |

**BCP lifecycle:** policy → BIA → risk assessment → strategy → plan development → training & awareness → **testing** (tabletop, walkthrough, simulation, parallel, full interruption) → maintenance.

---

### Q11. ⭐⭐ Describe the architecture and components of a modern data center.

| Area | Components |
|---|---|
| **Compute** | Rack/blade servers, hyper-converged infrastructure (HCI), virtualization hosts |
| **Storage** | SAN, NAS, object storage, backup appliances, tape libraries |
| **Network** | Spine-leaf switches, core routers, firewalls, load balancers, multiple ISPs, SDN |
| **Power** | Utility feeds (A/B), UPS, diesel generators, PDUs, automatic transfer switches (ATS) |
| **Cooling** | CRAC/CRAH units, hot/cold aisle containment, raised floor, in-row/liquid cooling |
| **Physical security** | Perimeter fencing, guards, biometric/card access, mantraps, CCTV |
| **Fire protection** | Smoke detection (VESDA), clean-agent suppression (FM-200, Novec 1230, inert gas) |
| **Monitoring** | DCIM (Data Center Infrastructure Management), NOC, environmental sensors |

**Tier classification (Uptime Institute):**

| Tier | Description | Redundancy | Availability | Downtime/yr |
|---|---|---|---|---|
| I | Basic capacity | N | 99.671% | 28.8 h |
| II | Redundant components | N+1 (components) | 99.741% | 22 h |
| III | Concurrently maintainable | N+1, multiple paths | 99.982% | 1.6 h |
| IV | Fault tolerant | 2N / 2N+1 | 99.995% | 26.3 min |

**Efficiency metric:** PUE = Total facility power / IT power (ideal 1.0; typical 1.2–1.8).

**Banking context:** banks typically run a **primary DC**, a **near DR** (synchronous replication, same city) and a **far DR** (asynchronous, different seismic zone/city).

---

### Q12. ⭐⭐⭐ 📜 Bangladesh Bank has internal client-server systems that communicate with a mail server, a DNS server and a web server. Draw a diagram showing how firewalls should secure these servers. *(BB AD ICT 2025 written)*

**Design principle:** place every server that must be reachable from the Internet (web, mail relay, public DNS) in a **DMZ** between two firewalls, and keep internal application and database servers behind the second (internal) firewall. A compromised DMZ server then gives no direct path to the core network (**defence in depth**).

```
                                   INTERNET
                                       |
                              +-----------------+
                              |  Border router  |  (ACLs, anti-spoofing, DDoS scrubbing upstream)
                              +-----------------+
                                       |
                        +-----------------------------+
                        |  External firewall (NGFW)   |  allow only: 443 -> web, 25 -> mail relay,
                        |  + IPS                      |  53 -> DNS; deny everything else
                        +-----------------------------+
                                       |
       ==================================  DMZ  ===================================
          |                    |                     |                    |
   +-------------+     +---------------+     +---------------+     +-------------+
   | Web server  |     | Mail relay /  |     | Public DNS    |     | Reverse     |
   | (behind WAF)|     | email gateway |     | (authoritative|     | proxy / WAF |
   +-------------+     | (spam, AV)    |     |  only)        |     +-------------+
                       +---------------+     +---------------+
       ===========================================================================
                                       |
                        +-----------------------------+
                        |  Internal firewall          |  DMZ -> inside only on specific ports
                        |  (different vendor ideal)   |  (web -> app 8443, relay -> mail 25)
                        +-----------------------------+
                                       |
        +------------------+-------------------+-------------------+------------------+
        |                  |                   |                   |                  |
 +-------------+   +---------------+   +---------------+   +---------------+   +-------------+
 | Internal    |   | Application   |   | Database      |   | Internal mail |   | Internal    |
 | clients     |   | servers       |   | servers (most |   | server        |   | DNS / AD    |
 | (staff PCs) |   |               |   | protected)    |   | (Exchange)    |   |             |
 +-------------+   +---------------+   +---------------+   +---------------+   +-------------+
        \_______________________ SIEM / SOC monitors logs from all zones ____________________/
```

**Firewall rules (examples):**

| From → To | Allowed | Reason |
|---|---|---|
| Internet → web server (DMZ) | TCP 443 (and 80 redirected to 443) | Public website |
| Internet → mail relay (DMZ) | TCP 25 | Incoming email |
| Internet → public DNS (DMZ) | UDP/TCP 53 | Name resolution for bank domains |
| DMZ web → internal app server | Only the specific app port | Web tier calls the business logic |
| DMZ relay → internal mail server | TCP 25 | Deliver filtered mail |
| Internal clients → Internet | Through a proxy (HTTP/HTTPS) | Content filtering, malware scanning |
| Internet → internal network | **Denied** | Default deny |
| Any → database servers | Only from application servers | Least privilege |

**Additional controls:** NGFW with **IPS**, **WAF** for the web server, email gateway with anti-spam/anti-malware and SPF/DKIM/DMARC, **split DNS** (public DNS answers only public names), VLAN segmentation inside, a separate highly restricted zone for SWIFT/payment systems, VPN with MFA for remote access, centralised logging to a **SIEM**, regular patching and VA/PT. Firewall and IDS/IPS types: Security_Written Q6.

---

# Part C: Last-Minute Cheat Sheet

- **NIST 5 characteristics:** on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service.
- **Service models:** IaaS (VMs: EC2) → PaaS (platform: App Engine, Heroku) → SaaS (apps: Gmail, M365). Control decreases left to right. FaaS = serverless (Lambda).
- **Deployment:** public, private, community, hybrid (cloud bursting), multi-cloud.
- **Shared responsibility:** provider = security OF the cloud; customer = security IN the cloud (data always customer's).
- **Elasticity** (automatic) vs **scalability** (capacity). Scale up (vertical) vs scale out (horizontal).
- **Hypervisor:** Type 1 bare-metal (ESXi, Hyper-V, Xen, KVM) vs Type 2 hosted (VirtualBox, Workstation).
- **Virtualization types:** full, para (modified guest), hardware-assisted (VT-x, AMD-V), OS-level (containers).
- **Containers:** share host kernel; namespaces + cgroups; MBs; seconds. **Docker:** Dockerfile → image → container; registry; volume; compose. **Kubernetes:** pods, orchestration.
- **RAID 0** stripe (no FT) · **RAID 1** mirror (50%) · **RAID 5** distributed parity (min 3, n − 1, 1 failure) · **RAID 6** double parity (min 4, n − 2, 2 failures) · **RAID 10** mirror + stripe (min 4, 50%). RAID ≠ backup.
- **Storage:** DAS (direct), NAS (file, NFS/SMB), SAN (block, FC/iSCSI), object (S3, HTTP API).
- **Thin provisioning**, **deduplication**, **tiering**, **snapshots**.
- **Load balancing algorithms:** round robin, weighted RR, least connections, least response time, IP hash (sticky). L4 vs L7. GSLB across sites.
- **Availability** = MTBF / (MTBF + MTTR). Series: multiply. Parallel: 1 − Π(1 − Aᵢ).
- **Nines:** 99% 3.65 d · 99.9% 8.76 h · 99.99% 52.6 min · 99.999% 5.26 min.
- **HA** (brief failover) vs **FT** (no interruption). Active-active vs active-passive; heartbeat; split-brain → quorum/fencing. Avoid SPOF; N+1, 2N.
- **Backups:** full; incremental (since last any, slow restore); differential (since last full); 3-2-1 rule; immutable/offline copy.
- **RPO** = data loss tolerance; **RTO** = downtime tolerance. RPO 0 → synchronous replication.
- **DR sites:** hot (minutes), warm (hours), cold (days), DRaaS.
- **BCP ⊃ DRP.** BIA identifies critical functions and RTO/RPO. Test plans: tabletop → simulation → parallel → full interruption.
- **Uptime Tiers:** I 99.671%, II 99.741%, III 99.982% (concurrently maintainable), IV 99.995% (fault tolerant).
- **PUE** = total facility power / IT power (ideal 1.0).
- **DC components:** UPS (bridge), generator (long-term), PDU, CRAC, hot/cold aisles, FM-200, VESDA, DCIM. Network: spine-leaf.
