# 🚀 Emerging Technologies & Big Data: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Emerging Technologies; Big Data* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: Not itemised in `wholesyllabus.png`: AI, ML, Deep Learning, Generative AI · IoT, Edge/Fog computing · Blockchain, DLT, Smart contracts · 5G, Quantum computing, AR/VR · Big Data 5Vs, Hadoop, Spark, NoSQL, Data warehouse, Data lake, Data mining
> (Reference texts: Tom White *Hadoop: The Definitive Guide*; Han, Kamber & Pei *Data Mining: Concepts and Techniques*; Russell & Norvig *Artificial Intelligence*)
>
> **How to use:** Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: MCQ](#part-a-mcq)
  - [A1. Artificial Intelligence and Machine Learning](#a1-artificial-intelligence-and-machine-learning)
  - [A2. Deep Learning, NLP and Generative AI](#a2-deep-learning-nlp-and-generative-ai)
  - [A3. Big Data and the Hadoop Ecosystem](#a3-big-data-and-the-hadoop-ecosystem)
  - [A4. Data Warehousing, Data Mining and Analytics](#a4-data-warehousing-data-mining-and-analytics)
  - [A5. Blockchain and Distributed Ledgers](#a5-blockchain-and-distributed-ledgers)
  - [A6. IoT, Edge, 5G and Other Emerging Technologies](#a6-iot-edge-5g-and-other-emerging-technologies)
  - [A7. Previous-Exam Questions](#a7-previous-exam-questions)

---

# Part A: MCQ

## A1. Artificial Intelligence and Machine Learning

**1.** ⭐ The term **"Artificial Intelligence"** was coined by John McCarthy at the:
- (a) 1950 Turing lecture
- (b) 1956 Dartmouth workshop
- (c) 1969 ARPANET meeting
- (d) 1997 Deep Blue match

<details><summary>Answer</summary>

**(b) 1956 Dartmouth workshop:** Alan Turing proposed the Turing Test (the "imitation game") in his 1950 paper "Computing Machinery and Intelligence".
</details>

**2.** ⭐ Learning from **labelled** examples (input → known output) is:
- (a) Unsupervised learning
- (b) Supervised learning
- (c) Reinforcement learning
- (d) Clustering

<details><summary>Answer</summary>

**(b) Supervised learning:** Unsupervised learning finds structure in unlabelled data; reinforcement learning learns from rewards and penalties.
</details>

**3.** ⭐ Predicting whether a borrower will **default (yes/no)** is a ______ problem; predicting a house's **price** is a ______ problem.
- (a) Regression; classification
- (b) Classification; regression
- (c) Clustering; regression
- (d) Classification; clustering

<details><summary>Answer</summary>

**(b) Classification; regression:** Classification predicts discrete classes; regression predicts continuous values.
</details>

**4.** **K-means** is an example of:
- (a) Supervised classification
- (b) Unsupervised clustering, where the number of clusters k is chosen in advance
- (c) Reinforcement learning
- (d) A neural network

<details><summary>Answer</summary>

**(b) Unsupervised clustering, where the number of clusters k is chosen in advance:** Banks use it, for example, to segment customers. KNN (k-nearest neighbours) is a different, supervised algorithm.
</details>

**5.** ⭐ A model scores 99% on training data but 60% on new test data. This is:
- (a) Underfitting
- (b) Overfitting
- (c) Good generalisation
- (d) Data leakage always

<details><summary>Answer</summary>

**(b) Overfitting:** It memorised noise. Remedies: more data, regularisation, a simpler model, cross-validation, dropout or early stopping.
</details>

**6.** **k-fold cross-validation** is used to:
- (a) Encrypt training data
- (b) Estimate model performance reliably by training and testing on k different splits
- (c) Speed up training
- (d) Label data

<details><summary>Answer</summary>

**(b) Estimate model performance reliably by training and testing on k different splits:** Every observation is used for testing exactly once.
</details>

**7.** ⭐ 🧮 A fraud model gives TP = 40, FP = 10, FN = 20, TN = 30. Its **precision** and **recall** are:
- (a) 0.80 and 0.67
- (b) 0.67 and 0.80
- (c) 0.70 and 0.70
- (d) 0.40 and 0.50

<details><summary>Answer</summary>

**(a) 0.80 and 0.67:** Precision = TP/(TP + FP) = 40/50 = 0.80. Recall = TP/(TP + FN) = 40/60 ≈ 0.67. Accuracy = 70/100.
</details>

**8.** 🧮 A model has precision 0.8 and recall 0.5. Its **F1 score** is about:
- (a) 0.65
- (b) 0.62
- (c) 0.40
- (d) 0.80

<details><summary>Answer</summary>

**(b) 0.62:** F1 = 2PR/(P + R) = 2 × 0.4 / 1.3 ≈ 0.615, the harmonic mean of the two.
</details>

**9.** ⭐ Why is **accuracy** misleading for fraud detection, where only 0.1% of transactions are fraud?
- (a) Accuracy cannot be computed
- (b) A model that predicts "not fraud" for everything scores 99.9% accuracy but catches no fraud
- (c) Fraud data is always labelled wrongly
- (d) Accuracy is always low

<details><summary>Answer</summary>

**(b) A model that predicts "not fraud" for everything scores 99.9% accuracy but catches no fraud:** For imbalanced classes, use recall, precision, F1 or ROC-AUC.
</details>

**10.** **Logistic regression** is mainly used for:
- (a) Predicting continuous values
- (b) Binary classification, outputting a probability through the sigmoid function
- (c) Clustering
- (d) Image generation

<details><summary>Answer</summary>

**(b) Binary classification, outputting a probability through the sigmoid function:** Despite the name, it is a classifier. It is widely used in credit scoring because it is interpretable.
</details>

**11.** A **random forest** is:
- (a) A single deep decision tree
- (b) An ensemble of many decision trees trained on random samples and features (bagging), combined by voting
- (c) A clustering algorithm
- (d) A neural network

<details><summary>Answer</summary>

**(b) An ensemble of many decision trees trained on random samples and features (bagging), combined by voting:** Gradient boosting (XGBoost) is another tree ensemble, which builds trees one after another.
</details>

**12.** **Naive Bayes** classifiers are popular for spam filtering. They assume that:
- (a) Features are independent of each other, given the class
- (b) Data has no labels
- (c) Classes are equally likely
- (d) Features are images

<details><summary>Answer</summary>

**(a) Features are independent of each other, given the class:** The assumption is "naive" but often works well for text.
</details>

**13.** A **Support Vector Machine (SVM)** finds:
- (a) The cluster centres
- (b) The hyperplane that separates classes with the maximum margin
- (c) The shortest path
- (d) Association rules

<details><summary>Answer</summary>

**(b) The hyperplane that separates classes with the maximum margin:** The kernel trick allows non-linear boundaries.
</details>

**14.** **Gradient descent** is used in machine learning to:
- (a) Sort data
- (b) Iteratively adjust model parameters to minimise a loss function
- (c) Compress data
- (d) Encrypt models

<details><summary>Answer</summary>

**(b) Iteratively adjust model parameters to minimise a loss function:** The learning rate sets the step size: too large and it diverges, too small and it learns slowly.
</details>

**15.** **PCA (Principal Component Analysis)** is used for:
- (a) Classification
- (b) Dimensionality reduction: projecting data onto the directions of greatest variance
- (c) Encryption
- (d) Sorting

<details><summary>Answer</summary>

**(b) Dimensionality reduction: projecting data onto the directions of greatest variance:** It reduces features while keeping most of the information, which helps visualisation and speed.
</details>

**16.** An **expert system** consists mainly of:
- (a) A GPU and a dataset
- (b) A knowledge base (rules) and an inference engine
- (c) A web server and database
- (d) Sensors and actuators

<details><summary>Answer</summary>

**(b) A knowledge base (rules) and an inference engine:** MYCIN (1970s, medical diagnosis) is the classic example.
</details>

**17.** The **A\*** search algorithm chooses nodes by minimising:
- (a) g(n) only
- (b) h(n) only
- (c) f(n) = g(n) + h(n)
- (d) Depth only

<details><summary>Answer</summary>

**(c) f(n) = g(n) + h(n):** g = cost so far; h = heuristic estimate to the goal. A* is optimal if h is admissible (never overestimates).
</details>

**18.** ⭐ The Python libraries **TensorFlow** and **PyTorch** were created by, respectively:
- (a) Meta and Google
- (b) Google and Meta (Facebook)
- (c) Microsoft and Amazon
- (d) OpenAI and Google

<details><summary>Answer</summary>

**(b) Google and Meta (Facebook):** scikit-learn is used for classical ML; pandas for data frames.
</details>

**19.** **Explainable AI (XAI)** matters in banking because:
- (a) It makes models faster
- (b) Regulators and customers need reasons for automated decisions such as loan rejections
- (c) It removes the need for data
- (d) It encrypts decisions

<details><summary>Answer</summary>

**(b) Regulators and customers need reasons for automated decisions such as loan rejections:** SHAP and LIME are common techniques for explaining individual predictions.
</details>

## A2. Deep Learning, NLP and Generative AI

**20.** A single-layer **perceptron** cannot learn the:
- (a) AND function
- (b) OR function
- (c) XOR function
- (d) NOT function

<details><summary>Answer</summary>

**(c) XOR function:** XOR is not linearly separable; solving it needs a hidden layer (a multi-layer perceptron).
</details>

**21.** ⭐ The **ReLU** activation function is:
- (a) 1 / (1 + e⁻ˣ)
- (b) max(0, x)
- (c) tanh(x)
- (d) x²

<details><summary>Answer</summary>

**(b) max(0, x):** ReLU is simple and avoids the vanishing gradients of sigmoid/tanh in deep networks.
</details>

**22.** **Backpropagation** is used to:
- (a) Collect data
- (b) Compute the gradient of the loss with respect to every weight, layer by layer using the chain rule
- (c) Deploy models
- (d) Label images

<details><summary>Answer</summary>

**(b) Compute the gradient of the loss with respect to every weight, layer by layer using the chain rule:** Gradient descent then uses these gradients to update the weights.
</details>

**23.** ⭐ Which network type is best suited to **image** recognition?
- (a) RNN
- (b) CNN (Convolutional Neural Network)
- (c) Naive Bayes
- (d) Linear regression

<details><summary>Answer</summary>

**(b) CNN (Convolutional Neural Network):** Convolutions detect local patterns (edges → shapes → objects). RNNs and LSTMs suit sequences.
</details>

**24.** ⭐ The **Transformer** architecture, the basis of modern LLMs, was introduced in the 2017 paper:
- (a) "ImageNet Classification"
- (b) "Attention Is All You Need"
- (c) "Deep Residual Learning"
- (d) "Generative Adversarial Nets"

<details><summary>Answer</summary>

**(b) "Attention Is All You Need":** Self-attention lets every token attend to every other token, and it parallelises far better than RNNs.
</details>

**25.** In **GPT**, the letters stand for:
- (a) General Purpose Technology
- (b) Generative Pre-trained Transformer
- (c) Graph Processing Tool
- (d) Global Prediction Table

<details><summary>Answer</summary>

**(b) Generative Pre-trained Transformer:** The model is pre-trained on a large text corpus to predict the next token, then fine-tuned or instructed.
</details>

**26.** An LLM confidently stating a **false** fact is called:
- (a) Overfitting
- (b) Hallucination
- (c) Tokenisation
- (d) Bias

<details><summary>Answer</summary>

**(b) Hallucination:** Mitigations include grounding answers in source documents (RAG), citations and human review.
</details>

**27.** ⭐ **RAG (Retrieval-Augmented Generation)** means:
- (a) Training a new model from scratch
- (b) Retrieving relevant documents (e.g. from a vector database) and giving them to the LLM to ground its answer
- (c) Generating random data
- (d) Compressing the model

<details><summary>Answer</summary>

**(b) Retrieving relevant documents (e.g. from a vector database) and giving them to the LLM to ground its answer:** A bank chatbot might use it to answer from the bank's own policy documents.
</details>

**28.** A **GAN** consists of two competing networks:
- (a) Encoder and decoder
- (b) Generator and discriminator
- (c) CNN and RNN
- (d) Teacher and student

<details><summary>Answer</summary>

**(b) Generator and discriminator:** Ian Goodfellow introduced GANs in 2014. They can produce realistic images, including deepfakes.
</details>

**29.** Which is an **NLP** task?
- (a) Image segmentation
- (b) Sentiment analysis of customer complaints
- (c) Sorting numbers
- (d) Disk scheduling

<details><summary>Answer</summary>

**(b) Sentiment analysis of customer complaints:** Other NLP tasks: named-entity recognition, machine translation, summarisation, chatbots.
</details>

**30.** **Transfer learning** means:
- (a) Moving data between servers
- (b) Reusing a model pre-trained on a large dataset and fine-tuning it for a related task with less data
- (c) Copying code
- (d) Training without labels

<details><summary>Answer</summary>

**(b) Reusing a model pre-trained on a large dataset and fine-tuning it for a related task with less data:** Example: fine-tuning an ImageNet model to read cheque images.
</details>

**31.** Which is a typical **AI application in banking**?
- (a) Replacing the core banking database
- (b) Real-time fraud detection, credit scoring, AML transaction monitoring and customer chatbots
- (c) Printing banknotes
- (d) Physical vault security only

<details><summary>Answer</summary>

**(b) Real-time fraud detection, credit scoring, AML transaction monitoring and customer chatbots:** Each use raises model-risk, data-privacy and fairness questions, which regulators expect banks to govern.
</details>

## A3. Big Data and the Hadoop Ecosystem

**32.** ⭐ The original **3 Vs** of Big Data (Laney, 2001) are:
- (a) Value, Vision, Volume
- (b) Volume, Velocity, Variety
- (c) Validity, Velocity, Version
- (d) Volume, Visibility, Value

<details><summary>Answer</summary>

**(b) Volume, Velocity, Variety:** Later models add Veracity (trustworthiness/quality) and Value, giving 5 Vs.
</details>

**33.** The "V" that refers to the **quality and trustworthiness** of data is:
- (a) Volume
- (b) Velocity
- (c) Veracity
- (d) Variety

<details><summary>Answer</summary>

**(c) Veracity:** Velocity is speed of generation (e.g. card transactions per second); variety covers data types and formats.
</details>

**34.** JSON and XML documents are examples of:
- (a) Structured data
- (b) Semi-structured data
- (c) Unstructured data
- (d) Metadata only

<details><summary>Answer</summary>

**(b) Semi-structured data:** Relational tables are structured; emails, images, video and audio are unstructured.
</details>

**35.** ⭐ The three core components of Apache Hadoop 2+ are:
- (a) Hive, Pig, HBase
- (b) HDFS (storage), MapReduce (processing), YARN (resource management)
- (c) Spark, Kafka, Flink
- (d) NameNode, Hive, Oozie

<details><summary>Answer</summary>

**(b) HDFS (storage), MapReduce (processing), YARN (resource management):** Hadoop is open source (Apache), written in Java, created by Doug Cutting and inspired by Google's GFS and MapReduce papers.
</details>

**36.** ⭐ In HDFS, the **NameNode** stores:
- (a) The actual data blocks
- (b) Metadata: the namespace and which DataNodes hold each block
- (c) User passwords
- (d) MapReduce code only

<details><summary>Answer</summary>

**(b) Metadata: the namespace and which DataNodes hold each block:** DataNodes store the blocks. Losing the NameNode without high availability makes the cluster unusable.
</details>

**37.** ⭐ 🧮 HDFS block size = 128 MB, replication factor = 3. Storing a 1 GB file creates how many block **copies**?
- (a) 8
- (b) 16
- (c) 24
- (d) 3

<details><summary>Answer</summary>

**(c) 24:** 1024/128 = 8 blocks × 3 replicas = 24 block copies, using about 3 GB of raw disk.
</details>

**38.** ⭐ The phases of a **MapReduce** job, in order, are:
- (a) Reduce → Map → Shuffle
- (b) Map → Shuffle & Sort → Reduce
- (c) Sort → Map → Reduce
- (d) Split → Reduce → Map

<details><summary>Answer</summary>

**(b) Map → Shuffle & Sort → Reduce:** In word count, map emits (word, 1); shuffle groups the pairs by word; reduce sums the counts.
</details>

**39.** ⭐ Apache **Spark** is generally faster than Hadoop MapReduce because it:
- (a) Uses more disks
- (b) Processes data **in memory** (RDDs/DataFrames) and avoids writing to disk between steps
- (c) Runs only on GPUs
- (d) Uses no cluster

<details><summary>Answer</summary>

**(b) Processes data **in memory** (RDDs/DataFrames) and avoids writing to disk between steps:** It is especially faster for iterative ML and interactive queries. Its libraries are Spark SQL, MLlib, Structured Streaming and GraphX.
</details>

**40.** **Apache Kafka** is mainly a:
- (a) Relational database
- (b) Distributed event-streaming platform: a durable, partitioned publish/subscribe log
- (c) File system
- (d) BI dashboard tool

<details><summary>Answer</summary>

**(b) Distributed event-streaming platform: a durable, partitioned publish/subscribe log:** It is used for real-time pipelines, e.g. streaming card transactions to a fraud engine.
</details>

**41.** Match the Hadoop tool: **Hive** provides ______, while **HBase** provides ______.
- (a) Coordination; ingestion
- (b) SQL-like queries (HiveQL) over Hadoop data; a NoSQL column-family store on HDFS
- (c) Scripting; scheduling
- (d) Streaming; security

<details><summary>Answer</summary>

**(b) SQL-like queries (HiveQL) over Hadoop data; a NoSQL column-family store on HDFS:** Pig = scripting (Pig Latin); Sqoop = transfer between RDBMS and Hadoop; Flume = log ingestion; ZooKeeper = coordination; Oozie = workflow scheduling.
</details>

**42.** ⭐ Match each NoSQL database to its type: Redis, MongoDB, Cassandra, Neo4j.
- (a) Document, key-value, graph, column
- (b) Key-value, document, wide-column, graph
- (c) Graph, column, document, key-value
- (d) All are relational

<details><summary>Answer</summary>

**(b) Key-value, document, wide-column, graph:** Graph databases suit relationship-heavy problems such as fraud rings and social networks.
</details>

**43.** **BASE** (as opposed to ACID) stands for:
- (a) Basic, Atomic, Secure, Encrypted
- (b) Basically Available, Soft state, Eventually consistent
- (c) Batch, Analytics, Storage, Engine
- (d) Binary, ASCII, Script, Executable

<details><summary>Answer</summary>

**(b) Basically Available, Soft state, Eventually consistent:** Many NoSQL systems trade strict consistency for availability and scale (see the CAP theorem).
</details>

**44.** Adding **more machines** to handle more load is:
- (a) Vertical scaling (scale up)
- (b) Horizontal scaling (scale out)
- (c) Downscaling
- (d) Virtualisation

<details><summary>Answer</summary>

**(b) Horizontal scaling (scale out):** Big-data systems scale out on commodity hardware. Scaling up means a bigger CPU or more RAM in one machine.
</details>

**45.** **Data locality** in Hadoop means:
- (a) Storing data in one country
- (b) Moving the computation to the nodes where the data already sits, instead of moving data across the network
- (c) Using local passwords
- (d) Keeping data in RAM only

<details><summary>Answer</summary>

**(b) Moving the computation to the nodes where the data already sits, instead of moving data across the network:** Moving gigabytes is expensive; moving a small program is cheap.
</details>

**46.** ⭐ A **data lake**, unlike a data warehouse, stores:
- (a) Only cleaned, structured, modelled data (schema-on-write)
- (b) Raw data of every type in its native format, applying the schema when read (schema-on-read)
- (c) Only images
- (d) Only backups

<details><summary>Answer</summary>

**(b) Raw data of every type in its native format, applying the schema when read (schema-on-read):** Without governance a lake can turn into a "data swamp". A lakehouse combines both approaches.
</details>

**47.** Processing data **continuously as events arrive** (e.g. flagging a suspicious card swipe within milliseconds) is:
- (a) Batch processing
- (b) Stream processing
- (c) Archiving
- (d) ETL only

<details><summary>Answer</summary>

**(b) Stream processing:** Tools include Kafka Streams, Spark Structured Streaming and Apache Flink. Batch processing handles large accumulated datasets periodically.
</details>

**48.** 🧮 Which list is in **increasing** order of size?
- (a) PB < TB < EB < ZB
- (b) TB < PB < EB < ZB
- (c) TB < EB < PB < ZB
- (d) ZB < EB < PB < TB

<details><summary>Answer</summary>

**(b) TB < PB < EB < ZB:** Each step is ×1024 (or ×1000 in SI): terabyte, petabyte, exabyte, zettabyte, yottabyte.
</details>

## A4. Data Warehousing, Data Mining and Analytics

**49.** ⭐ **OLTP** vs **OLAP**:
- (a) OLTP handles complex historical analysis; OLAP handles day-to-day transactions
- (b) OLTP handles many short transactions on current data (e.g. core banking); OLAP handles complex analytical queries on historical, aggregated data
- (c) They are identical
- (d) OLAP is for inserts only

<details><summary>Answer</summary>

**(b) OLTP handles many short transactions on current data (e.g. core banking); OLAP handles complex analytical queries on historical, aggregated data:** OLTP schemas are normalised; OLAP and warehouses are often denormalised (star schemas).
</details>

**50.** **ETL** stands for:
- (a) Encrypt, Transfer, Log
- (b) Extract, Transform, Load
- (c) Evaluate, Test, Launch
- (d) Export, Translate, Link

<details><summary>Answer</summary>

**(b) Extract, Transform, Load:** Data is pulled from sources, cleaned and conformed, then loaded into the warehouse. Cloud platforms often use ELT (transform after loading).
</details>

**51.** ⭐ In a **star schema**, the central table holding numeric measures (e.g. transaction amount) is the:
- (a) Dimension table
- (b) Fact table
- (c) Lookup view
- (d) Index table

<details><summary>Answer</summary>

**(b) Fact table:** Dimension tables (date, branch, customer, product) surround it. A snowflake schema normalises the dimensions further.
</details>

**52.** Bill Inmon defined a data warehouse as subject-oriented, integrated, time-variant and:
- (a) Volatile
- (b) Non-volatile
- (c) Unstructured
- (d) Real-time only

<details><summary>Answer</summary>

**(b) Non-volatile:** Data is loaded and read, not updated in place, so history is preserved.
</details>

**53.** The OLAP operation that moves from **monthly to yearly** totals is:
- (a) Drill-down
- (b) Roll-up
- (c) Slice
- (d) Pivot

<details><summary>Answer</summary>

**(b) Roll-up:** Drill-down goes to finer detail (year → month → day); slice fixes one dimension; dice selects a sub-cube; pivot rotates the axes.
</details>

**54.** A **data mart** is:
- (a) A shop selling data
- (b) A subject-specific subset of a data warehouse for one department (e.g. credit or treasury)
- (c) A backup tape
- (d) A NoSQL engine

<details><summary>Answer</summary>

**(b) A subject-specific subset of a data warehouse for one department (e.g. credit or treasury):** It is smaller and faster to build than an enterprise-wide warehouse.
</details>

**55.** ⭐ "Customers who buy bread often also buy butter" is found by:
- (a) Classification
- (b) Association-rule mining (market-basket analysis)
- (c) Regression
- (d) Clustering

<details><summary>Answer</summary>

**(b) Association-rule mining (market-basket analysis):** The Apriori algorithm finds frequent itemsets using the rule that every subset of a frequent itemset is also frequent.
</details>

**56.** ⭐ 🧮 Of 100 transactions, 40 contain bread and 20 contain both bread and butter. For the rule bread → butter, support and confidence are:
- (a) 20% and 50%
- (b) 40% and 20%
- (c) 50% and 20%
- (d) 20% and 40%

<details><summary>Answer</summary>

**(a) 20% and 50%:** Support = 20/100. Confidence = support(bread ∧ butter) / support(bread) = 20/40.
</details>

**57.** The four types of analytics in order of increasing sophistication are:
- (a) Predictive, descriptive, prescriptive, diagnostic
- (b) Descriptive, diagnostic, predictive, prescriptive
- (c) Diagnostic, descriptive, prescriptive, predictive
- (d) Prescriptive, predictive, diagnostic, descriptive

<details><summary>Answer</summary>

**(b) Descriptive, diagnostic, predictive, prescriptive:** They answer: What happened? Why did it happen? What will happen? What should we do?
</details>

**58.** **Power BI** and **Tableau** are:
- (a) Databases
- (b) Business intelligence and data-visualisation tools
- (c) Programming languages
- (d) Operating systems

<details><summary>Answer</summary>

**(b) Business intelligence and data-visualisation tools:** They build dashboards, e.g. on deposits, NPLs or liquidity.
</details>

**59.** The **KDD** (Knowledge Discovery in Databases) process puts data mining:
- (a) Before data selection
- (b) After selection, preprocessing and transformation, and before interpretation/evaluation
- (c) At the very start only
- (d) Outside the process

<details><summary>Answer</summary>

**(b) After selection, preprocessing and transformation, and before interpretation/evaluation:** Usama Fayyad and colleagues described this model (1996).
</details>

**60.** **Outlier (anomaly) detection** is particularly useful for:
- (a) Sorting customer names
- (b) Spotting unusual transactions that may indicate fraud or money laundering
- (c) Increasing data volume
- (d) Compressing logs

<details><summary>Answer</summary>

**(b) Spotting unusual transactions that may indicate fraud or money laundering:** Methods include statistical thresholds, isolation forests and autoencoders.
</details>

**61.** **Data governance** refers to:
- (a) Hardware maintenance
- (b) Policies, roles and standards for data quality, ownership, security and lifecycle across an organisation
- (c) Writing SQL only
- (d) Hiring data scientists

<details><summary>Answer</summary>

**(b) Policies, roles and standards for data quality, ownership, security and lifecycle across an organisation:** Master Data Management (MDM) keeps a single "golden record" of key entities, such as one customer view.
</details>

## A5. Blockchain and Distributed Ledgers

**62.** ⭐ The Bitcoin whitepaper was published in 2008 by:
- (a) Vitalik Buterin
- (b) Satoshi Nakamoto (a pseudonym)
- (c) Nick Szabo
- (d) Tim Berners-Lee

<details><summary>Answer</summary>

**(b) Satoshi Nakamoto (a pseudonym):** The network launched in January 2009. Vitalik Buterin co-founded Ethereum (2015); Nick Szabo coined "smart contracts" in the 1990s.
</details>

**63.** ⭐ Blocks in a blockchain are tamper-evident because each block contains:
- (a) The full copy of every other block
- (b) The cryptographic hash of the previous block
- (c) A password
- (d) The miner's name

<details><summary>Answer</summary>

**(b) The cryptographic hash of the previous block:** Changing an old block changes its hash, breaking every later link unless all of those blocks are recomputed.
</details>

**64.** ⭐ Ethereum moved from Proof-of-Work to **Proof-of-Stake** in:
- (a) 2015
- (b) 2022 ("The Merge")
- (c) 2009
- (d) 2025

<details><summary>Answer</summary>

**(b) 2022 ("The Merge"):** PoS selects validators by staked coins, cutting energy use by about 99.9%. Bitcoin still uses PoW.
</details>

**65.** A **smart contract** is:
- (a) A paper contract signed digitally
- (b) Self-executing code on a blockchain that runs automatically when its conditions are met
- (c) A bank's loan agreement
- (d) An encrypted email

<details><summary>Answer</summary>

**(b) Self-executing code on a blockchain that runs automatically when its conditions are met:** Ethereum smart contracts are usually written in Solidity.
</details>

**66.** Hyperledger Fabric and R3 Corda are examples of:
- (a) Public permissionless cryptocurrencies
- (b) Permissioned (private/consortium) DLT platforms aimed at enterprises and finance
- (c) Hardware wallets
- (d) Mining pools

<details><summary>Answer</summary>

**(b) Permissioned (private/consortium) DLT platforms aimed at enterprises and finance:** Participants are known and authorised, which suits trade finance and interbank settlement pilots.
</details>

**67.** A blockchain's design primarily solves the digital-currency problem of:
- (a) Slow internet
- (b) Double-spending without a trusted central authority
- (c) High interest rates
- (d) Lost passwords

<details><summary>Answer</summary>

**(b) Double-spending without a trusted central authority:** Consensus makes every node agree on a single transaction history.
</details>

**68.** A **51% attack** occurs when:
- (a) Half the nodes go offline
- (b) One party controls the majority of mining or staking power and can rewrite recent history or double-spend
- (c) 51% of users lose their keys
- (d) Fees rise 51%

<details><summary>Answer</summary>

**(b) One party controls the majority of mining or staking power and can rewrite recent history or double-spend:** Small PoW chains are most vulnerable because renting enough hash power is cheap.
</details>

**69.** A **Merkle tree** in a block allows:
- (a) Faster mining
- (b) Efficient verification that a transaction is in a block using only a small proof (log n hashes)
- (c) Encryption of transactions
- (d) Unlimited block size

<details><summary>Answer</summary>

**(b) Efficient verification that a transaction is in a block using only a small proof (log n hashes):** The single Merkle root in the block header commits to every transaction.
</details>

**70.** The maximum supply of Bitcoin is capped at:
- (a) 1 million
- (b) 21 million
- (c) 100 million
- (d) Unlimited

<details><summary>Answer</summary>

**(b) 21 million:** The block reward halves every 210,000 blocks (about every 4 years); the average block time is about 10 minutes.
</details>

**71.** Ownership of cryptocurrency is controlled by:
- (a) The exchange's database only
- (b) Possession of the private key; whoever holds it can spend the funds
- (c) The user's email address
- (d) The central bank

<details><summary>Answer</summary>

**(b) Possession of the private key; whoever holds it can spend the funds:** "Not your keys, not your coins." Losing the key means losing the funds permanently.
</details>

**72.** A **blockchain oracle**:
- (a) Predicts prices with AI
- (b) Feeds external, off-chain data (prices, weather, events) into smart contracts
- (c) Mines blocks
- (d) Stores private keys

<details><summary>Answer</summary>

**(b) Feeds external, off-chain data (prices, weather, events) into smart contracts:** Smart contracts cannot fetch outside data themselves, so oracles are a trust and attack point.
</details>

**73.** An **NFT** is:
- (a) A fungible coin like Bitcoin
- (b) A non-fungible token: a unique, non-interchangeable token, usually representing a digital asset
- (c) A network firewall
- (d) A type of fiat currency

<details><summary>Answer</summary>

**(b) A non-fungible token: a unique, non-interchangeable token, usually representing a digital asset:** Fungible means interchangeable: one taka equals any other taka. Each NFT is distinct.
</details>

## A6. IoT, Edge, 5G and Other Emerging Technologies

**74.** The term **"Internet of Things"** was coined in 1999 by:
- (a) Kevin Ashton
- (b) Tim Berners-Lee
- (c) Vint Cerf
- (d) Mark Weiser

<details><summary>Answer</summary>

**(a) Kevin Ashton:** Mark Weiser coined "ubiquitous computing" (1988). Vint Cerf co-designed TCP/IP.
</details>

**75.** A typical three-layer IoT architecture consists of:
- (a) Presentation, session, transport
- (b) Perception (sensors/devices), network (connectivity), application (services)
- (c) Client, server, database
- (d) Kernel, shell, user

<details><summary>Answer</summary>

**(b) Perception (sensors/devices), network (connectivity), application (services):** Some models add middleware/processing and business layers (five layers).
</details>

**76.** ⭐ **NFC**, used for tap-to-pay cards and phones, operates at:
- (a) Around 4 cm range at 13.56 MHz
- (b) 100 m at 2.4 GHz
- (c) 1 km at 900 MHz
- (d) Line-of-sight infrared

<details><summary>Answer</summary>

**(a) Around 4 cm range at 13.56 MHz:** The very short range reduces eavesdropping. RFID covers a wider family of tag systems.
</details>

**77.** ⭐ **Edge computing** processes data:
- (a) Only in a central cloud data centre
- (b) Close to where it is generated (devices, local gateways), reducing latency and bandwidth
- (c) Only on mainframes
- (d) After it is archived

<details><summary>Answer</summary>

**(b) Close to where it is generated (devices, local gateways), reducing latency and bandwidth:** Fog computing (a term coined by Cisco) is an intermediate layer between the edge and the cloud.
</details>

**78.** The three 5G service categories are:
- (a) 2G, 3G, 4G
- (b) eMBB (enhanced mobile broadband), URLLC (ultra-reliable low-latency), mMTC (massive machine-type communications)
- (c) LTE, Wi-Fi, Bluetooth
- (d) SMS, MMS, USSD

<details><summary>Answer</summary>

**(b) eMBB (enhanced mobile broadband), URLLC (ultra-reliable low-latency), mMTC (massive machine-type communications):** 5G targets around 1 ms latency for URLLC, peak rates up to about 20 Gbps, and around a million devices per km².
</details>

**79.** **Network slicing** in 5G means:
- (a) Cutting fibre cables
- (b) Creating multiple virtual end-to-end networks on shared infrastructure, each tuned for a different service
- (c) Splitting IP addresses
- (d) Throttling users

<details><summary>Answer</summary>

**(b) Creating multiple virtual end-to-end networks on shared infrastructure, each tuned for a different service:** One slice can serve low-latency industrial control while another serves mobile broadband.
</details>

**80.** A **qubit** differs from a classical bit because it can be in a:
- (a) 0 state only
- (b) Superposition of 0 and 1, and can be entangled with other qubits
- (c) Third state 2
- (d) Permanent 1 state

<details><summary>Answer</summary>

**(b) Superposition of 0 and 1, and can be entangled with other qubits:** Quantum computers threaten RSA/ECC through Shor's algorithm, which drives post-quantum cryptography.
</details>

**81.** **Augmented Reality (AR)**, unlike Virtual Reality (VR):
- (a) Fully replaces the real world with a simulated one
- (b) Overlays digital content on the user's view of the real world
- (c) Needs no device
- (d) Works only in cinemas

<details><summary>Answer</summary>

**(b) Overlays digital content on the user's view of the real world:** Examples: Pokémon Go, AR furniture apps. VR uses a headset for full immersion; MR (mixed reality) blends both.
</details>

**82.** A **digital twin** is:
- (a) A duplicate bank account
- (b) A live virtual model of a physical asset, process or system, updated with real data for simulation and monitoring
- (c) A backup server
- (d) A clone of a website

<details><summary>Answer</summary>

**(b) A live virtual model of a physical asset, process or system, updated with real data for simulation and monitoring:** It is used in manufacturing, smart cities, power grids and data-centre operations.
</details>

**83.** ⭐ **RPA (Robotic Process Automation)** uses:
- (a) Physical robots on factory floors
- (b) Software bots that mimic human actions on user interfaces to automate repetitive, rule-based tasks
- (c) Neural networks only
- (d) Drones

<details><summary>Answer</summary>

**(b) Software bots that mimic human actions on user interfaces to automate repetitive, rule-based tasks:** Banking examples: reconciliation, report generation, account-opening data entry. UiPath, Automation Anywhere and Blue Prism are vendors.
</details>

**84.** ⭐ In biometric authentication, the point where the false acceptance rate (FAR) equals the false rejection rate (FRR) is the:
- (a) Crossover / Equal Error Rate (EER)
- (b) Threshold of failure
- (c) Recall
- (d) Biometric hash

<details><summary>Answer</summary>

**(a) Crossover / Equal Error Rate (EER):** A lower EER means a more accurate system. Banks use fingerprint, face and iris matching, e.g. in e-KYC against the NID database.
</details>

**85.** The term **"Fourth Industrial Revolution" (Industry 4.0)** was popularised in 2016 by:
- (a) Bill Gates
- (b) Klaus Schwab (World Economic Forum)
- (c) Elon Musk
- (d) Satya Nadella

<details><summary>Answer</summary>

**(b) Klaus Schwab (World Economic Forum):** It describes the fusion of AI, IoT, robotics, biotechnology and cyber-physical systems.
</details>

**86.** **Smart Bangladesh 2041**, announced in December 2022 as the successor to "Digital Bangladesh", was built on four pillars:
- (a) Smart Citizen, Smart Government, Smart Economy, Smart Society
- (b) Smart Cities, Smart Grids, Smart Roads, Smart Farms
- (c) Smart Schools, Smart Banks, Smart Ports, Smart Cards
- (d) Smart Army, Smart Police, Smart Courts, Smart Prisons

<details><summary>Answer</summary>

**(a) Smart Citizen, Smart Government, Smart Economy, Smart Society:** Digital Bangladesh (Vision 2021) was announced in 2008. Policy priorities may have changed since 2024; the four pillars remain a common exam fact.
</details>

**87.** **3D printing** is also known as:
- (a) Subtractive manufacturing
- (b) Additive manufacturing
- (c) Injection moulding
- (d) Lithography

<details><summary>Answer</summary>

**(b) Additive manufacturing:** Objects are built up layer by layer from a digital model.
</details>

**88.** The SAE scale for **autonomous vehicles** runs from:
- (a) Level 1 to Level 3
- (b) Level 0 (no automation) to Level 5 (full automation)
- (c) Level A to Level F
- (d) Level 1 to Level 10

<details><summary>Answer</summary>

**(b) Level 0 (no automation) to Level 5 (full automation):** Most commercial driver-assist systems today are Level 2.
</details>

**89.** **Green computing** aims to:
- (a) Paint servers green
- (b) Reduce the environmental impact of IT through energy-efficient hardware, virtualisation, better cooling and e-waste recycling
- (c) Use only open-source software
- (d) Increase power usage

<details><summary>Answer</summary>

**(b) Reduce the environmental impact of IT through energy-efficient hardware, virtualisation, better cooling and e-waste recycling:** Data-centre efficiency is measured by PUE (Power Usage Effectiveness), where values closer to 1.0 are better.
</details>

## A7. Previous-Exam Questions

Questions from the **49th BCS Computer Science (2025)** paper (machine learning and AI search), plus the BB AD (ICT) 2025 written short note on AI/ML against cyber-attacks. Already in this bank: what gradient descent does (Q14).

**90.** 📜 ______ is a **first-order** optimisation method. *(49th BCS CS 2025)*
- (a) Newton's method
- (b) Quasi-Newton
- (c) Gradient descent
- (d) Conjugate gradient

<details><summary>Answer</summary>

**(c) Gradient descent:** First-order methods use only the gradient. Newton's method uses second derivatives (the Hessian); quasi-Newton approximates them.
</details>

**91.** ⭐ 📜 Which is a **supervised** learning algorithm? *(49th BCS CS 2025)*
- (a) K-means
- (b) Decision tree
- (c) Apriori
- (d) DBSCAN

<details><summary>Answer</summary>

**(b) Decision tree:** Decision trees learn from labelled data. K-means and DBSCAN are clustering; Apriori is association-rule mining.
</details>

**92.** 📜 In machine learning, supervised learning means: *(49th BCS CS 2025)*
- (a) Training with unlabelled data
- (b) No training is needed
- (c) Training with labelled data
- (d) Only reinforcement signals are used

<details><summary>Answer</summary>

**(c) Training with labelled data:** Supervised models learn a mapping from inputs to known output labels.
</details>

**93.** 📜 The **A\*** search algorithm is: *(49th BCS CS 2025)*
- (a) Complete but not optimal
- (b) Optimal but not complete
- (c) Complete, and optimal if its heuristic is admissible
- (d) Neither complete nor optimal

<details><summary>Answer</summary>

**(c) Complete, and optimal if its heuristic is admissible:** A* uses f(n) = g(n) + h(n); with an admissible h (never overestimates) and positive edge costs it finds an optimal path.
</details>

**94.** 📜 **Alpha-beta pruning** in game-tree search: *(49th BCS CS 2025)*
- (a) Can change the minimax result
- (b) Only reduces the number of nodes evaluated
- (c) Increases the depth of the tree
- (d) Increases the branching factor

<details><summary>Answer</summary>

**(b) Only reduces the number of nodes evaluated:** It skips branches that cannot affect the decision and returns exactly the minimax value.
</details>

**95.** 📜 Which is a **NoSQL** database? *(49th BCS CS 2025)*
- (a) MySQL
- (b) MongoDB
- (c) Oracle
- (d) PostgreSQL

<details><summary>Answer</summary>

**(b) MongoDB:** MongoDB stores JSON-like (BSON) documents; the others are relational.
</details>

**96.** 📜 How does machine learning mainly help a bank defend against cyber-attacks? *(BB AD ICT 2025 written)*
- (a) It replaces firewalls
- (b) It learns normal behaviour and flags anomalies (fraud, intrusions, phishing) in real time
- (c) It encrypts data automatically
- (d) It removes the need for patching

<details><summary>Answer</summary>

**(b) It learns normal behaviour and flags anomalies (fraud, intrusions, phishing) in real time:** Anomaly detection, phishing/malware classification and behavioural analytics catch new attack patterns that fixed signatures miss. The 2025 written paper asked for a short note on this.
</details>
