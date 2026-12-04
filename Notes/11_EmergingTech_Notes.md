# 🤖 Emerging Technologies and Big Data: Revision Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **11 of 12** · 🟠 **P2** · about **2–4 of 70** Preliminary MCQs. **New in circular 95/2026**: mostly definitions and terms.\
> **Practice:** `Preliminary/ICT/11 - Emerging Technologies and Big Data/EmergingTech_MCQ` (no written bank yet)\
> **Key:** 🔴 P1 = must know · 🟠 P2 = know well · 🟢 P3 = quick read

---

## 🔴 1. AI and machine learning

**AI ⊃ Machine Learning ⊃ Deep Learning.** ML learns patterns from data instead of following hand-written rules.

| Type | Data | Tasks / algorithms | Banking example |
|---|---|---|---|
| **Supervised** | Labelled | Classification (logistic regression, decision tree, SVM, random forest, k-NN, Naive Bayes) · Regression (linear regression) | Loan default prediction, credit scoring |
| **Unsupervised** | Unlabelled | Clustering (**k-means**, hierarchical) · dimensionality reduction (**PCA**) · association rules (**Apriori**) | Customer segmentation, anomaly/fraud detection |
| **Reinforcement** | Rewards from an environment | Agent learns by trial and error (Q-learning) | Trading strategies, game playing |

- **Overfitting:** great on training data, poor on new data (high variance). Fix: more data, regularisation, cross-validation, dropout, simpler model. **Underfitting:** poor everywhere (high bias).
- **Data split:** training set (learn) · validation set (tune) · test set (final check).

**Confusion matrix:** TP = 40, FP = 10, FN = 20, TN = 30

| Metric | Formula | Value |
|---|---|---|
| Accuracy | (TP + TN) / total | 70 / 100 = **0.70** |
| **Precision** | TP / (TP + FP) | 40 / 50 = **0.80** |
| **Recall** (sensitivity) | TP / (TP + FN) | 40 / 60 = **0.67** |
| F1 score | 2PR / (P + R) | **0.73** |

For fraud detection, **recall** matters most (missing fraud is costly); accuracy misleads when classes are imbalanced.

- **Neural networks:** **CNN** (images) · **RNN/LSTM** (sequences, time series) · **Transformer** (attention; basis of LLMs).
- **NLP** (language: chatbots, sentiment) · **computer vision** (images: face recognition, cheque reading).

## 🔴 2. Big Data and Hadoop

- **5 Vs:** **Volume** (size) · **Velocity** (speed of arrival) · **Variety** (structured, semi-structured like JSON/XML, unstructured like video/text) · **Veracity** (trustworthiness) · **Value** (usefulness).

| Component | Role |
|---|---|
| **HDFS** | Distributed storage. **NameNode** (master, metadata) + **DataNodes** (store blocks). Block size **128 MB**, replication factor **3** |
| **MapReduce** | Batch processing: **Map → Shuffle/Sort → Reduce** |
| **YARN** | Resource manager (ResourceManager + NodeManagers) |
| Hive / Pig | SQL-like queries / scripting on Hadoop |
| HBase | Column-family NoSQL on HDFS |
| **Spark** | **In-memory** processing (much faster than MapReduce); RDDs; batch + streaming + ML |
| Kafka | Distributed real-time event streaming |

| NoSQL type | Examples |
|---|---|
| Key-value | Redis, DynamoDB |
| Document | **MongoDB**, CouchDB |
| Column-family | **Cassandra**, HBase |
| Graph | **Neo4j** |

**SQL vs NoSQL:** fixed schema, ACID, vertical scaling vs flexible schema, BASE (eventual consistency), horizontal scaling.

## 🟠 3. Blockchain

- **Block** = data + timestamp + nonce + **hash of the previous block** + own hash; changing one block breaks every later link → **immutability**. Transactions are summarised by a **Merkle tree** root.
- **Distributed ledger:** every node keeps a copy; no central authority.
- **Consensus:** **Proof of Work** (miners solve hash puzzles; Bitcoin; energy-heavy) · **Proof of Stake** (validators stake coins; Ethereum since the 2022 "Merge").
- **Types:** public (Bitcoin, Ethereum) · private/permissioned (**Hyperledger Fabric**, used by enterprises and banks) · consortium.
- **Smart contract:** self-executing code on a blockchain (Ethereum, written in Solidity).
- **Bitcoin:** Satoshi Nakamoto white paper 2008, launched 2009, max supply **21 million**, uses **SHA-256**.
- **Banking uses:** trade finance, cross-border payments, KYC sharing, wholesale CBDC trials.

## 🟠 4. Data warehousing and mining

| OLTP | OLAP |
|---|---|
| Day-to-day transactions (CBS, ATM) | Analysis and reporting |
| Many short INSERT/UPDATE | Few complex read queries |
| Normalised | Denormalised (star schema) |
| Current data | Historical data |

- **ETL:** Extract → Transform → Load into the warehouse (**ELT** loads first, transforms inside). **Data mart** = subject-specific subset (e.g. loans).
- **Star schema:** central **fact table** (measures) + denormalised **dimension** tables. **Snowflake:** dimensions normalised.
- **Data lake** (raw data, schema-on-read) vs **data warehouse** (cleaned data, schema-on-write).
- **OLAP operations:** roll-up (summarise) · drill-down (detail) · slice (one dimension fixed) · dice (sub-cube) · pivot (rotate).
- **Data mining (KDD):** classification, clustering, association (support, confidence), outlier detection.

## 🟢 5. Other emerging technologies

- **Generative AI / LLMs:** GPT = Generative Pre-trained Transformer. Terms: token, prompt, **hallucination** (confident but false output), **RAG** (retrieve documents to ground answers), fine-tuning.
- **IoT:** sensors + connectivity; protocols **MQTT**, CoAP. **Edge/fog computing** processes data near the source (low latency).
- **5G:** eMBB (high bandwidth), **URLLC** (ultra-reliable low latency), mMTC (massive IoT).
- **RPA:** software bots automating rule-based repetitive tasks (reconciliation, report generation).
- **Quantum computing:** **qubits**, superposition, entanglement. **Shor's algorithm** could break RSA/ECC → post-quantum cryptography.
- **AR** (overlay on the real world) · **VR** (fully virtual) · metaverse · **digital twin** (virtual copy of a physical system).

## ⚠️ Exam traps

- Clustering is **unsupervised**; classification is **supervised**.
- Precision asks "of those flagged, how many were right?"; recall asks "of the real positives, how many did we catch?".
- HDFS NameNode stores **metadata only**, not the data.
- Spark is faster than MapReduce because it works **in memory**.
- Ethereum uses Proof of **Stake** now; Bitcoin uses Proof of **Work**.
