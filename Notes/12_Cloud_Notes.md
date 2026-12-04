# ☁️ Data Centre, Cloud Computing and Virtualization: Revision Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **12 of 12** · 🟠 **P2** · about **2–4 of 70** Preliminary MCQs; RAID and RPO/RTO are the most-asked items.\
> **Practice:** `Preliminary/ICT/13 - Data Centre, Cloud Computing and Virtualization/Cloud_MCQ` · **Written:** `Written/ICT/11 - Cloud Computing and Data Center/Cloud_Written`\
> **Key:** 🔴 P1 = must know · 🟠 P2 = know well · 🟢 P3 = quick read

---

## 🔴 1. Cloud basics

**NIST's 5 essential characteristics:** on-demand self-service · broad network access · resource pooling (multi-tenancy) · rapid elasticity · measured service (pay per use).

| Model | Provider manages | You manage | Examples |
|---|---|---|---|
| **IaaS** | Hardware, network, virtualisation | OS, runtime, apps, data | AWS EC2, Azure VMs, Google Compute Engine |
| **PaaS** | + OS and runtime | Apps and data | Google App Engine, Azure App Service, Heroku |
| **SaaS** | Everything | Only your data/settings | Gmail, Microsoft 365, Salesforce |
| FaaS (serverless) | Servers and scaling | Functions only | AWS Lambda, Azure Functions |

**Deployment models:** public · private (one organisation) · **hybrid** (private + public) · community (shared by similar organisations) · multi-cloud (several providers).\
**Shared responsibility:** the provider secures the cloud itself; the customer secures what they put **in** it (data, identities, configuration). Customer duty grows from SaaS → PaaS → IaaS.

- **Scalability:** vertical (bigger machine, scale up) vs horizontal (more machines, scale out). **Elasticity** = scaling automatically up and down with demand.
- **Benefits:** CapEx → OpEx, fast provisioning, global reach. **Risks:** vendor lock-in, data residency, outages, misconfiguration.

## 🔴 2. RAID

| Level | Method | Min disks | Usable capacity | Survives |
|---|---|---|---|---|
| **RAID 0** | Striping | 2 | 100% (n disks) | **No** disk failure |
| **RAID 1** | Mirroring | 2 | 50% | 1 disk (per mirror) |
| **RAID 5** | Striping + distributed parity | 3 | (n − 1) disks | **1** disk |
| **RAID 6** | Striping + double parity | 4 | (n − 2) disks | **2** disks |
| **RAID 10** | Mirror, then stripe (1 + 0) | 4 | 50% | 1 per mirror pair |

**Example:** 6 disks × 2 TB → RAID 0 = 12 TB · RAID 5 = **10 TB** · RAID 6 = **8 TB** · RAID 10 = **6 TB**.\
RAID is **not a backup**: it does not protect against deletion, ransomware or site loss.

## 🔴 3. Backup and disaster recovery

- **RPO** (Recovery Point Objective) = maximum acceptable **data loss**, measured back in time (drives backup frequency).
- **RTO** (Recovery Time Objective) = maximum acceptable **downtime** (drives DR site type).

| DR site | Ready? | Recovery time | Cost |
|---|---|---|---|
| **Hot** | Fully equipped, data replicated live | Minutes | Highest |
| Warm | Equipment ready, data somewhat behind | Hours | Medium |
| **Cold** | Space and power only | Days | Lowest |

| Backup type | Copies | Backup speed | Restore needs |
|---|---|---|---|
| Full | Everything | Slowest | Last full only |
| **Incremental** | Changes since **last backup of any type** | Fastest | Full + **every** incremental |
| **Differential** | Changes since **last full** | Medium | Full + **last** differential |

- **3-2-1 rule:** 3 copies, on 2 different media, 1 off-site. Banks keep the DR site geographically separate from the primary data centre (DC) and run regular DR drills.
- **BCP** (Business Continuity Plan) keeps the business running; **DRP** restores IT. **BIA** (Business Impact Analysis) sets the RPO/RTO.

## 🟠 4. Virtualisation and containers

| Hypervisor | Runs on | Examples |
|---|---|---|
| **Type 1** (bare-metal) | Hardware directly | VMware ESXi, Microsoft Hyper-V, Xen, KVM |
| **Type 2** (hosted) | A host OS | Oracle VirtualBox, VMware Workstation |

- **Full virtualisation** (unmodified guest OS) vs **para-virtualisation** (guest OS modified to cooperate with the hypervisor). **Live migration** (e.g. vMotion) moves a running VM between hosts.

| | Virtual machine | Container |
|---|---|---|
| Virtualises | Hardware | Operating system |
| Includes | Full guest OS | App + libraries; **shares host kernel** |
| Size / start | GBs / minutes | MBs / seconds |
| Isolation | Stronger | Lighter |

- **Docker:** Dockerfile → **image** → **container**; images stored in a registry (Docker Hub).
- **Kubernetes:** orchestrates containers; smallest unit = **pod**; nodes form a cluster run by the control plane; handles scaling and self-healing.

## 🟠 5. Data centre facilities

| Availability | Downtime per year |
|---|---|
| 99% | 3.65 days (87.6 h) |
| 99.9% | 8.76 hours |
| 99.99% | 52.6 minutes |
| 99.999% ("five nines") | 5.26 minutes |

| Uptime Institute Tier | Availability | Downtime / yr | Key feature |
|---|---|---|---|
| Tier I | 99.671% | 28.8 h | Basic, no redundancy |
| Tier II | 99.741% | 22 h | Redundant components |
| **Tier III** | 99.982% | 1.6 h | **Concurrently maintainable**, N+1 |
| **Tier IV** | 99.995% | 26.3 min | **Fault tolerant**, 2N / 2N+1 |

- **PUE** = total facility power ÷ IT equipment power (ideal **1.0**). 1500 kW ÷ 1000 kW = **1.5**.
- **Redundancy:** N (just enough) · N+1 (one spare) · 2N (full duplicate).
- **Facilities:** UPS + generator, precision cooling (CRAC), **hot aisle / cold aisle**, raised floor, gas fire suppression (FM-200, no water), biometric access, CCTV.
- **Storage:** **DAS** (attached directly) · **NAS** (file-level over the LAN: NFS, SMB) · **SAN** (block-level, dedicated network: Fibre Channel, iSCSI).

## 🟢 6. Cloud security and terms

- Encrypt data at rest and in transit; manage keys (KMS/HSM); use IAM with least privilege and MFA; watch for misconfigured storage buckets (a top cause of leaks).
- **CASB** (control cloud app use) · **CSPM** (find misconfigurations) · data residency (where data is physically stored; regulators may require local storage).
- **Load balancer** spreads traffic; **auto-scaling** adds/removes instances. **Major providers:** AWS, Microsoft Azure, Google Cloud.

## ⚠️ Exam traps

- RAID 0 gives **no** fault tolerance.
- RPO is about **data loss**; RTO is about **downtime**.
- Incremental = fastest backup, slowest restore; differential = the reverse.
- Containers share the host **kernel**; VMs each run their own OS.
- Lower PUE is better; 1.0 is the theoretical best.
