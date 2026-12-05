# 💳 Fintech, Payment Systems and CBDC: Detailed Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **7 of 12** · 🔴 **P1** · about **3–5 of 70** Preliminary MCQs. **New in circular 95/2026** and Bangladesh Bank's own business, so expect questions in both papers.\
> **Syllabus sub-topics:** Money and the central bank's payment role · Payment-system concepts: clearing, settlement, RTGS, netting · Bangladesh payment systems: BACH (BACPS, BEFTN), BD-RTGS, NPSB, Binimoy, Bangla QR, TakaPay · MFS and agent banking · AML/CFT and e-KYC · Cards and card security · Cross-border payments: SWIFT, ISO 20022 · Core banking technology · CBDC · Crypto-assets and stablecoins · Fintech concepts.\
> **Practice after reading:** `Preliminary/ICT/12 - Fintech, Payment Systems and CBDC/Fintech_MCQ` (no written bank yet)\
> **Priority key:** 🔴 P1 = must know, asked almost every year · 🟠 P2 = know well · 🟢 P3 = read once. **📝** marks a point that is often asked as an MCQ.\
> ⚠️ **Launch years, limits and laws change by circular.** These notes keep to stable facts and leave out transaction limits and fees. Recheck anything Bangladesh-specific on **bb.org.bd** (Payment Systems Department pages) just before the exam.

---

## 📑 Contents

1. 🟠 Money, banks and the central bank's payment role
2. 🔴 Payment-system fundamentals
3. 🔴 Bangladesh payment systems
4. 🔴 MFS, agent banking and digital channels
5. 🔴 AML/CFT, KYC and e-KYC
6. 🟠 Cards and card security
7. 🟠 Cross-border payments, SWIFT and ISO 20022
8. 🟠 Banking technology
9. 🔴 CBDC (Central Bank Digital Currency)
10. 🟠 Crypto-assets, stablecoins and blockchain in finance
11. 🟢 Fintech concepts and business models
12. 🟢 Digital-finance fraud and consumer protection
13. ⚠️ Exam traps and quick revision

---

## 🟠 1. Money, banks and the central bank's payment role

### 1.1 Forms of money

| Form | Issued by | Whose liability | Physical / digital | Access |
|---|---|---|---|---|
| **Cash** (banknotes, coins) | Central bank (coins: government in some countries) | **Central bank** | Physical | Everyone |
| **Central-bank reserves** | Central bank | **Central bank** | Digital | **Banks only** (accounts at the central bank) |
| **Commercial-bank deposits** | Commercial banks | **Commercial bank** | Digital | Bank customers |
| **E-money** (MFS wallet balance, prepaid cards) | E-money issuer / MFS provider | **Issuer** (backed by trust accounts at banks) | Digital | Wallet holders |
| **Retail CBDC** | Central bank | **Central bank** | Digital | Everyone |
| **Stablecoin** | Private firm | Issuer (backed by reserves of varying quality) | Digital | Holders |
| **Bitcoin and similar crypto** | No issuer | **Nobody's liability** | Digital | Anyone with a wallet |

📝 **Central-bank money** (cash, reserves, CBDC) carries no credit risk; **commercial-bank money** (deposits) depends on the bank's soundness (protected up to a limit by deposit insurance).

**Functions of money:** medium of exchange, unit of account, store of value, standard of deferred payment.

### 1.2 Bangladesh Bank and payments

**Bangladesh Bank** is the central bank of Bangladesh, established under the **Bangladesh Bank Order, 1972** (effective from **16 December 1971**); head office at **Motijheel, Dhaka**.

**Main functions:** formulating and implementing **monetary policy**; issuing currency; managing **foreign-exchange reserves**; regulating and supervising banks and financial institutions; being **banker to the government** and **banker to banks** (lender of last resort); and **operating and overseeing payment and settlement systems**.

**Role in payments:**
- **Operator:** runs the core national payment infrastructure (BACH, BD-RTGS, NPSB) through its **Payment Systems Department (PSD)**.
- **Settlement agent:** final settlement happens across banks' **current accounts held at Bangladesh Bank** (central-bank money).
- **Regulator and overseer:** licenses PSOs and PSPs, sets rules for MFS, agent banking and e-commerce payments, and oversees systems against international standards (PFMI).
- **Catalyst:** promotes interoperability (Binimoy, Bangla QR, TakaPay), digital financial inclusion and cashless payments.

---

## 🔴 2. Payment-system fundamentals

### 2.1 Key terms

| Term | Meaning |
|---|---|
| **Payment system** | Set of instruments, procedures, rules and infrastructure for transferring money between participants |
| **Payment instrument** | Tool used to start a payment: cash, cheque, card, credit transfer, direct debit, e-money, QR |
| **Clearing** | **Transmitting, reconciling and confirming** payment orders and **calculating** each participant's obligations |
| **Settlement** | The **actual transfer of funds** that discharges those obligations (in banks' accounts at the central bank) |
| **Settlement finality** | The point after which a settled transfer is **irrevocable and unconditional**, even if the sender later becomes insolvent |
| **Credit transfer** | **Payer pushes** money (salary payment, fund transfer) |
| **Direct debit** | **Payee pulls** money with the payer's prior authorisation (utility bills, loan instalments) |
| **PSO** (Payment System Operator) | Operates a payment system or switch |
| **PSP** (Payment Service Provider) | Offers payment services to users (e-wallets, payment gateways) |
| **FMI** (Financial Market Infrastructure) | Payment systems, securities settlement systems, central counterparties, central securities depositories, trade repositories |
| **Interoperability** | Users of one provider can pay users of another (bank ↔ MFS ↔ PSP) |
| **Straight-Through Processing (STP)** | End-to-end automated processing with no manual intervention |

📝 **Clearing ≠ settlement.** Clearing works out **who owes whom**; settlement **moves the money**.

### 2.2 Large-value vs retail systems

| Basis | Large-value (wholesale) system | Retail system |
|---|---|---|
| Payments | Few, **high-value, time-critical** (interbank, money market, securities) | Many, **low-value** (salaries, bills, card and QR payments) |
| Settlement | Usually **RTGS** | Usually **deferred net settlement** in batches |
| Bangladesh example | **BD-RTGS** | **BEFTN, BACPS, NPSB**, Binimoy, MFS |
| Systemic importance | High: failure can spread through the financial system | Lower individually, but vital to the public |

### 2.3 RTGS vs deferred net settlement

| Basis | **RTGS** (Real-Time Gross Settlement) | **DNS** (Deferred Net Settlement) |
|---|---|---|
| Real-time | Each payment settles **immediately** | Payments accumulate and settle at **set times** (sessions) |
| Gross / net | **Gross**: each payment settled individually, in full | **Net**: only the net positions are settled |
| Liquidity needed | **High** (must fund every payment in full) | **Low** (netting can cut the amount by 90%+) |
| Settlement risk | **Eliminated** (immediate finality) | **Present**: if one participant cannot pay its net debit, the netting may have to be unwound |
| Use | High-value, urgent payments | Bulk, low-value payments |
| Bangladesh | **BD-RTGS** | BACPS, BEFTN, NPSB |

**Liquidity tools in RTGS:** an **intraday liquidity facility (ILF)** from the central bank (usually against collateral such as government securities), queuing, and **liquidity-saving mechanisms** that offset queued payments to avoid **gridlock**.

**Hybrid systems** combine RTGS with continuous offsetting of queued payments.

### 2.4 Netting worked example (📝)

Four interbank payments in one clearing session: **A → B 100**, **B → C 70**, **C → A 50**, **B → A 30** (Tk crore).

| Bank | Pays | Receives | **Net position** |
|---|---|---|---|
| A | 100 | 50 + 30 = 80 | **−20** (net payer) |
| B | 70 + 30 = 100 | 100 | **0** |
| C | 50 | 70 | **+20** (net receiver) |

Gross value **Tk 250** is settled with a single **Tk 20** transfer from A to C. Net positions always sum to zero.

- **Bilateral netting:** net between each pair of participants.
- **Multilateral netting:** each participant's net against all others (as above); used by clearing houses.

### 2.5 Risks in payment systems

| Risk | Meaning |
|---|---|
| **Credit risk** | A counterparty **never pays** (insolvent) |
| **Liquidity risk** | A counterparty **pays late** although it is solvent (temporary shortage of funds) |
| **Settlement risk** | A general term for credit + liquidity risk in settlement; in FX it is **Herstatt risk** (one leg paid, the other not) |
| **Operational risk** | System failures, human error, cyber-attacks, fraud |
| **Legal risk** | Unclear laws or unenforceable rules (e.g. finality not protected by law) |
| **Systemic risk** | One participant's failure causes others to fail in a chain reaction |

📝 **Herstatt risk** is named after Bankhaus Herstatt (Germany, 1974), which was closed after receiving Deutsche Marks but before paying US dollars to its counterparties.

### 2.6 International standards

- **PFMI (Principles for Financial Market Infrastructures, 2012)** by **CPMI** (Committee on Payments and Market Infrastructures, part of the BIS) and **IOSCO**: **24 principles** covering legal basis, governance, risk management, settlement finality, money settlement, operational risk, access, efficiency and transparency. Central banks, Bangladesh Bank included, use them to oversee systemically important systems.
- **BIS (Bank for International Settlements)**, Basel, Switzerland: the "central bank of central banks"; it hosts the CPMI and the Basel Committee.
- **Basel III** concerns bank capital and liquidity (not payment systems); **FATF** concerns AML/CFT.

---

## 🔴 3. Bangladesh payment systems

### 3.1 Overview

| System | What it does | Settlement type | Launched |
|---|---|---|---|
| **BACH** | Bangladesh Automated Clearing House = **BACPS + BEFTN** | Deferred net | 2010–11 |
| **BACPS** | Automated **cheque** clearing by **image-based cheque truncation** | Deferred net, in sessions | **October 2010** |
| **BEFTN** | **Batch** electronic **credit and debit transfers** (salary, dividends, pensions, bills, government payments) | Deferred net, in sessions | **February 2011** |
| **NPSB** | National Payment Switch Bangladesh: interbank **ATM/POS** card transactions, **interbank fund transfer** and internet-banking transfers | Deferred net | **2012** |
| **BD-RTGS** | **High-value, time-critical** payments settled **individually and in real time** | **Real-time gross** | **October 2015** |
| **Bangla QR** | National **interoperable QR standard** for merchant payments (EMVCo-based) | Through participants' systems | **2021** |
| **Binimoy** | **Interoperable Digital Transaction Platform (IDTP)** linking banks, MFS and PSPs | Through Bangladesh Bank | **2022** |
| **TakaPay** | **National domestic debit card scheme**, routed through NPSB | Through NPSB | **2023** |

```
                       Bangladesh Bank (settlement in banks' current accounts)
                                           |
       +-------------------+---------------+--------------+------------------+
       |                   |               |              |                  |
    BD-RTGS              BACH            NPSB          Binimoy          MFS, PSPs,
  high-value,       +------+------+   cards (ATM,    bank <-> MFS     agent banking,
  real-time gross   |             |   POS), IBFT,    <-> PSP          Bangla QR
                  BACPS         BEFTN  TakaPay       interoperability
                (cheques)    (batch EFT)
```

### 3.2 BACH: BACPS and BEFTN

**BACPS (Bangladesh Automated Cheque Processing System):**
- Uses **cheque truncation**: the **physical cheque stays with the presenting (collecting) bank**; its **scanned image plus MICR data** travel electronically to the paying bank.
- **MICR** (Magnetic Ink Character Recognition) line printed at the bottom of the cheque encodes the **cheque number, routing number, account number and transaction code**; it is read by machines.
- Replaced the manual clearing house, where physical cheques were exchanged; clearing time fell from days to the same or next day.
- Sessions: **high-value** and **regular-value** cheque clearing sessions. Results are netted and settled in banks' accounts at Bangladesh Bank.

**BEFTN (Bangladesh Electronic Funds Transfer Network):**
- Handles **credit transfers** (payroll, dividends, pensions, foreign remittance credit, vendor payments, government payments) and **debit transfers** (utility bills, insurance premiums, loan instalments, with the payer's authorisation).
- **Batch-based**: transfers are cleared and **settled in scheduled sessions**, not instantly (📝 BEFTN is **not** real-time).
- Cheaper and faster than cheques; reduces paper handling and fraud.

### 3.3 BD-RTGS

- Settles **high-value and time-critical** payments **one by one, immediately, in central-bank money**, with **finality**.
- Used for interbank money-market deals, large customer payments, securities settlement and government payments.
- Handles **BDT and selected foreign currencies**.
- Operates during set business hours on working days; banks need enough balance (or intraday liquidity) for each payment.
- 📝 Eliminates **settlement risk** of netting but needs **more liquidity**.

### 3.4 NPSB (National Payment Switch Bangladesh)

- Before NPSB, ATM networks were fragmented (a card worked only at its own bank's or its consortium's machines).
- NPSB makes **cards interoperable**: a customer of bank A can use bank B's **ATM** or **POS** terminal. It also provides **interbank fund transfer (IBFT)** through internet and app banking and routes **TakaPay** transactions.
- Operated by Bangladesh Bank's **Payment Systems Department**.

### 3.5 Binimoy, Bangla QR and TakaPay

- **Binimoy (Interoperable Digital Transaction Platform):** one platform that lets money move seamlessly between **bank accounts, MFS wallets and PSP accounts** (e.g. bank account → another provider's mobile wallet), using a common address/identifier. Aim: full interoperability and a cash-light economy.
- **Bangla QR:** a single national **merchant-presented QR** standard based on the **EMVCo QR specification**. One QR code at a shop accepts payment from any participating bank app, MFS or PSP wallet, instead of separate QR codes for each provider.
  - **Merchant-presented mode:** the customer scans the merchant's QR and approves the payment in their app.
  - **Customer-presented mode:** the merchant scans a QR shown on the customer's phone.
  - **Static QR** (same code for every payment; customer enters the amount) vs **dynamic QR** (generated per transaction with the amount included).
- **TakaPay:** Bangladesh's **own domestic card scheme** (debit), processed through **NPSB**. A domestic scheme keeps local transactions and their data **inside the country**, lowers fees paid to international schemes and saves foreign exchange. (India's equivalent is **RuPay**; China's is **UnionPay**.)

### 3.6 Legal framework and identifiers

- **Payment and Settlement Systems Act, 2024** is the main law for payment systems. Before it, the **Bangladesh Payment and Settlement Systems Regulations 2014** applied. Licences: **PSO** and **PSP** from Bangladesh Bank.
- **MFS** operate under Bangladesh Bank's MFS regulations (bank-led model).
- **Bank routing number:** **9 digits**, identifying the bank and branch for domestic clearing (BACPS, BEFTN). Different from a SWIFT **BIC** (8 or 11 characters, international).
- **Currency code:** BDT; numeric code **050** (USD = 840, EUR = 978).
- **Other infrastructure:** **CIB** (Credit Information Bureau) at Bangladesh Bank collects borrower data and provides **credit reports**; Bangladesh Bank's online reporting systems collect returns from banks.

---

## 🔴 4. MFS, agent banking and digital channels

### 4.1 Mobile Financial Services (MFS)

**MFS** provide e-money wallets on a mobile phone (app or **USSD**) for cash-in, cash-out, person-to-person (P2P) transfers, merchant payments, bill payments, salary and government allowance payments (G2P), and inward remittances.

**Models:**

| Model | Who holds the licence | Example |
|---|---|---|
| **Bank-led** | A **bank** (or its subsidiary); mobile operators provide only the communication channel | **Bangladesh** |
| **Telco (MNO)-led** | A mobile network operator | Kenya's **M-Pesa** (Safaricom, 2007) |
| Hybrid / non-bank-led | Non-bank e-money institutions under central-bank licence | Several countries |

📝 **Bangladesh follows the bank-led model.** MFS started in **2011**.

| Provider | Linked to | USSD code |
|---|---|---|
| **bKash** | Subsidiary of **BRAC Bank** | `*247#` |
| **Rocket** | **Dutch-Bangla Bank**'s MFS | `*322#` |
| **Nagad** | Digital financial service of the **Bangladesh Post Office** (launched **2019**) | `*167#` |

**Key MFS concepts:**
- **E-money** in wallets is backed 1:1 by money kept in **trust/settlement accounts** at scheduled banks; the provider cannot lend it out.
- **Cash-in/cash-out (CICO) agents** convert cash ↔ e-money at shops across the country. **Distributors** manage agents' liquidity.
- **USSD** (Unstructured Supplementary Service Data) works on basic phones **without internet**, important for rural users.
- **Interoperability:** MFS ↔ bank and MFS ↔ MFS transfers through **Binimoy**/NPSB; merchant payments via **Bangla QR**.
- **Mobile banking vs MFS:** mobile banking = app access to an **existing bank account**; MFS = a **separate e-money wallet**, often for people without bank accounts.

### 4.2 Agent banking

- Banks provide **basic banking services through contracted agents' outlets** (shops, small businesses) in areas without branches: **account opening, deposits, withdrawals, fund transfers, inward remittance payout, utility bills, small loan collection**, and social safety-net payments.
- Bangladesh Bank issued agent banking guidelines in **2013**; services began in **2014**.
- Transactions are online and real-time, using **biometric (fingerprint) authentication** and receipts.
- 📝 **Agent banking agents** act for a **bank** (customers hold bank accounts); **MFS agents** handle **e-money** cash-in/cash-out.

### 4.3 Other digital channels

| Channel | Description |
|---|---|
| **Internet banking** | Web-based access to accounts: statements, fund transfer (BEFTN, NPSB, RTGS), bill payment |
| **Mobile (app) banking** | Bank's smartphone app; may use biometrics, device binding and OTP |
| **ATM** | Cash withdrawal, balance enquiry; **CRM** (Cash Recycling Machine) also accepts deposits |
| **POS / mPOS / SoftPOS** | Card terminals at merchants; mPOS attaches to a phone; SoftPOS turns an NFC phone into a terminal |
| **Payment gateway** | Lets e-commerce sites accept cards, MFS and internet-banking payments (e.g. SSLCOMMERZ in Bangladesh); carries payment data securely between the merchant, acquirer and networks |
| **Payment aggregator** | Onboards many small merchants under its own merchant account |
| **E-wallet / PSP** | Non-bank payment apps licensed as PSPs |
| **G2P payments** | Government-to-person transfers (allowances, stipends) directly to bank or MFS accounts, reducing leakage |

**E-commerce safety tools:** **escrow** (the buyer's payment is held and released to the seller **only after delivery** is confirmed), **cash on delivery**, 3-D Secure for cards.

---

## 🔴 5. AML/CFT, KYC and e-KYC

### 5.1 Money laundering and terrorist financing

- **Money laundering (ML):** making **illegally obtained money look legitimate**.
- **Terrorist financing (TF):** providing funds for terrorism; the money may be **clean or dirty** (the concern is its **use**, not its source).

**Three stages of money laundering (📝):**

| Stage | What happens | Example |
|---|---|---|
| **1. Placement** | Dirty cash **enters** the financial system | Many small cash deposits; buying chips at a casino |
| **2. Layering** | Funds moved through **complex transactions** to hide the trail | Rapid transfers between accounts and countries, shell companies, over/under-invoicing |
| **3. Integration** | Money **returns** to the criminal looking legitimate | Buying property, business investment, luxury goods |

**Common techniques and terms:**
- **Structuring / smurfing:** splitting cash into many deposits **just below the reporting threshold**, often from different places, then moving it out quickly.
- **Trade-Based Money Laundering (TBML):** over- or under-invoicing imports/exports, multiple invoicing, misdescribed goods.
- **Hundi / hawala:** **informal, unregulated** cross-border money transfer that bypasses the banking channel; illegal in Bangladesh; undermines foreign-exchange reserves and AML controls.
- **Shell company:** a company with no real operations, used to hide ownership. **Beneficial owner:** the natural person who ultimately owns or controls a customer.
- **Money mule:** a person who lets criminals move money through their account.

### 5.2 Legal and institutional framework

| Item | Fact |
|---|---|
| **Money Laundering Prevention Act, 2012** | Main AML law of Bangladesh (with later amendments and rules) |
| **Anti-Terrorism Act, 2009** | Covers terrorist financing |
| **BFIU (Bangladesh Financial Intelligence Unit)** | Bangladesh's national **FIU**; receives and analyses **STRs/SARs** and **CTRs**, issues AML/CFT instructions and the **e-KYC guidelines**, and shares intelligence with law enforcement and foreign FIUs |
| Reporting organisations | Banks, NBFIs, insurers, MFS providers, capital-market intermediaries, money changers and certain businesses must comply and appoint compliance officers (CAMLCO in banks) |
| **FATF** (Financial Action Task Force, founded 1989 by the G7) | Sets the international AML/CFT standards: the **40 Recommendations**; publishes "grey" and "black" lists |
| **APG** (Asia/Pacific Group on Money Laundering) | FATF-style regional body; Bangladesh is a member and is evaluated through **mutual evaluations** |
| **Egmont Group** | Global network of FIUs for secure information exchange; BFIU is a member |

### 5.3 Reports

| Report | When |
|---|---|
| **STR / SAR** (Suspicious Transaction / Activity Report) | Whenever a transaction or activity **looks suspicious**, regardless of amount |
| **CTR** (Cash Transaction Report) | **Cash** transactions at or above a threshold set by BFIU, regardless of suspicion |

📝 **Tipping-off** (telling a customer that an STR was filed) is an offence.

### 5.4 KYC and customer due diligence

**KYC (Know Your Customer):** identifying and verifying customers and understanding their business so that unusual activity can be spotted.

| Level | When | What |
|---|---|---|
| **CDD** (Customer Due Diligence) | Standard customers | Identify and verify identity (NID, photo, address), purpose of account, source of funds, **beneficial owner** |
| **SDD** (Simplified Due Diligence) | Low-risk customers/products (small-value accounts, basic MFS wallets) | Fewer checks, with limits on use |
| **EDD** (Enhanced Due Diligence) | **High-risk**: **PEPs**, high-risk countries, complex structures, unusual large transactions | Senior management approval, source of wealth/funds, closer monitoring |

- **PEP (Politically Exposed Person):** a person with a prominent public function (senior politicians, senior officials, judges, military officers, executives of state-owned enterprises) **plus family members and close associates**. Requires **EDD**.
- **Transaction Profile (TP):** expected monthly transaction volume declared at account opening, used to spot unusual activity.
- **Ongoing monitoring** and **periodic KYC review** (more often for high-risk customers).
- **Sanctions screening:** checking customers and transactions against **UN Security Council** and other sanctions lists.
- **Risk-based approach (RBA):** controls proportionate to the assessed risk (FATF principle).

### 5.5 e-KYC

**e-KYC** opens accounts **remotely in minutes**: the customer's **NID data and a live photo (or fingerprint)** are matched electronically against the **Election Commission** database (the national ID server), with **liveness detection** to stop photo spoofing. It is used for MFS wallets, bank accounts and simplified accounts, and greatly supports financial inclusion. BFIU issues the e-KYC guidelines.

### 5.6 Transaction monitoring red flags

Sudden large cash deposits inconsistent with the customer's profile; many small deposits just under the threshold; rapid in-and-out movement (pass-through accounts); dormant account suddenly active; transfers to high-risk countries; many third-party deposits into one account; customer reluctant to provide information.

---

## 🟠 6. Cards and card security

### 6.1 Parties and models

| Party | Role |
|---|---|
| **Cardholder** | Uses the card |
| **Issuer** | **Cardholder's bank**: issues the card, **approves or declines** transactions, bills the cardholder |
| **Merchant** | Accepts the card |
| **Acquirer** | **Merchant's bank**: provides terminals/gateway, sends transactions to the network, pays the merchant |
| **Card network (scheme)** | Routes messages and sets rules: **Visa, Mastercard, UnionPay, JCB, Amex**, domestic schemes (**TakaPay**, RuPay) |
| Processor | Technical processing on behalf of issuers/acquirers |

- **Four-party (open) model:** issuer and acquirer are different banks (Visa, Mastercard).
- **Three-party (closed) model:** the scheme is both issuer and acquirer (American Express, Discover traditionally).

### 6.2 Transaction flow

```
              (1) card + PIN / tap
   Cardholder ----------------------> Merchant terminal
                                            | (2) authorisation request
                                            v
                                        Acquirer --(3)--> Card network --(4)--> Issuer: checks
                                                                                balance, limit,
                                                                                PIN, cryptogram,
                                        Acquirer <-(6)--- Card network <-(5)--- approve/decline
                                            |
                                            v (7) approved: receipt printed

   Later: CLEARING (transaction details exchanged) and SETTLEMENT (issuer pays acquirer
          through the scheme's settlement bank; acquirer pays the merchant minus MDR)
```

1. **Authorisation:** real-time approval; the issuer **blocks (holds)** the amount.
2. **Clearing:** batch exchange of transaction details.
3. **Settlement:** funds move from issuer to acquirer, then to the merchant.

**Fees:**
- **MDR (Merchant Discount Rate):** fee the **merchant pays its acquirer**, as a percentage of each card sale.
- **Interchange fee:** part of the MDR that the **acquirer pays the issuer**.
- Scheme fees go to the network.

### 6.3 Card types

| Type | Funds from |
|---|---|
| **Debit card** | The cardholder's own bank account (money leaves immediately) |
| **Credit card** | A credit line from the issuer; repay later (interest if not paid in full by the due date) |
| **Prepaid card** | Money loaded in advance (gift cards, travel cards) |
| Virtual card | Card number for online use only, no plastic |
| Co-branded card | Issued with a retailer or airline |
| Corporate / commercial card | For business expenses |

### 6.4 Card numbers

- **PAN (Primary Account Number):** usually **16 digits** (12–19 allowed).
- **BIN/IIN (Bank/Issuer Identification Number):** the **first 6–8 digits**, identifying the issuer.
- **MII (Major Industry Identifier):** the first digit.

| First digit(s) | Scheme |
|---|---|
| **4** | **Visa** |
| **51–55, 2221–2720** | **Mastercard** |
| 34, 37 | American Express (15 digits) |
| 62 | UnionPay |
| 35 | JCB |

- **Luhn algorithm (mod 10):** the last digit is a **check digit** that catches typing errors (not fraud). From the right, double every second digit (subtract 9 if the result is above 9), add all digits; the total must be a multiple of 10.\
  Example: for `7992739871_` the check digit is **3** (`79927398713` sums to 70 ✓).
- **CVV/CVC:** CVV1 is on the magnetic stripe; **CVV2/CVC2** (3 digits on the back, 4 on the front for Amex) proves card possession for online payments. **It must never be stored** after authorisation.

### 6.5 Card security technologies

| Technology | What it does |
|---|---|
| **EMV chip** (Europay, Mastercard, Visa) | The chip generates a **unique cryptogram (ARQC)** for each transaction, so copied data cannot be reused; makes **cloned magnetic-stripe cards** useless at chip terminals. **Chip and PIN** |
| **Liability shift** | If a fraud happens on a chip card at a non-chip terminal, liability moves to the party that did not adopt EMV |
| **Contactless (NFC)** | Tap-to-pay using EMV contactless; small payments may not need a PIN |
| **3-D Secure** (Visa Secure, Mastercard Identity Check) | Extra authentication (**OTP or app approval**) for online **card-not-present** payments; shifts fraud liability toward the issuer |
| **Tokenisation** | A device- or merchant-specific **token** replaces the real PAN (Apple Pay, Google Pay, card-on-file); each payment uses a one-time cryptogram, so a merchant breach does not expose card numbers |
| **PIN block + HSM** | PIN is encrypted inside the PIN pad and verified only inside **HSMs** |
| **PCI DSS** | Security standard for anyone storing, processing or transmitting card data (see `06_Security_Notes` §11.5) |
| **PCI PIN, PCI PTS** | Standards for PIN handling and PIN-entry devices |

### 6.6 Card fraud and disputes

- **Skimming:** a hidden device on an ATM/POS copies magnetic-stripe data; a hidden camera or fake keypad captures the PIN. Defences: EMV, anti-skimming devices, PIN shields.
- **Card-not-present (CNP) fraud:** stolen card details used online (defence: 3-D Secure, CVV2, velocity checks).
- Lost/stolen cards, counterfeit cards, **account takeover**, card-testing (many small attempts to test stolen numbers), friendly fraud (cardholder falsely disputes).
- **Chargeback:** the cardholder disputes a transaction and the **issuer reverses it through the card network**, debiting the acquirer/merchant (reasons: fraud, goods not received, duplicate charge).
- **Reversal** (cancelled before settlement) vs **refund** (merchant returns money after settlement).

---

## 🟠 7. Cross-border payments, SWIFT and ISO 20022

### 7.1 Correspondent banking

Banks without a direct presence abroad hold accounts with each other to make international payments.

| Account | Meaning (from a Bangladeshi bank's view) |
|---|---|
| **Nostro** | "**Our** account with you": a Bangladeshi bank's **foreign-currency account held at a foreign bank** (e.g. its USD account at a New York bank) |
| **Vostro** | "**Your** account with us": a **foreign bank's taka account** held at the Bangladeshi bank |
| Loro | "Their account with you": a third bank's account, referred to by two other banks |

📝 The 2016 heist targeted **Bangladesh Bank's nostro-type account at the Federal Reserve Bank of New York** (see `06_Security_Notes` §13).

- **Nostro reconciliation:** daily matching of the bank's own records with the correspondent's statements (MT940/950 or camt.053); unmatched items must be investigated quickly.

### 7.2 SWIFT

- **SWIFT (Society for Worldwide Interbank Financial Telecommunication):** a **member-owned cooperative** founded in **1973**, headquartered in **Belgium** (La Hulpe). It provides a **secure financial messaging network** used by over 11,000 institutions.
- 📝 SWIFT **carries payment instructions**; it does **not hold accounts, move money or settle**. Settlement happens through **correspondent accounts** and central-bank systems.
- **BIC (Business Identifier Code, "SWIFT code"):** **8 or 11 characters** = **bank code (4 letters) + country code (2 letters) + location code (2) + optional branch code (3)**. An 8-character BIC refers to the head office (branch "XXX").

**Common SWIFT MT messages:**

| Message | Purpose |
|---|---|
| **MT103** | **Single customer credit transfer** (e.g. a remittance from a person or company) |
| **MT202** | **Bank-to-bank** (financial institution) transfer; MT202 COV carries customer details for cover payments |
| MT199 / MT299 | Free-format messages |
| **MT700** | Issue of a **documentary credit (letter of credit)** |
| MT760 | Guarantee / standby LC |
| MT940 / MT950 | Customer / bank **statement** |
| MT300 | Foreign-exchange confirmation |

MT categories: 1xx customer payments, 2xx FI transfers, 3xx FX, 4xx collections, 5xx securities, 7xx documentary credits, 9xx cash management.

**SWIFT gpi (global payments innovation, 2017):** **end-to-end tracking** of cross-border payments using a unique transaction reference (**UETR**), faster same-day credit and **fee transparency**.

**SWIFT CSP (Customer Security Programme, 2016):** mandatory security controls (CSCF) with annual attestation, launched after the Bangladesh Bank heist.

### 7.3 ISO 20022

**ISO 20022** is a global standard for financial messaging that uses **rich, structured data** (usually **XML**). SWIFT moved cross-border payments from MT to ISO 20022 "MX" messages; the **MT/MX coexistence period for cross-border payments ended in November 2025**. Many RTGS systems (including newer domestic systems) use ISO 20022.

| ISO 20022 message | Purpose (similar MT) |
|---|---|
| **pacs.008** | FI-to-FI customer credit transfer (≈ MT103) |
| **pacs.009** | FI credit transfer (≈ MT202) |
| pacs.002 | Payment status report |
| pacs.004 | Payment return |
| **pain.001** | Customer credit-transfer initiation (customer to bank) |
| **camt.053** | Bank-to-customer statement (≈ MT940) |
| camt.054 | Debit/credit notification |

**Message families:** **pain** (payment initiation), **pacs** (payments clearing and settlement), **camt** (cash management).

**Benefits:** structured names and addresses improve **AML and sanctions screening**, higher **STP**, richer remittance information, interoperability across systems.

**ISO 8583** (card messages) is a different standard: see §8.

### 7.4 FX settlement, DvP and PvP

- **PvP (Payment versus Payment):** both currency legs of an FX trade settle **simultaneously**, removing **Herstatt risk**. **CLS Bank** (Continuous Linked Settlement, 2002) does this for major currencies.
- **DvP (Delivery versus Payment):** securities are delivered **if and only if** payment is made, removing principal risk in securities settlement.

### 7.5 Major payment systems abroad

| System | Country / region | Type |
|---|---|---|
| **Fedwire** | USA | RTGS (Federal Reserve) |
| CHIPS | USA | Large-value, private, netting-based |
| **FedNow** | USA | Instant retail payments (**2023**) |
| **CHAPS** | UK | RTGS (Bank of England) |
| Faster Payments | UK | Instant retail (2008) |
| **TARGET2 / T2** | Euro area | RTGS (Eurosystem); T2 replaced TARGET2 in 2023 |
| SEPA | Euro area | Euro credit transfers and direct debits; SEPA Instant |
| **UPI** | India | Instant mobile account-to-account payments (**2016**, NPCI) |
| **PIX** | Brazil | Instant payments (**2020**, central bank) |
| CIPS | China | Cross-border RMB payments |
| M-Pesa | Kenya | Telco-led mobile money (2007) |

**G20 roadmap for cross-border payments:** targets for cheaper, faster, more transparent and more accessible cross-border payments; linking fast payment systems (e.g. BIS **Project Nexus**) and multi-CBDC platforms are among the solutions.

### 7.6 Remittances

- Inward **remittances** from expatriate workers are a major source of Bangladesh's foreign exchange. Formal channels: banks, exchange houses abroad, MFS wallets (remittance credited directly to a bKash/Nagad/Rocket wallet), BEFTN for account credit, spot cash at branches and agent outlets.
- The government has encouraged formal channels with **incentives** (the rate changes by circular) to compete with **hundi**.
- **FATF Recommendation 16 ("travel rule")** requires originator and beneficiary information to travel with wire transfers (extended to virtual-asset transfers).

---

## 🟠 8. Banking technology

### 8.1 Core Banking System (CBS)

- A **Core Banking System** processes all branches' accounts **centrally and in real time** on one system, allowing **"any-branch banking"** (deposit or withdraw at any branch, consistent balances everywhere). "CORE" is often expanded as **C**entralized **O**nline **R**eal-time **E**xchange.
- Before CBS, each branch kept its own database, and inter-branch transactions were slow and reconciled manually.
- **Modules:** customer information (CIF), deposits, loans, general ledger (GL), payments, trade finance, treasury, interest and charges, reporting.
- **Products:** **Finacle (Infosys)**, **FLEXCUBE (Oracle)**, **T24/Transact (Temenos)**, **BaNCS (TCS)**, and several locally developed systems.
- **Surrounding systems:** internet/mobile banking, card management system, ATM/POS switch, payment hubs (RTGS, BEFTN, NPSB interfaces), SWIFT interface, AML system, treasury system, data warehouse, middleware/**API gateway** or ESB.

### 8.2 Key processes and terms

- **EOD/BOD (End of Day / Beginning of Day):** batch jobs such as **interest accrual, charge posting, standing instructions, report generation and date roll-over** to the next business date. EOD failures delay the next day's operations, so they are closely monitored.
- **STP (Straight-Through Processing):** end-to-end automated processing without manual intervention.
- **Maker-checker:** one user enters, another approves (dual control).
- **Reconciliation:** matching records between systems (CBS vs switch, CBS vs nostro statements).
- **Suspense account:** temporary account for unidentified or unmatched entries.
- **Standing instruction:** recurring automatic transfer set up by the customer.

### 8.3 Card and ATM processing

- **ISO 8583:** the standard for **card transaction messages** between terminals, acquirers, switches and issuers. Each message has a **4-digit Message Type Indicator (MTI)**:

| MTI | Meaning |
|---|---|
| 0100 / 0110 | Authorisation request / response |
| **0200** / 0210 | **Financial transaction request** (e.g. ATM withdrawal) / response |
| 0400 / 0410 | **Reversal** request / response |
| 0800 / 0810 | Network management (sign-on, echo test, key exchange) |

- **PIN security:** the PIN is encrypted as a **PIN block** inside the **encrypting PIN pad (EPP)**, then verified or translated **only inside HSMs**; the clear PIN never appears in host software or logs.
- **ATM switch / EFT switch:** routes card transactions between ATMs/POS, the bank's CBS and networks (NPSB, Visa, Mastercard).

### 8.4 APIs and integration

- **API (Application Programming Interface):** a defined way for systems to exchange data. Banks expose APIs for open banking, fintech partnerships, MFS links, utility bill aggregators and corporate clients (host-to-host).
- **API gateway:** manages authentication (OAuth 2.0, mutual TLS), rate limiting and logging.
- **Middleware / ESB (Enterprise Service Bus):** connects the CBS with surrounding systems.

### 8.5 Resilience

Primary **data centre** and geographically separate **DR site**, regular DR drills, high availability for payment systems, defined RPO/RTO (see `12_Cloud_Notes`), 24 × 7 monitoring, **BCP** for branch and channel outages.

---

## 🔴 9. CBDC (Central Bank Digital Currency)

### 9.1 Definition

A **CBDC** is a **digital form of sovereign money**, denominated in the national unit of account, **issued by the central bank and a direct liability of the central bank**.

| Basis | CBDC | Commercial-bank deposit | E-money (MFS) | Stablecoin | Bitcoin |
|---|---|---|---|---|---|
| Issuer | **Central bank** | Commercial bank | E-money issuer | Private firm | None (decentralised) |
| Liability of | **Central bank** | Commercial bank | Issuer | Issuer | **Nobody** |
| Legal tender | Yes (if so declared) | No (but convertible to cash) | No | No | No (except where declared) |
| Credit risk | **None** | Bank's risk (deposit insurance) | Issuer's risk (trust account) | Reserve and issuer risk | No issuer; high price volatility |
| Value | Fixed 1:1 with currency | Fixed | Fixed | Pegged (can de-peg) | Market price |
| Regulated | Central bank itself | Banking regulation | Central-bank licence | Varies | Mostly unregulated/restricted |

### 9.2 Retail vs wholesale CBDC

| Basis | **Retail CBDC** | **Wholesale CBDC** |
|---|---|---|
| Users | **General public and businesses** | **Financial institutions only** |
| Use | Everyday payments (a digital equivalent of cash) | **Interbank payments, securities settlement (DvP), cross-border FX (PvP)** |
| Builds on | New form of public money | The **reserves** banks already hold at the central bank, on a new platform |
| Key issues | Privacy, bank disintermediation, inclusion, offline use | Interoperability, settlement finality, tokenised assets |
| Examples | Sand Dollar, eNaira, e-CNY, e₹-R | e₹-W, multi-CBDC projects (mBridge) |

### 9.3 Design choices

**1. Architecture (who does what):**

| Model | Central bank's role | Intermediaries' role |
|---|---|---|
| **Direct (one-tier)** | Issues CBDC, keeps all accounts, handles all payments and customers | None |
| **Two-tier / hybrid** | **Issues** CBDC and keeps a record of retail holdings (in the hybrid model) | **Distribute** CBDC, do **KYC** and customer service, run wallets |
| **Intermediated (indirect)** | Issues and keeps only wholesale records | Hold retail claims and handle payments |

📝 **Most central banks prefer the two-tier model**: it keeps commercial banks involved, uses their KYC and customer service, and spares the central bank from handling millions of retail customers. **China's e-CNY** uses a two-tier model.

**2. Access: account-based vs token-based**

| Account-based | Token-based |
|---|---|
| Verifies the **identity of the account holder** (like bank deposits) | Verifies the **validity of the token** itself (like cash) |
| Easier AML/KYC | Better **privacy** and **offline** use |
| Needs identity infrastructure | Risk of double-spending offline; AML concerns |

**3. Other choices:**
- **Technology:** centralised database or **DLT** (distributed ledger); a CBDC does **not have to** use blockchain.
- **Remuneration:** interest-bearing or not (most designs: **no interest** to limit competition with deposits).
- **Holding limits** per person (to prevent large flights from bank deposits).
- **Privacy:** tiered (small payments more private) while keeping AML/CFT controls.
- **Offline payments:** device-to-device without network connectivity (useful in remote areas and outages; preventing double-spending is a key challenge).
- **Programmability:** "**programmable money**" with built-in rules (subsidies spendable only on food; automatic conditional payments). Raises questions about freedom of use; most central banks say they will not restrict how ordinary money is used.
- **Interoperability** with existing payment systems and other CBDCs.

### 9.4 Motivations (benefits)

- **Payment efficiency:** faster, cheaper, 24 × 7 payments; competition with private systems.
- **Financial inclusion:** basic digital money for people without bank accounts.
- **Resilience:** a public backup if private payment systems fail.
- **Keeping public money relevant** as cash use declines and private digital money (big-tech, stablecoins) grows; **monetary sovereignty**.
- **Cross-border efficiency:** multi-CBDC platforms could make cross-border payments cheaper and faster (one of the strongest cases for **wholesale** CBDC).
- Reduced cost of printing, storing and transporting cash; better traceability against the informal economy (depending on design).
- Programmable government transfers (G2P).

### 9.5 Risks and challenges

| Risk | Explanation | Mitigation |
|---|---|---|
| **Bank disintermediation** | Depositors move money from bank deposits into CBDC, especially in a crisis (**digital bank run**), reducing banks' funding for loans | **Holding limits**, **no or low interest**, tiered remuneration, two-tier distribution |
| **Privacy** | The central bank or state might see every transaction | Tiered privacy, data-protection law, privacy-enhancing technology |
| **Cyber and operational risk** | A national-scale target; outages affect everyone | Strong security, resilience, offline capability |
| Cost and complexity | Building and running national infrastructure | Phased pilots |
| Financial stability and monetary policy | Changes in the money supply's structure | Careful design and calibration |
| Exclusion | People without smartphones or literacy | Feature-phone/USSD, cards, offline options |
| AML/CFT | Especially for token-based or offline designs | Limits and KYC tiers |

### 9.6 Global examples

| Country | CBDC | Status / note |
|---|---|---|
| **The Bahamas** | **Sand Dollar** | **First nationwide retail CBDC (October 2020)** |
| Eastern Caribbean | DCash | Pilot (2021) |
| **Nigeria** | **eNaira** | Launched **2021**; very low adoption |
| Jamaica | JAM-DEX | Launched 2022 |
| **China** | **e-CNY** (digital renminbi) | Large pilot by the **People's Bank of China** since 2020; two-tier model |
| **India** | **e₹** (digital rupee) | **e₹-W (wholesale) pilot November 2022**, **e₹-R (retail) pilot December 2022** (Reserve Bank of India) |
| Euro area | Digital euro | ECB preparation phase |
| USA | – | The US government ruled out a US retail CBDC in 2025 |
| Multi-CBDC | **Project mBridge** | Multi-CBDC platform for cross-border payments (central banks of China, Hong Kong, Thailand, UAE, later Saudi Arabia; started under the BIS Innovation Hub) |

Many other central banks, Bangladesh Bank included, have studied CBDC; check bb.org.bd for Bangladesh Bank's current position before the exam.

---

## 🟠 10. Crypto-assets, stablecoins and blockchain in finance

### 10.1 Crypto-assets

- **Cryptocurrency:** a digital asset recorded on a **blockchain**, secured by cryptography, usually with **no central issuer** (Bitcoin: Satoshi Nakamoto white paper 2008, launched 2009, maximum supply 21 million). Blockchain mechanics (hashing, PoW/PoS, smart contracts) are in `11_EmergingTech_Notes`.
- **Not money in the economic sense:** highly volatile value, limited acceptance, no issuer backing.
- **Bangladesh position:** crypto is **not legal tender**; dealing in it can breach **foreign-exchange and AML laws**. **Bangladesh Bank issued public cautions in 2014, 2017 and 2022** advising people to avoid virtual currencies.
- **El Salvador** made Bitcoin legal tender in **2021** (the first country to do so); acceptance was later made **voluntary (2025)** under an IMF programme.

### 10.2 Stablecoins and tokenised deposits

| Type | Description |
|---|---|
| **Fiat-backed stablecoin** | Pegged 1:1 to a currency (usually USD) and backed by reserves: **USDT (Tether)**, **USDC (Circle)** |
| Crypto-backed | Over-collateralised with other crypto (DAI) |
| **Algorithmic** | Keeps its peg through algorithms and incentives, not reserves; **TerraUSD (UST) collapsed in 2022** |
| **Tokenised deposit** | A **commercial-bank deposit represented on a ledger**; remains a regulated **bank liability** with deposit protection |

📝 Stablecoins are issued by **non-bank firms** with varying reserve quality; a tokenised deposit is **bank money**; a CBDC is **central-bank money**.

### 10.3 Crypto ecosystem terms

- **Exchange:** platform to buy/sell crypto. **Custodial wallet:** a third party (exchange) holds the private keys ("not your keys, not your coins"; the **FTX** collapse in 2022 showed the risk). **Non-custodial (self-custody) wallet:** the user holds the keys. **Hot wallet** (online) vs **cold wallet** (offline hardware/paper).
- **VASP (Virtual Asset Service Provider):** FATF's term for exchanges, wallet providers and similar businesses; subject to AML rules and the **travel rule**.
- **DeFi (Decentralised Finance):** lending, trading and other financial services run by **smart contracts** without intermediaries (Uniswap, Aave). Risks: code bugs, hacks, no consumer protection.
- **NFT (Non-Fungible Token):** a unique token representing ownership of a digital or physical item.
- **ICO (Initial Coin Offering):** fundraising by selling new tokens (many were scams).
- **Asset tokenisation:** representing real-world assets (bonds, property, deposits) as tokens on a ledger for faster settlement and fractional ownership.

### 10.4 Blockchain/DLT uses in finance

- **Trade finance:** digital letters of credit and shared document platforms reduce paper and fraud.
- **Cross-border payments and remittances**, wholesale CBDC trials (several central banks found **DLT feasible** for interbank settlement but raised questions about **scalability, privacy and settlement finality**).
- **KYC sharing** between banks, **securities settlement** (DvP on tokenised assets), syndicated loans.
- Banks generally use **permissioned (private) DLTs** such as **Hyperledger Fabric** or Corda rather than public blockchains.

---

## 🟢 11. Fintech concepts and business models

### 11.1 Definitions

- **Fintech:** the **FSB** (Financial Stability Board) defines it as **technology-enabled innovation in financial services** that results in new business models, applications, processes or products with a material effect on financial markets, institutions and services.
- **RegTech:** technology that helps **regulated firms comply** with rules (automated regulatory reporting, AML screening, KYC).
- **SupTech:** technology used by **supervisors/regulators** (a central bank analysing submitted data with analytics, automated data collection).
- **InsurTech** (insurance), **WealthTech** (investment management), **PropTech** (property), **LendTech** (lending).

### 11.2 Business models

| Model | Description |
|---|---|
| **Open banking** | Banks **share customer-permitted account data and payment initiation with third parties through standard APIs**. The EU's **PSD2** (Revised Payment Services Directive) made it mandatory in Europe. Enables account aggregation and third-party payment apps |
| Open finance | Extends open banking to investments, insurance and pensions |
| **BaaS (Banking-as-a-Service)** | Licensed banks expose banking capabilities (accounts, payments, cards) through **APIs** so non-banks can offer them |
| **Embedded finance** | Financial services built into non-financial apps (a ride-hailing app with a wallet, "buy now pay later" at checkout) |
| **Digital bank / neobank** | A bank operating mainly or entirely through **digital channels without branches**. **Bangladesh Bank issued a Digital Bank guideline in 2023** to license such banks |
| **BNPL (Buy Now, Pay Later)** | Split a purchase into short-term instalments, often interest-free, at the point of sale |
| **P2P lending** | Platforms **match individual lenders directly with borrowers**, handling credit assessment and servicing |
| **Crowdfunding** | Raising small amounts from many people (reward, donation, equity, debt) |
| **Robo-advisor** | Algorithm-based portfolio building and rebalancing at low cost |
| **Super-app** | One app offering payments, shopping, transport, lending (WeChat, Alipay) |
| **Alternative credit scoring** | Using non-traditional data (mobile wallet usage, utility payments) to score people with no credit history |
| Microfinance-tech | Digital disbursement and collection for microfinance institutions |

### 11.3 Regulatory approaches to innovation

- **Regulatory sandbox:** fintech firms **test innovative products with real customers under relaxed rules, close supervision and set limits** (number of customers, time). Pioneered by the **UK FCA in 2016**; many central banks now run sandboxes.
- **Innovation hub / office:** a regulator's contact point to guide fintechs.
- **Proportionate regulation:** "same activity, same risk, same rules".

### 11.4 Technologies behind fintech

AI/ML (credit scoring, fraud detection, chatbots), big data analytics, cloud computing, APIs, mobile and USSD, biometrics (e-KYC), QR codes and NFC, blockchain/DLT, RPA (back-office automation). Details in `11_EmergingTech_Notes`.

### 11.5 Financial inclusion

**Financial inclusion** means individuals and businesses have **access to useful, affordable financial services** (payments, savings, credit, insurance) delivered responsibly. In Bangladesh, **MFS and agent banking greatly expanded access**, along with simplified accounts (e.g. Tk 10 accounts for farmers) and e-KYC. Barriers: lack of documents, distance, cost, digital and financial literacy, trust, gender gaps.

---

## 🟢 12. Digital-finance fraud and consumer protection

### 12.1 Common frauds

| Fraud | How it works | Defence |
|---|---|---|
| **SIM swap** | Fraudster gets the victim's mobile number moved to a new SIM, so **OTPs and USSD access go to the fraudster** | Check **SIM-change dates** before high-risk transactions, app-bound device binding, alerts |
| **Social engineering / vishing** | "I am calling from your MFS provider; tell me your PIN/OTP" | Awareness: providers **never** ask for PIN/OTP |
| **Wrong-transfer scam** | "I sent money to you by mistake, please return it" (the original transfer was fake or reversed) | Check the actual balance/statement |
| **Account takeover** | Stolen credentials used to log in | MFA, device binding, behavioural analytics |
| **Money mules** | Accounts/wallets rented to criminals to move funds | e-KYC, monitoring of pass-through activity |
| **Phishing sites and fake apps** | Imitate bank or MFS login pages | Official app stores, domain checks |
| **Merchant fraud** | Fake merchants, collusion to cash out | Merchant KYC and monitoring |
| **Insider fraud** | Staff misuse of access | Maker-checker, access reviews, audit trails |

**Fraud-detection rules:** **velocity checks** (unusually many or large transactions in a short time), **geolocation mismatch** (impossible travel between two transactions), first-time high-value transfer to a new beneficiary, transactions at unusual hours, new device plus a high-value transfer. Modern systems add **machine-learning anomaly detection**.

### 12.2 Consumer protection

- Clear disclosure of fees and terms; **transaction alerts** (SMS/app) for every debit.
- Complaint handling and dispute resolution within set times; escalation to Bangladesh Bank's **customer services/complaint** channels.
- Data privacy and security of customer information.
- Fair treatment, no misleading marketing, financial literacy programmes.

---

## ⚠️ 13. Exam traps and quick revision

### Exam traps

1. **BEFTN is batch**, not real-time; **BD-RTGS** is real-time **gross** settlement.
2. **BACPS** clears **cheques** by **image truncation** (the paper cheque stays with the presenting bank); BEFTN clears **electronic transfers**.
3. **Clearing** calculates obligations; **settlement** moves the money.
4. RTGS **removes settlement risk** but needs **more liquidity**; netting saves liquidity but keeps settlement risk.
5. **SWIFT is messaging**, not settlement; it holds no accounts.
6. BIC = **8 or 11** characters; domestic routing number = **9** digits.
7. **Nostro** = our account abroad (with you); **vostro** = your account with us.
8. Bangladesh MFS is **bank-led**, not telco-led (M-Pesa is telco-led).
9. bKash `*247#` (BRAC Bank) · Rocket `*322#` (Dutch-Bangla Bank) · Nagad `*167#` (Post Office, 2019).
10. Money-laundering stages: **placement → layering → integration**.
11. An **STR** depends on **suspicion**, not amount; a **CTR** depends on the **cash amount**.
12. **PEPs** need **enhanced** due diligence; e-KYC matches against the **Election Commission** NID database.
13. **Issuer** = cardholder's bank; **acquirer** = merchant's bank; MDR is paid by the **merchant**.
14. Card starting with **4** = Visa; **5** = Mastercard. **Luhn** catches typing errors, not fraud.
15. **EMV** chip stops **cloning** of magnetic-stripe data; **3-D Secure** protects **online (CNP)** payments.
16. A **CBDC** is a **central-bank liability**; a stablecoin and an MFS balance are **not**.
17. **Retail** CBDC = public; **wholesale** CBDC = financial institutions only. Most designs are **two-tier**.
18. The biggest CBDC risk to banks is **disintermediation**; mitigations are **holding limits** and **no interest**.
19. First nationwide retail CBDC = **Sand Dollar (Bahamas, 2020)**; e-CNY = China (PBoC); e₹ = India (RBI).
20. Crypto is **not legal tender** in Bangladesh; El Salvador made Bitcoin legal tender in 2021.

### Quick revision table

| Topic | Remember |
|---|---|
| BACH | BACPS (cheques, Oct 2010) + BEFTN (batch EFT, Feb 2011) |
| BD-RTGS | High-value, real-time gross, final; Oct 2015 |
| NPSB | Interbank ATM/POS + IBFT; 2012; routes TakaPay |
| New platforms | Bangla QR (2021) · Binimoy (2022) · TakaPay (2023) |
| Law | Payment and Settlement Systems Act 2024 · PSO vs PSP |
| AML | MLPA 2012 · ATA 2009 · BFIU · FATF 40 Recommendations · APG · Egmont |
| KYC levels | SDD (low risk) · CDD (standard) · EDD (high risk, PEPs) |
| Card parties | Cardholder · Issuer · Merchant · Acquirer · Scheme |
| Card flow | Authorisation → Clearing → Settlement |
| ISO standards | **ISO 8583** = card messages (MTI 0200) · **ISO 20022** = rich XML payments (pacs.008 ≈ MT103) |
| SWIFT | 1973, Belgium, messaging · MT103 customer · MT202 bank · MT700 LC · gpi UETR · CSP 2016 |
| Settlement safety | PvP (FX, CLS) · DvP (securities) · PFMI 24 principles |
| CBDC types | Retail vs wholesale · direct vs two-tier · account vs token |
| CBDC examples | Sand Dollar 2020 · eNaira 2021 · e-CNY (PBoC) · e₹-W Nov 2022, e₹-R Dec 2022 |
| Fintech terms | RegTech (firms comply) · SupTech (regulators supervise) · Open banking (PSD2 APIs) · Sandbox (UK FCA 2016) |
| Fast payments abroad | UPI 2016 · PIX 2020 · FedNow 2023 |
