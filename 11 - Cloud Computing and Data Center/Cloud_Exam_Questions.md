# ☁️ Cloud Computing & Data Center: Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 11):** IaaS, PaaS, SaaS · Public, Private, Hybrid Cloud · Virtualization, Virtual Machine · Container, Hypervisor, Docker · RAID, Storage Technologies · Load Balancing, High Availability · Fault Tolerance, Backup · Disaster Recovery · Data Center Architecture · Business Continuity Planning
> (Reference texts: Buyya, Vecchiola & Selvi *Mastering Cloud Computing*; Erl *Cloud Computing: Concepts, Technology & Architecture*; NIST SP 800-145; Uptime Institute Tier Standard; TIA-942)
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written / Problem-solving bank with full model answers. Part C is a cheat sheet for the night before.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a-mcq-preliminary)
  - [A1. Cloud Basics, Service and Deployment Models](#a1-cloud-basics-service-and-deployment-models)
  - [A2. Virtualization, Hypervisors, Containers, Docker](#a2-virtualization-hypervisors-containers-docker)
  - [A3. RAID and Storage Technologies](#a3-raid-and-storage-technologies)
  - [A4. Load Balancing, High Availability, Fault Tolerance](#a4-load-balancing-high-availability-fault-tolerance)
  - [A5. Backup, DR, BCP, Data Center](#a5-backup-dr-bcp-data-center)
- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

## A1. Cloud Basics, Service and Deployment Models

**1.** ⭐ Which is NOT one of NIST's five essential characteristics of cloud computing?
- (a) On-demand self-service
- (b) Broad network access
- (c) Resource pooling
- (d) Fixed long-term contracts

<details><summary>Answer</summary>

**(d).** The five: on-demand self-service, broad network access, resource pooling (multi-tenancy), rapid elasticity, measured service (pay-as-you-go). Defined in **NIST SP 800-145**.
</details>

**2.** ⭐ Amazon EC2 and Google Compute Engine are examples of:
- (a) SaaS
- (b) PaaS
- (c) IaaS
- (d) FaaS

<details><summary>Answer</summary>

**(c) IaaS:** virtual machines, storage, networks. The customer manages OS and above.
</details>

**3.** ⭐ Google App Engine, Heroku and AWS Elastic Beanstalk are examples of:
- (a) IaaS
- (b) PaaS
- (c) SaaS
- (d) DaaS

<details><summary>Answer</summary>

**(b) PaaS:** provider manages runtime, OS, middleware; the customer deploys code and manages data.
</details>

**4.** ⭐ Gmail, Microsoft 365 and Salesforce are:
- (a) IaaS
- (b) PaaS
- (c) SaaS
- (d) Private cloud

<details><summary>Answer</summary>

**(c) SaaS:** complete application over the Internet; the customer manages only data/users/settings.
</details>

**5.** ⭐ In which service model does the customer have the MOST control (and responsibility)?
- (a) SaaS
- (b) PaaS
- (c) IaaS
- (d) All equal

<details><summary>Answer</summary>

**(c) IaaS.** Control decreases IaaS → PaaS → SaaS; provider responsibility increases. On-premises = customer manages everything.
</details>

**6.** AWS Lambda and Azure Functions belong to:
- (a) Serverless / Function as a Service (FaaS)
- (b) IaaS
- (c) DaaS
- (d) Private cloud

<details><summary>Answer</summary>

**(a) FaaS (serverless):** run code in response to events, billed per execution; no server management.
</details>

**7.** ⭐ A cloud shared by several organizations with common concerns (e.g. several banks with the same regulatory requirements) is a:
- (a) Public cloud
- (b) Private cloud
- (c) Community cloud
- (d) Hybrid cloud

<details><summary>Answer</summary>

**(c) Community cloud.** Hybrid = combination of two or more (e.g. private + public), with data/app portability.
</details>

**8.** Temporarily using public cloud resources when the private cloud reaches capacity is called:
- (a) Cloud bursting
- (b) Cloud washing
- (c) Cloud locking
- (d) Multi-tenancy

<details><summary>Answer</summary>

**(a) Cloud bursting** (a hybrid cloud pattern).
</details>

**9.** ⭐ Ability to automatically add or remove resources according to demand is:
- (a) Scalability only
- (b) Elasticity
- (c) Availability
- (d) Portability

<details><summary>Answer</summary>

**(b) Elasticity** (dynamic, automatic). Scalability = ability to handle growth. **Vertical scaling** = bigger machine (scale up); **horizontal** = more machines (scale out).
</details>

**10.** Dependence on one cloud provider's proprietary services, making migration hard, is:
- (a) Vendor lock-in
- (b) Multi-tenancy
- (c) Federation
- (d) Interoperability

<details><summary>Answer</summary>

**(a) Vendor lock-in.** Mitigations: open standards, containers, multi-cloud.
</details>

**11.** In the cloud shared responsibility model for IaaS, who is responsible for patching the guest OS?
- (a) Cloud provider
- (b) Customer
- (c) Neither
- (d) The hypervisor

<details><summary>Answer</summary>

**(b) Customer.** Provider secures the physical data center, hardware and hypervisor ("security **of** the cloud"); customer secures what they put **in** the cloud.
</details>

**12.** Processing data near its source (IoT devices, branch) instead of a central cloud is:
- (a) Grid computing
- (b) Edge computing
- (c) Mainframe computing
- (d) Utility computing

<details><summary>Answer</summary>

**(b) Edge computing** (fog computing = intermediate layer). Reduces latency and bandwidth.
</details>

## A2. Virtualization, Hypervisors, Containers, Docker

**13.** ⭐ A hypervisor that runs directly on hardware is:
- (a) Type 1 (bare-metal)
- (b) Type 2 (hosted)
- (c) Container engine
- (d) Emulator

<details><summary>Answer</summary>

**(a) Type 1:** VMware ESXi, Microsoft Hyper-V, Xen, KVM. **Type 2** runs on a host OS: VirtualBox, VMware Workstation, Parallels. Type 1 = better performance & security (data centers).
</details>

**14.** In ______ virtualization, the guest OS is modified to make hypercalls to the hypervisor.
- (a) Full
- (b) Para-
- (c) Hardware-assisted
- (d) OS-level

<details><summary>Answer</summary>

**(b) Paravirtualization** (e.g. Xen PV). Full virtualization = unmodified guest (binary translation). Hardware-assisted = Intel VT-x / AMD-V.
</details>

**15.** ⭐ Containers differ from VMs because containers:
- (a) Each include a full guest OS
- (b) Share the host OS kernel and package only the app + dependencies
- (c) Need a Type 2 hypervisor
- (d) Are slower to start

<details><summary>Answer</summary>

**(b).** Containers are lightweight (MBs), start in seconds, but offer weaker isolation than VMs. Linux features: **namespaces** (isolation) and **cgroups** (resource limits).
</details>

**16.** ⭐ A read-only template from which Docker containers are created is a:
- (a) Dockerfile
- (b) Docker image
- (c) Docker volume
- (d) Docker registry

<details><summary>Answer</summary>

**(b) Image** (built in layers). **Dockerfile** = build instructions; **container** = running instance of an image; **registry** = image storage (Docker Hub); **volume** = persistent storage.
</details>

**17.** Which tool orchestrates containers across a cluster (scheduling, scaling, self-healing)?
- (a) Git
- (b) Kubernetes
- (c) Jenkins
- (d) Ansible

<details><summary>Answer</summary>

**(b) Kubernetes (K8s).** Smallest deployable unit = **Pod**. Others: Docker Swarm, OpenShift. Ansible = configuration management; Jenkins = CI/CD.
</details>

**18.** Moving a running VM from one physical host to another without downtime is:
- (a) Cold migration
- (b) Live migration (e.g. VMware vMotion)
- (c) Snapshotting
- (d) Cloning

<details><summary>Answer</summary>

**(b) Live migration.** Snapshot = point-in-time state of a VM (not a substitute for backup).
</details>

**19.** The command to run a container from the `nginx` image, mapping host port 8080 to container port 80, is:
- (a) `docker build -p 80:8080 nginx`
- (b) `docker run -d -p 8080:80 nginx`
- (c) `docker pull 8080 nginx`
- (d) `docker exec nginx 8080`

<details><summary>Answer</summary>

**(b)** `-p host:container`, `-d` = detached. Other commands: `docker ps`, `docker images`, `docker stop`, `docker logs`, `docker compose up`.
</details>

## A3. RAID and Storage Technologies

**20.** ⭐ RAID 0 provides:
- (a) Mirroring
- (b) Striping without redundancy
- (c) Parity
- (d) Double parity

<details><summary>Answer</summary>

**(b) Striping:** best performance, **no fault tolerance**; one disk failure loses everything. Capacity = n × disk.
</details>

**21.** ⭐ RAID 1 provides:
- (a) Striping
- (b) Mirroring
- (c) Distributed parity
- (d) No redundancy

<details><summary>Answer</summary>

**(b) Mirroring:** 50% usable capacity, survives one disk failure (per mirror pair), fast reads.
</details>

**22.** ⭐ RAID 5 requires a minimum of ______ disks and can tolerate ______ disk failure(s).
- (a) 2; 1
- (b) 3; 1
- (c) 4; 2
- (d) 3; 2

<details><summary>Answer</summary>

**(b) 3 disks, 1 failure:** block striping with **distributed parity**. Usable = (n − 1) × disk. **RAID 6** = double parity, min 4 disks, tolerates 2 failures, usable (n − 2).
</details>

**23.** 🧮 Six 2 TB disks in RAID 6 give usable capacity:
- (a) 12 TB
- (b) 10 TB
- (c) 8 TB
- (d) 6 TB

<details><summary>Answer</summary>

**(c) 8 TB** = (6 − 2) × 2 TB. RAID 5 would give 10 TB; RAID 10 gives 6 TB.
</details>

**24.** RAID 10 (1+0) is:
- (a) Mirrored disks that are then striped
- (b) Striped disks with parity
- (c) Single disk
- (d) Mirroring only with 3 disks

<details><summary>Answer</summary>

**(a) Stripe of mirrors:** min 4 disks, 50% capacity, high performance + redundancy; preferred for databases (no parity write penalty).
</details>

**25.** ⭐ Which storage provides block-level access over a dedicated high-speed network (Fibre Channel / iSCSI)?
- (a) DAS
- (b) NAS
- (c) SAN
- (d) Object storage

<details><summary>Answer</summary>

**(c) SAN.** **NAS** = file-level access over LAN (NFS, SMB/CIFS). **DAS** = directly attached (no network). **Object storage** (S3) = objects with metadata via HTTP APIs, massively scalable.
</details>

**26.** Amazon S3 is an example of:
- (a) Block storage
- (b) File storage
- (c) Object storage
- (d) Tape storage

<details><summary>Answer</summary>

**(c) Object storage.** EBS = block; EFS = file.
</details>

**27.** Allocating storage on demand as data is written, rather than all upfront, is:
- (a) Thick provisioning
- (b) Thin provisioning
- (c) Deduplication
- (d) Tiering

<details><summary>Answer</summary>

**(b) Thin provisioning.** **Deduplication** stores identical data only once. **Tiering** moves data between fast and cheap media by usage.
</details>

## A4. Load Balancing, High Availability, Fault Tolerance

**28.** ⭐ A load-balancing algorithm that sends each new request to the server with the fewest active connections is:
- (a) Round robin
- (b) Least connections
- (c) IP hash
- (d) Random

<details><summary>Answer</summary>

**(b) Least connections.** Round robin = in turn; weighted round robin = by capacity; IP hash = same client → same server (session persistence/"sticky").
</details>

**29.** A Layer 7 load balancer can route based on:
- (a) Only IP and port
- (b) HTTP headers, URL path, cookies
- (c) MAC address only
- (d) Nothing

<details><summary>Answer</summary>

**(b).** L4 load balancers use IP/port (faster); L7 inspect application content (e.g. `/api` → API servers). Examples: HAProxy, NGINX, F5, AWS ALB (L7) / NLB (L4).
</details>

**30.** ⭐ 🧮 An availability of 99.99% ("four nines") allows approximately how much downtime per year?
- (a) 8.76 hours
- (b) 52.6 minutes
- (c) 5.26 minutes
- (d) 3.65 days

<details><summary>Answer</summary>

**(b) ≈ 52.6 minutes.** 99% = 3.65 days; 99.9% = 8.76 hours; 99.99% = 52.6 min; 99.999% = 5.26 min.
</details>

**31.** ⭐ 🧮 Availability formula using MTBF and MTTR is:
- (a) MTTR / MTBF
- (b) MTBF / (MTBF + MTTR)
- (c) MTBF × MTTR
- (d) (MTBF − MTTR) / MTBF

<details><summary>Answer</summary>

**(b) MTBF / (MTBF + MTTR).** E.g. MTBF = 999 h, MTTR = 1 h → 99.9%.
</details>

**32.** 🧮 Two independent servers in parallel each have 99% availability. The combined availability (either one sufficient) is:
- (a) 98.01%
- (b) 99%
- (c) 99.99%
- (d) 100%

<details><summary>Answer</summary>

**(c) 99.99%** = 1 − (0.01 × 0.01). In **series** (both needed): 0.99 × 0.99 = 98.01%.
</details>

**33.** ⭐ High availability vs fault tolerance:
- (a) Same thing
- (b) HA minimizes downtime (brief interruption possible during failover); FT continues with zero interruption via full redundancy
- (c) FT allows longer downtime
- (d) HA requires no redundancy

<details><summary>Answer</summary>

**(b).** FT is costlier (e.g. lock-step redundant hardware). HA uses clustering and failover.
</details>

**34.** In an active-passive cluster:
- (a) All nodes serve traffic simultaneously
- (b) The standby node takes over only when the active node fails
- (c) No failover exists
- (d) Nodes are in different clouds always

<details><summary>Answer</summary>

**(b).** Active-active: all nodes serve load (better utilization, need load balancing). **Heartbeat** messages detect failure; **split-brain** = both think they are active (prevented by quorum/fencing).
</details>

**35.** A component whose failure stops the entire system is a:
- (a) Redundant path
- (b) Single point of failure (SPOF)
- (c) Hot spare
- (d) Cluster

<details><summary>Answer</summary>

**(b) SPOF.** Eliminated with redundancy (N+1, 2N): dual power supplies, dual NICs, multiple ISPs, clustered servers.
</details>

## A5. Backup, DR, BCP, Data Center

**36.** ⭐ Which backup copies only the data changed since the last FULL backup?
- (a) Incremental
- (b) Differential
- (c) Mirror
- (d) Full

<details><summary>Answer</summary>

**(b) Differential.** **Incremental** = changed since the last backup of any type (fastest backup, slowest restore: full + all incrementals). Differential restore = full + last differential.
</details>

**37.** ⭐ RPO (Recovery Point Objective) means:
- (a) Maximum tolerable downtime to restore service
- (b) Maximum tolerable data loss measured in time
- (c) Mean time between failures
- (d) Backup storage size

<details><summary>Answer</summary>

**(b) Maximum acceptable data loss** (e.g. RPO 15 min → backups/replication at least every 15 min). **RTO** = maximum acceptable time to restore service.
</details>

**38.** ⭐ A DR site with fully running, synchronized systems ready to take over immediately is a:
- (a) Cold site
- (b) Warm site
- (c) Hot site
- (d) Mobile site

<details><summary>Answer</summary>

**(c) Hot site:** lowest RTO, highest cost. **Warm** = hardware & connectivity, data restored from recent backups (hours). **Cold** = space, power, cooling only (days/weeks).
</details>

**39.** ⭐ The 3-2-1 backup rule says:
- (a) 3 copies of data, on 2 different media, with 1 copy off-site
- (b) 3 backups a day, 2 weekly, 1 monthly
- (c) 3 servers, 2 disks, 1 tape
- (d) 3 TB, 2 TB, 1 TB

<details><summary>Answer</summary>

**(a).** Modern variant: 3-2-1-1-0 (one offline/immutable copy, zero errors after verification), important against ransomware.
</details>

**40.** BCP differs from DRP in that:
- (a) BCP covers only IT recovery
- (b) BCP keeps the entire business functioning during/after disruption; DRP focuses on restoring IT systems and data
- (c) They are identical
- (d) DRP is broader than BCP

<details><summary>Answer</summary>

**(b).** DRP is a **subset** of BCP. **BIA** (Business Impact Analysis) identifies critical functions, impacts and RTO/RPO.
</details>

**41.** ⭐ The Uptime Institute Tier that is "fault tolerant" with 2N+1 redundancy and about 99.995% availability is:
- (a) Tier I
- (b) Tier II
- (c) Tier III
- (d) Tier IV

<details><summary>Answer</summary>

**(d) Tier IV.** Tier I basic (99.671%), Tier II redundant components (99.741%), Tier III concurrently maintainable N+1 (99.982%), Tier IV fault tolerant (99.995%).
</details>

**42.** 🧮 PUE (Power Usage Effectiveness) of a data center using 1.5 MW total facility power and 1.0 MW IT equipment power is:
- (a) 0.67
- (b) 1.5
- (c) 2.5
- (d) 0.5

<details><summary>Answer</summary>

**(b) 1.5** = total facility power / IT equipment power. Ideal = 1.0; lower is better.
</details>

**43.** Arranging racks so that cold air intakes face each other and hot exhausts face each other is:
- (a) Hot aisle / cold aisle containment
- (b) Raised floor only
- (c) Free cooling
- (d) Liquid immersion

<details><summary>Answer</summary>

**(a)** Improves cooling efficiency. Other DC components: UPS, generators, PDUs, CRAC/CRAH units, fire suppression (FM-200, inert gas), access control, CCTV.
</details>

**44.** A UPS in a data center primarily provides:
- (a) Long-term power for days
- (b) Instant power during outages until generators start, plus power conditioning
- (c) Cooling
- (d) Network redundancy

<details><summary>Answer</summary>

**(b).** Generators provide long-term backup power (starting in seconds to a minute).
</details>

**45.** The modern three-layer data-center network topology (access, aggregation, core) is increasingly replaced by:
- (a) Bus topology
- (b) Spine-leaf architecture
- (c) Ring topology
- (d) Token ring

<details><summary>Answer</summary>

**(b) Spine-leaf:** every leaf connects to every spine → predictable low latency, good for east-west (server-to-server) traffic.
</details>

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
