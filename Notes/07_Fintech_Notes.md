# 💳 Fintech, Payment Systems and CBDC: Revision Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **7 of 12** · 🔴 **P1** · about **3–5 of 70** Preliminary MCQs. **New in circular 95/2026** and Bangladesh Bank's own business, so expect questions.\
> **Practice:** `Preliminary/ICT/12 - Fintech, Payment Systems and CBDC/Fintech_MCQ` (no written bank yet)\
> **Key:** 🔴 P1 = must know · 🟠 P2 = know well · 🟢 P3 = quick read\
> ⚠️ Launch years and limits change by circular: recheck on **bb.org.bd** before the exam.

---

## 🔴 1. Bangladesh payment systems

| System | What it does | Launched |
|---|---|---|
| **BACH** | Bangladesh Automated Clearing House = **BACPS** + **BEFTN** | 2010–11 |
| **BACPS** | Automated **cheque** clearing by **image-based cheque truncation** (scanned image + MICR data) | Oct 2010 |
| **BEFTN** | **Batch** electronic credit/debit transfers: salary, dividends, pensions, bills (settles in sessions, not instantly) | Feb 2011 |
| **BD-RTGS** | **High-value, time-critical** payments settled **one by one in real time** (gross) with finality | Oct 2015 |
| **NPSB** | National Payment Switch: interbank ATM/POS card use and online interbank fund transfer | 2012 |
| **Binimoy** | Interoperable digital transaction platform linking banks, MFS and PSPs | 2022 |
| **Bangla QR** | National interoperable merchant QR standard (EMVCo-based) | 2021 |
| **TakaPay** | National domestic debit card scheme, routed through NPSB | 2023 |

- **Law:** **Payment and Settlement Systems Act, 2024** (earlier: Payment and Settlement Systems Regulations 2014). Licences: **PSO** (operates a payment system/switch) and **PSP** (offers payment services such as e-wallets).
- **Clearing** = exchanging and calculating obligations · **Settlement** = actual transfer of funds (in banks' accounts at Bangladesh Bank).
- **Bank routing number** = 9 digits (domestic); SWIFT BIC is for international transfers.

## 🔴 2. CBDC (Central Bank Digital Currency)

- **Definition:** digital sovereign money that is a **direct liability of the central bank** (bank deposits are liabilities of commercial banks; Bitcoin is nobody's liability).
- **Retail CBDC:** for the public's everyday payments. **Wholesale CBDC:** only for financial institutions (interbank, securities settlement).
- **Two-tier (hybrid) model:** central bank issues; commercial banks/PSPs distribute and do KYC.
- **Account-based** (verify the holder's identity) vs **token-based** (verify the token, like cash; better privacy and offline use).

| Country | CBDC |
|---|---|
| The Bahamas | **Sand Dollar** (first nationwide retail CBDC, 2020) |
| Nigeria | eNaira (2021) |
| China | **e-CNY** (PBoC pilot, two-tier) |
| India | **e₹-W** wholesale (Nov 2022) and **e₹-R** retail (Dec 2022) pilots |

- **Benefits:** payment efficiency, financial inclusion, resilience, keeps public money relevant as cash declines, cheaper cross-border payments (multi-CBDC platforms).
- **Risks:** **bank disintermediation** (deposits flow out of banks; mitigated by holding limits and zero/low interest), privacy, cyber risk, cost.
- **Programmable money:** payments with built-in rules (e.g. subsidy spendable only on food).
- **Crypto in Bangladesh:** **not legal tender**; Bangladesh Bank warned the public in 2014, 2017 and 2022. El Salvador made Bitcoin legal tender (2021). **Stablecoin** = private crypto pegged to an asset (USDT, USDC); **tokenised deposit** = bank deposit on a ledger (still a bank liability).

## 🔴 3. MFS, agent banking and AML/KYC

- **MFS in Bangladesh = bank-led model:** a bank or its subsidiary holds the licence; mobile operators only provide the channel. **bKash** (BRAC Bank subsidiary, `*247#`), **Rocket** (Dutch-Bangla Bank, `*322#`), **Nagad** (Bangladesh Post Office digital service, `*167#`, 2019).
- **Mobile banking** = app access to an existing bank account; **MFS** = separate e-money wallet (backed by trust accounts at banks).
- **Agent banking:** basic services (deposit, withdrawal, remittance, account opening) through agents' outlets; guidelines **2013**, services from **2014**.
- **e-KYC:** remote account opening by matching NID + live photo against the **Election Commission** database.
- **BFIU** (Bangladesh Financial Intelligence Unit): national FIU under the **Money Laundering Prevention Act 2012** and **Anti-Terrorism Act 2009**; receives **STRs** (suspicious) and CTRs; issues e-KYC guidelines.
- **Money-laundering stages:** **placement → layering → integration**. Structuring/smurfing = many small deposits below the reporting threshold. **PEP** (politically exposed person) needs **enhanced due diligence**. **Hundi** = informal, illegal cross-border transfer.
- **CIB** (Credit Information Bureau) at Bangladesh Bank provides borrowers' credit reports.

## 🟠 4. Settlement, SWIFT and cross-border

| | RTGS (gross) | DNS (deferred net) |
|---|---|---|
| Settlement | Each payment, immediately | Net positions at set times |
| Liquidity needed | High (intraday liquidity facility helps) | Low |
| Settlement risk | Eliminated | One failure can unwind the net |

**Netting example:** A → B 100, B → C 70, C → A 50, B → A 30.\
A: −100 + 50 + 30 = **−20** · B: +100 − 70 − 30 = **0** · C: +70 − 50 = **+20** → Tk 250 gross settles with **one Tk 20** transfer.

- **SWIFT:** secure financial **messaging** network (member cooperative, Belgium); it carries instructions, it does **not** move money. **BIC** = **8 or 11** characters (bank 4 + country 2 + location 2 + branch 3).
- **ISO 20022:** rich structured XML messages replacing SWIFT MT; MT/MX coexistence for cross-border payments ended **November 2025**. **SWIFT gpi:** end-to-end tracking with a **UETR**.
- **Nostro** = "our account with you" (our foreign-currency account abroad) · **Vostro** = "your account with us".
- **DvP** (securities delivered only if paid) · **PvP** (both currency legs together; **CLS Bank** reduces FX/Herstatt risk).
- **PFMI (2012):** 24 principles for financial market infrastructures, used by central banks to oversee payment systems. **Settlement finality:** settled transfers are irrevocable.
- **Risks:** liquidity risk (pays late but solvent) · credit risk (never pays) · operational · systemic.
- **Foreign fast payment systems:** India **UPI** (2016) · Brazil **PIX** (2020) · USA **FedNow** (2023). BDT currency code: **BDT / 050**.

## 🟠 5. Cards

- **Parties:** cardholder · **issuer** (cardholder's bank, approves/declines) · merchant · **acquirer** (merchant's bank) · card network/scheme (routes).
- **MDR** = fee the merchant pays the acquirer (% of sale); part goes to the issuer as **interchange**.
- **EMV** = Europay, Mastercard, Visa chip standard; a unique cryptogram per transaction stops cloned-stripe fraud. **3-D Secure** = extra OTP/app step for online (card-not-present) payments.
- **PCI DSS:** industry security standard for anyone handling card data (not a law).
- **BIN/IIN** = first 6–8 digits (issuer). 4 = Visa · 5 (and 2221–2720) = Mastercard · 34/37 = Amex · 62 = UnionPay. **Luhn** check digit catches typing errors.
- **Tokenisation** (Apple/Google Pay): device token replaces the card number. **Chargeback:** issuer reverses a disputed transaction through the network. **Skimming:** hidden reader copies card data at ATM/POS.

## 🟠 6. Banking technology

- **Core Banking System (CBS):** centralised real-time processing → "any-branch banking". Products: Finacle (Infosys), FLEXCUBE (Oracle), T24/Transact (Temenos), BaNCS (TCS).
- **ISO 8583:** card transaction messages (MTI, e.g. **0200** = financial request). ISO 20022 = bank-to-bank payments.
- **PIN security:** PIN encrypted as a **PIN block** in the PIN pad, verified inside an **HSM**.
- **EOD:** batch jobs (interest accrual, charges, reports, date roll-over). **STP:** end-to-end processing without manual work.
- **Payment gateway:** lets e-commerce sites accept cards/MFS/internet banking. **Escrow:** money held until delivery is confirmed.
- **Fraud:** SIM swap (OTPs go to fraudster), velocity checks (many transactions in a short time), geolocation mismatch.

## 🟢 7. Fintech concepts

- **Fintech** (FSB): technology-enabled innovation in financial services. **RegTech** = compliance tools for firms; **SupTech** = supervision tools for regulators.
- **Open banking:** banks share customer-permitted data and payment initiation via APIs (EU PSD2). **BaaS / embedded finance:** banks expose services through APIs to non-banks.
- **Digital bank:** branchless bank; Bangladesh Bank issued a Digital Bank guideline in **2023**.
- **Regulatory sandbox:** test products with real customers under relaxed rules (UK FCA, 2016). Others: BNPL, P2P lending, crowdfunding, insurtech, robo-advisors.
- **Financial inclusion:** affordable access to payments, savings, credit and insurance for the unbanked (MFS and agent banking drove it in Bangladesh).

## ⚠️ Exam traps

- BEFTN is **batch**, not real-time; BD-RTGS is real-time **gross**.
- SWIFT is **messaging**, not settlement.
- Bangladesh MFS is **bank-led**, not telco-led.
- A CBDC is a central-bank liability; a stablecoin is **not**.
- Crypto is **not** legal tender in Bangladesh.
