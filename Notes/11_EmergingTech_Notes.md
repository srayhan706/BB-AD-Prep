# 🤖 Emerging Technologies and Big Data: Detailed Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **11 of 12** · 🟠 **P2** · about **2–4 of 70** Preliminary MCQs. **New in circular 95/2026**: mostly definitions and terms, plus "explain the use of AI/Big Data/blockchain in banking" questions in the written paper.\
> **Syllabus sub-topics:** Artificial intelligence and machine learning · Deep learning and generative AI · NLP and computer vision · Big Data characteristics and analytics · Hadoop, Spark and streaming · NoSQL · Data warehousing, OLAP and data mining · Blockchain and smart contracts · IoT and edge computing · 5G, quantum computing, AR/VR, RPA, digital twins.\
> **Practice after reading:** `Preliminary/ICT/11 - Emerging Technologies and Big Data/EmergingTech_MCQ` (no written bank yet)\
> **Priority key:** 🔴 P1 = must know, asked almost every year · 🟠 P2 = know well · 🟢 P3 = read once. **📝** marks a point that is often asked as an MCQ. All numerical examples below were checked by computing them.

---

## 📑 Contents

1. 🔴 Artificial intelligence fundamentals
2. 🔴 Machine learning
3. 🔴 Model evaluation
4. 🟠 Deep learning and neural networks
5. 🟠 Generative AI and large language models
6. 🟢 NLP, computer vision and responsible AI
7. 🔴 Big Data
8. 🔴 Hadoop, Spark and stream processing
9. 🔴 NoSQL databases
10. 🟠 Data warehousing, OLAP and data mining
11. 🟠 Blockchain and distributed ledgers
12. 🟢 IoT and edge computing
13. 🟢 Other emerging technologies
14. ⚠️ Exam traps and quick revision

---

## 🔴 1. Artificial intelligence fundamentals

### 1.1 Definitions and history

**Artificial Intelligence (AI)** is the field of building machines and software that perform tasks normally needing **human intelligence**: learning, reasoning, problem-solving, perception and language understanding.

| Year | Milestone |
|---|---|
| **1950** | **Alan Turing** proposes the **Turing Test** ("Computing Machinery and Intelligence"): a machine is intelligent if a human judge cannot tell it from a human in conversation |
| **1956** | **Dartmouth Conference**: **John McCarthy** coins the term "**artificial intelligence**" (**father of AI**) |
| 1958 | Perceptron (Frank Rosenblatt); LISP language (McCarthy) |
| 1966 | ELIZA chatbot (Joseph Weizenbaum) |
| 1970s, late 1980s | "**AI winters**" (funding cuts after over-promising) |
| 1980s | **Expert systems** (MYCIN for medical diagnosis) |
| **1997** | IBM **Deep Blue** beats chess champion Garry Kasparov |
| 2011 | IBM Watson wins *Jeopardy!* |
| **2012** | **AlexNet** (deep CNN) wins ImageNet → deep-learning boom |
| **2016** | DeepMind's **AlphaGo** beats Go champion Lee Sedol |
| **2017** | "**Attention Is All You Need**" (Google) introduces the **Transformer** |
| **2022** | **ChatGPT** (OpenAI) brings generative AI to the public |

### 1.2 Types of AI

**By capability:**

| Type | Description | Status |
|---|---|---|
| **Narrow AI (ANI, weak AI)** | Does **one specific task** well (fraud detection, face unlock, chess) | **All AI today** |
| **General AI (AGI, strong AI)** | Human-level intelligence across any task | Not yet achieved |
| **Super AI (ASI)** | Surpasses human intelligence in all areas | Hypothetical |

**By functionality:** **reactive machines** (no memory; Deep Blue) → **limited memory** (learn from past data; self-driving cars, most modern AI) → theory of mind (understand emotions; research) → self-aware (hypothetical).

### 1.3 Approaches and subfields

```
   Artificial Intelligence (machines that act intelligently)
     └── Machine Learning (learn patterns from data instead of hand-written rules)
           └── Deep Learning (multi-layer neural networks)
                 └── Generative AI / LLMs (create new text, images, code)
```

📝 **AI ⊃ ML ⊃ DL ⊃ GenAI.** All deep learning is machine learning, but not all ML is deep learning.

| Subfield | Focus | Banking example |
|---|---|---|
| **Machine learning** | Learning from data | Credit scoring, fraud detection |
| **Deep learning** | Neural networks with many layers | Signature/cheque image verification |
| **NLP** (Natural Language Processing) | Understanding and generating human language | Chatbots, complaint classification |
| **Computer vision** | Understanding images and video | Face matching in e-KYC, OCR of documents |
| **Expert systems** | **Knowledge base (if-then rules) + inference engine** that mimic a human expert | Loan-eligibility rule engines |
| **Robotics** | Physical machines that sense and act | Cash-handling robots |
| Speech recognition | Speech ↔ text | Voice banking (IVR) |
| Planning and search | Finding action sequences | Route optimisation |

**Symbolic AI** (rules, logic, knowledge representation) vs **connectionist AI** (neural networks that learn from data).

### 1.4 Search, agents and reasoning (🟢)

- **Intelligent agent:** perceives its environment through **sensors** and acts through **actuators** to achieve goals (PEAS: Performance, Environment, Actuators, Sensors). Types: simple reflex, model-based, goal-based, utility-based, learning agents.
- **Uninformed search:** BFS, DFS, uniform-cost, iterative deepening. **Informed (heuristic) search:** greedy best-first, **A\*** (f(n) = g(n) + h(n): cost so far + estimated cost to goal; optimal if h never overestimates, i.e. is **admissible**).
- **Adversarial search (games):** **minimax** with **alpha-beta pruning**.
- **Knowledge representation:** propositional and first-order logic, semantic networks, frames, ontologies, rules.
- **Fuzzy logic** (Lotfi Zadeh, 1965): truth values between 0 and 1 (partial truth) instead of strict true/false; used in control systems and risk scoring.
- **Genetic algorithms:** optimisation inspired by natural selection (selection, crossover, mutation).

---

## 🔴 2. Machine learning

### 2.1 Definitions

- **Machine Learning (ML):** the ability of computers to **learn from data without being explicitly programmed** (**Arthur Samuel, 1959**, who also built a self-learning checkers program).
- **Tom Mitchell (1997):** a program learns from **experience E** with respect to **task T** and **performance measure P** if its performance at T, measured by P, improves with E.
- **Model:** the learned function. **Training:** fitting the model to data. **Inference/prediction:** using it on new data.
- **Features** (input variables, attributes: income, age, transaction amount) and **label/target** (output to predict: default yes/no).
- **Parameters** are learned (weights); **hyperparameters** are set before training (learning rate, number of trees, k in k-NN).

### 2.2 Types of machine learning

| Type | Training data | Goal | Algorithms | Banking example |
|---|---|---|---|---|
| **Supervised** | **Labelled** (input + correct output) | Predict labels for new data | **Classification** (discrete output): logistic regression, decision tree, random forest, SVM, k-NN, Naive Bayes, neural networks · **Regression** (continuous output): linear regression, polynomial regression | Loan default prediction, credit scoring, predicting deposit growth |
| **Unsupervised** | **Unlabelled** | Find hidden structure | **Clustering** (k-means, hierarchical, DBSCAN) · **Dimensionality reduction** (PCA, t-SNE) · **Association rules** (Apriori, FP-Growth) · Anomaly detection | Customer segmentation, unusual-transaction detection, market-basket analysis |
| **Reinforcement** | **Rewards/penalties** from interacting with an environment | Learn a **policy** that maximises total reward by **trial and error** | Q-learning, Deep Q-Networks, policy gradients | Game playing (AlphaGo), robotics, trading strategies, dynamic pricing |
| **Semi-supervised** | A few labelled + many unlabelled | Use both | Self-training, label propagation | Fraud data where only some cases are confirmed |
| **Self-supervised** | Creates its own labels from raw data (predict the next word) | Pre-training | Used to pre-train **LLMs** | |

**Classification vs regression:**

| Classification | Regression |
|---|---|
| Output is a **category/class** | Output is a **continuous number** |
| "Will this customer default? Yes/No" | "How much will this customer deposit next month?" |
| Metrics: accuracy, precision, recall, F1, AUC | Metrics: MAE, MSE, RMSE, R² |

**Classification vs clustering:** classification is **supervised** (classes known in advance); clustering is **unsupervised** (groups discovered from data).

### 2.3 Key algorithms

| Algorithm | Type | Idea |
|---|---|---|
| **Linear regression** | Supervised, regression | Fits a straight line y = a + bx minimising squared errors (least squares) |
| **Logistic regression** | Supervised, **classification** (despite its name) | Applies the **sigmoid** function to a linear combination to give a probability between 0 and 1 |
| **Decision tree** | Supervised (both) | If-then splits on features chosen by **information gain (entropy)** or **Gini impurity** (ID3, C4.5, CART); easy to explain |
| **Random forest** | Supervised, ensemble | Many decision trees on random samples/features (**bagging**); **majority vote/average** → less overfitting |
| **Gradient boosting** (XGBoost, LightGBM) | Supervised, ensemble | Trees built **sequentially**, each correcting the previous errors (**boosting**); often best on tabular data (credit scoring) |
| **SVM** (Support Vector Machine) | Supervised | Finds the **hyperplane with the maximum margin** between classes; **kernel trick** handles non-linear data |
| **k-NN** (k-Nearest Neighbours) | Supervised, "lazy" learner | Classifies by the **majority class of the k nearest** training points (distance-based; no training phase) |
| **Naive Bayes** | Supervised, probabilistic | Bayes' theorem assuming **features are independent**; fast; spam filtering |
| **k-means** | Unsupervised, clustering | Choose k centroids → assign each point to the nearest → move centroids to the mean → repeat until stable; **k must be chosen in advance** (elbow method) |
| **Hierarchical clustering** | Unsupervised | Builds a tree of clusters (**dendrogram**): agglomerative (bottom-up) or divisive |
| **DBSCAN** | Unsupervised | Density-based; finds arbitrary-shaped clusters and **outliers** |
| **PCA** (Principal Component Analysis) | Unsupervised, dimensionality reduction | Projects data onto fewer **uncorrelated** components that keep most of the variance |
| **Apriori** | Unsupervised, association rules | Finds frequent itemsets ("if any subset is infrequent, its supersets are too") |

**Simple linear regression example:** points (1, 2), (2, 4), (3, 5), (4, 8) → least-squares line **y = 1.9x + 0**; prediction for x = 5 is **9.5**.

**Decision-tree entropy example:** 14 records, 9 "yes" and 5 "no":\
Entropy = −(9/14) log₂(9/14) − (5/14) log₂(5/14) = **0.940** bits · Gini = 1 − (9/14)² − (5/14)² = **0.459**.\
Entropy is **0** for a pure node and **1** for a 50/50 split (two classes). The split with the **highest information gain** (largest drop in entropy) is chosen.

### 2.4 Ensemble learning

| Bagging (Bootstrap Aggregating) | Boosting |
|---|---|
| Models trained **in parallel** on random bootstrap samples | Models trained **sequentially**; each focuses on the errors of the previous ones |
| Reduces **variance** (overfitting) | Reduces **bias** (and variance) |
| **Random forest** | **AdaBoost, Gradient Boosting, XGBoost** |

**Stacking** combines different model types using a meta-model.

### 2.5 The ML workflow

```
 Define problem -> Collect data -> Clean & prepare -> Feature engineering -> Split data
   -> Train model -> Validate & tune hyperparameters -> Test -> Deploy -> Monitor (drift) -> Retrain
```

- **Data preparation:** handle missing values, remove duplicates and outliers, encode categories (**one-hot encoding**), **normalise/standardise** (min-max scaling to 0–1, or z-score).
- **Data split:** **training set** (fit the model, e.g. 70%) · **validation set** (tune hyperparameters, e.g. 15%) · **test set** (final unbiased check, e.g. 15%; used **only once** at the end).
- **k-fold cross-validation:** split data into k parts; train on k − 1 and validate on the remaining one, k times; average the results. Gives a reliable estimate with limited data.
- **Feature engineering:** creating informative inputs (e.g. "number of transactions in the last hour" for fraud).
- **MLOps:** practices for deploying, monitoring and retraining models in production. **Model drift:** performance drops as real-world data changes.

### 2.6 Overfitting, underfitting and the bias-variance trade-off

| Basis | **Underfitting** | **Good fit** | **Overfitting** |
|---|---|---|---|
| Training error | **High** | Low | **Very low** |
| Test (new data) error | **High** | Low | **High** |
| Cause | Model too **simple** | Right complexity | Model too **complex**; memorises noise |
| Bias / variance | **High bias** | Balanced | **High variance** |
| Fix | More features, more complex model, train longer | – | **More data**, **regularisation** (L1 Lasso, L2 Ridge), **cross-validation**, **dropout**, early stopping, pruning trees, simpler model, feature selection |

- **Bias:** error from wrong assumptions (too simple). **Variance:** error from sensitivity to the training data (too complex). The goal is to minimise **total error** by balancing them.
- **Curse of dimensionality:** with too many features, data becomes sparse and models need far more data.
- **Class imbalance:** fraud may be 0.1% of transactions. Fixes: oversampling (**SMOTE**), undersampling, class weights, choosing metrics like **recall, precision, F1, AUC** instead of accuracy.

### 2.7 Transfer learning and other terms

- **Transfer learning:** reuse a model pre-trained on a large dataset and **fine-tune** it for a new task with less data.
- **Federated learning:** train a model across many devices/banks **without moving raw data** (privacy-preserving).
- **AutoML:** automatic model selection and tuning.
- **Online learning:** model updates continuously as data arrives. **Batch learning:** trained on the whole dataset at once.

---

## 🔴 3. Model evaluation

### 3.1 Confusion matrix

For a binary classifier (positive = "fraud"):

| | **Predicted positive** | **Predicted negative** |
|---|---|---|
| **Actually positive** | **TP** (true positive): fraud caught | **FN** (false negative, **Type II error**): fraud **missed** |
| **Actually negative** | **FP** (false positive, **Type I error**): genuine transaction flagged | **TN** (true negative) |

### 3.2 Metrics

**Worked example:** TP = 40, FP = 10, FN = 20, TN = 30 (100 cases)

| Metric | Formula | Meaning | Value |
|---|---|---|---|
| **Accuracy** | (TP + TN) / total | Overall correctness | 70 / 100 = **0.70** |
| **Precision** | TP / (TP + FP) | "Of those **flagged**, how many were really positive?" | 40 / 50 = **0.80** |
| **Recall (sensitivity, TPR)** | TP / (TP + FN) | "Of the **real** positives, how many did we catch?" | 40 / 60 = **0.67** |
| **Specificity (TNR)** | TN / (TN + FP) | Of the real negatives, how many were correctly cleared? | 30 / 40 = **0.75** |
| False positive rate | FP / (FP + TN) = 1 − specificity | | 0.25 |
| **F1 score** | 2 × P × R / (P + R) | Harmonic mean of precision and recall | **0.73** |

- **When recall matters most:** missing a positive is costly: **fraud detection**, disease screening, AML alerts.
- **When precision matters most:** false alarms are costly: spam filters (not losing real email), blocking customers' cards.
- **Accuracy is misleading on imbalanced data:** if 99% of transactions are genuine, a model that always says "genuine" is 99% accurate but catches **no** fraud.
- **ROC curve:** plots TPR against FPR at different thresholds; **AUC** (area under the curve) from 0.5 (random guessing) to 1.0 (perfect).

**Regression metrics:** **MAE** (mean absolute error) · **MSE** (mean squared error, penalises large errors) · **RMSE** (square root of MSE, same units as the target) · **R²** (coefficient of determination: share of variance explained; 1 = perfect).

---

## 🟠 4. Deep learning and neural networks

### 4.1 Artificial neural networks

An **artificial neural network (ANN)** is loosely inspired by the brain: layers of **neurons (nodes)** connected by **weighted** links.

```
   Input layer        Hidden layer(s)        Output layer
     x1  o-------\  /----o-------\
                  \/              \
     x2  o--------/\----o----------o  y  (prediction)
                  /  \            /
     x3  o-------/    \--o-------/
         each connection has a weight w; each neuron computes  output = activation( Σ wᵢxᵢ + b )
```

- **Perceptron** (Rosenblatt, 1958): a single neuron; can only learn **linearly separable** problems (it **cannot learn XOR**, a limitation shown by Minsky and Papert in 1969). A **multi-layer perceptron (MLP)** can.
- **Deep learning** = neural networks with **many hidden layers**; they learn features automatically from raw data (images, text, audio). Needs **large data** and **GPUs/TPUs**.

### 4.2 Activation functions

| Function | Output range | Use |
|---|---|---|
| **Sigmoid** | (0, 1) | Binary classification output; suffers **vanishing gradients** |
| **Tanh** | (−1, 1) | Hidden layers (zero-centred) |
| **ReLU** (max(0, x)) | [0, ∞) | **Most common in hidden layers**: simple, fast, reduces vanishing gradients |
| **Softmax** | Probabilities summing to 1 | **Multi-class** output layer |

📝 Without a **non-linear** activation function, a deep network would be equivalent to a single linear layer.

### 4.3 Training

1. **Forward propagation:** compute predictions layer by layer.
2. **Loss function:** measure the error (**cross-entropy** for classification, **MSE** for regression).
3. **Backpropagation:** compute the gradient of the loss with respect to each weight using the **chain rule**.
4. **Gradient descent:** update weights in the direction that reduces the loss: w ← w − η × ∂L/∂w (η = **learning rate**).

- **Epoch** = one full pass through the training data; **batch size** = samples per update; **iteration** = one update.
- **Variants:** batch, **stochastic (SGD)**, mini-batch gradient descent; optimisers **Adam**, RMSprop.
- **Learning rate** too high → overshoots and diverges; too low → very slow training.
- **Vanishing/exploding gradients** in deep or recurrent networks; fixes include ReLU, careful initialisation, batch normalisation, LSTM, residual connections.
- **Dropout** randomly switches off neurons during training to reduce overfitting.

### 4.4 Network architectures

| Architecture | Best for | Key idea |
|---|---|---|
| **CNN** (Convolutional Neural Network) | **Images**, video (face recognition, cheque/signature verification, OCR) | **Convolution** filters detect local patterns (edges → shapes → objects); **pooling** layers reduce size; shared weights |
| **RNN** (Recurrent Neural Network) | **Sequences**: time series, text, speech | Has **memory** of previous inputs through loops; struggles with long sequences |
| **LSTM / GRU** | Long sequences (transaction histories, forecasting) | **Gates** (input, forget, output) control what to remember, solving the vanishing-gradient problem of plain RNNs |
| **Transformer** | **Language** (and now images, audio) | **Self-attention** weighs the relevance of every token to every other token; processes sequences **in parallel**; basis of **LLMs** (GPT, BERT, Claude, Gemini) |
| **GAN** (Generative Adversarial Network, Ian Goodfellow, 2014) | Generating realistic images, synthetic data, **deepfakes** | Two networks compete: a **generator** creates fakes and a **discriminator** tries to detect them |
| **Autoencoder** | Compression, **anomaly detection** (fraud), denoising | Encoder compresses input; decoder reconstructs it; high reconstruction error = anomaly |
| **Diffusion model** | Image generation (Stable Diffusion, DALL·E, Midjourney) | Learns to remove noise step by step |

**Frameworks:** **TensorFlow** (Google), **PyTorch** (Meta), **Keras** (high-level API), scikit-learn (classical ML), Hugging Face (pre-trained models). **Hardware:** **GPUs** (NVIDIA, CUDA), **TPUs** (Google), NPUs in phones.

---

## 🟠 5. Generative AI and large language models

### 5.1 Concepts

- **Generative AI** creates **new content** (text, images, audio, video, code) from patterns learned in training data. **Discriminative** models only classify/predict.
- **Large Language Model (LLM):** a very large **Transformer** network **pre-trained** on huge amounts of text using **self-supervised learning** (predict the next token), then adapted to follow instructions.
- **GPT** = **G**enerative **P**re-trained **T**ransformer (OpenAI). Other LLM families: **Claude** (Anthropic), **Gemini** (Google), **Llama** (Meta, open-weight), Mistral, DeepSeek. **BERT** (Google, 2018) is an encoder model used for understanding tasks (classification, search).
- **Foundation model:** a large model trained on broad data that can be adapted to many tasks. **Multimodal model:** handles several input types (text + images + audio).

### 5.2 Key terms

| Term | Meaning |
|---|---|
| **Token** | A piece of text (word or part of a word) that the model processes; limits and pricing are in tokens |
| **Context window** | Maximum number of tokens the model can consider at once (prompt + response) |
| **Prompt** | The input instruction/question given to the model |
| **Prompt engineering** | Writing prompts to get better results: clear instructions, examples (**few-shot**), roles, step-by-step reasoning (**chain-of-thought**) |
| Zero-shot / few-shot | Task with no examples / with a few examples in the prompt |
| **Hallucination** | The model produces **confident but false or invented** information (fake citations, wrong figures) |
| **RAG** (Retrieval-Augmented Generation) | **Retrieve relevant documents** (e.g. bank circulars) from a knowledge base and give them to the model so its answer is **grounded** in real sources: reduces hallucination and adds up-to-date knowledge |
| **Embedding** | A numerical **vector** representing the meaning of text; similar meanings → nearby vectors |
| **Vector database** | Stores embeddings for fast **similarity search** (used in RAG): Pinecone, FAISS, pgvector |
| **Fine-tuning** | Further training a pre-trained model on a smaller, task-specific dataset |
| **RLHF** | Reinforcement Learning from Human Feedback: aligns model behaviour with human preferences |
| **Temperature** | Randomness of output: low = focused and predictable; high = more creative/varied |
| **AI agent** | An LLM that can plan and **take actions using tools** (search, APIs, code) to complete multi-step tasks |
| **Guardrails** | Controls that filter unsafe inputs/outputs |
| **Prompt injection** | Malicious text that tries to override the model's instructions (a key GenAI security risk) |

### 5.3 GenAI in banking

Customer-service chatbots and virtual assistants · summarising long documents (credit files, circulars, audit reports) · drafting reports and emails · code generation for developers · searching internal policies (RAG) · KYC document extraction · fraud-pattern explanation · personalised financial advice.\
**Risks:** hallucinated answers to customers, leakage of confidential data into public AI tools, bias, prompt injection, regulatory and explainability requirements. Banks usually require **human review**, approved/private deployments and data-protection controls.

---

## 🟢 6. NLP, computer vision and responsible AI

### 6.1 Natural Language Processing

**NLP** lets computers understand, interpret and generate human language.

| Task | Example |
|---|---|
| **Sentiment analysis** | Is a customer review/complaint positive or negative? |
| **Named Entity Recognition (NER)** | Find names, amounts, dates, account numbers in text |
| Text classification | Route complaints to the right department; spam detection |
| **Machine translation** | Bangla ↔ English |
| Speech recognition / text-to-speech | Voice banking, IVR |
| Question answering, **chatbots** | Customer support |
| Summarisation | Summarise reports |

**Pre-processing steps:** **tokenisation** (split into words/tokens) → lower-casing → stop-word removal ("the", "is") → **stemming** (crude cut to a root: "running" → "run", "studies" → "studi") or **lemmatisation** (dictionary-based root: "better" → "good", "studies" → "study").\
**Text representations:** **bag of words**, **TF-IDF** (term frequency × inverse document frequency: important words are frequent in one document but rare overall), **word embeddings** (Word2Vec, GloVe), contextual embeddings (BERT).

### 6.2 Computer vision

| Task | Example |
|---|---|
| Image classification | Is this image a cheque or an NID? |
| **Object detection** | Locate objects (YOLO, Faster R-CNN): count people in a branch, detect skimmers on ATMs |
| **Face recognition** | e-KYC face match with the NID photo; **liveness detection** stops photo/video spoofing |
| **OCR** (Optical Character Recognition) | Read printed text from documents; **ICR** (Intelligent Character Recognition) reads handwriting (cheque amounts) |
| Image segmentation | Pixel-level labelling |
| Signature verification | Compare a cheque signature with the specimen |

### 6.3 Responsible and explainable AI

- **Bias and fairness:** models can learn and amplify bias in training data (e.g. unfair loan rejections for some groups). Needs diverse data, fairness testing and monitoring.
- **Explainable AI (XAI):** making model decisions understandable. Important in credit decisions (customers and regulators need reasons). Tools: **SHAP**, **LIME**, feature importance; simpler interpretable models (decision trees, scorecards). Deep networks are often "**black boxes**".
- **Privacy:** training data may include personal data; techniques include anonymisation, **differential privacy**, federated learning.
- **Security of AI:** adversarial examples (small input changes fool the model), data poisoning, model theft, prompt injection.
- **Deepfakes:** realistic fake video/audio generated by AI, used in fraud (fake executive voice requesting a transfer).
- **Accountability and human oversight:** a human stays responsible for important decisions.
- **Regulation:** the **EU AI Act (2024)** is the first comprehensive AI law, using a **risk-based approach** (unacceptable, high, limited, minimal risk; credit scoring is "high-risk"). **UNESCO Recommendation on the Ethics of AI (2021)**; OECD AI Principles. Bangladesh has published a national AI strategy and draft AI policy (check the current version).

---

## 🔴 7. Big Data

### 7.1 Definition and the Vs

**Big Data** refers to datasets so **large, fast or varied** that traditional databases and tools cannot store or process them efficiently.

| V | Meaning | Banking example |
|---|---|---|
| **Volume** | **Huge amount** of data (terabytes to petabytes) | Years of transaction records for millions of customers |
| **Velocity** | **Speed** at which data is generated and must be processed | Thousands of card/MFS transactions per second needing real-time fraud checks |
| **Variety** | **Different types and formats** | Structured (CBS tables), semi-structured (JSON API logs), unstructured (emails, call recordings, scanned documents) |
| **Veracity** | **Trustworthiness/quality** of data (noise, errors, bias) | Duplicate customer records, wrong addresses |
| **Value** | **Useful insight** that can be extracted | Cross-selling, risk reduction |

📝 The original three Vs (Volume, Velocity, Variety) were described by **Doug Laney (2001)**. Some sources add **Variability** (changing meaning/flow) and **Visualisation** (7 Vs).

### 7.2 Types of data

| Type | Description | Examples | Storage |
|---|---|---|---|
| **Structured** | Fixed schema, rows and columns | Account tables, transactions | RDBMS (SQL) |
| **Semi-structured** | Has tags/markers but no rigid schema | **JSON, XML**, CSV, emails (headers + body), log files | NoSQL document stores, data lakes |
| **Unstructured** | No predefined structure (about **80%** of all data) | Text documents, images, video, audio, social-media posts | Data lakes, object storage, HDFS |

**Sources of Big Data:** transactions, web and mobile app logs, social media, sensors/IoT, CCTV, call-centre recordings, GPS, clickstreams.

### 7.3 Types of analytics

| Type | Question | Example |
|---|---|---|
| **Descriptive** | **What happened?** | Monthly transaction reports, dashboards |
| **Diagnostic** | **Why did it happen?** | Why did NPLs rise in one region? (drill-down) |
| **Predictive** | **What will happen?** | Which customers will default or leave (churn)? |
| **Prescriptive** | **What should we do?** | Recommend the best loan offer or collection action |

Difficulty and value increase from descriptive to prescriptive.

### 7.4 Batch vs stream processing

| Batch processing | Stream (real-time) processing |
|---|---|
| Processes **large volumes collected over time**, at scheduled intervals | Processes data **continuously as it arrives** (milliseconds to seconds) |
| High latency (minutes to hours) | **Low latency** |
| End-of-day reports, monthly statements, model training | **Real-time fraud detection**, live dashboards, alerts |
| Hadoop MapReduce, Spark (batch) | **Kafka Streams, Apache Flink, Spark Structured Streaming, Storm** |

**Architectures:** **Lambda architecture** (a batch layer + a speed layer + a serving layer) and **Kappa architecture** (a single streaming pipeline for everything).

### 7.5 Big Data in banking

Fraud and AML detection, credit scoring with alternative data, customer 360° view and segmentation, churn prediction, personalised offers, risk management and stress testing, regulatory reporting (RegTech), cash/ATM replenishment forecasting, sentiment analysis of complaints, supervisory analytics at central banks (SupTech).

---

## 🔴 8. Hadoop, Spark and stream processing

### 8.1 Apache Hadoop

**Hadoop** is an **open-source framework** (Apache; created by **Doug Cutting and Mike Cafarella**, inspired by Google's GFS and MapReduce papers; named after a toy elephant) for **distributed storage and processing** of very large datasets across **clusters of commodity hardware**. It is written in **Java**.

**Core components:**

| Component | Role |
|---|---|
| **HDFS** (Hadoop Distributed File System) | Distributed **storage** |
| **MapReduce** | Distributed **batch processing** model |
| **YARN** (Yet Another Resource Negotiator, Hadoop 2.0) | **Resource management** and job scheduling |
| Hadoop Common | Shared libraries and utilities |

**Key principles:** **scale out** (add more cheap machines), **fault tolerance** through replication, **data locality** ("move computation to the data", not data to the computation), **write once, read many**.

### 8.2 HDFS architecture

```
                         +------------------------------+
                         |  NameNode (master)            |   metadata only: file names,
                         |  namespace + block locations  |   directories, block -> DataNode map
                         +------------------------------+
                            |            |            |
                  +---------+     +------+-----+      +---------+
                  v               v            v                v
            DataNode 1       DataNode 2     DataNode 3      DataNode 4
            [B1][B2]         [B1][B3]       [B2][B3]        [B1][B2][B3]

   DataNodes (workers) store the actual data blocks and send heartbeats to the NameNode.
```

| Element | Fact |
|---|---|
| **NameNode** | **Master**; stores **metadata only** (namespace, which blocks make up each file, where replicas live); does not store data. Historically a **single point of failure** (fixed by **HA** with a standby NameNode in Hadoop 2) |
| **DataNode** | **Slave/worker**; stores the actual **data blocks**; sends **heartbeats** and block reports to the NameNode |
| **Secondary NameNode** | Periodically **merges the edit log into the fsimage (checkpointing)**; **not a backup or failover** NameNode |
| **Block size** | **128 MB** by default (Hadoop 2/3; 64 MB in Hadoop 1) |
| **Replication factor** | **3** by default |
| **Rack awareness** | Replicas placed on different racks (e.g. one on the local rack, two on another) to survive rack failure |

**Block numerical:** a **500 MB** file with 128 MB blocks → **4 blocks** (three of 128 MB and one of **116 MB**; the last block uses only the space it needs). With replication 3 → 12 block replicas, about 1.5 GB of raw storage.\
A **1 GB** file → 8 blocks → **24** block replicas.

📝 HDFS suits **very large files** and **streaming reads**; it is **not** good for many small files (each uses NameNode memory) or low-latency random updates.

### 8.3 MapReduce

**MapReduce** (from Google, 2004) processes data in parallel in two main phases:

1. **Map:** each mapper processes one input split and emits **(key, value)** pairs.
2. **Shuffle and sort:** pairs are grouped by key and sent to reducers (done by the framework).
3. **Reduce:** each reducer aggregates all values for a key.

**Word count example:** input "bank loan bank" and "loan deposit"
```
 Map:      (bank,1) (loan,1) (bank,1)        (loan,1) (deposit,1)
 Shuffle:  bank -> [1,1]    deposit -> [1]    loan -> [1,1]
 Reduce:   (bank,2)         (deposit,1)       (loan,2)
```

- A **combiner** ("mini-reducer") aggregates on the mapper side to reduce network traffic.
- **Limitations:** writes intermediate results to **disk** → slow for iterative jobs (machine learning) and interactive queries; batch only.

### 8.4 YARN

**YARN** separates resource management from processing, so other engines (Spark, Tez) can run on Hadoop.
- **ResourceManager** (master: allocates cluster resources), **NodeManager** (per node: manages containers), **ApplicationMaster** (per application: negotiates resources and tracks tasks), **containers** (units of CPU and memory).

### 8.5 Hadoop ecosystem

| Tool | Purpose |
|---|---|
| **Hive** | **SQL-like queries (HiveQL)** on Hadoop data; data-warehouse layer (from Facebook) |
| **Pig** | High-level **scripting** language (Pig Latin) for data flows (from Yahoo) |
| **HBase** | **Column-family NoSQL** database on HDFS; real-time random read/write (modelled on Google Bigtable) |
| **Sqoop** | Bulk transfer between **relational databases and Hadoop** ("SQL-to-Hadoop") |
| **Flume** | Collect and move large volumes of **log/streaming data** into HDFS |
| **Kafka** | Distributed **event-streaming / publish-subscribe** platform (from LinkedIn); topics, partitions, producers, consumers, brokers |
| **ZooKeeper** | **Coordination service** for distributed systems (configuration, leader election, synchronisation) |
| **Oozie** | **Workflow scheduler** for Hadoop jobs |
| Mahout | Scalable machine-learning library |
| Ambari | Cluster provisioning and monitoring |
| **Spark** | Fast in-memory processing engine (below) |
| Impala, Presto/Trino | Fast interactive SQL engines |

### 8.6 Apache Spark

**Spark** (from UC Berkeley's AMPLab, 2009; Apache project) is a **fast, general-purpose, in-memory** cluster-computing engine.
- **Up to 100× faster than MapReduce in memory** (10× on disk), because it keeps intermediate data **in RAM** instead of writing it to disk after each step.
- **RDD (Resilient Distributed Dataset):** an immutable, distributed collection that can be **rebuilt from its lineage** if a partition is lost (fault tolerance). Higher-level APIs: **DataFrames** and Datasets.
- **Lazy evaluation:** **transformations** (`map`, `filter`, `join`) only build a **DAG** (directed acyclic graph) of steps; nothing runs until an **action** (`count`, `collect`, `save`) is called. This lets Spark optimise the whole plan.
- **Components:** **Spark Core**, **Spark SQL** (structured data, SQL queries), **Spark Streaming / Structured Streaming** (micro-batch streams), **MLlib** (machine learning), **GraphX** (graph processing).
- Languages: **Scala** (Spark's own language), Java, **Python (PySpark)**, R, SQL.
- Can run on YARN, Kubernetes, Mesos or standalone, reading from HDFS, S3, Cassandra, Kafka and more.

| Basis | Hadoop MapReduce | Apache Spark |
|---|---|---|
| Processing | **Disk-based** | **In-memory** |
| Speed | Slower | Much faster (iterative ML, interactive queries) |
| Processing types | Batch only | Batch, **streaming**, SQL, ML, graph |
| Ease of use | Low-level Java code | High-level APIs (Python, Scala, SQL) |
| Fault tolerance | Replication and re-execution | RDD **lineage** |
| Cost | Cheaper hardware (disk) | Needs more RAM |
| Storage | Uses HDFS | Has **no storage of its own**; uses HDFS, S3, etc. |

### 8.7 Data lake and lakehouse

| Basis | **Data warehouse** | **Data lake** | **Lakehouse** |
|---|---|---|---|
| Data | **Cleaned, structured**, processed | **Raw** data in **any format** | Raw + structured on open table formats |
| Schema | **Schema-on-write** (define before loading) | **Schema-on-read** (define when querying) | Both |
| Users | Business analysts, BI reports | Data scientists, ML | Both |
| Storage cost | Higher | **Low-cost object storage** (HDFS, S3, ADLS) | Low |
| Risk | Less flexible | Can become a "**data swamp**" without governance | |
| Examples | Teradata, Oracle Exadata, Snowflake, Redshift, BigQuery | Hadoop/HDFS, Amazon S3 | Databricks Delta Lake, Apache Iceberg |

---

## 🔴 9. NoSQL databases

**NoSQL** ("Not only SQL") databases store data in **non-relational** models with **flexible schemas**, designed for **horizontal scaling** and large or fast-changing data.

| Type | Data model | Examples | Best for |
|---|---|---|---|
| **Key-value** | Key → value (opaque blob) | **Redis**, Amazon **DynamoDB**, Riak, Memcached | **Caching**, session storage, shopping carts |
| **Document** | Self-describing **JSON/BSON** documents | **MongoDB**, CouchDB, Couchbase, Firestore | Product catalogues, user profiles, content management |
| **Column-family (wide-column)** | Rows with dynamic column families | **Cassandra**, **HBase**, Google Bigtable | Time series, IoT data, **write-heavy** workloads |
| **Graph** | **Nodes and edges** with properties | **Neo4j**, Amazon Neptune, JanusGraph | **Relationships**: fraud rings, social networks, recommendations |

**Other categories:** time-series databases (InfluxDB), search engines (**Elasticsearch**), vector databases (for AI embeddings).

| Basis | **SQL (relational)** | **NoSQL** |
|---|---|---|
| Data model | Tables with fixed **schema** | Key-value, document, column-family, graph; **flexible/dynamic schema** |
| Query language | **SQL** (standard) | Database-specific APIs |
| Consistency | **ACID** (strong) | Often **BASE** (eventual consistency); many now offer tunable or ACID options |
| Scaling | Mainly **vertical** (bigger server) | **Horizontal** (more servers: **sharding**) |
| Joins | Powerful joins | Limited; data often **denormalised** |
| Best for | Complex queries, transactions (**core banking, accounting**) | Huge volumes, varied/rapidly changing data, high write throughput |
| Examples | Oracle, MySQL, PostgreSQL, SQL Server | MongoDB, Cassandra, Redis, Neo4j |

- **CAP theorem** and **BASE** (Basically Available, Soft state, Eventual consistency): see `02_DBMS_Notes` §14.
- **Sharding** = horizontal partitioning of data across servers by a shard key; **replication** = copies on several servers (master-slave/primary-replica or peer-to-peer like Cassandra).
- **MongoDB terms:** database → **collection** (≈ table) → **document** (≈ row) → field (≈ column); `_id` is the primary key; documents stored as **BSON**.
- **Polyglot persistence:** using different databases for different needs in one system.

---

## 🟠 10. Data warehousing, OLAP and data mining

### 10.1 Data warehouse

**Bill Inmon** ("father of data warehousing") defined a **data warehouse** as a collection of data that is:
- **Subject-oriented** (organised around subjects: customers, loans, deposits; not applications),
- **Integrated** (consistent formats and codes from many sources),
- **Time-variant** (keeps **historical** data with a time element),
- **Non-volatile** (data is loaded and read, **not updated or deleted** in normal use),

to support **management decision-making**.

**Ralph Kimball** promoted the **bottom-up**, **dimensional modelling** approach (star schemas, data marts first); **Inmon** the **top-down** approach (enterprise warehouse first, normalised).

### 10.2 OLTP vs OLAP

| Basis | **OLTP** (Online Transaction Processing) | **OLAP** (Online Analytical Processing) |
|---|---|---|
| Purpose | Run **day-to-day operations** | **Analysis, reporting, decision support** |
| Example | Core banking, ATM, MFS transactions | Branch profitability analysis, NPL trends |
| Operations | Many short **INSERT/UPDATE/DELETE** | Few, complex **read** queries (aggregations) |
| Data | **Current**, detailed | **Historical**, summarised |
| Design | **Normalised** (3NF) | **Denormalised** (star/snowflake schema) |
| Users | Clerks, customers, applications (many) | Analysts, managers (fewer) |
| Response time | Milliseconds | Seconds to minutes |
| Size | GB | TB to PB |
| Priority | High availability, integrity (ACID) | Query speed, flexibility |

### 10.3 ETL and ELT

**ETL (Extract → Transform → Load):**
1. **Extract** data from source systems (CBS, card system, loan system, Excel files).
2. **Transform:** clean (remove duplicates, fix errors), standardise codes and formats, integrate, aggregate, derive new fields, apply business rules.
3. **Load** into the data warehouse (full or incremental loads).

**ELT (Extract → Load → Transform):** load raw data first and transform **inside** the powerful target system (cloud warehouses, data lakes). Tools: Informatica, Talend, SSIS, Apache NiFi, Airflow, dbt.

**Staging area:** intermediate storage where data is cleaned before loading.

### 10.4 Dimensional modelling

- **Fact table:** stores **measurable, numeric facts** (transaction amount, quantity, balance) and **foreign keys** to dimensions. Usually very large.
- **Dimension tables:** **descriptive context** (who, what, where, when): Customer, Branch, Product, Time. Usually smaller, with textual attributes.
- **Grain:** the level of detail of one fact row (one transaction, or one account per day).

```
                        +---------------+
                        |  Dim_Time     |
                        +---------------+
                               |
  +---------------+    +-------------------+    +---------------+
  | Dim_Customer  |----|  Fact_Transaction |----|  Dim_Branch   |
  +---------------+    |  (amount, count,  |    +---------------+
                       |   fee + keys)     |
                       +-------------------+
                               |
                        +---------------+
                        |  Dim_Product  |
                        +---------------+
                   STAR SCHEMA: one fact table surrounded by denormalised dimensions
```

| Schema | Structure | Pros / cons |
|---|---|---|
| **Star** | One fact table + **denormalised** dimension tables (one level) | **Simple, fast queries** (fewer joins); some redundancy |
| **Snowflake** | Dimensions **normalised** into sub-dimensions (Branch → District → Division) | Less redundancy, less storage; **more joins**, slower |
| **Galaxy (fact constellation)** | **Several fact tables share dimensions** | Models several business processes |

**Slowly Changing Dimensions (SCD):** how to handle changes in dimension data (a customer moves branch): **Type 1** overwrite (no history), **Type 2** add a new row with dates (keeps full history), **Type 3** add a "previous value" column.

### 10.5 OLAP operations

Data is viewed as a multidimensional **cube** (e.g. dimensions Time × Branch × Product, measure = deposit amount).

| Operation | What it does | Example |
|---|---|---|
| **Roll-up** (drill-up, consolidation) | **Summarise** to a higher level (or remove a dimension) | Branch → district → division; month → quarter → year |
| **Drill-down** | Go to **more detail** | Year → quarter → month → day |
| **Slice** | Fix **one dimension** to a single value → a 2-D sub-cube | Only Year = 2025 |
| **Dice** | Select a **sub-cube** using conditions on **two or more** dimensions | Year 2025 **and** Dhaka division **and** SME loans |
| **Pivot (rotate)** | **Rotate** the axes to view the data differently | Swap rows (branches) and columns (products) |

**OLAP server types:** **MOLAP** (multidimensional arrays: fast, pre-computed cubes) · **ROLAP** (on a relational database: scalable) · **HOLAP** (hybrid).

**Data mart:** a smaller, **subject-specific** subset of a warehouse for one department (e.g. a loans data mart). **Dependent** (fed from the warehouse) or **independent** (fed directly from sources).

**BI (Business Intelligence) tools:** **Power BI** (Microsoft), **Tableau**, Qlik, Oracle BI, Apache Superset: dashboards, reports, KPIs, visual analytics.

### 10.6 Data mining and KDD

**Data mining** discovers **hidden patterns, correlations and anomalies** in large datasets. It is one step of **KDD (Knowledge Discovery in Databases)**:

```
 Data -> Selection -> Pre-processing (cleaning) -> Transformation -> DATA MINING
      -> Interpretation/Evaluation -> Knowledge
```

**CRISP-DM** (industry process): business understanding → data understanding → data preparation → modelling → evaluation → deployment.

| Data-mining task | Description | Example |
|---|---|---|
| **Classification** | Assign to predefined classes (supervised) | Good/bad loan |
| **Clustering** | Group similar records (unsupervised) | Customer segments |
| **Association rule mining** | Find items that occur together | Customers with a savings account and a credit card often take a car loan |
| **Regression / prediction** | Predict numeric values | Deposit forecasting |
| **Outlier/anomaly detection** | Find unusual records | Fraudulent transactions |
| Sequential pattern mining | Ordered patterns over time | Product adoption sequences |

**Association rule measures** (rule X → Y):
- **Support** = fraction of transactions containing **both X and Y**.
- **Confidence** = support(X ∪ Y) / support(X) = how often Y appears when X does.
- **Lift** = confidence / support(Y): **> 1** positive association, **= 1** independent, **< 1** negative.

**Example:** 5 transactions: {bread, milk}, {bread, butter, milk}, {bread, butter}, {milk, tea}, {bread, milk, butter}.\
Rule bread → milk: support = 3/5 = **0.6**; support(bread) = 4/5 → confidence = 0.6 / 0.8 = **0.75**; support(milk) = 0.8 → lift = 0.75 / 0.8 = **0.94** (slightly below 1: no positive association).

### 10.7 Data governance and quality

- **Data governance:** policies, roles (**data owner**, **data steward**), standards and processes for managing data as an asset.
- **Data quality dimensions:** accuracy, completeness, consistency, timeliness, validity, uniqueness.
- **Metadata:** "data about data" (technical, business, operational). **Data lineage:** where data came from and how it changed.
- **Master Data Management (MDM):** a single, consistent "golden record" for key entities (customer, product).
- **Data visualisation:** charts and dashboards that communicate insights.

---

## 🟠 11. Blockchain and distributed ledgers

### 11.1 Concepts

- **Distributed ledger technology (DLT):** a database **shared and synchronised** across many nodes (participants), with no single central administrator.
- **Blockchain:** a type of DLT in which records are grouped into **blocks** linked in a **chain** by cryptographic hashes. It is **append-only** and **tamper-evident**.

```
   +------------------+      +------------------+      +------------------+
   | Block 1 (genesis)|      | Block 2          |      | Block 3          |
   | prev hash: 0000  | <--- | prev hash: H(B1) | <--- | prev hash: H(B2) |
   | timestamp, nonce |      | timestamp, nonce |      | timestamp, nonce |
   | Merkle root      |      | Merkle root      |      | Merkle root      |
   | transactions     |      | transactions     |      | transactions     |
   +------------------+      +------------------+      +------------------+
```

**Block contents:** **block header** (hash of the **previous block**, **timestamp**, **nonce**, **Merkle root** of the transactions, difficulty target) and the list of **transactions**. The first block is the **genesis block**.

**Why it is immutable:** changing any transaction changes that block's hash, which no longer matches the "previous hash" stored in the next block; the attacker would have to **redo all following blocks** and out-compete the honest majority.

- **Merkle tree:** a binary tree of hashes; the root summarises all transactions, allowing efficient verification that a transaction is included.
- **Public/private keys and digital signatures** prove ownership; a **wallet address** is derived from the public key.
- **Node** = a computer in the network; **full nodes** keep the whole chain; **miners/validators** create new blocks.

### 11.2 Consensus mechanisms

**Consensus** is how distributed nodes **agree** on the valid state of the ledger without a central authority (solving the **double-spending** problem and the **Byzantine Generals Problem**).

| Mechanism | How | Examples | Notes |
|---|---|---|---|
| **Proof of Work (PoW)** | **Miners** compete to solve a hard **hash puzzle** (find a nonce so the block hash is below a target); the winner adds the block and gets a reward | **Bitcoin** | Very secure but **energy-intensive**, slow |
| **Proof of Stake (PoS)** | **Validators** are chosen in proportion to the coins they **stake** (lock up); dishonest validators lose stake (**slashing**) | **Ethereum** (since **The Merge, September 2022**), Cardano | ~99.9% less energy than PoW |
| Delegated PoS (DPoS) | Holders vote for a small set of delegates | EOS, Tron | Faster, more centralised |
| **PBFT** (Practical Byzantine Fault Tolerance) | Known nodes vote in rounds; tolerates up to **⌊(n − 1)/3⌋** faulty nodes | Hyperledger Fabric variants | Fast finality; for **permissioned** networks |
| Proof of Authority (PoA) | Approved, identified validators | Private/consortium chains | |
| Raft | Leader-based crash-fault tolerance | Hyperledger Fabric ordering service | Not Byzantine-tolerant |

📝 **51% attack:** if one party controls more than half of the mining power (PoW) or stake (PoS), it can **rewrite recent history and double-spend**.

### 11.3 Types of blockchain

| Type | Who can join and validate | Examples | Use |
|---|---|---|---|
| **Public (permissionless)** | **Anyone** | **Bitcoin, Ethereum** | Cryptocurrencies, DeFi |
| **Private (permissioned)** | **One organisation** controls access | Internal bank ledgers | Internal record keeping |
| **Consortium (federated)** | A **group of organisations** | **Hyperledger Fabric**, **R3 Corda** networks among banks | Trade finance, interbank settlement, KYC sharing |
| Hybrid | Mix of public and private | | |

📝 **Hyperledger** is an open-source umbrella project hosted by the **Linux Foundation**; **Hyperledger Fabric** (originally from IBM) is permissioned, has **no native cryptocurrency**, and uses "**chaincode**" for smart contracts.

### 11.4 Bitcoin and Ethereum

| Basis | **Bitcoin** | **Ethereum** |
|---|---|---|
| Creator | **Satoshi Nakamoto** (pseudonym); white paper **2008**, launched **January 2009** | **Vitalik Buterin** (proposed 2013); launched **2015** |
| Purpose | Peer-to-peer **electronic cash** / digital gold | **Programmable platform** for smart contracts and DApps |
| Currency | BTC (smallest unit **satoshi** = 10⁻⁸ BTC) | Ether (ETH) |
| Supply | **Capped at 21 million** | No hard cap |
| Consensus | **Proof of Work** (SHA-256) | **Proof of Stake** (since 2022) |
| Block time | ~**10 minutes** | ~12 seconds |
| Smart contracts | Very limited scripting | **Turing-complete** (Solidity language; Ethereum Virtual Machine) |

**Bitcoin halving:** the block reward halves about every **210,000 blocks (~4 years)**.

### 11.5 Smart contracts, tokens and DApps

- **Smart contract:** **self-executing code** stored on a blockchain that **automatically enforces an agreement** when conditions are met (concept by **Nick Szabo, 1994**). Example: release payment automatically when a shipment's arrival is confirmed. Written in **Solidity** on Ethereum. Code is hard to change once deployed, so **bugs are dangerous** (The DAO hack, 2016).
- **Gas:** the fee paid (in ETH) for computation on Ethereum.
- **Oracle:** a service that brings **external (off-chain) data** into smart contracts (price feeds, delivery confirmations).
- **DApp:** decentralised application running on a blockchain. **DeFi** = decentralised finance; **DAO** = decentralised autonomous organisation (governed by token-holder votes).
- **Tokens:** **fungible** (interchangeable, e.g. ERC-20 tokens, stablecoins) vs **non-fungible (NFT, ERC-721)**: unique digital ownership records.

### 11.6 Benefits, limitations and uses

| Benefits | Limitations |
|---|---|
| **Decentralisation** (no single point of control) | **Scalability**: low transactions per second on public chains (Bitcoin ~7 TPS vs card networks' thousands) |
| **Immutability** and audit trail | **Energy use** (PoW) |
| **Transparency** (public chains) | **Privacy** concerns on public chains |
| Trust between parties who do not trust each other | Irreversible mistakes; lost private keys = lost funds |
| Faster settlement, fewer intermediaries | Regulatory uncertainty; scams and illicit use |
| Security through cryptography | Integration with legacy systems; "garbage in, garbage out" (oracle problem) |

📝 **Blockchain trilemma:** it is hard to achieve **decentralisation, security and scalability** at the same time. **Layer-2 solutions** (Bitcoin's Lightning Network, Ethereum rollups) process transactions off the main chain to scale.

**Uses in finance and government:** trade finance (digital letters of credit), cross-border payments and remittances, **wholesale CBDC** trials, securities tokenisation and settlement, KYC sharing, supply-chain traceability, land records, digital identity, certificate verification. Crypto-assets, stablecoins and CBDC are covered in `07_Fintech_Notes`.

---

## 🟢 12. IoT and edge computing

### 12.1 Internet of Things

The **Internet of Things (IoT)** is a network of physical devices ("things") with **sensors, software and connectivity** that collect and exchange data, often with little human involvement. The term is credited to **Kevin Ashton (1999)**.

**IoT architecture (layers):**
1. **Perception (sensing) layer:** sensors and actuators (temperature, motion, GPS, RFID tags).
2. **Network (transport) layer:** connectivity (Wi-Fi, cellular, LPWAN, Bluetooth).
3. **Processing (middleware) layer:** storage and analytics (cloud, edge).
4. **Application layer:** services for users (smart home app, fleet dashboard).

| Protocol / technology | Notes |
|---|---|
| **MQTT** | Lightweight **publish/subscribe** messaging via a **broker**, over TCP; ideal for constrained devices and unreliable networks |
| **CoAP** | Constrained Application Protocol: REST-like, over **UDP** |
| **Zigbee**, Z-Wave | Low-power mesh networks for home automation |
| **Bluetooth Low Energy (BLE)** | Short range, low power (wearables, beacons) |
| **LoRaWAN**, **NB-IoT**, Sigfox | **LPWAN**: long range, low power, low data rate (smart meters, agriculture) |
| **RFID / NFC** | Identification by radio tags; NFC (≈ 4 cm range) for contactless payment |
| 6LoWPAN | IPv6 over low-power wireless networks |

**Uses:** smart homes and cities, smart meters, wearables (health monitoring), **Industrial IoT (IIoT)**/Industry 4.0, agriculture, logistics tracking. **In banking:** ATM health monitoring, branch energy and security sensors, vehicle telematics for insurance, collateral (vehicle/inventory) tracking, wearable payments.\
**Security challenges:** default passwords, no updates/patching, weak encryption, huge attack surface (the **Mirai botnet (2016)** used hijacked IoT cameras and routers for massive DDoS attacks), privacy.

### 12.2 Edge and fog computing

| Model | Where processing happens | Benefit |
|---|---|---|
| **Cloud computing** | Central, remote data centres | Massive scale, central management |
| **Fog computing** (Cisco term) | Intermediate nodes between devices and the cloud (gateways, local servers) | Distributes processing across the network |
| **Edge computing** | **On or near the device** that produces the data | **Low latency**, less bandwidth, works offline, better privacy |

Edge computing suits autonomous vehicles, real-time video analytics, industrial control and fraud checks at POS terminals. **Edge AI** runs AI models on devices (phones, cameras).

---

## 🟢 13. Other emerging technologies

### 13.1 5G and beyond

| Generation | Key feature | Approximate peak speed |
|---|---|---|
| 1G (1980s) | **Analog voice** | – |
| 2G (1990s) | **Digital voice, SMS** (GSM); 2.5G GPRS, 2.75G EDGE | ~100–400 kbps |
| 3G (2000s) | **Mobile internet**, video calls (UMTS, HSPA) | ~2–42 Mbps |
| 4G (2010s) | **All-IP**, mobile broadband (**LTE**) | ~100 Mbps–1 Gbps |
| **5G** (2019+) | Very high speed, **ultra-low latency**, massive device density | up to ~10–20 Gbps |
| 6G (research, ~2030) | AI-native, terahertz bands | |

**5G use-case categories (ITU):**
- **eMBB** (enhanced Mobile Broadband): very high data rates (4K/8K streaming, AR/VR).
- **URLLC** (Ultra-Reliable Low-Latency Communications): latency about **1 ms** (remote surgery, autonomous vehicles, industrial automation).
- **mMTC** (massive Machine-Type Communications): up to about **1 million devices per km²** (IoT).

**Network slicing:** creating several virtual networks with different characteristics on one physical 5G network. 5G also uses **millimetre-wave** bands, massive MIMO and beamforming.

### 13.2 Quantum computing

- A **qubit** can exist in a **superposition** of 0 and 1 at the same time (unlike a classical bit). n qubits can represent 2ⁿ states simultaneously.
- **Entanglement:** the states of qubits become linked, so measuring one instantly determines the other, regardless of distance.
- **Measurement** collapses the superposition to 0 or 1. **Decoherence** (loss of quantum state through noise) is the main engineering challenge; qubits often need near-absolute-zero temperatures.
- **Shor's algorithm (1994):** factors large numbers in polynomial time → would break **RSA, ECC and Diffie-Hellman** on a large, fault-tolerant quantum computer.
- **Grover's algorithm (1996):** speeds up unstructured search **quadratically** (√N) → effectively halves symmetric key strength (AES-256 stays safe, roughly like AES-128).
- **Post-quantum cryptography (PQC):** new algorithms believed secure against quantum computers; NIST published the first standards in **2024** (ML-KEM, ML-DSA). Threat of "**harvest now, decrypt later**" (encrypted data stolen today and decrypted in future) matters for banks' long-lived secrets.
- **QKD (Quantum Key Distribution):** uses quantum physics to detect eavesdropping during key exchange (BB84 protocol).
- **Quantum supremacy/advantage:** a quantum computer solving a task infeasible for classical computers (Google's Sycamore claim, 2019).

### 13.3 Extended reality, metaverse and digital twins

| Technology | Description | Example |
|---|---|---|
| **VR** (Virtual Reality) | **Fully immersive**, computer-generated environment; real world blocked out | Headsets (Meta Quest) for training simulations |
| **AR** (Augmented Reality) | **Digital overlays on the real world** | Pokémon GO; showing ATM locations through the phone camera |
| **MR** (Mixed Reality) | Digital objects **interact** with the real world | Microsoft HoloLens, Apple Vision Pro |
| **XR** (Extended Reality) | Umbrella term for AR, VR and MR | |
| **Metaverse** | Persistent, shared 3-D virtual worlds where people interact through avatars | Virtual bank branches (experimental) |
| **Digital twin** | A **virtual replica of a physical object, process or system**, updated with real-time data, used for simulation and prediction | Data-centre twins, city planning, predictive maintenance |

### 13.4 Robotic Process Automation (RPA)

**RPA** uses software **"bots"** to **mimic human actions in user interfaces** (clicking, typing, copying data between systems) to automate **rule-based, repetitive, high-volume** tasks. **No change to the underlying systems** is needed.
- **Banking uses:** account opening data entry, **reconciliation**, KYC document checks, loan processing steps, report generation, regulatory returns, customer onboarding, card dispute handling.
- **Attended bots** (work alongside a human, triggered by them) vs **unattended bots** (run on schedules on servers).
- **Tools:** UiPath, Automation Anywhere, Blue Prism, Microsoft Power Automate.
- **Intelligent automation / hyperautomation** = RPA + AI (OCR, NLP, ML) for semi-structured tasks.

| RPA | AI |
|---|---|
| Follows **fixed rules** ("doing") | **Learns** and makes judgements ("thinking") |
| Structured data, stable processes | Unstructured data, variable situations |
| Breaks if the screen or process changes | Adapts with training |

### 13.5 Other technologies to recognise

- **Biometrics:** fingerprint, face, iris, voice, palm-vein authentication (agent banking, ATMs, e-KYC); behavioural biometrics.
- **Autonomous vehicles and drones**, **3D printing (additive manufacturing)**, **nanotechnology**.
- **Green IT / sustainable computing:** energy-efficient data centres (see PUE in `12_Cloud_Notes`), e-waste management.
- **Serverless, containers, microservices, multi-cloud:** see `12_Cloud_Notes`.
- **Super apps, embedded finance, open banking:** see `07_Fintech_Notes`.
- **Industry 4.0 (Fourth Industrial Revolution):** fusion of IoT, AI, robotics, cloud and cyber-physical systems. **Industry 5.0** adds human-centric, sustainable and resilient production.
- **Smart Bangladesh 2041:** the government's vision built on smart citizens, smart government, smart economy and smart society, following "Digital Bangladesh".

---

## ⚠️ 14. Exam traps and quick revision

### Exam traps

1. **AI ⊃ ML ⊃ DL**; all AI in use today is **narrow AI**.
2. **John McCarthy** coined "AI" (Dartmouth, **1956**); the **Turing Test** is from **1950**.
3. **Clustering is unsupervised**; **classification is supervised**; **logistic regression is a classification** algorithm.
4. **k-means** needs k chosen in advance; **k-NN** is supervised and has no real training phase.
5. **Precision** = TP / (TP + FP) ("of those flagged"); **recall** = TP / (TP + FN) ("of the real ones caught"). Fraud detection prioritises **recall**.
6. Accuracy is misleading on **imbalanced** data.
7. **Overfitting** = low training error, high test error (high variance); fix with more data, regularisation, cross-validation, dropout.
8. **Bagging** (random forest) reduces variance; **boosting** (XGBoost) reduces bias; boosting trains **sequentially**.
9. A single **perceptron cannot learn XOR**.
10. **CNN** → images; **RNN/LSTM** → sequences; **Transformer** (self-attention, 2017) → LLMs; **GAN** = generator vs discriminator.
11. **Hallucination** = confident false output; **RAG** grounds answers in retrieved documents.
12. The 5 Vs: **Volume, Velocity, Variety, Veracity, Value**.
13. HDFS **NameNode stores metadata only**; DataNodes store blocks; the **Secondary NameNode is not a backup**. Default block **128 MB**, replication **3**.
14. **Spark** is faster than MapReduce because it is **in-memory**; Spark has no storage of its own.
15. **Hive** = SQL on Hadoop; **HBase** = NoSQL column store; **Sqoop** = RDBMS ↔ Hadoop; **Kafka** = event streaming; **ZooKeeper** = coordination.
16. MongoDB = **document**; Cassandra/HBase = **column-family**; Redis = **key-value**; Neo4j = **graph**.
17. Data warehouse = **schema-on-write**, cleaned data; data lake = **schema-on-read**, raw data.
18. **Star** schema = denormalised dimensions (fast); **snowflake** = normalised dimensions (more joins).
19. **Slice** fixes one dimension; **dice** selects on two or more; **roll-up** summarises; **drill-down** adds detail.
20. **Bitcoin = PoW (SHA-256), 21 million cap, 2009**; **Ethereum = PoS since 2022**, smart contracts in Solidity; Hyperledger Fabric is **permissioned** with no native coin.

### Quick revision table

| Topic | Remember |
|---|---|
| AI history | Turing Test 1950 · Dartmouth 1956 (McCarthy) · Deep Blue 1997 · AlexNet 2012 · AlphaGo 2016 · Transformer 2017 · ChatGPT 2022 |
| ML types | Supervised (labelled) · Unsupervised (unlabelled) · Reinforcement (rewards) · Semi-/self-supervised |
| Metrics | Accuracy (TP + TN)/N · Precision TP/(TP + FP) · Recall TP/(TP + FN) · F1 = 2PR/(P + R) |
| Fit | Underfit = high bias · Overfit = high variance |
| Deep learning | ReLU hidden · Softmax multi-class · backpropagation + gradient descent |
| GenAI | Token · context window · prompt · hallucination · RAG · embeddings · fine-tuning · RLHF |
| Big Data | 5 Vs · structured/semi/unstructured · descriptive → diagnostic → predictive → prescriptive |
| Hadoop | HDFS (NameNode + DataNodes, 128 MB, ×3) · MapReduce (map → shuffle → reduce) · YARN |
| Spark | In-memory · RDD lineage · lazy transformations, actions trigger · SQL, Streaming, MLlib, GraphX |
| NoSQL | Key-value (Redis) · Document (MongoDB) · Column (Cassandra) · Graph (Neo4j) |
| Warehouse | Inmon: subject-oriented, integrated, time-variant, non-volatile · OLTP vs OLAP · ETL |
| Association | Support · Confidence = sup(X∪Y)/sup(X) · Lift = conf/sup(Y) |
| Blockchain | Hash-linked blocks · Merkle root · PoW vs PoS · public/private/consortium · smart contracts |
| IoT | Sensors → network → processing → application · MQTT (pub/sub) · CoAP (UDP) · LPWAN |
| 5G | eMBB · URLLC (~1 ms) · mMTC · network slicing |
| Quantum | Qubit, superposition, entanglement · Shor breaks RSA/ECC · Grover halves symmetric strength · PQC 2024 |
| RPA | Rule-based UI bots; attended vs unattended; UiPath, Automation Anywhere, Blue Prism |
