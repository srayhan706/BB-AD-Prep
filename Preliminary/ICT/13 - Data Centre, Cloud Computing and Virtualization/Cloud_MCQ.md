# ☁️ Data Centre, Cloud Computing & Virtualization: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Data Centre, Cloud Computing and Virtualization* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: IaaS, PaaS, SaaS · Public/Private/Hybrid · Virtualization, Hypervisor, Container, Docker · RAID, Storage · Load Balancing, HA, Fault Tolerance · Backup, DR, BCP · Data Centre architecture, Tier levels
> (Reference texts: Thomas Erl *Cloud Computing: Concepts, Technology & Architecture*; NIST SP 800-145; Uptime Institute Tier standard)
>
> **How to use:** Part A is the core bank carried over from the topic notes; Part B is a newer practice set. Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. Cloud Basics, Service and Deployment Models](#a1-cloud-basics-service-and-deployment-models)
  - [A2. Virtualization, Hypervisors, Containers, Docker](#a2-virtualization-hypervisors-containers-docker)
  - [A3. RAID and Storage Technologies](#a3-raid-and-storage-technologies)
  - [A4. Load Balancing, High Availability, Fault Tolerance](#a4-load-balancing-high-availability-fault-tolerance)
  - [A5. Backup, DR, BCP, Data Center](#a5-backup-dr-bcp-data-center)
- [Part B: Practice Set](#part-b-practice-set)
  - [B1. Cloud Concepts, Models and Providers](#b1-cloud-concepts-models-and-providers)
  - [B2. Virtualization and Containers](#b2-virtualization-and-containers)
  - [B3. Storage, RAID and Backup](#b3-storage-raid-and-backup)
  - [B4. High Availability, Load Balancing and Reliability](#b4-high-availability-load-balancing-and-reliability)
  - [B5. Disaster Recovery and Business Continuity](#b5-disaster-recovery-and-business-continuity)
  - [B6. Data Centre Infrastructure](#b6-data-centre-infrastructure)
  - [B7. Cloud Security and Governance](#b7-cloud-security-and-governance)
  - [B8. Previous-Exam Questions](#b8-previous-exam-questions)

---

# Part A: Core MCQs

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

# Part B: Practice Set

## B1. Cloud Concepts, Models and Providers

**46.** ⭐ NIST SP 800-145 defines how many cloud **deployment models**?
- (a) 2
- (b) 3
- (c) 4
- (d) 5

<details><summary>Answer</summary>

**(c) 4:** Public, private, community and hybrid. It also defines 5 essential characteristics and 3 service models (IaaS, PaaS, SaaS).
</details>

**47.** ⭐ A key financial benefit of the cloud is that it converts:
- (a) OpEx into CapEx
- (b) CapEx (buying servers upfront) into OpEx (paying for usage)
- (c) Salaries into hardware
- (d) Taxes into fees

<details><summary>Answer</summary>

**(b) CapEx (buying servers upfront) into OpEx (paying for usage):** It also avoids over-provisioning for peak demand.
</details>

**48.** **Multi-tenancy** in the cloud means:
- (a) One customer per physical server
- (b) Many customers share the same physical infrastructure while being logically isolated from one another
- (c) Many clouds per customer
- (d) Many passwords per user

<details><summary>Answer</summary>

**(b) Many customers share the same physical infrastructure while being logically isolated from one another:** It makes cloud economical, but isolation failures are a key security concern.
</details>

**49.** **Scalability** vs **elasticity**:
- (a) They are the same
- (b) Scalability is the ability to grow capacity; elasticity is automatically scaling up **and down** with demand in near real time
- (c) Elasticity means buying bigger servers only
- (d) Scalability means reducing cost

<details><summary>Answer</summary>

**(b) Scalability is the ability to grow capacity; elasticity is automatically scaling up **and down** with demand in near real time:** Elasticity is one of NIST's five essential characteristics ("rapid elasticity").
</details>

**50.** ⭐ Amazon Web Services (AWS) launched its S3 and EC2 services in:
- (a) 2000
- (b) 2006
- (c) 2010
- (d) 2014

<details><summary>Answer</summary>

**(b) 2006:** Microsoft Azure became generally available in 2010; Google App Engine launched in 2008.
</details>

**51.** Using services from **two or more public cloud providers** (e.g. AWS and Azure) is:
- (a) Hybrid cloud
- (b) Multi-cloud
- (c) Community cloud
- (d) Private cloud

<details><summary>Answer</summary>

**(b) Multi-cloud:** Hybrid cloud combines private (on-premises) and public cloud. Multi-cloud reduces vendor lock-in but adds complexity.
</details>

**52.** In AWS/Azure terms, an **availability zone** is:
- (a) A country
- (b) One or more isolated data centres within a region, with independent power, cooling and network
- (c) A billing account
- (d) A virtual machine

<details><summary>Answer</summary>

**(b) One or more isolated data centres within a region, with independent power, cooling and network:** Deploying across several AZs protects against a single data-centre failure; multi-region protects against regional disasters.
</details>

**53.** Amazon RDS and Azure SQL Database are examples of:
- (a) IaaS
- (b) DBaaS (a PaaS-type managed database)
- (c) SaaS email
- (d) On-premises software

<details><summary>Answer</summary>

**(b) DBaaS (a PaaS-type managed database):** The provider handles patching, backups and replication; the customer manages schema and data.
</details>

**54.** **Spot instances** (AWS) / spot VMs are:
- (a) The most expensive, guaranteed instances
- (b) Deeply discounted spare capacity that the provider can reclaim at short notice
- (c) Free forever
- (d) Physical servers

<details><summary>Answer</summary>

**(b) Deeply discounted spare capacity that the provider can reclaim at short notice:** Use them for fault-tolerant batch jobs. Reserved instances give discounts for a 1–3 year commitment; on-demand is pay-as-you-go.
</details>

**55.** A **cold start** is a known drawback of:
- (a) Tape backup
- (b) Serverless functions (FaaS): the first invocation after idle time is slow while a runtime spins up
- (c) RAID 5
- (d) Bare-metal servers

<details><summary>Answer</summary>

**(b) Serverless functions (FaaS): the first invocation after idle time is slow while a runtime spins up:** Serverless bills per execution and scales to zero, which is cheap for spiky workloads.
</details>

**56.** ⭐ Moving an application to the cloud **without changing it** ("lift and shift") is called:
- (a) Refactoring
- (b) Rehosting
- (c) Repurchasing
- (d) Retiring

<details><summary>Answer</summary>

**(b) Rehosting:** The "6 R's": rehost, replatform, refactor (re-architect), repurchase (move to SaaS), retire, retain.
</details>

**57.** The contract that defines a provider's promised uptime, support response and penalties is the:
- (a) NDA
- (b) SLA (Service Level Agreement)
- (c) MoU
- (d) RFP

<details><summary>Answer</summary>

**(b) SLA (Service Level Agreement):** Example: 99.95% monthly uptime, with service credits if it is missed. Check what the SLA excludes.
</details>

**58.** Amazon S3 Glacier is designed for:
- (a) Low-latency database storage
- (b) Low-cost, long-term archival storage with slower retrieval
- (c) GPU computing
- (d) DNS hosting

<details><summary>Answer</summary>

**(b) Low-cost, long-term archival storage with slower retrieval:** Storage tiers: hot (frequent access), cool/infrequent, archive (Glacier).
</details>

**59.** **Cloud-native** applications are typically built with:
- (a) Single monolithic mainframe programs
- (b) Microservices, containers, CI/CD pipelines and declarative APIs, designed for elasticity and resilience
- (c) Only spreadsheets
- (d) Manual deployment

<details><summary>Answer</summary>

**(b) Microservices, containers, CI/CD pipelines and declarative APIs, designed for elasticity and resilience:** The Cloud Native Computing Foundation (CNCF) hosts Kubernetes and related projects.
</details>

## B2. Virtualization and Containers

**60.** ⭐ Which is a **Type 2 (hosted)** hypervisor?
- (a) VMware ESXi
- (b) Microsoft Hyper-V
- (c) Oracle VirtualBox
- (d) Xen

<details><summary>Answer</summary>

**(c) Oracle VirtualBox:** Type 2 runs on a host OS (VirtualBox, VMware Workstation). Type 1 runs on bare metal (ESXi, Hyper-V, KVM, Xen).
</details>

**61.** Intel **VT-x** and AMD **AMD-V** provide:
- (a) Faster disks
- (b) Hardware-assisted virtualisation, so unmodified guest OSes run efficiently
- (c) Graphics acceleration
- (d) Network encryption

<details><summary>Answer</summary>

**(b) Hardware-assisted virtualisation, so unmodified guest OSes run efficiently:** They made full virtualisation fast without binary translation or paravirtualisation.
</details>

**62.** A VM **snapshot** captures:
- (a) Only the CPU type
- (b) The VM's disk (and optionally memory) state at a point in time, so it can be rolled back
- (c) A screenshot of the desktop
- (d) The hypervisor licence

<details><summary>Answer</summary>

**(b) The VM's disk (and optionally memory) state at a point in time, so it can be rolled back:** Snapshots are not a substitute for backups: they usually live on the same storage.
</details>

**63.** ⭐ Docker containers are isolated on Linux using kernel features called:
- (a) Hypervisors and BIOS
- (b) Namespaces (isolation) and cgroups (resource limits)
- (c) RAID and LVM
- (d) SELinux only

<details><summary>Answer</summary>

**(b) Namespaces (isolation) and cgroups (resource limits):** Containers share the host kernel, so a Linux host cannot natively run Windows containers.
</details>

**64.** The first instruction of most Dockerfiles, which specifies the base image, is:
- (a) RUN
- (b) FROM
- (c) COPY
- (d) CMD

<details><summary>Answer</summary>

**(b) FROM:** Example: `FROM python:3.12-slim`. RUN executes build steps; CMD sets the default runtime command.
</details>

**65.** The public registry from which Docker images are commonly pulled is:
- (a) GitHub Pages
- (b) Docker Hub
- (c) npm
- (d) PyPI

<details><summary>Answer</summary>

**(b) Docker Hub:** Organisations also run private registries (Harbor, ECR, ACR) for their own images.
</details>

**66.** ⭐ In Kubernetes, the **smallest deployable unit** is a:
- (a) Node
- (b) Pod (one or more containers sharing network and storage)
- (c) Cluster
- (d) Namespace

<details><summary>Answer</summary>

**(b) Pod (one or more containers sharing network and storage):** Kubernetes was originally developed by Google (based on its internal Borg system) and is now a CNCF project.
</details>

**67.** **Docker Compose** is used to:
- (a) Build the Linux kernel
- (b) Define and run multi-container applications from a YAML file
- (c) Encrypt containers
- (d) Replace Kubernetes in large clusters

<details><summary>Answer</summary>

**(b) Define and run multi-container applications from a YAML file:** Example: a web container, a database container and a cache container started with one command.
</details>

**68.** **VM sprawl** refers to:
- (a) VMs migrating automatically
- (b) Uncontrolled growth of VMs that are forgotten, unpatched and wasting resources
- (c) Faster VM boot
- (d) Memory sharing

<details><summary>Answer</summary>

**(b) Uncontrolled growth of VMs that are forgotten, unpatched and wasting resources:** Lifecycle management and tagging help control it.
</details>

**69.** **Memory overcommitment** by a hypervisor means:
- (a) Assigning VMs more total RAM than physically exists, relying on not all VMs using it at once
- (b) Removing RAM
- (c) Using RAID for memory
- (d) Encrypting memory

<details><summary>Answer</summary>

**(a) Assigning VMs more total RAM than physically exists, relying on not all VMs using it at once:** Techniques include ballooning, page sharing and swapping. Too much overcommitment causes performance collapse.
</details>

**70.** **VDI (Virtual Desktop Infrastructure)** delivers:
- (a) Physical desktops by post
- (b) Desktop OS sessions running on central servers, accessed remotely from thin clients
- (c) Only web apps
- (d) Storage arrays

<details><summary>Answer</summary>

**(b) Desktop OS sessions running on central servers, accessed remotely from thin clients:** Data stays in the data centre, which banks like for security and branch manageability.
</details>

**71.** **VXLAN** is used for:
- (a) Storage replication
- (b) Network virtualisation: stretching layer-2 segments over layer-3 networks, with about 16 million segment IDs
- (c) Wireless security
- (d) CPU virtualisation

<details><summary>Answer</summary>

**(b) Network virtualisation: stretching layer-2 segments over layer-3 networks, with about 16 million segment IDs:** Its 24-bit VNI gives about 16 million segments, against 4094 for VLANs.
</details>

**72.** A **VM escape** attack is:
- (a) Moving a VM to another host
- (b) Malicious code breaking out of a guest VM to access the hypervisor or other VMs
- (c) Deleting a snapshot
- (d) A failed boot

<details><summary>Answer</summary>

**(b) Malicious code breaking out of a guest VM to access the hypervisor or other VMs:** It is rare but critical. Keep hypervisors patched.
</details>

## B3. Storage, RAID and Backup

**73.** ⭐ 🧮 Four 1 TB disks in **RAID 5** give a usable capacity of:
- (a) 4 TB
- (b) 3 TB
- (c) 2 TB
- (d) 1 TB

<details><summary>Answer</summary>

**(b) 3 TB:** RAID 5 loses one disk's worth to parity: (n − 1) × size.
</details>

**74.** 🧮 Eight 1 TB disks in **RAID 10** give a usable capacity of:
- (a) 8 TB
- (b) 7 TB
- (c) 6 TB
- (d) 4 TB

<details><summary>Answer</summary>

**(d) 4 TB:** Mirroring halves the raw capacity. RAID 10 survives one failure in each mirror pair.
</details>

**75.** **RAID 4** differs from RAID 5 in that RAID 4:
- (a) Uses no parity
- (b) Stores all parity on a single dedicated disk, which becomes a write bottleneck
- (c) Mirrors disks
- (d) Needs two parity disks

<details><summary>Answer</summary>

**(b) Stores all parity on a single dedicated disk, which becomes a write bottleneck:** RAID 5 distributes parity across all disks.
</details>

**76.** ⭐ Why is RAID **not** a backup?
- (a) RAID is too slow
- (b) RAID protects against disk failure, but deletion, corruption, ransomware or a site disaster affect every copy at once
- (c) RAID cannot store data
- (d) RAID is illegal

<details><summary>Answer</summary>

**(b) RAID protects against disk failure, but deletion, corruption, ransomware or a site disaster affect every copy at once:** You still need separate, versioned (ideally offline or immutable) backups.
</details>

**77.** ⭐ **NAS** provides ______ access using protocols such as ______.
- (a) Block; Fibre Channel
- (b) File-level; NFS and SMB/CIFS over Ethernet
- (c) Object; S3 only
- (d) Tape; LTO

<details><summary>Answer</summary>

**(b) File-level; NFS and SMB/CIFS over Ethernet:** SAN provides block access (Fibre Channel or iSCSI); the server sees a raw disk.
</details>

**78.** **iSCSI** carries:
- (a) File-level traffic
- (b) SCSI block-storage commands over standard TCP/IP networks
- (c) Video streams
- (d) Email

<details><summary>Answer</summary>

**(b) SCSI block-storage commands over standard TCP/IP networks:** It is a cheaper SAN alternative to Fibre Channel, using ordinary Ethernet.
</details>

**79.** **Object storage** (e.g. Amazon S3) stores data as:
- (a) Fixed blocks with LUNs
- (b) Objects (data + metadata + unique ID) in a flat namespace, accessed through HTTP APIs
- (c) Files in deep folder trees
- (d) Tape records

<details><summary>Answer</summary>

**(b) Objects (data + metadata + unique ID) in a flat namespace, accessed through HTTP APIs:** It scales almost without limit, which suits backups, images, logs and data lakes.
</details>

**80.** **Data deduplication** in backup systems:
- (a) Encrypts backups
- (b) Stores identical data blocks only once, greatly reducing storage needs
- (c) Duplicates every file twice
- (d) Compresses video only

<details><summary>Answer</summary>

**(b) Stores identical data blocks only once, greatly reducing storage needs:** It is very effective for VM images and repeated full backups.
</details>

**81.** ⭐ 🧮 Full backup on Sunday, **incremental** backups Monday to Saturday. The server fails on Thursday morning. How many backup sets are needed to restore?
- (a) 1
- (b) 2
- (c) 4
- (d) 7

<details><summary>Answer</summary>

**(c) 4:** Sunday full + Monday + Tuesday + Wednesday incrementals. With **differential** backups only 2 sets would be needed (Sunday full + Wednesday differential).
</details>

**82.** **Synchronous** replication to a DR site:
- (a) Has some data loss
- (b) Confirms each write only after both sites have it, giving zero data loss (RPO ≈ 0) but limited distance because of latency
- (c) Works only once a day
- (d) Needs no network

<details><summary>Answer</summary>

**(b) Confirms each write only after both sites have it, giving zero data loss (RPO ≈ 0) but limited distance because of latency:** Asynchronous replication allows longer distances but can lose the last few seconds or minutes of data.
</details>

**83.** **LTO** is a family of:
- (a) SSD drives
- (b) Magnetic tape formats still widely used for low-cost, long-term and offline backup
- (c) Network protocols
- (d) RAID levels

<details><summary>Answer</summary>

**(b) Magnetic tape formats still widely used for low-cost, long-term and offline backup:** Offline tape is naturally air-gapped, which protects against ransomware.
</details>

**84.** **Erasure coding**, used in large object stores, protects data by:
- (a) Mirroring every byte three times
- (b) Splitting data into fragments plus parity fragments spread across nodes, so it survives several losses with less overhead than replication
- (c) Deleting old data
- (d) Encrypting it

<details><summary>Answer</summary>

**(b) Splitting data into fragments plus parity fragments spread across nodes, so it survives several losses with less overhead than replication:** It generalises RAID 5/6 to distributed systems.
</details>

**85.** **Immutable** backups help against ransomware because:
- (a) They are faster
- (b) Once written, they cannot be modified or deleted for a set retention period, even by administrators
- (c) They are unencrypted
- (d) They are stored on the same server

<details><summary>Answer</summary>

**(b) Once written, they cannot be modified or deleted for a set retention period, even by administrators:** Attackers often try to delete backups before encrypting production data.
</details>

## B4. High Availability, Load Balancing and Reliability

**86.** ⭐ 🧮 **99.9%** ("three nines") availability allows about how much downtime per year?
- (a) 52 minutes
- (b) 8.76 hours
- (c) 3.65 days
- (d) 5 minutes

<details><summary>Answer</summary>

**(b) 8.76 hours:** 0.1% × 8760 h = 8.76 h. Four nines ≈ 52.6 minutes; five nines ≈ 5.26 minutes.
</details>

**87.** ⭐ 🧮 Two components, each 99% available, are connected **in series** (both must work). The system availability is:
- (a) 99.99%
- (b) 98.01%
- (c) 99%
- (d) 98%

<details><summary>Answer</summary>

**(b) 98.01%:** 0.99 × 0.99 = 0.9801. Components in series lower availability; in parallel they raise it (1 − 0.01² = 99.99%).
</details>

**88.** 🧮 A server has MTBF = 990 h and MTTR = 10 h. Its availability is:
- (a) 99%
- (b) 99.9%
- (c) 98%
- (d) 90%

<details><summary>Answer</summary>

**(a) 99%:** A = MTBF ÷ (MTBF + MTTR) = 990 ÷ 1000.
</details>

**89.** ⭐ **Weighted round robin** load balancing:
- (a) Sends every request to one server
- (b) Distributes requests in rotation, giving more requests to servers with higher assigned weights (capacity)
- (c) Picks a random server
- (d) Uses the least connections only

<details><summary>Answer</summary>

**(b) Distributes requests in rotation, giving more requests to servers with higher assigned weights (capacity):** IP-hash balancing sends a client to the same server each time (session affinity).
</details>

**90.** **Sticky sessions** (session persistence) on a load balancer:
- (a) Encrypt sessions
- (b) Route all of a user's requests to the same back-end server
- (c) Spread each request randomly
- (d) Close idle sessions

<details><summary>Answer</summary>

**(b) Route all of a user's requests to the same back-end server:** They are needed when session state is stored locally on the server. Storing sessions centrally (e.g. Redis) avoids the need.
</details>

**91.** Load balancers decide which servers can receive traffic using:
- (a) DNS only
- (b) Health checks (periodic probes that remove failed servers from the pool)
- (c) Manual edits only
- (d) RAID status

<details><summary>Answer</summary>

**(b) Health checks (periodic probes that remove failed servers from the pool):** Auto-scaling groups replace unhealthy instances automatically.
</details>

**92.** In an **active-active** cluster:
- (a) Only one node serves while the other waits
- (b) All nodes serve traffic at the same time and share the load; if one fails, the others continue
- (c) No node is active
- (d) Nodes are in different clouds by rule

<details><summary>Answer</summary>

**(b) All nodes serve traffic at the same time and share the load; if one fails, the others continue:** Active-passive keeps a standby that takes over on failover.
</details>

**93.** **Split-brain** in a cluster happens when:
- (a) One node has two CPUs
- (b) A network partition makes two nodes each believe the other is dead and both act as primary, risking data corruption
- (c) A disk splits into partitions
- (d) The cluster has three nodes

<details><summary>Answer</summary>

**(b) A network partition makes two nodes each believe the other is dead and both act as primary, risking data corruption:** Prevention: a quorum (majority voting), witness or tie-breaker nodes, and fencing (STONITH).
</details>

**94.** **N+1 redundancy** means:
- (a) Exactly N components with no spare
- (b) One extra component beyond the N needed, so any single failure is tolerated
- (c) Doubling everything (2N)
- (d) No redundancy

<details><summary>Answer</summary>

**(b) One extra component beyond the N needed, so any single failure is tolerated:** 2N fully duplicates everything (as in Tier IV); 2N+1 adds a spare on top.
</details>

**95.** **GSLB (Global Server Load Balancing)** distributes users across:
- (a) CPU cores
- (b) Multiple data centres or regions, usually through DNS, based on location, health and load
- (c) Disks in a RAID
- (d) VLANs in a switch

<details><summary>Answer</summary>

**(b) Multiple data centres or regions, usually through DNS, based on location, health and load:** It also enables automatic failover between the primary and DR sites.
</details>

**96.** Netflix's **Chaos Monkey** is an example of:
- (a) A video codec
- (b) Chaos engineering: deliberately injecting failures in production to verify resilience
- (c) A load balancer
- (d) A backup tool

<details><summary>Answer</summary>

**(b) Chaos engineering: deliberately injecting failures in production to verify resilience:** Tested recovery is the only recovery you can trust.
</details>

## B5. Disaster Recovery and Business Continuity

**97.** ⭐ **RTO (Recovery Time Objective)** is:
- (a) The maximum acceptable data loss measured in time
- (b) The maximum acceptable time to restore a service after a disruption
- (c) The time between backups
- (d) The age of the hardware

<details><summary>Answer</summary>

**(b) The maximum acceptable time to restore a service after a disruption:** RPO is about how much data you can afford to lose; RTO is about how long you can be down.
</details>

**98.** 🧮 Backups run every 4 hours. The worst-case **RPO** is:
- (a) 0 hours
- (b) 2 hours
- (c) 4 hours
- (d) 24 hours

<details><summary>Answer</summary>

**(c) 4 hours:** A failure just before the next backup loses up to 4 hours of data.
</details>

**99.** ⭐ A DR site with space, power and cooling but **no ready equipment** is a:
- (a) Hot site
- (b) Warm site
- (c) Cold site
- (d) Mirror site

<details><summary>Answer</summary>

**(c) Cold site:** A warm site has partial equipment and older data (hours to days to recover); a hot site is fully running (minutes).
</details>

**100.** The **Business Impact Analysis (BIA)** is used to:
- (a) Buy insurance
- (b) Identify critical business processes, the impact of their disruption, and the required RTO/RPO
- (c) Install antivirus
- (d) Design logos

<details><summary>Answer</summary>

**(b) Identify critical business processes, the impact of their disruption, and the required RTO/RPO:** The BIA comes first; BCP and DR strategies are built on its results.
</details>

**101.** **MTD (Maximum Tolerable Downtime)** must be:
- (a) Less than the RTO
- (b) Greater than or equal to the RTO
- (c) Unrelated to the RTO
- (d) Zero always

<details><summary>Answer</summary>

**(b) Greater than or equal to the RTO:** If recovery takes longer than the MTD, the business suffers unacceptable harm.
</details>

**102.** The least disruptive DR test, in which team members talk through the plan around a table, is a:
- (a) Full interruption test
- (b) Tabletop exercise (walkthrough)
- (c) Parallel test
- (d) Live failover

<details><summary>Answer</summary>

**(b) Tabletop exercise (walkthrough):** Parallel tests bring the DR systems up alongside production; full interruption actually shuts production down (riskiest).
</details>

**103.** In cloud DR, the **pilot light** strategy:
- (a) Keeps a full duplicate running
- (b) Keeps a minimal core (e.g. replicated database) running, and scales up the rest only during a disaster
- (c) Has no DR at all
- (d) Uses tape only

<details><summary>Answer</summary>

**(b) Keeps a minimal core (e.g. replicated database) running, and scales up the rest only during a disaster:** Strategies from cheapest to costliest: backup & restore → pilot light → warm standby → multi-site active-active.
</details>

**104.** The international standard for **Business Continuity Management Systems** is:
- (a) ISO 27001
- (b) ISO 22301
- (c) ISO 9001
- (d) ISO 20022

<details><summary>Answer</summary>

**(b) ISO 22301:** ISO 27001 covers information security; ISO 20022 covers financial messaging.
</details>

**105.** A DR site should be located:
- (a) In the same building, for convenience
- (b) Far enough away that a single disaster (flood, earthquake, power-grid failure) cannot affect both sites, while still meeting latency needs
- (c) On the same rack
- (d) Anywhere, location does not matter

<details><summary>Answer</summary>

**(b) Far enough away that a single disaster (flood, earthquake, power-grid failure) cannot affect both sites, while still meeting latency needs:** Regulators, including central banks, set requirements for banks' DR sites and drills.
</details>

## B6. Data Centre Infrastructure

**106.** ⭐ An Uptime Institute **Tier III** data centre is described as:
- (a) Basic capacity
- (b) Concurrently maintainable: any component can be taken down for maintenance without affecting IT, with N+1 and about 99.982% availability
- (c) Fault tolerant
- (d) Having no redundancy

<details><summary>Answer</summary>

**(b) Concurrently maintainable: any component can be taken down for maintenance without affecting IT, with N+1 and about 99.982% availability:** Tier I 99.671%, Tier II 99.741%, Tier III 99.982%, Tier IV 99.995% (fault tolerant, 2N).
</details>

**107.** 🧮 Tier I availability of 99.671% corresponds to about how much downtime per year?
- (a) 1.6 hours
- (b) 28.8 hours
- (c) 22 hours
- (d) 52 minutes

<details><summary>Answer</summary>

**(b) 28.8 hours:** 0.329% × 8760 h ≈ 28.8 h. Tier IV (99.995%) allows about 26 minutes.
</details>

**108.** 🧮 A data centre with **PUE = 2.0** has a DCiE of:
- (a) 200%
- (b) 50%
- (c) 2%
- (d) 100%

<details><summary>Answer</summary>

**(b) 50%:** DCiE = 1/PUE = IT power ÷ total facility power. Half the power goes to cooling and losses.
</details>

**109.** ⭐ Data centre fire suppression usually uses **clean agents** such as FM-200 or Novec 1230 because they:
- (a) Are cheaper than water
- (b) Put out fires without leaving residue or damaging electronics
- (c) Cool the servers
- (d) Are flammable

<details><summary>Answer</summary>

**(b) Put out fires without leaving residue or damaging electronics:** Pre-action (dry-pipe) sprinklers may serve as a backup. Very early smoke detection (VESDA) gives early warning.
</details>

**110.** One **rack unit (1U)** is:
- (a) 1 inch
- (b) 1.75 inches (44.45 mm)
- (c) 2 inches
- (d) 10 cm

<details><summary>Answer</summary>

**(b) 1.75 inches (44.45 mm):** A standard full-height rack is 42U.
</details>

**111.** The **ASHRAE** recommended server inlet air temperature range is about:
- (a) 5–10 °C
- (b) 18–27 °C
- (c) 30–40 °C
- (d) 0–5 °C

<details><summary>Answer</summary>

**(b) 18–27 °C:** Running warmer within this range saves cooling energy. Humidity is also controlled (preventing static and condensation).
</details>

**112.** **CRAC/CRAH** units in a data centre provide:
- (a) Power backup
- (b) Precision cooling and humidity control of the computer room air
- (c) Network routing
- (d) Fire detection

<details><summary>Answer</summary>

**(b) Precision cooling and humidity control of the computer room air:** They are often combined with raised floors and hot/cold aisle containment.
</details>

**113.** The TIA standard for data-centre telecommunications infrastructure (cabling, spaces, tiers) is:
- (a) TIA-568
- (b) TIA-942
- (c) TIA-232
- (d) TIA-485

<details><summary>Answer</summary>

**(b) TIA-942:** TIA-568 covers general commercial building cabling.
</details>

**114.** **Colocation** means:
- (a) Running everything in a public cloud
- (b) Renting space, power, cooling and connectivity in a third-party data centre for your own servers
- (c) Sharing VMs
- (d) Working from home

<details><summary>Answer</summary>

**(b) Renting space, power, cooling and connectivity in a third-party data centre for your own servers:** You own the hardware; the provider runs the facility.
</details>

**115.** **Hyper-converged infrastructure (HCI)** combines:
- (a) Only storage and backup
- (b) Compute, storage and networking in software-defined nodes managed as one system
- (c) Fire and cooling
- (d) Mainframes and tape

<details><summary>Answer</summary>

**(b) Compute, storage and networking in software-defined nodes managed as one system:** It scales by adding nodes. Examples: Nutanix, VMware vSAN.
</details>

**116.** Bangladesh's national **Tier IV** data centre, operated by Bangladesh Data Center Company Limited (BDCCL), is located at:
- (a) Agargaon, Dhaka
- (b) Kaliakoir, Gazipur (Hi-Tech Park)
- (c) Chattogram
- (d) Jashore

<details><summary>Answer</summary>

**(b) Kaliakoir, Gazipur (Hi-Tech Park):** It offers government cloud, colocation and DR services. Bangladesh Computer Council also runs the National Data Centre in Dhaka.
</details>

**117.** Servers with **dual power supplies** connected to separate A and B power feeds protect against:
- (a) Disk failure
- (b) The failure of a single power path (PDU, UPS or feed)
- (c) CPU overheating
- (d) Network loops

<details><summary>Answer</summary>

**(b) The failure of a single power path (PDU, UPS or feed):** Each feed is sized to carry the full load on its own.
</details>

## B7. Cloud Security and Governance

**118.** ⭐ Under the shared responsibility model, which is **always** the customer's responsibility, even in SaaS?
- (a) Physical data-centre security
- (b) Hypervisor patching
- (c) Their own data and user access management (who can log in and with what rights)
- (d) Hardware replacement

<details><summary>Answer</summary>

**(c) Their own data and user access management (who can log in and with what rights):** The provider's responsibility grows from IaaS to SaaS, but data, identities and access stay with the customer.
</details>

**119.** A common cause of cloud data breaches is:
- (a) Hardware failure
- (b) Misconfiguration, such as a storage bucket left publicly accessible or overly broad IAM permissions
- (c) Too much encryption
- (d) Excessive logging

<details><summary>Answer</summary>

**(b) Misconfiguration, such as a storage bucket left publicly accessible or overly broad IAM permissions:** Cloud Security Posture Management (CSPM) tools detect such misconfigurations.
</details>

**120.** A **CASB** (Cloud Access Security Broker) is used to:
- (a) Speed up the cloud
- (b) Give visibility and policy control (DLP, access, shadow-IT discovery) over employees' use of cloud services
- (c) Build data centres
- (d) Replace firewalls entirely

<details><summary>Answer</summary>

**(b) Give visibility and policy control (DLP, access, shadow-IT discovery) over employees' use of cloud services:** It sits between users and cloud services.
</details>

**121.** **BYOK** in cloud encryption means:
- (a) Bring Your Own Keyboard
- (b) Bring Your Own Key: the customer generates and controls the encryption keys used by the cloud service
- (c) Buy Your Own Kubernetes
- (d) Backup Your Own Kernel

<details><summary>Answer</summary>

**(b) Bring Your Own Key: the customer generates and controls the encryption keys used by the cloud service:** It strengthens control and regulatory comfort; keys often live in an HSM or cloud KMS.
</details>

**122.** The ISO standard giving security controls specifically for **cloud services** is:
- (a) ISO 27017
- (b) ISO 9001
- (c) ISO 22301
- (d) ISO 14001

<details><summary>Answer</summary>

**(a) ISO 27017:** ISO 27018 covers protection of personal data (PII) in public clouds.
</details>

**123.** A **VPC (Virtual Private Cloud)** is:
- (a) A private data centre on-premises
- (b) A logically isolated virtual network inside a public cloud, with its own IP ranges, subnets and routing
- (c) A VPN app
- (d) A billing plan

<details><summary>Answer</summary>

**(b) A logically isolated virtual network inside a public cloud, with its own IP ranges, subnets and routing:** Security groups (stateful) and network ACLs (stateless) filter its traffic.
</details>

**124.** Cloud audit logs such as AWS CloudTrail record:
- (a) CPU temperature
- (b) API calls and management actions (who did what, when and from where) for security investigation and compliance
- (c) User passwords
- (d) Website visitors only

<details><summary>Answer</summary>

**(b) API calls and management actions (who did what, when and from where) for security investigation and compliance:** Send them to a protected account or SIEM so that attackers cannot erase their tracks.
</details>

## B8. Previous-Exam Questions

Questions from the **BB AD (ICT) 2025** papers and the **49th BCS Computer Science (2025)** paper. Already in this bank: Docker Hub as the public image registry (Q65).

**125.** ⭐ 📜 What are **Docker** and **Docker Hub**? *(BB AD ICT 2025)*
- (a) Docker is a container platform; Docker Hub is a cloud repository (registry) for Docker images
- (b) Docker is virtual-machine software; Docker Hub is a database
- (c) Docker is a programming language; Docker Hub is a code editor
- (d) Docker is a firewall; Docker Hub is a security tool

<details><summary>Answer</summary>

**(a) Docker is a container platform; Docker Hub is a cloud repository (registry) for Docker images:** Images are built with Docker and pushed to/pulled from a registry such as Docker Hub.
</details>

**126.** 📜 **Garbage collection** is needed inside an SSD because: *(49th BCS CS 2025)*
- (a) Flash cells must be erased before they can be rewritten
- (b) SSDs cannot store large files
- (c) SSDs do not support random access
- (d) It reduces read latency

<details><summary>Answer</summary>

**(a) Flash cells must be erased before they can be rewritten:** NAND flash cannot overwrite in place and erases whole blocks, so the controller moves valid pages and erases blocks of stale pages (helped by TRIM).
</details>

**127.** ⭐ 📜 Bangladesh Bank's mail, DNS and web servers must be reachable from the Internet while internal servers stay protected. Where should the public servers be placed? *(BB AD ICT 2025 written)*
- (a) On the internal LAN
- (b) In a DMZ between an external and an internal firewall
- (c) Outside every firewall
- (d) On the database server

<details><summary>Answer</summary>

**(b) In a DMZ between an external and an internal firewall:** A DMZ isolates public-facing servers; if one is compromised, the internal firewall still protects the core network. The 2025 written paper asked for this diagram.
</details>
