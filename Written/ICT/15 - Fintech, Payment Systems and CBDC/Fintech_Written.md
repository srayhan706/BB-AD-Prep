# 💳 Fintech, Payment Systems and CBDC: Written Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 puts *Fintech, Payment Systems and Central Bank Digital Currency (CBDC)* in the 150-mark ICT written paper. These topics are new in the circular, so this bank covers the questions most likely to be set from them, plus one past question on technology in financial services (BB Assistant Programmer 2023).
> (Reference material: Bangladesh Bank Payment Systems Department publications; BIS/CPMI reports on CBDC and fast payments; the detailed notes `Notes/07_Fintech_Notes.md`)
>
> **How to use:** Part B has full model answers, Part C is the night-before cheat sheet. This topic's MCQs live in `Preliminary/ICT/12 - Fintech, Payment Systems and CBDC/Fintech_MCQ.md`. Part letters start at B to match the other written banks.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam
>
> ⚠️ Launch years and limits change by circular: recheck Bangladesh-specific facts on **bb.org.bd** before the exam. Transaction limits and fees are deliberately left out.

---

## 📑 Table of Contents

- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part B: Written & Problem-Solving Questions

> 💡 **Written exam tip:** Open with a one-line definition, give the Bangladesh example (BD-RTGS, BEFTN, NPSB, Binimoy, bKash), use a comparison table for "differentiate" questions, and end with benefits/risks or a recommendation for Bangladesh Bank.

---

### Q1. ⭐⭐⭐ 📜 Write a short note on the growing use of technology in the financial services industry. *(BB Assistant Programmer 2023 written)*

**Fintech** is technology-enabled innovation in financial services that creates new business models, applications, processes or products (FSB definition).

**Drivers:** smartphones and cheap mobile data, cloud computing, APIs, big data and AI, biometrics/e-KYC, customer demand for 24 × 7 digital service, and regulators promoting digital payments and financial inclusion.

| Area | Technology | Bangladesh example |
|---|---|---|
| Payments | Mobile wallets, QR, instant interbank transfer | bKash, Nagad, Rocket; Bangla QR; NPSB; Binimoy |
| Banking channels | Internet/app banking, ATMs, CRMs, agent banking | Any-branch banking on core banking systems |
| Onboarding | **e-KYC** with NID and face matching | Remote account and wallet opening |
| Lending | Alternative credit scoring with AI on transaction data | Digital nano-loans |
| Risk and compliance | AI fraud detection, **RegTech** (automated AML screening and reporting) | Transaction monitoring, STR filing to BFIU |
| Supervision | **SupTech** (data analytics at the regulator) | Central-bank dashboards |
| New money | **CBDC**, tokenised deposits, blockchain | Global pilots (e-CNY, e₹) |
| Infrastructure | Cloud, open APIs, ISO 20022 messaging | Bank–fintech integration |

**Benefits:** financial inclusion of the unbanked, lower cost per transaction, speed and convenience, better risk management through data, transparency and less cash handling.

**Risks and challenges:** cyber-attacks and fraud (SIM swap, phishing, account takeover), data privacy, operational outages, digital illiteracy and exclusion, money laundering through digital channels, concentration on a few providers, regulatory gaps.

**Role of Bangladesh Bank:** licensing and supervision (PSO/PSP, MFS, digital banks), building national infrastructure (BACH, BD-RTGS, NPSB, Binimoy, Bangla QR), cybersecurity guidelines, consumer protection and promoting interoperability.

---

### Q2. ⭐⭐⭐ Describe Bangladesh's national payment infrastructure.

| System | Function | Settlement | Launched |
|---|---|---|---|
| **BACH** | Bangladesh Automated Clearing House = BACPS + BEFTN | Deferred net | 2010–11 |
| **BACPS** | Cheque clearing by **image-based cheque truncation** (scanned image + MICR data travel; paper stays with the presenting bank) | Deferred net, in sessions | Oct 2010 |
| **BEFTN** | **Batch** electronic credit transfers (salary, pensions, dividends, government payments) and debit transfers (bills, instalments) | Deferred net, in sessions | Feb 2011 |
| **NPSB** | National Payment Switch Bangladesh: interbank ATM/POS card transactions, interbank fund transfer, internet banking transfers | Deferred net | 2012 |
| **BD-RTGS** | High-value, time-critical payments, settled **individually and in real time** with finality | **Real-time gross** | Oct 2015 |
| **Bangla QR** | National interoperable merchant QR standard (EMVCo-based) | Through participants | 2021 |
| **Binimoy** | Interoperable Digital Transaction Platform linking banks, MFS and PSPs | Through Bangladesh Bank | 2022 |
| **TakaPay** | National domestic debit card scheme, routed through NPSB | Through NPSB | 2023 |

```
                       Bangladesh Bank (settlement in banks' current accounts)
                                           |
       +-------------------+---------------+--------------+------------------+
       |                   |               |              |                  |
    BD-RTGS              BACH            NPSB          Binimoy          MFS, PSPs,
  high-value,       +------+------+   cards (ATM,    bank <-> MFS     agent banking,
  real-time gross   |             |   POS), IBFT,    <-> PSP          Bangla QR
                  BACPS         BEFTN  TakaPay       interoperability
```

**Legal basis:** **Payment and Settlement Systems Act, 2024** (licences for Payment System Operators and Payment Service Providers). Bangladesh Bank is **operator**, **settlement agent** and **overseer** of these systems.

---

### Q3. ⭐⭐⭐ 🧮 Differentiate RTGS and deferred net settlement. Calculate the net positions for the payments A → B 100, B → C 70, C → A 50, B → A 30 (Tk crore).

| Basis | RTGS (real-time gross settlement) | DNS (deferred net settlement) |
|---|---|---|
| Timing | Each payment settles **immediately** | Payments are collected and settled at **set times** |
| Gross / net | **Gross**: every payment in full | **Net**: only each bank's net position |
| Liquidity needed | **High** (intraday liquidity facility helps) | **Low** |
| Settlement risk | **Eliminated** (immediate finality) | Present: one failure can unwind the netting |
| Use | Large-value, urgent | Bulk, low-value |
| Bangladesh | **BD-RTGS** | BACPS, BEFTN, NPSB |

**Net positions (multilateral netting):**\
A: pays 100, receives 50 + 30 = 80 → **−20**\
B: pays 70 + 30 = 100, receives 100 → **0**\
C: pays 50, receives 70 → **+20**\
Check: −20 + 0 + 20 = 0 ✓

Gross obligations of **Tk 250 crore** settle with a single transfer of **Tk 20 crore** from A to C: netting saves 92% of the liquidity, but if A fails to pay, the whole batch is at risk.

---

### Q4. ⭐⭐⭐ What is a CBDC? Explain retail and wholesale CBDC, design choices, benefits and risks. Should Bangladesh Bank issue one?

**Definition:** a **Central Bank Digital Currency** is a digital form of sovereign money, denominated in the national currency, **issued by and a direct liability of the central bank**.

| Basis | Retail CBDC | Wholesale CBDC |
|---|---|---|
| Users | General public and businesses | Banks and financial institutions only |
| Purpose | Everyday payments (digital cash) | Interbank settlement, securities DvP, cross-border PvP |
| Main issues | Privacy, disintermediation, inclusion, offline use | Interoperability, finality, tokenised assets |
| Examples | Sand Dollar (Bahamas, 2020), eNaira (2021), e-CNY pilot, e₹-R | e₹-W, multi-CBDC platforms (mBridge) |

**Design choices:**
- **Architecture:** direct (central bank serves everyone) · **two-tier/hybrid** (central bank issues; banks and PSPs distribute and do KYC: preferred by most) · intermediated.
- **Access:** **account-based** (verify identity) vs **token-based** (verify the token; cash-like privacy and offline use).
- **Technology:** centralised ledger or DLT (blockchain is optional).
- Interest (usually none), **holding limits**, tiered privacy, offline capability, programmability, interoperability.

**Benefits:** efficient and resilient payments, financial inclusion, keeps public money relevant as cash declines, monetary sovereignty against private stablecoins, cheaper cross-border payments, traceability against illicit flows.

**Risks:** **bank disintermediation** (deposits moving into CBDC, especially in a crisis), privacy concerns, cyber and operational risk at national scale, cost, exclusion of people without phones or literacy.

**Recommendation for Bangladesh (sample conclusion):** a cautious, research-led path: study and pilot a **wholesale** CBDC first (interbank and cross-border efficiency), then consider a **two-tier, account-based retail** design with holding limits and no interest, built on existing MFS and bank channels and offline features for rural users, after strengthening cybersecurity and data-protection law. (Check bb.org.bd for Bangladesh Bank's current official position.)

---

### Q5. ⭐⭐ Differentiate CBDC, commercial bank deposits, e-money (MFS balance), stablecoins and cryptocurrency.

| Basis | CBDC | Bank deposit | E-money (MFS) | Stablecoin | Cryptocurrency (Bitcoin) |
|---|---|---|---|---|---|
| Issuer | Central bank | Commercial bank | E-money issuer/MFS | Private firm | None (decentralised) |
| Whose liability | **Central bank** | Commercial bank | Issuer (backed by trust accounts) | Issuer | **Nobody** |
| Value | Fixed 1:1 | Fixed | Fixed | Pegged (can de-peg) | Volatile market price |
| Legal tender | Yes, if declared | No | No | No | **Not in Bangladesh** |
| Credit risk | None | Bank risk (deposit insurance) | Issuer risk | Reserve risk | Price risk |
| Regulated by | The central bank itself | Banking law | Bangladesh Bank (MFS rules) | Varies by country | Largely unregulated; prohibited activities in Bangladesh |

**Bangladesh position:** Bangladesh Bank has repeatedly cautioned the public (2014, 2017, 2022) that virtual currencies are **not legal tender** and dealing in them may breach foreign-exchange and anti-money-laundering laws.

---

### Q6. ⭐⭐⭐ Explain the MFS model of Bangladesh. How does interoperability improve it?

- **Bank-led model:** a bank or its subsidiary holds the MFS licence; mobile operators provide only the channel (USSD/app). Contrast: Kenya's **M-Pesa** is telco-led.
- **Providers:** bKash (BRAC Bank subsidiary, `*247#`), Rocket (Dutch-Bangla Bank, `*322#`), Nagad (Bangladesh Post Office, 2019, `*167#`).
- **How e-money works:** customer cash is converted to e-money at **agents**; the full amount is held in **trust/settlement accounts** at scheduled banks, so wallets are fully backed.
- **Services:** cash-in/cash-out, P2P transfer, merchant payment, bill payment, salary and **G2P** (government allowances), inward remittance, savings and micro-loans with partner banks.
- **e-KYC** with NID and face matching lets customers open wallets remotely.

**Interoperability:** before it, money could move only within one provider. **Binimoy** (bank ↔ MFS ↔ PSP), **NPSB** links and **Bangla QR** (one QR accepted by all) let customers pay anyone, cut costs, increase competition and support a cash-light economy.

**Risks:** SIM-swap and social-engineering fraud, agent liquidity, money laundering through structuring, service outages. Controls: transaction limits, transaction monitoring, device binding, customer awareness.

---

### Q7. ⭐⭐ Explain a card transaction from tap to settlement. How do EMV, 3-D Secure, tokenisation and PCI DSS protect it?

```
  Cardholder --(1) card + PIN/tap--> Merchant POS --(2)--> Acquirer --(3)--> Network --(4)--> Issuer
                                                                                      checks balance,
  Merchant <--(7) receipt--- Acquirer <--(6)--- Network <--(5) approve/decline ------ PIN, cryptogram
  Later: clearing (details exchanged), then settlement (issuer -> acquirer -> merchant, minus MDR)
```

| Party | Role |
|---|---|
| **Issuer** | Cardholder's bank: approves/declines, bills the cardholder |
| **Acquirer** | Merchant's bank: provides terminals, pays the merchant |
| **Card network** | Visa, Mastercard, UnionPay, TakaPay: routes messages, sets rules |
| **MDR / interchange** | Merchant pays MDR to the acquirer; part goes to the issuer as interchange |

**Security:**
- **EMV chip:** a unique cryptogram per transaction stops **cloned magnetic-stripe** fraud.
- **PIN** encrypted as a PIN block and verified in an **HSM**.
- **3-D Secure:** OTP/app approval for **card-not-present** online payments.
- **Tokenisation:** wallets (Apple/Google Pay) and merchants store a **token**, not the real card number.
- **PCI DSS:** industry security standard (12 requirements) for anyone storing, processing or transmitting card data; never store the CVV or PIN.
- Messages between ATMs, POS and switches use **ISO 8583** (MTI 0200 = financial request).

---

### Q8. ⭐⭐⭐ What is SWIFT? Explain ISO 20022 and the lessons of the 2016 Bangladesh Bank heist for payment-system security.

- **SWIFT** (Society for Worldwide Interbank Financial Telecommunication, founded 1973, Belgium) is a secure **messaging** network. It carries payment instructions; it does **not** hold accounts or settle money. Settlement happens through **correspondent (nostro/vostro) accounts**.
- **BIC:** 8 or 11 characters (bank 4 + country 2 + location 2 + branch 3).
- **Messages:** MT103 customer credit transfer, MT202 bank-to-bank transfer, MT700 letter of credit, MT940/950 statements.
- **ISO 20022:** structured, data-rich XML messages (pacs.008 ≈ MT103, pacs.009 ≈ MT202, camt.053 statements). Benefits: better sanctions/AML screening, straight-through processing, richer remittance data. The MT/MX coexistence period for cross-border payments ended in November 2025.
- **SWIFT gpi:** end-to-end tracking with a UETR.

**The 2016 heist (lessons):** attackers inside Bangladesh Bank's network sent **35 fraudulent SWIFT messages** (about US$951 million) to the Federal Reserve Bank of New York; **US$81 million** reached accounts in the Philippines. Attributed to the Lazarus Group.

| Weakness | Lesson / control |
|---|---|
| SWIFT environment not isolated | **Segregate** the SWIFT zone behind dedicated firewalls (SWIFT CSP) |
| Stolen operator credentials | **MFA**, privileged access management, least privilege |
| Tampered software and printer hid evidence | File-integrity monitoring, independent reconciliation |
| Weak monitoring | 24 × 7 **SOC/SIEM**, daily reconciliation of nostro accounts, payment-pattern controls |
| Weekend/holiday timing | Alerting and staffing across time zones |

SWIFT responded with the **Customer Security Programme (CSP)**: mandatory controls (CSCF) and annual attestation by every user.

---

### Q9. ⭐⭐ Explain AML/CFT controls in digital finance: money-laundering stages, KYC levels and e-KYC.

**Money-laundering stages:** **placement** (dirty cash enters, e.g. many small deposits: structuring/smurfing) → **layering** (complex transfers to hide the trail) → **integration** (returns as apparently legitimate wealth).

**Framework in Bangladesh:** Money Laundering Prevention Act 2012, Anti-Terrorism Act 2009; **BFIU** (Bangladesh Financial Intelligence Unit) receives STRs/SARs and CTRs and issues guidelines; international standards from **FATF** (40 Recommendations) and peer review through **APG**.

| KYC level | Applies to | Measures |
|---|---|---|
| Simplified (SDD) | Low-risk products (small wallets, basic accounts) | Fewer checks, with limits |
| Standard (CDD) | Normal customers | Identity, address, purpose, source of funds, beneficial owner |
| Enhanced (EDD) | High risk: **PEPs**, high-risk countries, complex structures | Senior approval, source of wealth, closer monitoring |

**e-KYC:** remote onboarding by matching NID data and a live photo/fingerprint with the **Election Commission** database, with liveness detection; BFIU sets the guidelines. Benefits: speed, lower cost, inclusion, less document fraud.

**Monitoring red flags:** transactions far above the customer's profile, many deposits just under the threshold, rapid pass-through, dormant accounts suddenly active, many third-party deposits. **Tipping off** a customer about an STR is an offence.

---

### Q10. ⭐⭐ What is open banking? Explain APIs, BaaS, digital banks and regulatory sandboxes.

- **Open banking:** with the customer's consent, banks share account data and allow payment initiation by licensed third parties through **standard, secure APIs** (made mandatory in the EU by **PSD2**). Enables account aggregation, budgeting apps and new payment services.
- **API security:** OAuth 2.0/OpenID Connect consent, mutual TLS, rate limiting, API gateways, logging.
- **BaaS (Banking-as-a-Service) / embedded finance:** licensed banks expose accounts, payments or cards through APIs so non-banks (e-commerce, ride-hailing) can embed them.
- **Digital bank:** a bank operating mainly through digital channels without branches; Bangladesh Bank issued a **Digital Bank guideline in 2023**.
- **Regulatory sandbox:** fintechs test products with real customers under relaxed rules, limits and close supervision (pioneered by the UK FCA, 2016).
- **RegTech / SupTech:** compliance technology for firms / supervisory technology for regulators.

**Benefits:** competition, innovation, better products, inclusion. **Risks:** data privacy, consent misuse, cyber-attacks on APIs, liability when things go wrong, third-party risk.

---

# Part C: Last-Minute Cheat Sheet

- **Systems:** BACH = BACPS (cheques, Oct 2010) + BEFTN (batch EFT, Feb 2011) · NPSB 2012 · BD-RTGS Oct 2015 (real-time gross) · Bangla QR 2021 · Binimoy 2022 · TakaPay 2023.
- **Law:** Payment and Settlement Systems Act 2024 · PSO runs a system; PSP offers services.
- **Clearing** = calculate obligations; **settlement** = move money; **finality** = irrevocable.
- **RTGS:** no settlement risk, high liquidity · **DNS:** low liquidity, settlement risk.
- **MFS:** bank-led; bKash `*247#`, Rocket `*322#`, Nagad `*167#`; interoperability via Binimoy and Bangla QR.
- **CBDC:** central-bank liability · retail vs wholesale · two-tier · account vs token · risk = disintermediation (fix: holding limits, no interest) · Sand Dollar first (2020).
- **Crypto:** not legal tender in Bangladesh (BB cautions 2014, 2017, 2022).
- **Cards:** issuer (cardholder's bank) · acquirer (merchant's bank) · EMV stops cloning · 3-D Secure for online · PCI DSS · ISO 8583.
- **SWIFT:** messaging only · BIC 8/11 · MT103 customer, MT202 bank · ISO 20022 (pacs.008) · CSP after 2016 heist (US$81 million lost).
- **AML:** placement → layering → integration · MLPA 2012 · BFIU · FATF 40 · PEP → EDD · e-KYC via EC NID database.
