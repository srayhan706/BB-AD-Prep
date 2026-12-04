# 🔐 Cybersecurity, Secure Programming and Data Security: Revision Notes for Bangladesh Bank AD (ICT)

> **Priority:** Rank **6 of 12** · 🔴 **P1** · about **5–6 of 70** Preliminary MCQs; a central bank always asks about security, and the 2016 heist is a favourite.\
> **Practice:** `Preliminary/ICT/07 - Cybersecurity, Secure Programming and Data Security/Security_MCQ` · **Written:** `Written/ICT/08 - Cyber Security and Cryptography/Security_Written`\
> **Key:** 🔴 P1 = must know · 🟠 P2 = know well · 🟢 P3 = quick read

---

## 🔴 1. Security basics

- **CIA triad:** **Confidentiality** (only authorised people see data: encryption) · **Integrity** (data not altered: hashing, signatures) · **Availability** (accessible when needed: backups, redundancy, anti-DDoS).
- **AAA:** Authentication (who are you?) → Authorisation (what may you do?) → Accounting (what did you do? logs).
- **Authentication factors:** something you **know** (password, PIN) · **have** (card, OTP token) · **are** (fingerprint). **MFA** = two or more **different** factors (password + PIN is still one factor).
- **Principles:** least privilege · separation of duties (**maker-checker** in banks) · defence in depth · need to know · fail securely.

| Access control | Who decides | Example |
|---|---|---|
| DAC | Owner of the resource | File permissions in Windows/Linux |
| MAC | System, by security labels | Military "Top Secret" |
| **RBAC** | Role of the user | Teller vs manager in a bank |
| ABAC | Attributes (time, location, device) | "Only from office network, 9–5" |

## 🔴 2. Cryptography

| | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared secret key | Public + private key pair |
| Speed | Fast (bulk data) | Slow (key exchange, signatures) |
| Keys for n users | n(n − 1)/2 | 2n |
| Examples | DES, 3DES, **AES**, Blowfish, RC4 | **RSA**, ECC, Diffie-Hellman, DSA |

| Algorithm | Key facts |
|---|---|
| DES | 56-bit key, 64-bit block, 16 rounds (broken) |
| 3DES | 112/168-bit effective key, three DES passes |
| **AES** | 128-bit block; 128/192/256-bit keys → **10/12/14 rounds**; Rijndael |
| **RSA** | Security from **factoring** large n = p × q |
| Diffie-Hellman | Key **exchange** only (discrete logarithm); vulnerable to MITM without authentication |
| ECC | Same strength as RSA with much smaller keys (mobile, cards) |

**RSA mini-example:** p = 3, q = 11 → n = 33, φ(n) = 20; e = 3; d = 7 (3 × 7 = 21 ≡ 1 mod 20).\
Encrypt m = 4: c = 4³ mod 33 = **31**. Decrypt: 31⁷ mod 33 = **4** ✓.

- **Classical:** Caesar (shift), substitution, transposition (rearrange), Vigenère (polyalphabetic), one-time pad (unbreakable if key is random, as long as message, used once).
- **Block modes:** ECB (same block → same ciphertext, leaks patterns) · CBC (IV + chaining) · CTR · **GCM** (encryption + integrity).

## 🔴 3. Hashing, signatures and PKI

| Hash | Output size |
|---|---|
| MD5 | 128 bits (broken) |
| SHA-1 | 160 bits (broken) |
| SHA-256 / SHA-512 | 256 / 512 bits (SHA-2) |

**Hash properties:** one-way · fixed-length output · collision-resistant · avalanche effect. Store passwords as **salted** slow hashes (bcrypt, Argon2); salt defeats rainbow tables.

| Goal | Sender uses | Receiver uses |
|---|---|---|
| Confidentiality | **Receiver's public** key to encrypt | Own private key to decrypt |
| Digital signature | **Own private** key to sign the hash | Sender's public key to verify |

- A digital signature gives **authentication, integrity and non-repudiation**, but **not** confidentiality. **HMAC** gives integrity + authentication with a shared key (no non-repudiation).
- **PKI:** CA issues **X.509** certificates (binds public key to identity); RA verifies identity; revoked certificates via **CRL** or **OCSP**.
- **TLS:** asymmetric crypto to authenticate the server and agree a key, then **symmetric** encryption for the data. HTTPS = HTTP over TLS (443).

## 🔴 4. Malware and attacks

| Malware | Key point |
|---|---|
| Virus | Attaches to a host file; needs user action |
| Worm | **Self-replicates over networks**, no host needed |
| Trojan | Looks legitimate, hides a malicious payload |
| Ransomware | Encrypts files, demands payment (WannaCry 2017) |
| Rootkit | Hides deep in OS/kernel to keep access |
| Spyware / keylogger | Steals information / keystrokes |
| Botnet | Network of infected "zombies" under a C&C server (used for DDoS) |
| Logic bomb | Triggers on a condition or date |
| Backdoor | Secret way in that bypasses authentication |

| Attack | Key point |
|---|---|
| Phishing family | Phishing (mass email) · spear phishing (targeted) · **whaling** (executives) · **vishing** (voice) · **smishing** (SMS) · **pharming** (DNS poisoning to fake site) |
| DoS / DDoS | Flood a service (SYN flood, ping flood); DDoS uses many sources |
| MITM | Intercepts traffic (ARP spoofing, rogue Wi-Fi) |
| Password | Brute force · dictionary · credential stuffing · rainbow table |
| Others | Replay, session hijacking, social engineering, zero-day, **APT** (long, stealthy, targeted), insider threat |

## 🔴 5. Secure programming and web attacks

| Attack | How | Fix |
|---|---|---|
| **SQL injection** | `' OR '1'='1` in input changes the query | **Parameterised queries / prepared statements**, input validation, least-privilege DB account |
| **XSS** | Injected script runs in other users' browsers (stored, reflected, DOM) | Output encoding, input validation, Content Security Policy, HttpOnly cookies |
| **CSRF** | Tricks a logged-in user's browser into sending a request | Anti-CSRF tokens, SameSite cookies, re-authentication |
| Buffer overflow | Writing past an array's end (e.g. `gets`) | Bounds checking, `fgets`, ASLR, stack canaries |
| Command injection | Input passed to a shell | Avoid shell calls, allow-list input |
| IDOR | Changing an ID in the URL to see others' data | Server-side authorisation checks |

**OWASP Top 10 (2021):** A01 Broken Access Control · A02 Cryptographic Failures · A03 Injection · A04 Insecure Design · A05 Security Misconfiguration · A06 Vulnerable and Outdated Components · A07 Identification and Authentication Failures · A08 Software and Data Integrity Failures · A09 Security Logging and Monitoring Failures · A10 SSRF.\
**Secure coding rules:** validate input (allow-list), encode output, no hard-coded secrets, least privilege, safe error messages, log security events.

## 🔴 6. Bangladesh context

- **Bangladesh Bank heist (February 2016):** attackers compromised BB's systems and sent **35 fraudulent SWIFT payment messages** (about US$951 million) to the **Federal Reserve Bank of New York**; most were stopped, but **US$81 million** went to RCBC accounts in the **Philippines** (casinos). Attributed to the **Lazarus Group**. SWIFT then launched the **Customer Security Programme (CSP)**.
- **Laws:** ICT Act 2006 → Digital Security Act 2018 → Cyber Security Act 2023 → **Cyber Security Ordinance 2025**. The ICT Act 2006 still governs e-signatures and the Controller of Certifying Authorities (CCA).
- **BGD e-GOV CIRT:** national computer incident response team. Bangladesh Bank issues the ICT Security Guideline for banks.

## 🟠 7. Network security

| Control | What it does |
|---|---|
| Packet-filter firewall | Checks IP/port/protocol per packet (stateless) |
| Stateful firewall | Tracks connection state |
| Proxy / application firewall, WAF | Inspects application data (L7); WAF protects web apps |
| NGFW | Firewall + IPS + app awareness |
| **IDS** | **Detects** and alerts (passive, out of band) |
| **IPS** | **Blocks** (inline) |
| DMZ | Zone for public-facing servers between two firewalls |
| Honeypot | Decoy to attract and study attackers |
| SIEM / SOC | Collects and correlates logs / team that monitors 24×7 |

- **Detection methods:** signature-based (known attacks) vs anomaly-based (unknown, more false positives).
- **VPN / IPsec:** **AH** = integrity + authentication (no encryption) · **ESP** = encryption + integrity. Transport mode protects payload; tunnel mode protects the whole packet (site-to-site).

## 🟢 8. Data security and standards

- **Tokenisation** (replace data with a meaningless token) · **masking** (`XXXX-1234`) · **DLP** (stops data leaving) · **HSM** (tamper-resistant hardware for keys and PINs).
- Encrypt data **at rest** and **in transit**; classify data (public, internal, confidential, restricted). **3-2-1 backup:** 3 copies, 2 media, 1 off-site.
- **Standards:** ISO/IEC **27001** (ISMS) · **PCI DSS** (card data) · NIST CSF (Govern, Identify, Protect, Detect, Respond, Recover).

## ⚠️ Exam traps

- A **worm** spreads by itself; a **virus** needs a host and user action.
- Signing uses the **sender's private** key; encrypting for secrecy uses the **receiver's public** key.
- Hashing is not encryption: it cannot be reversed.
- IDS detects; IPS prevents.
- Diffie-Hellman exchanges keys; it does not encrypt messages.
