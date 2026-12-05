# ☁️ Data Centre, Cloud Computing and Virtualization: Detailed Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **12 of 12** · 🟠 **P2** · about **2–4 of 70** Preliminary MCQs; RAID and RPO/RTO are the most-asked items, and DR/BCP and cloud-adoption questions appear in the written paper.\
> **Syllabus sub-topics:** Cloud characteristics, service and deployment models · Shared responsibility · Virtualisation and hypervisors · Containers, Docker and Kubernetes · Storage: DAS, NAS, SAN, block/file/object · RAID · Backup, disaster recovery and business continuity (RPO, RTO) · Data-centre facilities: tiers, power, cooling, PUE · High availability and scaling · Cloud security, governance and migration.\
> **Practice after reading:** `Preliminary/ICT/13 - Data Centre, Cloud Computing and Virtualization/Cloud_MCQ` · **Written model answers:** `Written/ICT/11 - Cloud Computing and Data Center/Cloud_Written`\
> **Priority key:** 🔴 P1 = must know, asked almost every year · 🟠 P2 = know well · 🟢 P3 = read once. **📝** marks a point that is often asked as an MCQ. All numerical answers below were checked by computing them.

---

## 📑 Contents

1. 🔴 Cloud computing fundamentals
2. 🔴 Service models: IaaS, PaaS, SaaS and more
3. 🔴 Deployment models
4. 🟠 Virtualisation
5. 🟠 Containers, Docker and Kubernetes
6. 🔴 Storage architectures and RAID
7. 🔴 Backup, disaster recovery and business continuity
8. 🟠 High availability, scaling and cloud networking
9. 🟠 Data-centre facilities
10. 🟠 Cloud security, governance and compliance
11. 🟢 Cloud economics, migration and providers
12. ⚠️ Exam traps and quick revision

---

## 🔴 1. Cloud computing fundamentals

### 1.1 Definition

**NIST (SP 800-145, 2011):** cloud computing is a model for enabling **ubiquitous, convenient, on-demand network access** to a **shared pool of configurable computing resources** (networks, servers, storage, applications and services) that can be **rapidly provisioned and released with minimal management effort** or service-provider interaction.

📝 The NIST model = **5 essential characteristics + 3 service models + 4 deployment models**.

### 1.2 Five essential characteristics (NIST)

| Characteristic | Meaning | Example |
|---|---|---|
| **On-demand self-service** | Users provision resources themselves, without human interaction with the provider | Launch a server from a web console in minutes |
| **Broad network access** | Available over the network through standard devices (laptops, phones) | Access from anywhere |
| **Resource pooling** | Provider's resources serve **many customers (multi-tenancy)**; customers usually do not know the exact physical location (**location independence**) | Many banks' VMs on the same physical hosts |
| **Rapid elasticity** | Resources **scale out and in quickly**, often automatically; capacity appears unlimited | Add servers during Eid salary disbursement peaks |
| **Measured service** | Usage is **metered** and billed (**pay-as-you-go**), like electricity | Billing per second of compute or per GB stored |

### 1.3 Key terms

- **Scalability:** ability to handle more load by adding resources. **Vertical scaling (scale up):** a bigger machine (more CPU/RAM); limited by hardware and usually needs downtime. **Horizontal scaling (scale out):** **more machines**; nearly unlimited, needs load balancing.
- **Elasticity:** **automatic** scaling **up and down** to match demand in real time (scalability is the capacity to grow; elasticity is growing and shrinking dynamically).
- **Multi-tenancy:** several customers (tenants) share the same infrastructure while being logically isolated.
- **Virtualisation** is the main **enabling technology** of cloud computing.
- **Utility computing:** paying for computing like a utility; **grid computing:** many loosely coupled computers working on one large task; **cluster computing:** tightly coupled computers acting as one system.

### 1.4 Benefits and risks

| Benefits | Risks / challenges |
|---|---|
| **CapEx → OpEx**: no large upfront hardware purchase; pay for what you use | **Data security and privacy**; loss of direct control |
| **Fast provisioning**, agility, faster time to market | **Data residency/sovereignty**: data may be stored abroad; regulators may require local storage |
| **Elastic scalability** for peaks | **Vendor lock-in**: hard to move between providers |
| Global reach, many regions | **Dependence on Internet connectivity**; latency |
| High availability and built-in DR options | **Provider outages** affect many customers at once |
| Provider handles hardware maintenance and much patching | **Misconfiguration** (the biggest cause of cloud breaches) |
| Access to advanced services (AI, analytics) | Compliance and audit complexity; hidden/variable costs |
| Economies of scale; greener, efficient data centres | Multi-tenancy risks (side-channel attacks, VM escape) |

📝 **CapEx** (capital expenditure) = buying assets up front (servers, data-centre buildings). **OpEx** (operational expenditure) = ongoing costs (cloud subscriptions, electricity). Cloud shifts spending from CapEx to **OpEx**.

---

## 🔴 2. Service models: IaaS, PaaS, SaaS and more

### 2.1 The three NIST service models

| Model | What the provider gives | What the customer manages | Examples | Typical user |
|---|---|---|---|---|
| **IaaS** (Infrastructure as a Service) | **Virtual machines, storage, networks** (hardware + virtualisation) | **OS, middleware, runtime, applications, data** | **AWS EC2**, Azure Virtual Machines, Google Compute Engine, AWS S3 (storage) | System administrators |
| **PaaS** (Platform as a Service) | **IaaS + OS + runtime + middleware + development tools** | **Applications and data** only | **Google App Engine**, **Azure App Service**, **Heroku**, AWS Elastic Beanstalk, managed databases | **Developers** |
| **SaaS** (Software as a Service) | **Complete application** | Only **user settings and data** | **Gmail**, **Microsoft 365**, **Salesforce**, Zoom, Dropbox, Google Workspace | **End users** |

```
          On-premises     IaaS          PaaS          SaaS
          -----------     ----          ----          ----
 Data         YOU          YOU           YOU           YOU (your data, users, access)
 Application  YOU          YOU           YOU          provider
 Runtime      YOU          YOU         provider       provider
 Middleware   YOU          YOU         provider       provider
 OS           YOU          YOU         provider       provider
 Virtualis.   YOU        provider      provider       provider
 Servers      YOU        provider      provider       provider
 Storage      YOU        provider      provider       provider
 Networking   YOU        provider      provider       provider
```

📝 **Control and customer responsibility decrease** from on-premises → IaaS → PaaS → SaaS; **convenience increases**. Even in SaaS, the customer is always responsible for **its data, user accounts and access management**.

**Pizza analogy:** on-premises = make pizza at home · IaaS = buy ingredients, cook yourself · PaaS = take-and-bake pizza · SaaS = eat at the restaurant.

### 2.2 Other "as a Service" models

| Model | Description | Examples |
|---|---|---|
| **FaaS (Function as a Service) / serverless** | Upload **functions** that run in response to **events**; provider manages servers and **scales automatically to zero**; **pay per execution** | **AWS Lambda**, Azure Functions, Google Cloud Functions |
| CaaS (Containers as a Service) | Managed container platforms | Amazon EKS/ECS, Azure AKS, Google GKE |
| DBaaS (Database as a Service) | Managed databases | Amazon RDS, Azure SQL Database, Cloud SQL |
| STaaS (Storage as a Service) | Storage capacity | Amazon S3, Azure Blob Storage |
| DaaS (Desktop as a Service) | Virtual desktops delivered from the cloud | Amazon WorkSpaces, Azure Virtual Desktop |
| SECaaS (Security as a Service) | Cloud-delivered security | Cloud WAF, email security, SIEM |
| BaaS (Backend as a Service) | Ready-made back-end for mobile apps | Firebase |
| DRaaS (Disaster Recovery as a Service) | Cloud-hosted DR environment | Replication to a cloud region |
| AIaaS / MLaaS | AI models and ML platforms via APIs | Azure OpenAI, Amazon SageMaker, Vertex AI |
| XaaS | "Everything as a Service" | |

📝 **Serverless does not mean there are no servers**; it means the **customer does not manage** them. Drawbacks: **cold starts** (delay when a function starts after idling), execution time limits, vendor lock-in.

---

## 🔴 3. Deployment models

| Model | Owned/used by | Advantages | Disadvantages | Example |
|---|---|---|---|---|
| **Public cloud** | Third-party provider; **shared by the general public** (multi-tenant) | Lowest cost, no maintenance, huge scalability | Less control; data-residency and compliance concerns | AWS, Azure, Google Cloud |
| **Private cloud** | **One organisation** (on-premises or hosted by a provider) | **Most control, security and customisation**; meets strict regulation | **Costly**; organisation runs it; limited scalability | A bank's own virtualised data centre (VMware, OpenStack) |
| **Hybrid cloud** | **Combination of private and public**, connected so data and apps can move | Keep sensitive data private, use public cloud for peaks (**cloud bursting**) and non-sensitive workloads | Complex integration and management | Core banking private; analytics/test or website in public cloud |
| **Community cloud** | **Several organisations with shared concerns** (security, compliance, mission) | Shared costs, common compliance | Limited availability; shared governance | A government or banking-sector cloud |
| **Multi-cloud** | Uses **several public cloud providers** | Avoids lock-in, best service from each, resilience | Complex skills and management | Microsoft 365 + AWS + Google analytics |

📝 **Hybrid ≠ multi-cloud:** hybrid mixes **private and public**; multi-cloud uses **more than one public provider** (they can overlap).

**Other terms:** **sovereign cloud** (data and operations kept under one country's jurisdiction), **government cloud**, **on-premises** (in the organisation's own data centre), **colocation** (own servers placed in a provider's data centre), **distributed cloud / edge cloud**.

**Bangladesh context:** the government's **National Data Centre** operated by the **Bangladesh Computer Council (BCC)** hosts government services; a large Tier IV data centre at the Bangabandhu Hi-Tech City, **Kaliakoir (Gazipur)**, is run by **Bangladesh Data Center Company Limited (BDCCL)**. Banks must follow **Bangladesh Bank's ICT security guidelines** and any **data-localisation and outsourcing rules** before putting customer data in a cloud; check the latest Bangladesh Bank instructions.

---

## 🟠 4. Virtualisation

### 4.1 Concept

**Virtualisation** creates **virtual (software-based) versions** of computing resources (servers, storage, networks, desktops), so **one physical machine runs several isolated virtual machines (VMs)**, each with its own OS and applications.

- **Host** = the physical machine; **guest** = a VM.
- **Hypervisor (Virtual Machine Monitor, VMM)** = software that creates and runs VMs and allocates physical resources (CPU, memory, storage, network) to them.

### 4.2 Types of hypervisor

```
     TYPE 1 (bare-metal)                    TYPE 2 (hosted)
   +------+------+------+                +------+------+
   | VM 1 | VM 2 | VM 3 |                | VM 1 | VM 2 |  Other apps
   +------+------+------+                +------+------+-------------+
   |     Hypervisor     |                |  Hypervisor (an app)      |
   +--------------------+                +---------------------------+
   |     Hardware       |                |  Host operating system    |
   +--------------------+                +---------------------------+
                                         |  Hardware                 |
                                         +---------------------------+
```

| Basis | **Type 1 (bare-metal / native)** | **Type 2 (hosted)** |
|---|---|---|
| Runs on | **Directly on the hardware** | **On top of a host OS** |
| Performance | **Higher** (no host OS overhead) | Lower |
| Security | Stronger (smaller attack surface) | Depends on the host OS |
| Use | **Servers, data centres, cloud** | **Desktops, testing, learning** |
| Examples | **VMware ESXi**, **Microsoft Hyper-V**, **Xen**, **KVM** (Linux kernel-based), Nutanix AHV | **Oracle VirtualBox**, **VMware Workstation**, VMware Fusion, Parallels Desktop |

### 4.3 Virtualisation techniques

| Technique | How it works | Guest OS modified? |
|---|---|---|
| **Full virtualisation** | Hypervisor completely emulates the hardware; privileged instructions are trapped and translated (**binary translation**) | **No** |
| **Para-virtualisation** | Guest OS is **modified** to make **hypercalls** directly to the hypervisor | **Yes** (e.g. Xen with modified Linux) |
| **Hardware-assisted virtualisation** | CPU extensions (**Intel VT-x, AMD-V**) support virtualisation directly | No |
| **OS-level virtualisation (containers)** | One OS kernel runs many isolated user spaces | Shares the host kernel |
| Emulation | Software imitates a **different** hardware architecture (QEMU) | No; slow |

### 4.4 Types of virtualisation

| Type | Description |
|---|---|
| **Server virtualisation** | Many VMs on one physical server (most common) |
| **Storage virtualisation** | Pools physical storage from many devices into one logical resource (SAN virtualisation, software-defined storage) |
| **Network virtualisation** | Virtual networks (VLANs, virtual switches, **SDN**, NFV, overlay networks like VXLAN) |
| **Desktop virtualisation (VDI)** | Users' desktops run as VMs in the data centre and are accessed remotely (Citrix, VMware Horizon) → central control, data stays in the DC |
| **Application virtualisation** | Apps run isolated from the OS or are streamed (Citrix Virtual Apps, App-V) |
| Memory virtualisation | Abstracts physical memory (virtual memory, memory overcommitment) |
| Data virtualisation | Unified view of data from many sources without copying it |

### 4.5 Features and benefits

- **Server consolidation:** fewer physical servers → lower hardware, power, cooling and space costs; higher utilisation (typical physical servers ran at 10–15% utilisation).
- **Isolation:** a crash or compromise in one VM does not affect others (if the hypervisor is secure).
- **Live migration** (VMware **vMotion**, Hyper-V Live Migration): move a **running VM** between hosts **with no downtime** (for maintenance or load balancing).
- **Snapshots:** save a VM's state at a point in time; quick rollback (but **snapshots are not backups**).
- **Templates/cloning:** rapid provisioning of standard VMs.
- **High availability (HA):** VMs restart automatically on another host if a host fails; **DRS** balances load.
- **Encapsulation:** a VM is a set of files → easy to copy, move, back up and replicate to a DR site.
- **Overcommitment:** allocating more virtual CPU/RAM than physically exists, relying on not all VMs peaking at once.

**Risks:** **VM sprawl** (too many unmanaged VMs), **VM escape** (malware breaking out of a VM to the hypervisor/host), hypervisor as a single point of failure, resource contention ("noisy neighbour"), licensing complexity.

---

## 🟠 5. Containers, Docker and Kubernetes

### 5.1 Containers vs virtual machines

```
          VIRTUAL MACHINES                            CONTAINERS
   +---------+---------+---------+          +---------+---------+---------+
   |  App A  |  App B  |  App C  |          |  App A  |  App B  |  App C  |
   | Bins/Lib| Bins/Lib| Bins/Lib|          | Bins/Lib| Bins/Lib| Bins/Lib|
   |Guest OS |Guest OS |Guest OS |          +---------+---------+---------+
   +---------+---------+---------+          |   Container engine (Docker)  |
   |          Hypervisor         |          +------------------------------+
   +-----------------------------+          |     Host OS (shared kernel)  |
   |       Physical hardware     |          +------------------------------+
   +-----------------------------+          |      Physical hardware       |
                                            +------------------------------+
```

| Basis | **Virtual machine** | **Container** |
|---|---|---|
| Virtualises | **Hardware** | **Operating system** |
| Contains | **Full guest OS** + app | App + its libraries/dependencies; **shares the host kernel** |
| Size | **Gigabytes** | **Megabytes** |
| Start-up time | **Minutes** | **Seconds or less** |
| Performance overhead | Higher | Near-native |
| Isolation | **Stronger** (separate kernels) | Weaker (shared kernel) |
| Density | Tens per host | Hundreds per host |
| OS flexibility | Any OS (Windows VM on a Linux host) | Must match the host kernel type (Linux containers on Linux) |
| Portability | Moderate | **High: "build once, run anywhere"** |
| Best for | Running different OSs, strong isolation, legacy apps | **Microservices**, CI/CD, cloud-native apps |

📝 Containers use Linux kernel features **namespaces** (isolation of processes, network, file system) and **cgroups** (control groups: limit CPU and memory).

### 5.2 Docker

**Docker** (2013) is the most popular container platform.

| Term | Meaning |
|---|---|
| **Dockerfile** | Text file of instructions to build an image (`FROM`, `RUN`, `COPY`, `EXPOSE`, `CMD`) |
| **Image** | **Read-only template** (in layers) containing the app and its dependencies |
| **Container** | A **running instance of an image** |
| **Registry** | Stores and distributes images: **Docker Hub**, private registries, Amazon ECR |
| Docker Engine | The runtime (daemon) that builds and runs containers |
| Docker Compose | Defines and runs **multi-container** applications (YAML file) |
| Volume | Persistent storage outside the container's life cycle |

**Flow:** Dockerfile → `docker build` → **image** → `docker push` to a registry → `docker run` → **container**.\
📝 Analogy: image = **class**, container = **object**. Containers are **ephemeral**: data inside is lost when the container is removed unless stored in a **volume**.

### 5.3 Kubernetes

**Kubernetes (K8s)** is an open-source **container orchestration** platform originally developed by **Google** (2014), now maintained by the **CNCF** (Cloud Native Computing Foundation). It automates **deployment, scaling, load balancing, self-healing and rolling updates** of containers across a **cluster**.

```
   +---------------------------- CONTROL PLANE (master) ----------------------------+
   |  kube-apiserver (front door)  ·  etcd (cluster state, key-value store)          |
   |  kube-scheduler (places pods on nodes)  ·  controller-manager (desired state)   |
   +---------------------------------------------------------------------------------+
             |                         |                          |
   +-------------------+     +-------------------+      +-------------------+
   | Worker node 1     |     | Worker node 2     |      | Worker node 3     |
   | kubelet           |     | kubelet           |      | kubelet           |
   | kube-proxy        |     | kube-proxy        |      | kube-proxy        |
   | container runtime |     | container runtime |      | container runtime |
   | [Pod][Pod]        |     | [Pod][Pod][Pod]   |      | [Pod]             |
   +-------------------+     +-------------------+      +-------------------+
```

| Object/component | Role |
|---|---|
| **Pod** | **Smallest deployable unit**: one or more containers sharing network and storage |
| **Node** | A worker machine (VM or physical) that runs pods |
| **Cluster** | Control plane + nodes |
| **kubelet** | Agent on each node that ensures containers in pods are running |
| **kube-proxy** | Network rules on each node for Services |
| **etcd** | Distributed key-value store holding the cluster's **state/configuration** |
| **Deployment** | Declares the desired number of pod replicas and handles **rolling updates and rollbacks** |
| **ReplicaSet** | Keeps the specified number of pod replicas running |
| **Service** | Stable network address and **load balancing** for a set of pods |
| Ingress | HTTP(S) routing from outside into Services |
| Namespace | Logical partition of a cluster (teams, environments) |
| ConfigMap / Secret | Configuration data / sensitive data (passwords, keys) |
| **HPA** (Horizontal Pod Autoscaler) | Adds/removes pods based on load |
| StatefulSet, DaemonSet | Pods with stable identity (databases) / one pod per node (log agents) |

**Self-healing:** Kubernetes restarts failed containers, replaces pods on failed nodes and kills unhealthy ones (liveness/readiness probes).\
**Managed Kubernetes:** Amazon **EKS**, Azure **AKS**, Google **GKE**; Red Hat **OpenShift** (enterprise platform). Docker Swarm is a simpler alternative orchestrator.

### 5.4 Cloud-native

**Cloud-native** applications are designed for the cloud: **microservices**, **containers**, **orchestration**, **CI/CD/DevOps**, **APIs**, automation and observability. **Microservices vs monolith:** see `09_SE_Notes` §6.4.

---

## 🔴 6. Storage architectures and RAID

### 6.1 DAS, NAS and SAN

| Basis | **DAS** (Direct-Attached Storage) | **NAS** (Network-Attached Storage) | **SAN** (Storage Area Network) |
|---|---|---|---|
| Connection | **Directly to one server** (SATA, SAS, USB) | Over the **ordinary LAN** (Ethernet, TCP/IP) | **Dedicated high-speed network** for storage |
| Access level | Block | **File-level** | **Block-level** |
| Protocols | SATA, SAS, SCSI | **NFS** (Unix/Linux), **SMB/CIFS** (Windows) | **Fibre Channel (FC)**, **iSCSI**, FCoE, NVMe-oF |
| Sharing | Not shared (one server) | **Shared files** among many clients | Shared block storage among servers (looks like local disks) |
| Performance | Good for one host | Moderate (shares LAN) | **Highest**, low latency |
| Cost / complexity | **Lowest** | Medium | **Highest** |
| Use | Single servers, PCs | File shares, home directories, backups | **Databases, core banking**, virtualisation clusters |

📝 **NAS = file-level over the LAN; SAN = block-level over a dedicated network.** **iSCSI** carries SCSI commands over **IP networks** (cheaper SAN); **Fibre Channel** is the traditional high-speed SAN fabric. **LUN** (Logical Unit Number) = a logical disk presented from a SAN to a server.

### 6.2 Block, file and object storage

| Type | Data unit | Access | Examples | Best for |
|---|---|---|---|---|
| **Block** | Fixed-size blocks | Mounted as a disk by the OS | SAN, AWS EBS, Azure Disk | Databases, VM disks (low latency) |
| **File** | Files in a **hierarchy** of folders | NFS/SMB paths | NAS, AWS EFS, Azure Files | Shared documents, home directories |
| **Object** | **Objects** = data + **metadata** + unique ID in a **flat** namespace (buckets) | HTTP/REST API | **AWS S3**, Azure Blob, Google Cloud Storage, MinIO | **Massive unstructured data**: backups, archives, images, logs, data lakes |

📝 Object storage scales almost without limit and is cheap, but is not suited to frequently changing data that needs low-latency, in-place updates (e.g. a database's files).

### 6.3 Storage features

- **Thin provisioning:** allocate storage on demand rather than reserving the full size up front. **Thick provisioning:** allocate all at once.
- **Deduplication:** store identical data blocks only once (great for backups and VDI). **Compression:** encode data in fewer bits.
- **Storage tiering:** hot data on fast SSD, cold data on cheap HDD or archive (e.g. cloud **hot, cool, archive** tiers; Amazon S3 Glacier).
- **Snapshots:** point-in-time copies (fast, usually on the same storage → **not a substitute for backup**).
- **Replication:** **synchronous** (write confirmed only after both sites have it: **RPO ≈ 0**, needs low latency, short distances) vs **asynchronous** (remote copy lags slightly: small RPO, works over long distances).
- **IOPS** (input/output operations per second), **throughput** (MB/s) and **latency** measure storage performance. A typical 7,200-rpm HDD gives ~75–100 IOPS; SSDs give tens of thousands or more.
- **SSD vs HDD:** SSD is faster, silent, shock-resistant, uses less power, but costs more per GB and has limited write cycles.

### 6.4 RAID

**RAID (Redundant Array of Independent/Inexpensive Disks)** combines several physical disks into one logical unit for **performance**, **redundancy**, or both.

**Techniques:**
- **Striping:** data split into blocks spread across disks → **faster**, no redundancy.
- **Mirroring:** identical copy on two disks → **redundancy**, 50% capacity.
- **Parity:** calculated (XOR) information from which lost data can be **rebuilt**.

| Level | Method | Min disks | Usable capacity (n disks of size s) | Fault tolerance | Read / write performance | Use |
|---|---|---|---|---|---|---|
| **RAID 0** | **Striping**, no redundancy | 2 | **n × s (100%)** | **None**: one disk failure loses **all** data | Excellent / excellent | Temporary, non-critical high-speed data |
| **RAID 1** | **Mirroring** | 2 | **s** (50% with 2 disks) | **1 disk** (per mirror) | Good read / slower write | OS disks, small critical data |
| RAID 2 | Bit-level striping + Hamming code | – | | | | Obsolete |
| RAID 3 | Byte-level striping + **dedicated** parity disk | 3 | (n − 1) × s | 1 | | Rare |
| RAID 4 | Block-level striping + **dedicated** parity disk | 3 | (n − 1) × s | 1 | Parity disk is a write **bottleneck** | Rare |
| **RAID 5** | Block-level striping + **distributed parity** | **3** | **(n − 1) × s** | **1 disk** | Good read / slower write (**write penalty 4**) | **File servers, general use** |
| **RAID 6** | Block-level striping + **double distributed parity** | **4** | **(n − 2) × s** | **2 disks** | Good read / slower write (**write penalty 6**) | **Large-capacity arrays**, archives |
| **RAID 10 (1 + 0)** | **Mirror pairs, then stripe** across them | **4** | **n × s / 2 (50%)** | **1 per mirror pair** (can survive several if in different pairs) | **Excellent** / very good (write penalty 2) | **Databases, high-performance transaction systems** |
| RAID 01 (0 + 1) | Stripe sets, then mirror them | 4 | 50% | Less robust than RAID 10 | | Less common |
| RAID 50 / 60 | RAID 5 / 6 groups striped together | 6 / 8 | | Higher | | Very large arrays |

**Capacity example:** **6 disks × 2 TB each**\
RAID 0 = 6 × 2 = **12 TB** · RAID 1 (mirrored pairs) / RAID 10 = 12 / 2 = **6 TB** · RAID 5 = (6 − 1) × 2 = **10 TB** · RAID 6 = (6 − 2) × 2 = **8 TB**

**Write penalty and IOPS (🟢 numerical):** functional IOPS = raw IOPS / (read% + write% × penalty).\
8 disks × 150 IOPS = 1,200 raw IOPS, workload 70% read / 30% write:\
RAID 10 → 1200 / (0.7 + 0.3 × 2) ≈ **923** · RAID 5 → 1200 / (0.7 + 0.3 × 4) ≈ **632** · RAID 6 → 1200 / (0.7 + 0.3 × 6) = **480**

**Other RAID terms:**
- **Hot spare:** an idle disk that automatically replaces a failed one and starts the **rebuild**.
- **Degraded mode:** the array works after a disk failure but without (full) redundancy, and more slowly.
- **Rebuild risk:** large disks take a long time to rebuild; a second failure (or unreadable sector) during a RAID 5 rebuild loses data → **RAID 6** preferred for large disks.
- **Hardware RAID** (dedicated controller with cache and battery) vs **software RAID** (OS-managed).
- **JBOD** ("just a bunch of disks"): disks used individually or concatenated, no redundancy.

📝 **RAID is NOT a backup.** It protects against **disk failure** only, not against **accidental deletion, corruption, ransomware, fire, theft or site loss** (changes are copied to all disks instantly).

---

## 🔴 7. Backup, disaster recovery and business continuity

### 7.1 RPO, RTO and related metrics

```
                     last good backup           DISASTER                 service restored
   time  ----------------|-------------------------X-----------------------------|----------->
                         |<-------- RPO ---------->|<----------- RTO ----------->|
                           data that may be lost       downtime that can be tolerated
```

| Metric | Meaning | Drives |
|---|---|---|
| **RPO (Recovery Point Objective)** | Maximum acceptable **data loss**, measured **back in time** from the disaster ("we can lose at most 15 minutes of transactions") | **Backup/replication frequency** |
| **RTO (Recovery Time Objective)** | Maximum acceptable **downtime**: time to restore service after the disaster ("the system must be back within 2 hours") | **DR site type**, recovery procedures, automation |
| **MTD / MTPD** (Maximum Tolerable (Period of) Downtime) | Longest outage the business can survive before unacceptable damage; **RTO must be less than MTD** | Business priorities |
| **WRT** (Work Recovery Time) | Time after systems are restored to verify data and resume normal work; RTO + WRT ≤ MTD | |
| MTBF, MTTR | Mean time between failures / mean time to repair | Reliability (see `09_SE_Notes` §10.4) |

📝 **RPO = data loss (how much)**; **RTO = downtime (how long)**. RPO = 0 needs **synchronous replication**; RTO near 0 needs **automatic failover** (active-active). A bank's RTGS or card switch needs very small RPO and RTO; an internal HR system can tolerate more.

### 7.2 Backup types

| Type | Copies | Backup time and space | Restore needs | Archive bit |
|---|---|---|---|---|
| **Full** | **All** selected data | **Slowest**, most space | **Only the last full backup** (fastest restore) | Cleared |
| **Incremental** | Changes since the **last backup of any type** (full or incremental) | **Fastest**, least space | **Last full + every incremental** since, in order (**slowest restore**) | Cleared |
| **Differential** | Changes since the **last full** backup (grows each day) | Medium; grows daily | **Last full + the latest differential** only | Not cleared |
| Synthetic full | Builds a new full backup from the last full + incrementals (on the backup server) | Avoids reading production again | Like a full | |
| Mirror | Exact copy of the source (deletions also copied) | | | |

**Worked example:** full backup on **Sunday**, daily backups Monday–Saturday; the server fails on **Friday morning** (before Friday's backup).
- **Incremental scheme:** restore Sunday full + Monday + Tuesday + Wednesday + Thursday incrementals = **5 backup sets**.
- **Differential scheme:** restore Sunday full + **Thursday's differential** = **2 backup sets**.

📝 **Incremental = fastest backup, slowest restore. Differential = slower backup, faster restore.**

**Backup rules and practices:**
- **3-2-1 rule:** keep **3 copies** of data, on **2 different media/types**, with **1 copy off-site**. Modern extension **3-2-1-1-0:** plus **1 offline/air-gapped or immutable** copy and **0 errors** after restore verification.
- **Immutable backups** (WORM: write once, read many) cannot be changed or deleted for a retention period: key defence against **ransomware**.
- **GFS rotation** (Grandfather-Father-Son): daily (son), weekly (father), monthly (grandfather) backups.
- **Hot (online) backup** (system running) vs **cold (offline) backup** (system shut down).
- **Test restores regularly**: an untested backup is not a backup. Encrypt backups and protect the keys.
- **Retention period** set by business needs and regulation (banks keep records for years).
- **Archive** (long-term retention of data no longer actively used) ≠ **backup** (copy for recovery).

### 7.3 Disaster recovery sites

| Site | Readiness | Data | Recovery time (RTO) | Cost |
|---|---|---|---|---|
| **Hot site** | **Fully equipped and running**; systems mirrored | **Real-time or near-real-time replication** | **Minutes to a few hours** | **Highest** |
| **Warm site** | Hardware and network ready; some systems running | Data restored from recent backups/replicas (somewhat behind) | **Hours to a day** | Medium |
| **Cold site** | **Only space, power, cooling, connectivity**; no ready hardware/data | Restored from backups after hardware arrives | **Days to weeks** | **Lowest** |
| **Mobile site** | Trailer/container with equipment | | Varies | |
| **Mirror site / active-active** | Two sites both **running production** and sharing load | Synchronous | **Near zero** | Very high |
| Reciprocal agreement | Two organisations agree to host each other | | Uncertain | Low |
| **Cloud DR (DRaaS)** | Replicate to a cloud region; start resources when needed | Replication | Minutes to hours | Pay mostly when used |

**Cloud DR strategies (from cheapest/slowest to costliest/fastest):** **backup and restore** → **pilot light** (core components such as the database always running, the rest started on demand) → **warm standby** (a scaled-down but fully working copy) → **multi-site active-active**.

📝 Banks keep the **DR site geographically separate** from the **primary data centre (DC)** (different seismic and flood zones and power grids), replicate critical systems, and run **regular DR drills** (switch-over tests). A **near-DR** site (close enough for synchronous replication) plus a **far-DR** site is a common design.

### 7.4 Business continuity

| Basis | **BCP (Business Continuity Plan)** | **DRP (Disaster Recovery Plan)** |
|---|---|---|
| Focus | Keeping the **whole business** running during and after a disruption | **Restoring IT systems and data** after a disaster |
| Scope | People, processes, facilities, suppliers, communications, IT | IT infrastructure and applications |
| Relationship | **DRP is a part of BCP** | |
| Example | Alternative branch operations, staff relocation, manual procedures, customer communication | Fail over core banking to the DR site |

**BCM life cycle:**
1. **Business Impact Analysis (BIA):** identify critical business functions, the impact of their disruption over time, dependencies, and set **MTD, RTO and RPO** for each.
2. **Risk assessment:** threats (fire, flood, earthquake, power failure, cyber-attack, pandemic) and likelihood.
3. **Strategy:** choose recovery options (DR site type, replication, alternate work locations).
4. **Plan development:** documented procedures, roles, call trees, contact lists.
5. **Testing and exercises:** **checklist review → tabletop (walk-through) → simulation → parallel test** (DR systems run alongside production) **→ full interruption test** (production shut down: most realistic, most risky).
6. **Maintenance:** update after changes and tests; train staff.

**Standard:** **ISO 22301** (business continuity management systems).

### 7.5 High availability vs fault tolerance vs DR

| Concept | Meaning | Example |
|---|---|---|
| **High availability (HA)** | System stays **available most of the time**; short interruptions possible during automatic failover | Clustered servers with automatic failover |
| **Fault tolerance (FT)** | **No interruption at all** when a component fails (fully redundant, lock-step) | Dual power supplies, RAID, FT VMs |
| **Disaster recovery (DR)** | Recovery after a **major event** affecting a whole site | Failover to the DR data centre |

**Clustering:** **active-active** (all nodes serve load; failure reduces capacity) vs **active-passive** (standby node takes over on failure: **failover**; returning to the primary = **failback**). A **heartbeat** link detects node failure; **split-brain** = both nodes think they are primary (prevented by a quorum/witness).

**Single Point of Failure (SPOF):** any component whose failure stops the whole system; remove SPOFs with redundancy (N+1 power supplies, dual network paths, clustered servers, RAID, multiple ISPs).

---

## 🟠 8. High availability, scaling and cloud networking

### 8.1 Availability and the "nines"

**Availability (%) = uptime / total time × 100 = MTBF / (MTBF + MTTR)**

| Availability | Downtime per year | Per month (approx.) |
|---|---|---|
| 99% ("two nines") | **3.65 days (87.6 h)** | 7.3 h |
| 99.5% | 43.8 h | 3.65 h |
| **99.9% ("three nines")** | **8.76 hours** | 43.8 min |
| 99.95% | 4.38 hours | 21.9 min |
| **99.99% ("four nines")** | **52.6 minutes** | 4.4 min |
| **99.999% ("five nines")** | **5.26 minutes** | 26 s |

**Availability of combined components (📝):**
- **In series** (all must work): A = A₁ × A₂ × … → **lower** than each part. Two components of 99% → 0.99 × 0.99 = **98.01%**.
- **In parallel** (redundant; any one is enough): A = 1 − (1 − A₁)(1 − A₂) → **higher**. Two 99% components → 1 − 0.01 × 0.01 = **99.99%**.

### 8.2 SLA (Service Level Agreement)

An **SLA** is a contract between the provider and customer that defines **service levels** (availability %, response and resolution times, support hours), how they are **measured**, responsibilities, and **remedies** (usually **service credits**) if targets are missed.
- **SLO** (Service Level Objective) = a specific target inside the SLA (e.g. 99.95% monthly uptime). **SLI** (Indicator) = the measured value.
- **OLA** (Operational Level Agreement) = internal agreement between teams that supports an SLA.

### 8.3 Scaling and load balancing

- **Load balancer:** distributes traffic across servers (round robin, least connections, weighted, IP hash); checks server **health** and stops sending traffic to failed ones. Layer 4 (TCP/UDP) or **Layer 7** (HTTP: routing by URL, TLS termination).
- **Auto-scaling:** automatically adds or removes instances based on metrics (CPU usage, request count, schedules). Together with load balancing it gives **elasticity**.
- **CDN** caches content near users; **caching** layers (Redis) reduce database load.
- **Stateless application tiers** scale horizontally easily; session data moves to a shared store.

### 8.4 Cloud infrastructure terms

| Term | Meaning |
|---|---|
| **Region** | A geographic area with several data centres (e.g. Asia Pacific (Singapore), Asia Pacific (Mumbai)) |
| **Availability Zone (AZ)** | One or more **isolated data centres** within a region, with independent power, cooling and networking; deploy across **multiple AZs** for high availability |
| **Edge location / PoP** | CDN cache site close to users |
| **VPC / VNet** (Virtual Private Cloud / Network) | A **logically isolated private network** inside the public cloud, with your own IP ranges, subnets and route tables |
| Public / private subnet | Subnet reachable from the Internet / internal only |
| **Security group** | **Stateful** virtual firewall at the instance level |
| Network ACL | **Stateless** firewall at the subnet level |
| Internet gateway / NAT gateway | Internet access for public subnets / outbound-only access for private subnets |
| **Site-to-site VPN** / **dedicated private connection** (AWS Direct Connect, Azure ExpressRoute) | Connect on-premises networks to the cloud (VPN over the Internet vs private leased connection with stable latency) |
| Instance / VM types | Sized by vCPU, memory, storage, network |
| Auto Scaling group | Set of instances managed by auto-scaling |

---

## 🟠 9. Data-centre facilities

### 9.1 What a data centre contains

A **data centre (DC)** is a facility that houses IT equipment (servers, storage, network) with the **power, cooling, connectivity and security** needed to run it reliably.

- **IT equipment:** servers (rack, blade), storage arrays, network switches, routers, firewalls, load balancers.
- **Racks:** standard **19-inch** racks; height in **rack units (1U = 1.75 inches)**, typically 42U.
- **Power:** utility feeds, **UPS**, **generators**, **ATS**, **PDUs**.
- **Cooling:** CRAC/CRAH units, containment.
- **Fire detection and suppression**, **physical security**, structured **cabling**, **monitoring (DCIM)**.

### 9.2 Uptime Institute tier classification

| Tier | Name | Availability | Downtime per year | Redundancy | Key feature |
|---|---|---|---|---|---|
| **Tier I** | Basic capacity | **99.671%** | **28.8 hours** | **N** (no redundancy); single path | Shut down for maintenance |
| **Tier II** | Redundant capacity components | **99.741%** | **~22 hours** (22.7) | **N+1** components; single distribution path | Some redundant components |
| **Tier III** | **Concurrently maintainable** | **99.982%** | **1.6 hours** | **N+1**; multiple paths (one active) | **Any component can be maintained without shutting down IT** |
| **Tier IV** | **Fault tolerant** | **99.995%** | **26.3 minutes** | **2N or 2N+1**; multiple **active** paths | **Survives any single failure** without impact; compartmentalised |

📝 **Tier III = concurrently maintainable; Tier IV = fault tolerant.** Banks' primary data centres usually target **Tier III or above**. Related standard: **ANSI/TIA-942** (Rated-1 to Rated-4) for data-centre telecommunications infrastructure.

### 9.3 Redundancy notation

| Notation | Meaning | Example (need = 4 UPS units) |
|---|---|---|
| **N** | **Exactly enough** capacity; no spare | 4 units |
| **N+1** | Enough + **one spare** | 5 units |
| N+2 | Two spares | 6 units |
| **2N** | **Fully duplicated** independent system | 8 units (two sets of 4) |
| **2N+1** | Fully duplicated plus one more spare | 9 units |

### 9.4 Power

- **Utility power** from two independent substations/feeders where possible.
- **UPS (Uninterruptible Power Supply):** batteries give **instant** power during an outage until generators start (usually minutes).

| UPS type | How it works | Protection |
|---|---|---|
| Offline / standby | Load on utility power; switches to battery on failure (small transfer time) | Basic (PCs) |
| Line-interactive | Regulates voltage; battery on failure | Medium |
| **Online (double conversion)** | Power is always converted AC → DC → AC, so the load always runs from the inverter; **zero transfer time** | **Best: used in data centres** |

- **Diesel generators:** long-duration backup power; tested regularly; fuel stored on site.
- **ATS (Automatic Transfer Switch):** switches from utility to generator automatically. **STS** (Static Transfer Switch) switches between two power sources almost instantly.
- **PDU (Power Distribution Unit):** distributes power to equipment in racks; servers have **dual power supplies** fed from **A and B** power paths.

### 9.5 Cooling

- IT equipment turns almost all its power into heat. **ASHRAE** recommends inlet air of about **18–27 °C**.
- **CRAC** (Computer Room Air Conditioner, with refrigerant compressors) and **CRAH** (Computer Room Air Handler, with chilled water).
- **Hot aisle / cold aisle layout:** racks face each other so **cold air** enters the fronts from a shared **cold aisle** and **hot exhaust** leaves the backs into a **hot aisle**, preventing mixing.
- **Containment** (cold-aisle or hot-aisle enclosures) improves efficiency further.
- **Raised floor** (cold air supplied through perforated tiles) or overhead/in-row cooling; **liquid cooling** for high-density racks; **free cooling** (using cool outside air or water).
- **Humidity control:** too dry → static discharge; too humid → condensation and corrosion.

### 9.6 Energy efficiency: PUE

**PUE (Power Usage Effectiveness)** = **total facility power ÷ IT equipment power** (The Green Grid).
- **Ideal = 1.0** (all power goes to IT equipment); **lower is better**. Typical older data centres 1.8–2.0; efficient modern ones 1.1–1.4.
- **Example:** total facility 1,500 kW, IT load 1,000 kW → **PUE = 1.5** (50% overhead for cooling, lighting, power losses).
- **DCiE** (Data Centre infrastructure Efficiency) = 1 / PUE × 100% = IT power / total power → 1,000 / 1,500 = **66.7%**.

### 9.7 Fire protection and physical security

- **Detection:** smoke and heat detectors; **VESDA** (Very Early Smoke Detection Apparatus) samples air continuously for very early warning.
- **Suppression:** **clean-agent gas** systems that do not damage electronics: **FM-200 (HFC-227ea)**, **Novec 1230**, **inert gases** (Inergen, argon, nitrogen) and CO₂ (dangerous to people). **Halon** is banned (ozone depletion). Water sprinklers damage equipment; **pre-action** sprinklers fill pipes with water only after detection, as a backup.
- **Physical security (layers):** perimeter fencing, guards, **CCTV**, **biometric** and card access, **mantrap** (two interlocking doors: only one opens at a time, preventing tailgating), visitor logs and escorts, locked racks, no external signage.
- **Site selection:** away from flood zones, airports, chemical plants; strong building structure; access to power and fibre routes.

### 9.8 Cabling and monitoring

- **Structured cabling** (TIA-568): organised horizontal and backbone cabling, patch panels, labelling; **fibre** (single-mode for long distance, multimode for short) for high-speed links; copper (Cat6/6A) for shorter runs.
- **DCIM (Data Centre Infrastructure Management):** monitors power, cooling, space, temperature and humidity, and asset inventory.
- **NOC** (Network Operations Centre) monitors IT systems 24 × 7; **SOC** monitors security (see `06_Security_Notes`).

### 9.9 Data-centre types

**Enterprise (on-premises)** · **colocation** (rent space, power and cooling for your own servers) · **managed hosting** · **hyperscale** (massive cloud provider data centres) · **edge data centres** (small sites near users for low latency) · **modular/containerised** data centres · **green data centres** (renewable energy, high efficiency).

---

## 🟠 10. Cloud security, governance and compliance

### 10.1 Shared responsibility model

📝 **The provider is responsible for security "OF" the cloud; the customer is responsible for security "IN" the cloud.**

| Responsibility | On-premises | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| **Data classification, accountability** | Customer | **Customer** | **Customer** | **Customer** |
| **Identities, access management** | Customer | Customer | Customer | Customer (shared) |
| Applications | Customer | Customer | Customer / shared | Provider |
| Network controls, OS, patching of guest OS | Customer | **Customer** | Provider | Provider |
| Physical hosts, network, data centre | Customer | **Provider** | **Provider** | **Provider** |

**The customer never hands over responsibility for its data, its users' access, or regulatory compliance**, even with SaaS.

### 10.2 Cloud security controls

- **IAM (Identity and Access Management):** least privilege, roles, **MFA** (especially for the root/administrator account), no shared accounts, regular access reviews, federation with the corporate directory (SSO).
- **Encryption:** data **at rest** (provider-managed or **customer-managed keys**), **in transit** (TLS), and key management with **KMS** or dedicated cloud **HSMs**; **BYOK** (Bring Your Own Key) and HYOK (Hold Your Own Key) give the customer more control.
- **Network security:** VPC isolation, security groups, private endpoints, WAF, DDoS protection.
- **Logging and monitoring:** audit trails (AWS CloudTrail, Azure Monitor), SIEM integration, alerts.
- **Configuration management:** **misconfiguration** (publicly open storage buckets, open ports, disabled logging) is the **most common cause of cloud data breaches**.
- **Backups** in a separate account/region, immutable copies.

| Tool category | Purpose |
|---|---|
| **CASB** (Cloud Access Security Broker) | Sits between users and cloud services: visibility of **shadow IT**, data-loss prevention, access policies |
| **CSPM** (Cloud Security Posture Management) | Continuously finds **misconfigurations** and compliance violations |
| **CWPP** (Cloud Workload Protection Platform) | Protects VMs, containers and serverless workloads |
| **CNAPP** | Combines CSPM + CWPP and more |
| CIEM | Manages cloud identities and excessive permissions |

**Cloud-specific threats:** misconfiguration, insecure APIs, account hijacking/stolen credentials, insider threats at the customer or provider, data loss, **shared-technology vulnerabilities** (VM escape, side-channel attacks), denial of service, **shadow IT** (staff using unapproved cloud services), abuse of cloud resources.

### 10.3 Governance and compliance

- **Data residency:** where data is **physically stored**. **Data sovereignty:** data is subject to the **laws of the country where it is stored**. Regulators (including central banks) may require certain data to stay in the country or require prior approval for cloud/outsourcing.
- **Due diligence on providers:** certifications, financial stability, location of data centres, sub-contractors, incident history.
- **Contract essentials for banks (outsourcing):** SLA, data ownership, **right to audit** (for the bank, its auditors and the **regulator**), data location, security obligations, incident notification, confidentiality, business continuity, **exit strategy** (data return in a usable format and secure deletion), sub-contracting limits.
- **Vendor lock-in mitigation:** open standards, containers/Kubernetes, multi-cloud design, data portability, documented exit plan.
- **Certifications and standards:**

| Standard | Focus |
|---|---|
| **ISO/IEC 27001** | Information security management system |
| **ISO/IEC 27017** | Security controls **for cloud services** |
| **ISO/IEC 27018** | Protection of **personal data (PII) in public clouds** |
| **SOC 1 / SOC 2 / SOC 3** reports | Independent audits of a service organisation's controls (SOC 2: security, availability, processing integrity, confidentiality, privacy) |
| **CSA STAR** (Cloud Security Alliance) | Cloud security assurance registry; Cloud Controls Matrix (CCM) |
| PCI DSS | If card data is processed in the cloud |
| NIST SP 800-144/145/146 | Cloud guidance and definitions |

---

## 🟢 11. Cloud economics, migration and providers

### 11.1 Pricing models

| Model | Description | Best for |
|---|---|---|
| **On-demand (pay-as-you-go)** | Pay per second/hour with no commitment | Variable or short-term workloads |
| **Reserved instances / savings plans** | Commit for **1 or 3 years** for a big discount (up to ~70%) | **Steady, predictable** workloads |
| **Spot / preemptible instances** | Use spare capacity at a deep discount; **can be reclaimed at short notice** | Fault-tolerant batch jobs, testing |
| Dedicated hosts | Physical server for one customer | Licensing or compliance needs |
| Free tier | Limited free usage | Learning, prototypes |

- **TCO (Total Cost of Ownership):** compare all costs (hardware, software, power, cooling, space, staff, downtime) of on-premises vs cloud.
- **FinOps:** practice of managing and optimising cloud spending (tagging, right-sizing, shutting down idle resources).
- **Egress charges:** data transferred **out** of the cloud is usually charged (ingress is usually free).

### 11.2 Migration strategies ("6 Rs")

| Strategy | What it means |
|---|---|
| **Rehost** ("lift and shift") | Move applications **as they are** to cloud VMs: fastest, least change |
| **Replatform** ("lift, tinker and shift") | Small optimisations (e.g. move the database to a managed DBaaS) |
| **Refactor / re-architect** | Redesign as **cloud-native** (microservices, serverless): most effort, most benefit |
| **Repurchase** | Replace with a **SaaS** product (e.g. move email to Microsoft 365) |
| **Retire** | Switch off applications no longer needed |
| **Retain** | Keep on-premises for now (regulatory, technical or cost reasons) |

(A 7th R, **Relocate**, moves whole virtualised environments, e.g. VMware to a cloud VMware service.)

**Migration steps:** assess (inventory, dependencies, TCO) → plan (strategy per application, landing zone, security) → migrate (pilot first, then waves) → optimise and operate.

### 11.3 Major cloud providers and equivalent services

| Category | **AWS** (Amazon, 2006) | **Microsoft Azure** (2010) | **Google Cloud (GCP)** |
|---|---|---|---|
| Virtual machines (IaaS) | **EC2** | Virtual Machines | Compute Engine |
| Object storage | **S3** | Blob Storage | Cloud Storage |
| Block storage | EBS | Managed Disks | Persistent Disk |
| Serverless functions | **Lambda** | Azure Functions | Cloud Functions / Cloud Run |
| Managed Kubernetes | EKS | AKS | **GKE** |
| Relational database | RDS, Aurora | Azure SQL Database | Cloud SQL, Spanner |
| NoSQL | DynamoDB | Cosmos DB | Firestore, Bigtable |
| Data warehouse | Redshift | Synapse Analytics | **BigQuery** |
| Virtual network | VPC | VNet | VPC |
| CDN | CloudFront | Azure Front Door/CDN | Cloud CDN |
| PaaS app hosting | Elastic Beanstalk | **App Service** | **App Engine** |
| Identity | IAM | Microsoft Entra ID (formerly Azure AD) | Cloud IAM |
| Monitoring / audit | CloudWatch / CloudTrail | Azure Monitor | Cloud Monitoring / Audit Logs |

Others: **Alibaba Cloud**, **Oracle Cloud Infrastructure (OCI)**, **IBM Cloud**. **OpenStack** is the leading open-source platform for building private/public IaaS clouds; **VMware vSphere** dominates enterprise virtualisation.

### 11.4 Cloud in banking: typical approach

- **Suitable first:** website, email and collaboration (SaaS), development and test environments, analytics on masked data, DR/backup copies (if permitted), customer-facing digital channels.
- **Kept on-premises or in a private/sovereign cloud:** core banking, payment switches, SWIFT environment, highly sensitive customer data (subject to regulation).
- **Controls:** regulator approval/notification where required, risk assessment, data classification, encryption with bank-controlled keys, strong IAM, contractual right to audit, exit plan, BCP integration.

---

## ⚠️ 12. Exam traps and quick revision

### Exam traps

1. NIST: **5 characteristics, 3 service models, 4 deployment models**.
2. **IaaS:** you manage the OS upward · **PaaS:** you manage only apps and data · **SaaS:** you manage only your data/settings. Gmail = SaaS; Google App Engine = PaaS; EC2 = IaaS; Lambda = FaaS.
3. **Elasticity** = automatic scale up **and down**; scalability alone is the ability to grow.
4. **Hybrid** = private + public; **multi-cloud** = several public providers; **community** = shared by similar organisations.
5. **Type 1** hypervisor runs on **bare metal** (ESXi, Hyper-V, Xen, KVM); **Type 2** runs on a **host OS** (VirtualBox, VMware Workstation).
6. **Para-virtualisation** needs a **modified** guest OS; full virtualisation does not.
7. **Containers share the host kernel**; VMs each run their own OS. Image = template; container = running instance.
8. In Kubernetes the **pod** is the smallest unit; **etcd** stores the cluster state.
9. **NAS = file-level over LAN (NFS/SMB); SAN = block-level over a dedicated network (FC/iSCSI).**
10. **RAID 0 has no fault tolerance**; RAID 5 needs **3** disks and survives **1** failure; RAID 6 needs **4** and survives **2**; RAID 10 needs **4**, 50% capacity.
11. **RAID is not a backup.** Snapshots are not backups either.
12. **RPO = data loss** (backup frequency); **RTO = downtime** (recovery speed); RTO < MTD.
13. **Incremental:** fastest backup, slowest restore (full + all incrementals). **Differential:** full + latest differential.
14. **Hot site** = minutes, costly; **cold site** = days, cheap.
15. **DRP is part of BCP**; **BIA** sets the RTO/RPO.
16. 99.9% ≈ **8.76 h/yr**; 99.99% ≈ **52.6 min/yr**; 99.999% ≈ **5.26 min/yr**.
17. Components **in series** lower availability; **in parallel** raise it.
18. **Tier III = concurrently maintainable (99.982%)**; **Tier IV = fault tolerant (99.995%, 2N)**.
19. **PUE = total facility power ÷ IT power**; ideal **1.0**, lower is better.
20. Shared responsibility: provider secures the cloud; **customer always owns data, identities and access**.

### Quick revision table

| Topic | Remember |
|---|---|
| NIST characteristics | On-demand self-service · Broad network access · Resource pooling · Rapid elasticity · Measured service |
| Service models | IaaS (EC2) · PaaS (App Engine, Heroku) · SaaS (Gmail, M365, Salesforce) · FaaS (Lambda) |
| Deployment | Public · Private · Hybrid · Community (+ multi-cloud) |
| Hypervisors | Type 1: ESXi, Hyper-V, Xen, KVM · Type 2: VirtualBox, Workstation |
| Containers | Docker (Dockerfile → image → container; registry) · Kubernetes (pods, nodes, etcd, kubelet) |
| Storage | DAS (direct) · NAS (file, NFS/SMB) · SAN (block, FC/iSCSI) · object (S3) |
| RAID | 0 stripe (n) · 1 mirror (n/2) · 5 parity (n − 1, min 3) · 6 double parity (n − 2, min 4) · 10 mirror + stripe (n/2, min 4) |
| Backup | Full · Incremental (since last any) · Differential (since last full) · 3-2-1 rule |
| DR | RPO (data loss) · RTO (downtime) · hot/warm/cold sites · BIA → BCP ⊃ DRP · ISO 22301 |
| Availability | 99.9% 8.76 h · 99.99% 52.6 min · 99.999% 5.26 min · series multiply, parallel 1 − Π(1 − A) |
| Tiers | I 99.671% (28.8 h) · II 99.741% (~22 h) · III 99.982% (1.6 h) · IV 99.995% (26.3 min) |
| Redundancy | N · N+1 · 2N · 2N+1 |
| Facilities | Online double-conversion UPS · generators + ATS · hot/cold aisles · FM-200/Novec 1230 · mantrap |
| PUE | Total ÷ IT (ideal 1.0) · DCiE = 1/PUE |
| Cloud security | Shared responsibility · IAM + MFA · encryption + KMS · CASB · CSPM · ISO 27017/27018 · SOC 2 |
| Migration | Rehost · Replatform · Refactor · Repurchase · Retire · Retain |
