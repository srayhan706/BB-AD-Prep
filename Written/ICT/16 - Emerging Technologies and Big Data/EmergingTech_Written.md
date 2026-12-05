# 🚀 Emerging Technologies and Big Data: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 puts *Emerging Technologies, Big Data and Data Security* in the 150-mark ICT written paper. The BB AD (ICT) 2025 written paper already asked a short note on AI/ML against cyber-attacks in banking (Q1 here).
> (Reference material: the detailed notes `Notes/11_EmergingTech_Notes.md`; Han, Kamber & Pei *Data Mining*; White *Hadoop: The Definitive Guide*)
>
> **How to use:** Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs live in `Preliminary/ICT/11 - Emerging Technologies and Big Data/EmergingTech_MCQ.md`. Part letters start at B to match the other written banks.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam

---

## 📑 Table of Contents

- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part B: Written & Problem-Solving Questions

> 💡 **Written exam tip:** Define the term, draw the architecture (Hadoop, blockchain, star schema), give one banking use case, and finish with benefits and risks.

---

### Q1. ⭐⭐⭐ 📜 Short note: AI and machine learning to mitigate cyber-attacks on the banking system. *(BB AD ICT 2025 written)*

The full model answer is in `Written/ICT/08 - Cyber Security and Cryptography/Security_Written.md` Q16. Outline to reproduce in the exam:
1. **Problem:** phishing, account takeover, ransomware, card/MFS fraud, insider misuse; signature-based tools miss new attacks.
2. **Techniques:** anomaly detection (unsupervised), fraud scoring (supervised), NLP phishing detection, ML malware detection (EDR), UEBA, SOC automation (SOAR), biometric liveness in e-KYC.
3. **Benefits:** real-time detection of unknown patterns, fewer false positives, scale.
4. **Limits:** data quality, adversarial attacks, explainability for regulators, attackers using AI (deepfakes), model drift.
5. **Conclusion:** AI supports, but does not replace, basic controls and human oversight.

---

### Q2. ⭐⭐⭐ Differentiate supervised, unsupervised and reinforcement learning with banking examples.

| Basis | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| Data | **Labelled** (input + correct output) | **Unlabelled** | Rewards/penalties from an environment |
| Goal | Predict labels/values | Find hidden structure | Learn a policy that maximises reward |
| Tasks | Classification, regression | Clustering, association, dimensionality reduction, anomaly detection | Sequential decision-making |
| Algorithms | Logistic regression, decision tree, random forest, SVM, k-NN, Naive Bayes, neural networks | k-means, hierarchical clustering, DBSCAN, PCA, Apriori | Q-learning, deep Q-networks, policy gradients |
| Feedback | Direct (error vs label) | None | Delayed reward |
| Banking example | Loan default prediction, credit scoring | Customer segmentation, unusual-transaction detection | Dynamic pricing, trading, collection strategies |

**Semi-supervised** (few labels + many unlabelled) and **self-supervised** (labels made from the data itself, used to pre-train LLMs) sit between these.

**Overfitting** (memorises training data, fails on new data: high variance) is reduced by more data, regularisation, cross-validation and simpler models; **underfitting** (too simple: high bias) by richer models and features.

---

### Q3. ⭐⭐⭐ 🧮 A fraud model gives TP = 40, FP = 10, FN = 20, TN = 30. Compute accuracy, precision, recall, specificity and F1. Which metric matters most for fraud detection?

**Formulas and values:**\
Accuracy = (TP + TN) / total = (40 + 30) / 100 = **0.70**\
Precision = TP / (TP + FP) = 40 / 50 = **0.80**\
Recall (sensitivity) = TP / (TP + FN) = 40 / 60 = **0.67**\
Specificity = TN / (TN + FP) = 30 / 40 = **0.75**\
F1 = 2PR / (P + R) = 2 × 0.80 × 0.67 / (0.80 + 0.67) = **0.73**

| | Predicted fraud | Predicted genuine |
|---|---|---|
| **Actual fraud** | TP = 40 | FN = 20 (missed fraud) |
| **Actual genuine** | FP = 10 (false alarm) | TN = 30 |

**Interpretation:** for fraud, **recall** matters most: each missed fraud (FN) is a direct loss, while a false alarm only costs a verification call. Accuracy is misleading on imbalanced data: if 99% of transactions are genuine, a model that never flags fraud is 99% accurate but useless. Use recall, precision, F1 and ROC-AUC, and tune the threshold to the cost of each error.

---

### Q4. ⭐⭐⭐ What is Big Data? Explain its characteristics and the Hadoop architecture.

**Big Data:** datasets too large, fast or varied for traditional databases to store and process efficiently.

| V | Meaning | Banking example |
|---|---|---|
| **Volume** | Huge size (TB–PB) | Years of transactions for millions of customers |
| **Velocity** | Speed of generation and processing | Real-time card and MFS fraud checks |
| **Variety** | Structured, semi-structured (JSON, logs), unstructured (emails, calls, images) | CBS tables, app logs, scanned documents |
| **Veracity** | Data quality and trustworthiness | Duplicate customer records |
| **Value** | Useful insight | Cross-selling, risk reduction |

**Hadoop** (Apache, open source) stores and processes big data on clusters of commodity machines: **HDFS** (storage) + **MapReduce** (processing) + **YARN** (resource management).

```
                       +------------------------------+
                       |  NameNode (master)            |   metadata only: file names, block
                       |  + Standby NameNode (HA)      |   -> DataNode map; no file data
                       +------------------------------+
                          |            |            |
                 +--------+     +------+-----+      +---------+
                 v                v            v                v
            DataNode 1       DataNode 2     DataNode 3      DataNode 4
            [B1][B2]         [B1][B3]       [B2][B3]        [B1][B2][B3]

   Blocks of 128 MB, each stored 3 times on different nodes/racks; DataNodes send heartbeats.
   YARN: ResourceManager (cluster) + NodeManager (per node) + ApplicationMaster (per job).
```

**Key features:** horizontal scaling, fault tolerance through replication (3 copies, rack awareness), **data locality** (move computation to the data), write once read many. The **Secondary NameNode** only checkpoints metadata; it is not a backup.

🧮 A 500 MB file → ⌈500/128⌉ = 4 blocks (128 + 128 + 128 + 116 MB) → 12 block replicas, about 1.5 GB of raw storage.

---

### Q5. ⭐⭐ 🧮 Explain MapReduce with the word-count example. Why is Spark faster?

**Phases:** **Map** (each mapper emits key-value pairs) → **Shuffle and sort** (group by key, done by the framework) → **Reduce** (aggregate the values of each key).

```
 Input split 1: "bank loan bank"        Input split 2: "loan deposit"
 Map:     (bank,1) (loan,1) (bank,1)    (loan,1) (deposit,1)
 Shuffle: bank -> [1,1]   deposit -> [1]   loan -> [1,1]
 Reduce:  (bank,2)        (deposit,1)       (loan,2)
```

A **combiner** pre-aggregates on each mapper to cut network traffic.

| Basis | Hadoop MapReduce | Apache Spark |
|---|---|---|
| Processing | Disk-based: writes intermediate results to HDFS | **In-memory** (RDDs, DataFrames) |
| Speed | Slower, especially for iterative ML | Up to ~100× faster in memory |
| Workloads | Batch only | Batch, streaming, SQL, ML (MLlib), graphs |
| Programming | Low-level Java | High-level APIs: Python, Scala, SQL |
| Fault tolerance | Re-execution, replication | RDD lineage (recompute lost partitions) |
| Storage | HDFS | None of its own (HDFS, S3, Cassandra) |

**Lazy evaluation:** Spark transformations (map, filter, join) only build a DAG; an action (count, save) runs the optimised plan.

---

### Q6. ⭐⭐⭐ Differentiate OLTP and OLAP. Design a star schema for a bank's transaction data warehouse.

| Basis | OLTP | OLAP |
|---|---|---|
| Purpose | Day-to-day operations | Analysis and decision support |
| Example | Core banking, ATM, MFS transactions | Branch profitability, NPL trends |
| Operations | Many short INSERT/UPDATE/DELETE | Few complex read queries (aggregations) |
| Data | Current, detailed | Historical, summarised |
| Design | Normalised (3NF) | Denormalised (star/snowflake) |
| Users | Tellers, customers, applications | Analysts, management |
| Priority | ACID, availability | Query speed |

**Star schema:**

```
                         +----------------+
                         |   Dim_Date     |  date_key, day, month, quarter, year, holiday_flag
                         +----------------+
                                 |
 +----------------+    +----------------------+    +----------------+
 |  Dim_Customer  |----|  Fact_Transaction    |----|   Dim_Branch   |  branch_key, name, district,
 | customer_key,  |    | date_key (FK)        |    +----------------+  division
 | name, segment, |    | customer_key (FK)    |
 | risk_grade     |    | branch_key (FK)      |    +----------------+
 +----------------+    | product_key (FK)     |----|  Dim_Product   |  product_key, type
                       | channel_key (FK)     |    +----------------+  (savings, SME loan, card)
                       | amount, fee, count   |
                       +----------------------+----+----------------+
                                                   |  Dim_Channel   |  branch, ATM, app, agent, MFS
                                                   +----------------+
```

**Fact table:** numeric measures (amount, fee, count) at a chosen **grain** (one row per transaction) plus foreign keys. **Dimensions:** descriptive context. **ETL** (extract from CBS, card and loan systems → transform: clean, standardise codes → load) fills it nightly.

**OLAP operations:** roll-up (branch → district → division), drill-down (year → month), slice (year = 2025), dice (2025 + Dhaka + SME), pivot.

**Snowflake schema** normalises dimensions (Branch → District → Division): less redundancy but more joins.

---

### Q7. ⭐⭐ Differentiate SQL and NoSQL databases. Explain the four NoSQL types and the CAP theorem.

| Basis | SQL (relational) | NoSQL |
|---|---|---|
| Model | Tables, fixed schema | Key-value, document, column-family, graph; flexible schema |
| Consistency | **ACID** | Often **BASE** (eventual consistency) |
| Scaling | Mainly vertical | **Horizontal** (sharding, replication) |
| Joins | Rich joins | Limited; data denormalised |
| Best for | Core banking, accounting, transactions | Huge, fast-changing or varied data |
| Examples | Oracle, PostgreSQL, MySQL | MongoDB, Cassandra, Redis, Neo4j |

| NoSQL type | Example | Use |
|---|---|---|
| Key-value | Redis, DynamoDB | Caching, sessions |
| Document | MongoDB | Customer profiles, product catalogues |
| Column-family | Cassandra, HBase | Time series, event logs |
| Graph | Neo4j | Fraud rings, relationship analysis |

**CAP theorem:** a distributed system can guarantee only two of **Consistency**, **Availability** and **Partition tolerance**. Since partitions happen, systems choose **CP** (consistent, e.g. banking ledgers) or **AP** (available, e.g. social feeds).

---

### Q8. ⭐⭐⭐ How does a blockchain work? Compare Proof of Work and Proof of Stake, and discuss uses in banking.

**Structure:** each block holds transactions, a timestamp, a nonce, the **Merkle root** of its transactions and the **hash of the previous block**. Changing any block changes its hash and breaks every later link, so the chain is **tamper-evident**. Every node keeps a copy of the ledger (**distributed ledger**).

```
 +----------------+     +----------------+     +----------------+
 | Block 1        |     | Block 2        |     | Block 3        |
 | prev: 0000     |<----| prev: H(B1)    |<----| prev: H(B2)    |
 | nonce, time    |     | nonce, time    |     | nonce, time    |
 | Merkle root    |     | Merkle root    |     | Merkle root    |
 +----------------+     +----------------+     +----------------+
```

| Basis | Proof of Work | Proof of Stake |
|---|---|---|
| Block creator | Miner who first solves a hash puzzle | Validator chosen in proportion to coins staked |
| Resource used | Computing power and electricity | Locked capital (stake) |
| Energy | Very high | ~99.9% less |
| Attack cost | Control > 50% of hash power | Control > 50% of stake (and lose it by slashing) |
| Example | **Bitcoin** | **Ethereum** (since 2022) |

**Types:** public (Bitcoin, Ethereum), private, **consortium/permissioned** (Hyperledger Fabric, Corda: preferred by banks). **Smart contracts:** self-executing code on the ledger.

**Banking uses:** trade finance (digital letters of credit), cross-border payments, KYC sharing between banks, securities settlement and tokenised assets, wholesale CBDC trials, audit trails, land and certificate records.

**Limitations:** scalability (low transactions per second on public chains), energy (PoW), privacy on public chains, irreversible errors, integration with legacy systems, regulatory uncertainty.

---

### Q9. ⭐⭐ Explain IoT architecture and edge computing. What are the security risks?

**IoT:** physical devices with sensors, software and connectivity that collect and exchange data.

```
 Perception layer      Network layer            Processing layer           Application layer
 (sensors, RFID,  -->  (Wi-Fi, 4G/5G, LoRaWAN, --> (edge gateway, cloud,  --> (dashboards, alerts,
  cameras, meters)      Zigbee, BLE; MQTT/CoAP)     analytics, storage)        mobile apps)
```

- **MQTT:** lightweight publish/subscribe over TCP via a broker; **CoAP:** REST-like over UDP.
- **Edge computing:** process data **near the device** for low latency, less bandwidth and offline operation (fog = intermediate nodes). Cloud = central, large-scale processing.
- **Banking uses:** ATM health monitoring, branch security sensors, data-centre environment monitoring, vehicle telematics for insurance and loan collateral.
- **Security risks:** default passwords, no patching, weak encryption, large attack surface, botnets (Mirai, 2016, used hacked cameras for DDoS), privacy. **Controls:** change defaults, network segmentation, encryption, firmware updates, device inventory and monitoring.

---

### Q10. ⭐⭐ Explain generative AI and LLMs. What risks must a bank manage, and how does RAG help?

- **Generative AI** creates new text, images, code or audio. **LLMs** are large **Transformer** models pre-trained on huge text corpora (self-supervised next-token prediction) and then aligned (e.g. RLHF) to follow instructions.
- **Key terms:** token, context window, prompt, **hallucination** (confident false output), **embedding** (meaning as a vector), **vector database**, **fine-tuning**, **AI agent** (uses tools).
- **RAG (Retrieval-Augmented Generation):** retrieve relevant documents (bank circulars, policies) from a vector database and give them to the model with the question, so answers are **grounded in approved sources**, cite them, and stay current without retraining.

**Bank use cases:** customer-service assistants, summarising credit files and audit reports, policy search for staff, code assistance, KYC document extraction.

| Risk | Control |
|---|---|
| Hallucinated answers to customers | RAG, guardrails, human review for advice |
| Leakage of confidential data into public tools | Approved private deployments, data-loss prevention, usage policy |
| **Prompt injection** | Input filtering, restricted tool permissions, output checks |
| Bias and unfair decisions | Testing, explainability, human decision-maker |
| Deepfake fraud (voice/video of executives) | Call-back verification, liveness checks, awareness |
| Regulatory and audit requirements | Model inventory, logging, governance (risk-based approach like the EU AI Act, 2024) |

---

# Part C: Last-Minute Cheat Sheet

- **AI ⊃ ML ⊃ DL ⊃ GenAI.** Turing Test 1950; "AI" coined at Dartmouth 1956 (McCarthy); Transformer 2017.
- **ML types:** supervised (labelled: classification, regression) · unsupervised (clustering, association) · reinforcement (rewards).
- **Metrics:** precision = TP/(TP + FP) · recall = TP/(TP + FN) · F1 = 2PR/(P + R) · fraud → recall.
- **5 Vs:** Volume, Velocity, Variety, Veracity, Value.
- **Hadoop:** HDFS (NameNode metadata, DataNodes blocks, 128 MB, ×3) · MapReduce (map → shuffle → reduce) · YARN.
- **Spark:** in-memory, RDD lineage, lazy evaluation; Hive = SQL on Hadoop; HBase = NoSQL; Kafka = streaming.
- **OLTP vs OLAP**; star (denormalised) vs snowflake (normalised); ETL; roll-up, drill-down, slice, dice, pivot.
- **NoSQL:** Redis (key-value), MongoDB (document), Cassandra (column), Neo4j (graph); CAP: pick two.
- **Blockchain:** hash-linked blocks, Merkle root; PoW (Bitcoin) vs PoS (Ethereum, 2022); Hyperledger = permissioned.
- **IoT:** perception → network → processing → application; MQTT, CoAP; edge = low latency.
- **GenAI:** hallucination, RAG, embeddings, prompt injection, deepfakes.
