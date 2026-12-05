# 🔐 Cybersecurity, Secure Programming & Data Security: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Secure Programming; Cybersecurity; Data Security* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: CIA triad, AuthN/AuthZ, access control · Symmetric/asymmetric crypto, AES, DES, RSA · Hashing, digital signature, PKI, TLS · Firewall, IDS/IPS, VPN · Malware, phishing, DoS · SQLi, XSS, CSRF · MFA, auditing
> (Reference texts: William Stallings *Cryptography and Network Security*; OWASP Top 10 (2021); OWASP Secure Coding Practices)
>
> **How to use:** Part A is the core bank carried over from the topic notes; Part B is a newer practice set. Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. Security Principles, AuthN, AuthZ, Access Control](#a1-security-principles-authn-authz-access-control)
  - [A2. Cryptography: Symmetric, Asymmetric, AES, DES, RSA](#a2-cryptography-symmetric-asymmetric-aes-des-rsa)
  - [A3. Hashing, Digital Signature, Certificates, PKI, TLS](#a3-hashing-digital-signature-certificates-pki-tls)
  - [A4. Network Security: Firewall, IDS/IPS, VPN](#a4-network-security-firewall-idsips-vpn)
  - [A5. Malware and Attacks](#a5-malware-and-attacks)
  - [A6. Web Attacks, MFA, Auditing](#a6-web-attacks-mfa-auditing)
- [Part B: Practice Set](#part-b-practice-set)
  - [B1. Security Fundamentals, Governance and Bangladesh Context](#b1-security-fundamentals-governance-and-bangladesh-context)
  - [B2. Cryptography](#b2-cryptography)
  - [B3. Hashing, Digital Signatures and PKI](#b3-hashing-digital-signatures-and-pki)
  - [B4. Network and System Security](#b4-network-and-system-security)
  - [B5. Malware and Attacks](#b5-malware-and-attacks)
  - [B6. Secure Programming (OWASP)](#b6-secure-programming-owasp)
  - [B7. Data Security and Privacy](#b7-data-security-and-privacy)
  - [B8. Previous-Exam Questions](#b8-previous-exam-questions)

---

# Part A: Core MCQs

## A1. Security Principles, AuthN, AuthZ, Access Control

**1.** ⭐ The CIA triad stands for:
- (a) Confidentiality, Integrity, Availability
- (b) Control, Identity, Access
- (c) Cryptography, Integrity, Authentication
- (d) Confidentiality, Identity, Authorization

<details><summary>Answer</summary>

**(a).** Extended goals: Authenticity, Accountability, **Non-repudiation**.
</details>

**2.** ⭐ A DDoS attack primarily violates:
- (a) Confidentiality
- (b) Integrity
- (c) Availability
- (d) Non-repudiation

<details><summary>Answer</summary>

**(c) Availability.** Eavesdropping → confidentiality; tampering → integrity.
</details>

**3.** ⭐ Authentication answers ______, authorization answers ______.
- (a) "What can you do?", "Who are you?"
- (b) "Who are you?", "What are you allowed to do?"
- (c) "Where are you?", "When?"
- (d) Both answer "Who are you?"

<details><summary>Answer</summary>

**(b).** Authentication comes **first**, then authorization. AAA = Authentication, Authorization, Accounting.
</details>

**4.** A fingerprint scan is an example of authentication by:
- (a) Something you know
- (b) Something you have
- (c) Something you are
- (d) Somewhere you are

<details><summary>Answer</summary>

**(c) Something you are** (biometric). Know = password/PIN; Have = smart card, OTP token, phone.
</details>

**5.** ⭐ An access-control model where the owner decides who can access a resource is:
- (a) MAC
- (b) DAC
- (c) RBAC
- (d) ABAC

<details><summary>Answer</summary>

**(b) DAC (Discretionary).** MAC (Mandatory) = system-enforced labels (Top Secret/Secret), used by military (Bell-LaPadula). RBAC = permissions via roles (most common in banks). ABAC = attribute/policy-based.
</details>

**6.** The Bell-LaPadula model enforces:
- (a) Integrity: no read down, no write up
- (b) Confidentiality: no read up, no write down
- (c) Availability
- (d) Non-repudiation

<details><summary>Answer</summary>

**(b) Confidentiality** ("simple security property": no read up; "*-property": no write down). **Biba** is the integrity model (no read down, no write up).
</details>

**7.** ⭐ Granting a user only the permissions needed to do their job is the principle of:
- (a) Defense in depth
- (b) Least privilege
- (c) Separation of duties
- (d) Security through obscurity

<details><summary>Answer</summary>

**(b) Least privilege.** Separation of duties = no single person controls a whole critical process (maker-checker in banking). Defense in depth = multiple layers of controls.
</details>

**8.** Non-repudiation ensures that:
- (a) Data is encrypted
- (b) A sender cannot deny having sent a message
- (c) The system is always available
- (d) Passwords are strong

<details><summary>Answer</summary>

**(b)** Provided by **digital signatures**.
</details>

## A2. Cryptography: Symmetric, Asymmetric, AES, DES, RSA

**9.** ⭐ In symmetric-key cryptography:
- (a) Different keys are used for encryption and decryption
- (b) The same secret key is used for encryption and decryption
- (c) No key is used
- (d) Only hashing is used

<details><summary>Answer</summary>

**(b) Same key.** Fast; problem is **key distribution**. Examples: DES, 3DES, AES, Blowfish, RC4, ChaCha20.
</details>

**10.** ⭐ 🧮 How many keys are needed for n = 100 users to communicate pairwise using symmetric cryptography?
- (a) 100
- (b) 200
- (c) 4950
- (d) 10000

<details><summary>Answer</summary>

**(c) 4950** = n(n − 1)/2 = 100 × 99 / 2. With asymmetric cryptography: **2n = 200** keys (one key pair per user).
</details>

**11.** ⭐ DES uses a key of effective length:
- (a) 64 bits
- (b) 56 bits
- (c) 128 bits
- (d) 256 bits

<details><summary>Answer</summary>

**(b) 56 bits** (64 bits including 8 parity bits), 64-bit block, **16 rounds**, Feistel structure. Broken by brute force (1998/99).
</details>

**12.** ⭐ AES has a block size of ______ and key sizes of ______.
- (a) 64 bits; 56 bits
- (b) 128 bits; 128, 192 or 256 bits
- (c) 256 bits; 512 bits
- (d) 128 bits; 64 bits only

<details><summary>Answer</summary>

**(b).** Rounds: **10 / 12 / 14** for 128/192/256-bit keys. Based on **Rijndael** (Daemen & Rijmen), a substitution-permutation network (not Feistel). Round steps: SubBytes, ShiftRows, MixColumns, AddRoundKey.
</details>

**13.** Triple DES with three independent keys has a nominal key length of:
- (a) 56 bits
- (b) 112 bits
- (c) 168 bits
- (d) 192 bits

<details><summary>Answer</summary>

**(c) 168 bits** (effective security ≈ 112 bits due to meet-in-the-middle). Operation: Encrypt-Decrypt-Encrypt (EDE).
</details>

**14.** ⭐ In public-key cryptography, to send a confidential message to Bob, Alice encrypts with:
- (a) Alice's private key
- (b) Alice's public key
- (c) Bob's public key
- (d) Bob's private key

<details><summary>Answer</summary>

**(c) Bob's public key;** only Bob's private key can decrypt. For a **signature**, Alice uses **her own private key**, and anyone verifies with her public key.
</details>

**15.** ⭐ The security of RSA is based on the difficulty of:
- (a) Discrete logarithm
- (b) Factoring large integers (product of two primes)
- (c) Sorting
- (d) Hash collisions

<details><summary>Answer</summary>

**(b) Integer factorization.** Diffie-Hellman, ElGamal, DSA rely on **discrete logarithm**; ECC on elliptic-curve discrete log.
</details>

**16.** 🧮 In RSA with p = 5 and q = 11, φ(n) is:
- (a) 55
- (b) 40
- (c) 16
- (d) 50

<details><summary>Answer</summary>

**(b) 40:** n = 55, φ(n) = (p − 1)(q − 1) = 4 × 10 = 40.
</details>

**17.** Diffie-Hellman is used for:
- (a) Digital signatures
- (b) Key exchange over an insecure channel
- (c) Hashing
- (d) Encrypting bulk data

<details><summary>Answer</summary>

**(b) Key exchange.** Vulnerable to **man-in-the-middle** without authentication.
</details>

**18.** 🧮 Caesar cipher with shift 3: "BANK" becomes:
- (a) EDQN
- (b) YXKH
- (c) CBOL
- (d) EDNQ

<details><summary>Answer</summary>

**(a) EDQN:** B→E, A→D, N→Q, K→N. A substitution (monoalphabetic) cipher; transposition ciphers rearrange letters instead.
</details>

**19.** The only theoretically unbreakable cipher (if used correctly) is:
- (a) AES-256
- (b) One-Time Pad
- (c) RSA-4096
- (d) Vigenère

<details><summary>Answer</summary>

**(b) One-Time Pad:** truly random key, as long as the message, used once (Shannon's perfect secrecy).
</details>

**20.** ECC achieves security comparable to RSA with:
- (a) Much longer keys
- (b) Much shorter keys (e.g. 256-bit ECC ≈ 3072-bit RSA)
- (c) No keys
- (d) Symmetric keys only

<details><summary>Answer</summary>

**(b) Shorter keys** → faster, less power; popular in mobile and TLS (ECDHE, ECDSA).
</details>

## A3. Hashing, Digital Signature, Certificates, PKI, TLS

**21.** ⭐ A cryptographic hash function should NOT be:
- (a) One-way
- (b) Collision resistant
- (c) Reversible
- (d) Fixed-length output

<details><summary>Answer</summary>

**(c) Reversible.** Properties: preimage resistance, second-preimage resistance, collision resistance, avalanche effect.
</details>

**22.** ⭐ Output size of SHA-256 and MD5 respectively:
- (a) 256 bits, 128 bits
- (b) 160 bits, 128 bits
- (c) 256 bits, 160 bits
- (d) 512 bits, 64 bits

<details><summary>Answer</summary>

**(a) 256 bits and 128 bits.** SHA-1 = 160 bits (broken, SHAttered 2017). MD5 = broken (collisions). SHA-512 = 512 bits. SHA-3 = Keccak.
</details>

**23.** ⭐ A digital signature provides:
- (a) Confidentiality only
- (b) Authentication, integrity and non-repudiation
- (c) Availability
- (d) Compression

<details><summary>Answer</summary>

**(b).** Not confidentiality (the message can still be read). Sign = hash the message, encrypt hash with **sender's private key**.
</details>

**24.** HMAC provides:
- (a) Non-repudiation
- (b) Integrity and authentication using a shared secret key
- (c) Encryption
- (d) Key exchange

<details><summary>Answer</summary>

**(b).** MAC uses a shared key, so either party could have created it → **no non-repudiation**.
</details>

**25.** ⭐ Digital certificates follow the standard:
- (a) X.25
- (b) X.509
- (c) X.400
- (d) IEEE 802.11

<details><summary>Answer</summary>

**(b) X.509.** Contains subject name, subject's **public key**, issuer (CA), validity period, serial number, CA's **signature**.
</details>

**26.** In PKI, the entity that issues and signs certificates is the:
- (a) RA
- (b) CA
- (c) DNS
- (d) KDC

<details><summary>Answer</summary>

**(b) Certificate Authority.** RA (Registration Authority) verifies identity before the CA issues. Revocation: **CRL** or **OCSP**.
</details>

**27.** Salting a password before hashing mainly defends against:
- (a) DDoS
- (b) Rainbow-table and pre-computed dictionary attacks
- (c) Phishing
- (d) SQL injection

<details><summary>Answer</summary>

**(b).** Use slow password hashes: **bcrypt, scrypt, Argon2, PBKDF2**.
</details>

**28.** ⭐ In TLS, asymmetric cryptography is mainly used for ______ and symmetric for ______.
- (a) Bulk data; key exchange
- (b) Key exchange & authentication; bulk data encryption
- (c) Compression; hashing
- (d) Nothing; everything

<details><summary>Answer</summary>

**(b)** Hybrid design: public key is slow, symmetric is fast. HTTPS = HTTP over TLS (port 443). TLS 1.3 removed RSA key exchange; uses (EC)DHE for forward secrecy.
</details>

**29.** Perfect Forward Secrecy means:
- (a) Keys never expire
- (b) Compromise of the long-term private key does not reveal past session keys
- (c) Encryption is unbreakable
- (d) Certificates are free

<details><summary>Answer</summary>

**(b)** Achieved with **ephemeral Diffie-Hellman** (DHE/ECDHE).
</details>

## A4. Network Security: Firewall, IDS/IPS, VPN

**30.** ⭐ A firewall that tracks the state of connections is a:
- (a) Packet-filtering firewall
- (b) Stateful inspection firewall
- (c) Application gateway
- (d) Circuit-level gateway

<details><summary>Answer</summary>

**(b) Stateful.** Packet filter = stateless, checks headers (IP, port, protocol) at L3/L4. Application gateway (proxy) = L7. Next-Generation Firewall (NGFW) = DPI + IPS + app awareness.
</details>

**31.** ⭐ The network segment between the internal network and the Internet that hosts public servers is the:
- (a) VLAN
- (b) DMZ
- (c) Intranet
- (d) Honeypot

<details><summary>Answer</summary>

**(b) DMZ** (demilitarized zone): web, mail, DNS servers.
</details>

**32.** ⭐ IDS vs IPS:
- (a) IDS blocks; IPS only alerts
- (b) IDS detects and alerts (passive); IPS sits inline and blocks (active)
- (c) Both are the same
- (d) IPS is a type of antivirus

<details><summary>Answer</summary>

**(b).** Detection methods: **signature-based** (known attacks, low false positive) and **anomaly-based** (unknown/zero-day, more false positives). NIDS vs HIDS by location.
</details>

**33.** An alarm raised by an IDS for legitimate traffic is a:
- (a) True positive
- (b) False positive
- (c) False negative
- (d) True negative

<details><summary>Answer</summary>

**(b) False positive.** False negative = a real attack missed (more dangerous).
</details>

**34.** ⭐ IPsec's ESP protocol provides:
- (a) Only authentication
- (b) Confidentiality (encryption) plus integrity/authentication
- (c) Only compression
- (d) Routing

<details><summary>Answer</summary>

**(b)** ESP = encryption + optional authentication. **AH** = integrity + authentication only (no encryption). Modes: **transport** (payload only, host-to-host) and **tunnel** (whole packet, site-to-site VPN). Key exchange: **IKE**.
</details>

**35.** A decoy system designed to attract and study attackers is a:
- (a) DMZ
- (b) Honeypot
- (c) Proxy
- (d) Bastion host

<details><summary>Answer</summary>

**(b) Honeypot** (network of them = honeynet). Bastion host = hardened system exposed to attacks (e.g. firewall host).
</details>

**36.** A SIEM system is used for:
- (a) Encrypting disks
- (b) Collecting, correlating and analyzing security logs/events in real time
- (c) Load balancing
- (d) Code compilation

<details><summary>Answer</summary>

**(b)** Security Information and Event Management (e.g. Splunk, QRadar), core of a SOC.
</details>

## A5. Malware and Attacks

**37.** ⭐ Malware that self-replicates across networks without attaching to a host program is a:
- (a) Virus
- (b) Worm
- (c) Trojan
- (d) Rootkit

<details><summary>Answer</summary>

**(b) Worm** (e.g. WannaCry, Morris). **Virus** needs a host file and user action. **Trojan** disguises as legitimate software; doesn't self-replicate.
</details>

**38.** ⭐ Malware that encrypts victim data and demands payment is:
- (a) Spyware
- (b) Adware
- (c) Ransomware
- (d) Keylogger

<details><summary>Answer</summary>

**(c) Ransomware** (WannaCry 2017, exploiting SMB EternalBlue). Best defense: **offline/immutable backups**, patching, least privilege.
</details>

**39.** Malware that hides its presence and gives privileged access, often modifying the OS kernel, is a:
- (a) Rootkit
- (b) Worm
- (c) Logic bomb
- (d) Botnet

<details><summary>Answer</summary>

**(a) Rootkit.** Logic bomb = triggers on a condition/date. Botnet = network of compromised "zombie" machines controlled by C&C.
</details>

**40.** ⭐ An email that appears to come from a bank and asks the user to verify account details on a fake site is:
- (a) Spoofing only
- (b) Phishing
- (c) Pharming
- (d) Vishing

<details><summary>Answer</summary>

**(b) Phishing.** Spear phishing = targeted; Whaling = targets executives; Vishing = voice; Smishing = SMS; **Pharming** = redirecting users via DNS poisoning/hosts file.
</details>

**41.** A SYN flood attack exploits:
- (a) The DNS cache
- (b) The TCP three-way handshake (half-open connections)
- (c) SQL queries
- (d) ARP tables

<details><summary>Answer</summary>

**(b).** Defense: SYN cookies, rate limiting. Other DoS: Ping of Death, Smurf (ICMP broadcast amplification), DNS/NTP amplification.
</details>

**42.** An attacker secretly relays and possibly alters communication between two parties:
- (a) Replay attack
- (b) Man-in-the-middle attack
- (c) Brute force
- (d) Dictionary attack

<details><summary>Answer</summary>

**(b) MITM** (e.g. ARP spoofing, rogue Wi-Fi). Replay = re-sending captured valid data (defense: nonces, timestamps).
</details>

**43.** Tricking people into revealing confidential information through psychological manipulation is:
- (a) Social engineering
- (b) Cryptanalysis
- (c) Sniffing
- (d) Fuzzing

<details><summary>Answer</summary>

**(a) Social engineering:** phishing, pretexting, baiting, tailgating, quid pro quo.
</details>

**44.** An attack exploiting a vulnerability unknown to the vendor (no patch available) is a:
- (a) Zero-day attack
- (b) Brute-force attack
- (c) Replay attack
- (d) Birthday attack

<details><summary>Answer</summary>

**(a) Zero-day.** APT (Advanced Persistent Threat) = long-term stealthy targeted campaign (e.g. the 2016 Bangladesh Bank SWIFT heist by the Lazarus group).
</details>

## A6. Web Attacks, MFA, Auditing

**45.** ⭐ The input `' OR '1'='1` in a login form is an attempt at:
- (a) XSS
- (b) SQL Injection
- (c) CSRF
- (d) Buffer overflow

<details><summary>Answer</summary>

**(b) SQL Injection.** Best defense: **parameterized queries / prepared statements**, plus input validation, least-privilege DB accounts, WAF.
</details>

**46.** ⭐ Injecting a malicious script into a web page viewed by other users is:
- (a) CSRF
- (b) XSS (Cross-Site Scripting)
- (c) SQLi
- (d) Clickjacking

<details><summary>Answer</summary>

**(b) XSS.** Types: Stored (persistent), Reflected, DOM-based. Defense: output encoding/escaping, Content Security Policy (CSP), HttpOnly cookies.
</details>

**47.** ⭐ An attack forcing a logged-in user's browser to submit an unwanted request (e.g. fund transfer) is:
- (a) XSS
- (b) CSRF
- (c) SSRF
- (d) Session fixation

<details><summary>Answer</summary>

**(b) CSRF** (Cross-Site Request Forgery). Defense: anti-CSRF tokens, `SameSite` cookies, re-authentication for sensitive actions, checking Origin/Referer.
</details>

**48.** ⭐ Password + OTP sent to a mobile phone is an example of:
- (a) Single-factor authentication
- (b) Two-factor / multi-factor authentication
- (c) Biometric authentication
- (d) Single sign-on

<details><summary>Answer</summary>

**(b) 2FA/MFA** (know + have). Password + security question = still single-factor (both "know"). OTP types: TOTP (time-based, RFC 6238), HOTP (counter-based).
</details>

**49.** Writing more data into a buffer than it can hold, overwriting adjacent memory, is a:
- (a) Race condition
- (b) Buffer overflow
- (c) Integer underflow only
- (d) Memory leak

<details><summary>Answer</summary>

**(b) Buffer overflow.** Defenses: bounds checking, ASLR, DEP/NX bit, stack canaries, safe languages.
</details>

**50.** The OWASP Top 10 is a list of the most critical:
- (a) Network protocols
- (b) Web application security risks
- (c) Programming languages
- (d) Antivirus products

<details><summary>Answer</summary>

**(b).** 2021 list starts with **A01 Broken Access Control**, A02 Cryptographic Failures, A03 Injection.
</details>

**51.** Authorized simulated attack on a system to evaluate its security is:
- (a) Vulnerability scanning
- (b) Penetration testing
- (c) Auditing
- (d) Patching

<details><summary>Answer</summary>

**(b) Penetration testing** (black/grey/white-box). Vulnerability assessment identifies weaknesses without exploiting them.
</details>

**52.** A security audit mainly:
- (a) Writes new code
- (b) Systematically evaluates controls, policies and logs against a standard (e.g. ISO 27001, PCI DSS)
- (c) Removes malware
- (d) Configures routers

<details><summary>Answer</summary>

**(b).** ISO/IEC 27001 = ISMS standard; PCI DSS = card industry; Bangladesh Bank publishes ICT Security Guidelines for banks.
</details>

---

# Part B: Practice Set

## B1. Security Fundamentals, Governance and Bangladesh Context

**53.** ⭐ A **weakness** in a system that a threat can exploit is a:
- (a) Threat
- (b) Vulnerability
- (c) Risk
- (d) Control

<details><summary>Answer</summary>

**(b) Vulnerability:** A threat is a potential cause of harm; risk = likelihood × impact of a threat exploiting a vulnerability; a control reduces risk.
</details>

**54.** ⭐ **Defence in depth** means:
- (a) Using one very strong firewall
- (b) Layering several independent controls (physical, network, host, application, data) so one failure does not expose everything
- (c) Hiding the system design
- (d) Encrypting only the database

<details><summary>Answer</summary>

**(b) Layering several independent controls (physical, network, host, application, data) so one failure does not expose everything:** It is like a castle's moat, walls and guards. Banks combine firewalls, IDS, endpoint protection, access control and monitoring.
</details>

**55.** The banking **maker-checker** control (one person enters a transaction, another approves it) applies the principle of:
- (a) Least privilege
- (b) Separation (segregation) of duties
- (c) Defence in depth
- (d) Security through obscurity

<details><summary>Answer</summary>

**(b) Separation (segregation) of duties:** No single person can complete a sensitive action alone, which reduces fraud and errors.
</details>

**56.** **AAA** in security stands for:
- (a) Access, Audit, Alert
- (b) Authentication, Authorisation, Accounting
- (c) Antivirus, Antispam, Antimalware
- (d) Asset, Attack, Assurance

<details><summary>Answer</summary>

**(b) Authentication, Authorisation, Accounting:** RADIUS and TACACS+ are AAA protocols. Accounting (auditing) records who did what.
</details>

**57.** ⭐ In **RBAC**, permissions are assigned to:
- (a) Individual users directly
- (b) Roles, and users receive permissions by being assigned roles
- (c) Files' owners
- (d) Security labels such as "Top Secret"

<details><summary>Answer</summary>

**(b) Roles, and users receive permissions by being assigned roles:** Examples of roles: Teller, Branch Manager, Auditor. MAC uses labels; DAC lets owners decide.
</details>

**58.** The **Biba** security model protects:
- (a) Confidentiality (no read up, no write down)
- (b) Integrity (no read down, no write up)
- (c) Availability
- (d) Non-repudiation

<details><summary>Answer</summary>

**(b) Integrity (no read down, no write up):** Bell-LaPadula protects confidentiality. Biba reverses its rules to stop low-integrity data from contaminating high-integrity data.
</details>

**59.** ⭐ **ISO/IEC 27001** specifies requirements for a(n):
- (a) Quality management system
- (b) Information Security Management System (ISMS)
- (c) Software process
- (d) Payment card security

<details><summary>Answer</summary>

**(b) Information Security Management System (ISMS):** ISO 27002 gives the control guidance. PCI DSS covers cardholder data; ISO 9001 covers quality.
</details>

**60.** ⭐ In February 2016, about **US$81 million** was stolen from Bangladesh Bank's account at the Federal Reserve Bank of New York by:
- (a) An ATM skimming gang
- (b) Fraudulent SWIFT payment messages sent after attackers compromised BB's systems
- (c) A ransomware attack
- (d) A DDoS attack

<details><summary>Answer</summary>

**(b) Fraudulent SWIFT payment messages sent after attackers compromised BB's systems:** Attackers sent 35 fraudulent SWIFT payment instructions worth about US$951 million; most were stopped, but US$81 million went to RCBC accounts in the Philippines. It was attributed to the Lazarus Group, and SWIFT responded with its Customer Security Programme (CSP).
</details>

**61.** Bangladesh's **Cyber Security Act 2023** replaced the:
- (a) ICT Act 2006
- (b) Digital Security Act 2018
- (c) Telecommunication Act 2001
- (d) Payment and Settlement Systems Act 2024

<details><summary>Answer</summary>

**(b) Digital Security Act 2018:** The CSA 2023 was itself replaced by the Cyber Security Ordinance 2025. The ICT Act 2006 still governs electronic signatures and the Controller of Certifying Authorities.
</details>

**62.** **BGD e-GOV CIRT** is:
- (a) A bank in Bangladesh
- (b) Bangladesh's national Computer Incident Response Team, operating under the Bangladesh Computer Council
- (c) A mobile banking app
- (d) A data centre in Gazipur

<details><summary>Answer</summary>

**(b) Bangladesh's national Computer Incident Response Team, operating under the Bangladesh Computer Council:** It coordinates the response to national cyber incidents and publishes advisories. Sectoral CIRTs, such as one for the financial sector, also exist.
</details>

**63.** The **NIST Cybersecurity Framework** core functions (CSF 1.1) are:
- (a) Plan, Do, Check, Act
- (b) Identify, Protect, Detect, Respond, Recover
- (c) Prevent, Detect, Correct
- (d) Assess, Authorise, Monitor

<details><summary>Answer</summary>

**(b) Identify, Protect, Detect, Respond, Recover:** CSF 2.0 (2024) adds a sixth function, **Govern**.
</details>

**64.** ⭐ **Zero Trust** security is summarised as:
- (a) Trust everything inside the firewall
- (b) Never trust, always verify: authenticate and authorise every request regardless of network location
- (c) Trust only encrypted traffic
- (d) Disable all user accounts

<details><summary>Answer</summary>

**(b) Never trust, always verify: authenticate and authorise every request regardless of network location:** It replaces the old perimeter model. Key elements are strong identity, device posture checks, micro-segmentation and least privilege.
</details>

**65.** **Kerckhoffs's principle** states that a cryptosystem should be secure even if:
- (a) The key is public
- (b) Everything about the system except the key is public
- (c) No key is used
- (d) The algorithm is secret

<details><summary>Answer</summary>

**(b) Everything about the system except the key is public:** Security should never depend on the secrecy of the algorithm ("security through obscurity").
</details>

## B2. Cryptography

**66.** **Rail-fence** and columnar ciphers are examples of:
- (a) Substitution ciphers
- (b) Transposition ciphers
- (c) Public-key ciphers
- (d) Hash functions

<details><summary>Answer</summary>

**(b) Transposition ciphers:** Transposition rearranges the letters; substitution replaces them (Caesar, Vigenère).
</details>

**67.** The **Vigenère** cipher is a:
- (a) Monoalphabetic substitution cipher
- (b) Polyalphabetic substitution cipher
- (c) Transposition cipher
- (d) Stream cipher using XOR

<details><summary>Answer</summary>

**(b) Polyalphabetic substitution cipher:** The shift changes with each key letter, which defeats simple frequency analysis (but the Kasiski test breaks it).
</details>

**68.** 🧮 Vigenère with key "AB" (A = shift 0, B = shift 1) encrypts "ICT" as:
- (a) ICT
- (b) IDT
- (c) JDU
- (d) IDU

<details><summary>Answer</summary>

**(b) IDT:** Key repeats as A B A: I + 0 = I, C + 1 = D, T + 0 = T.
</details>

**69.** ⭐ RC4 and ChaCha20 are ______ ciphers, while AES is a ______ cipher.
- (a) Block; stream
- (b) Stream; block
- (c) Hash; block
- (d) Public-key; symmetric

<details><summary>Answer</summary>

**(b) Stream; block:** Stream ciphers encrypt bit by bit or byte by byte with a keystream; block ciphers encrypt fixed-size blocks (128 bits for AES). RC4 is now deprecated.
</details>

**70.** ⭐ Which block-cipher mode encrypts identical plaintext blocks into **identical ciphertext** blocks (leaking patterns)?
- (a) CBC
- (b) CTR
- (c) GCM
- (d) ECB

<details><summary>Answer</summary>

**(d) ECB:** The famous "ECB penguin" image shows the leak. CBC chains each block with the previous one and an IV; GCM adds authentication (AEAD).
</details>

**71.** AES-128, AES-192 and AES-256 use how many rounds respectively?
- (a) 10, 12, 14
- (b) 16, 16, 16
- (c) 8, 10, 12
- (d) 12, 14, 16

<details><summary>Answer</summary>

**(a) 10, 12, 14:** AES (Rijndael) is a substitution-permutation network. DES is a 16-round Feistel cipher.
</details>

**72.** ⭐ DES has a block size and number of rounds of:
- (a) 128 bits, 10 rounds
- (b) 64 bits, 16 rounds
- (c) 56 bits, 16 rounds
- (d) 64 bits, 32 rounds

<details><summary>Answer</summary>

**(b) 64 bits, 16 rounds:** The key is 64 bits with 56 effective bits. Its Feistel structure means decryption uses the same circuit with the round keys reversed.
</details>

**73.** ⭐ 🧮 RSA with p = 3, q = 11 and e = 3. The private exponent d is:
- (a) 7
- (b) 3
- (c) 11
- (d) 13

<details><summary>Answer</summary>

**(a) 7:** n = 33, φ(n) = 2 × 10 = 20. Solve 3d ≡ 1 (mod 20): 3 × 7 = 21 ≡ 1.
</details>

**74.** 🧮 Using that RSA key (n = 33, e = 3), the message m = 4 encrypts to:
- (a) 12
- (b) 31
- (c) 64
- (d) 4

<details><summary>Answer</summary>

**(b) 31:** c = mᵉ mod n = 4³ mod 33 = 64 mod 33 = 31. Decryption: 31⁷ mod 33 = 4.
</details>

**75.** ⭐ 🧮 Diffie-Hellman with p = 23, g = 5. Alice picks a = 4 and Bob picks b = 3. The shared secret is:
- (a) 4
- (b) 10
- (c) 18
- (d) 2

<details><summary>Answer</summary>

**(c) 18:** A = 5⁴ mod 23 = 4; B = 5³ mod 23 = 10. Secret = Bᵃ = 10⁴ mod 23 = 18, and Aᵇ = 4³ = 64 mod 23 = 18 as well.
</details>

**76.** 🧮 A brute-force attack on a 56-bit key must try, **on average**:
- (a) 2⁵⁶ keys
- (b) 2⁵⁵ keys
- (c) 56² keys
- (d) 2²⁸ keys

<details><summary>Answer</summary>

**(b) 2⁵⁵ keys:** On average the key is found after searching half the key space. DES was broken this way in 1998 (EFF's "Deep Crack").
</details>

**77.** ⭐ Real systems such as TLS combine asymmetric and symmetric encryption ("hybrid encryption") because:
- (a) Asymmetric encryption is insecure
- (b) Asymmetric encryption is much slower, so it is used only to exchange or establish a symmetric session key
- (c) Symmetric keys cannot be shared
- (d) It is required by law

<details><summary>Answer</summary>

**(b) Asymmetric encryption is much slower, so it is used only to exchange or establish a symmetric session key:** RSA/ECDHE handle key establishment; AES-GCM or ChaCha20 encrypt the bulk data.
</details>

**78.** ⭐ **Shor's algorithm** on a large quantum computer would break:
- (a) AES-256 completely
- (b) RSA and ECC (factoring and discrete logarithms)
- (c) SHA-256 completely
- (d) One-time pad

<details><summary>Answer</summary>

**(b) RSA and ECC (factoring and discrete logarithms):** Grover's algorithm only halves symmetric key strength (so use AES-256). NIST standardised post-quantum algorithms (e.g. ML-KEM/Kyber) in 2024.
</details>

**79.** Hiding a secret message inside an image or audio file is:
- (a) Cryptography
- (b) Steganography
- (c) Hashing
- (d) Tokenisation

<details><summary>Answer</summary>

**(b) Steganography:** Steganography hides the **existence** of the message; cryptography hides its **meaning**.
</details>

**80.** **Kerberos** authenticates users using:
- (a) Public-key certificates only
- (b) Tickets issued by a trusted Key Distribution Center (KDC) using symmetric keys
- (c) Biometrics
- (d) SMS OTP

<details><summary>Answer</summary>

**(b) Tickets issued by a trusted Key Distribution Center (KDC) using symmetric keys:** The AS issues a Ticket-Granting Ticket (TGT); the TGS then issues service tickets. Active Directory uses it.
</details>

## B3. Hashing, Digital Signatures and PKI

**81.** ⭐ 🧮 By the **birthday paradox**, a collision in an n-bit hash can be found in about:
- (a) 2ⁿ attempts
- (b) 2ⁿ⁄² attempts
- (c) n² attempts
- (d) n attempts

<details><summary>Answer</summary>

**(b) 2ⁿ⁄² attempts:** For a 128-bit hash (MD5) that is about 2⁶⁴ attempts, which is why longer hashes like SHA-256 are needed.
</details>

**82.** Which hash functions are considered **broken for collision resistance**?
- (a) SHA-256 and SHA-3
- (b) MD5 and SHA-1
- (c) BLAKE2 and SHA-512
- (d) bcrypt and Argon2

<details><summary>Answer</summary>

**(b) MD5 and SHA-1:** Practical SHA-1 collisions were shown in 2017 (SHAttered). Do not use MD5 or SHA-1 for signatures or certificates.
</details>

**83.** ⭐ The best choice for storing user **passwords** is:
- (a) MD5
- (b) SHA-256 without salt
- (c) A slow, salted password-hashing function such as bcrypt, scrypt or Argon2
- (d) AES encryption with a key in the code

<details><summary>Answer</summary>

**(c) A slow, salted password-hashing function such as bcrypt, scrypt or Argon2:** Slow hashing makes brute force expensive and salts defeat rainbow tables. Passwords should be hashed, not encrypted.
</details>

**84.** ⭐ To create a digital signature, the sender:
- (a) Encrypts the message with the receiver's public key
- (b) Hashes the message and signs the hash with the **sender's private key**
- (c) Signs with the sender's public key
- (d) Uses a shared secret key

<details><summary>Answer</summary>

**(b) Hashes the message and signs the hash with the **sender's private key**:** Anyone verifies it with the sender's public key. This gives authenticity, integrity and non-repudiation, but not confidentiality.
</details>

**85.** Which is **not** contained in an X.509 digital certificate?
- (a) The subject's public key
- (b) The issuing CA's signature
- (c) The validity period
- (d) The subject's private key

<details><summary>Answer</summary>

**(d) The subject's private key:** The private key never leaves its owner. A certificate binds an identity to a public key.
</details>

**86.** A browser can check whether a certificate has been **revoked** using:
- (a) DNS
- (b) CRL or OCSP
- (c) ARP
- (d) DHCP

<details><summary>Answer</summary>

**(b) CRL or OCSP:** CRL = Certificate Revocation List (downloaded); OCSP = Online Certificate Status Protocol (a real-time query, often "stapled" by the server).
</details>

**87.** The top of a PKI chain of trust is a:
- (a) Leaf certificate
- (b) Self-signed root CA certificate pre-installed in browsers and operating systems
- (c) Intermediate CA signed by the website
- (d) DNS server

<details><summary>Answer</summary>

**(b) Self-signed root CA certificate pre-installed in browsers and operating systems:** Root keys are kept offline; intermediate CAs issue the end-entity certificates.
</details>

**88.** In Bangladesh, Certifying Authorities that issue digital certificates are licensed by the:
- (a) Bangladesh Bank
- (b) Office of the Controller of Certifying Authorities (CCA), under the ICT Act 2006
- (c) BTRC
- (d) Election Commission

<details><summary>Answer</summary>

**(b) Office of the Controller of Certifying Authorities (CCA), under the ICT Act 2006:** Licensed CAs issue the certificates used for e-signatures, e-tendering and similar services.
</details>

**89.** ⭐ **TLS 1.3** differs from TLS 1.2 in that it:
- (a) Allows RSA key exchange and RC4
- (b) Removes static-RSA key exchange and weak ciphers, mandates forward secrecy and uses a faster 1-RTT handshake
- (c) Has no encryption
- (d) Runs over UDP only

<details><summary>Answer</summary>

**(b) Removes static-RSA key exchange and weak ciphers, mandates forward secrecy and uses a faster 1-RTT handshake:** SSL 2.0/3.0, TLS 1.0 and TLS 1.1 are all deprecated.
</details>

**90.** A MAC (e.g. HMAC) differs from a digital signature in that a MAC:
- (a) Uses a public key
- (b) Uses a shared secret key, so it **cannot** provide non-repudiation
- (c) Provides confidentiality
- (d) Is unkeyed

<details><summary>Answer</summary>

**(b) Uses a shared secret key, so it **cannot** provide non-repudiation:** Either party holding the shared key could have produced the MAC; only the private-key holder can produce a signature.
</details>

**91.** Publishing the SHA-256 checksum next to a software download lets users verify:
- (a) Confidentiality
- (b) Integrity (the file was not corrupted or altered)
- (c) Availability
- (d) The vendor's identity strongly

<details><summary>Answer</summary>

**(b) Integrity (the file was not corrupted or altered):** Only a digital signature (code signing) proves who produced the file; a checksum on the same compromised site can be replaced too.
</details>

## B4. Network and System Security

**92.** A **packet-filtering** firewall makes decisions mainly using:
- (a) Application content such as SQL keywords
- (b) IP addresses, ports and protocol in packet headers
- (c) User passwords
- (d) File hashes

<details><summary>Answer</summary>

**(b) IP addresses, ports and protocol in packet headers:** It works at layers 3–4. An application-level gateway or proxy inspects layer 7; a WAF protects web apps from SQLi, XSS and similar attacks.
</details>

**93.** ⭐ **Signature-based** vs **anomaly-based** IDS:
- (a) Signature-based detects zero-day attacks best
- (b) Signature-based matches known attack patterns; anomaly-based flags deviations from normal behaviour and can catch new attacks, with more false positives
- (c) They are identical
- (d) Anomaly-based needs a signature database

<details><summary>Answer</summary>

**(b) Signature-based matches known attack patterns; anomaly-based flags deviations from normal behaviour and can catch new attacks, with more false positives:** Snort and Suricata are mainly signature-based.
</details>

**94.** Which IDS error is **more dangerous** for security?
- (a) False positive
- (b) False negative: a real attack goes undetected
- (c) True positive
- (d) True negative

<details><summary>Answer</summary>

**(b) False negative: a real attack goes undetected:** False positives cause alert fatigue; false negatives mean a breach goes unnoticed.
</details>

**95.** IPsec's **AH** protocol provides:
- (a) Confidentiality only
- (b) Integrity and authentication of the origin, but **no encryption**
- (c) Key exchange only
- (d) Compression

<details><summary>Answer</summary>

**(b) Integrity and authentication of the origin, but **no encryption**:** ESP provides confidentiality (plus optional integrity). IKE negotiates the keys.
</details>

**96.** In IPsec **tunnel mode**:
- (a) Only the payload is protected
- (b) The entire original IP packet is encapsulated inside a new IP packet (typical for site-to-site VPNs)
- (c) No header is added
- (d) Only routers can use it

<details><summary>Answer</summary>

**(b) The entire original IP packet is encapsulated inside a new IP packet (typical for site-to-site VPNs):** Transport mode protects only the payload and is used host-to-host.
</details>

**97.** ⭐ Which Wi-Fi security protocol is the **weakest**, crackable in minutes because of RC4 and its short IVs?
- (a) WPA3
- (b) WPA2-AES
- (c) WEP
- (d) WPA2-Enterprise

<details><summary>Answer</summary>

**(c) WEP:** WPA3 adds SAE, which resists offline password guessing.
</details>

**98.** **IEEE 802.1X** provides:
- (a) Wireless encryption
- (b) Port-based network access control: devices must authenticate (via EAP/RADIUS) before getting LAN access
- (c) VLAN tagging
- (d) Spanning tree

<details><summary>Answer</summary>

**(b) Port-based network access control: devices must authenticate (via EAP/RADIUS) before getting LAN access:** It is the basis of NAC (Network Access Control) and WPA2/WPA3-Enterprise. VLAN tagging is 802.1Q.
</details>

**99.** Nmap and Wireshark are used, respectively, for:
- (a) Packet capture; port scanning
- (b) Port/network scanning; packet capture and protocol analysis
- (c) Password cracking; firewalls
- (d) Antivirus; email filtering

<details><summary>Answer</summary>

**(b) Port/network scanning; packet capture and protocol analysis:** Metasploit is an exploitation framework; John the Ripper and Hashcat crack passwords.
</details>

**100.** **System hardening** includes:
- (a) Installing every available service
- (b) Removing unused services and accounts, changing default passwords and applying secure configuration baselines
- (c) Disabling all logs
- (d) Giving every user admin rights

<details><summary>Answer</summary>

**(b) Removing unused services and accounts, changing default passwords and applying secure configuration baselines:** CIS Benchmarks give hardening baselines for operating systems and databases.
</details>

**101.** **DNSSEC** protects against:
- (a) DDoS on DNS
- (b) Forged or poisoned DNS responses, by digitally signing DNS records
- (c) Phishing emails
- (d) SQL injection

<details><summary>Answer</summary>

**(b) Forged or poisoned DNS responses, by digitally signing DNS records:** It provides authenticity and integrity but not confidentiality (DoH/DoT encrypt DNS queries).
</details>

**102.** An **air-gapped** system is one that:
- (a) Has a fan for cooling
- (b) Is physically isolated from untrusted networks such as the Internet
- (c) Uses Wi-Fi only
- (d) Is in the cloud

<details><summary>Answer</summary>

**(b) Is physically isolated from untrusted networks such as the Internet:** Stuxnet showed that air gaps can still be crossed through USB media.
</details>

**103.** A **UTM** appliance combines:
- (a) Only routing and switching
- (b) Firewall, IDS/IPS, antivirus, web filtering and VPN in one device
- (c) Storage and backup
- (d) Email and DNS hosting

<details><summary>Answer</summary>

**(b) Firewall, IDS/IPS, antivirus, web filtering and VPN in one device:** It suits branches and SMEs. Next-generation firewalls (NGFW) add application awareness.
</details>

**104.** **EDR** (Endpoint Detection and Response) differs from traditional antivirus in that it:
- (a) Only scans email
- (b) Continuously monitors endpoint behaviour, records telemetry and supports investigation and response to threats
- (c) Replaces firewalls
- (d) Works only on servers

<details><summary>Answer</summary>

**(b) Continuously monitors endpoint behaviour, records telemetry and supports investigation and response to threats:** XDR extends this across endpoints, network and cloud; a SOC uses these tools with SIEM.
</details>

## B5. Malware and Attacks

**105.** ⭐ A program that looks legitimate but secretly performs malicious actions, **without self-replicating**, is a:
- (a) Worm
- (b) Trojan horse
- (c) Virus
- (d) Rabbit

<details><summary>Answer</summary>

**(b) Trojan horse:** A virus attaches to host files and needs user action to spread; a worm spreads on its own over networks.
</details>

**106.** Malware that records a user's keystrokes to steal passwords is a:
- (a) Logic bomb
- (b) Keylogger (a type of spyware)
- (c) Adware
- (d) Rootkit only

<details><summary>Answer</summary>

**(b) Keylogger (a type of spyware):** Virtual keyboards and MFA reduce its impact on online banking.
</details>

**107.** ⭐ A network of compromised computers controlled by an attacker through a command-and-control server is a:
- (a) Honeynet
- (b) Botnet
- (c) VLAN
- (d) Darknet

<details><summary>Answer</summary>

**(b) Botnet:** Botnets are used for DDoS, spam and credential stuffing. Mirai (2016) used insecure IoT devices.
</details>

**108.** Malicious code that activates when a **condition is met** (e.g. a date, or an employee's name removed from payroll) is a:
- (a) Worm
- (b) Logic bomb
- (c) Trojan
- (d) Backdoor

<details><summary>Answer</summary>

**(b) Logic bomb:** Insiders often plant them; code review and separation of duties help.
</details>

**109.** ⭐ A phishing attack that targets **senior executives** specifically is called:
- (a) Vishing
- (b) Smishing
- (c) Whaling
- (d) Pharming

<details><summary>Answer</summary>

**(c) Whaling:** Spear phishing targets specific people; vishing uses voice calls; smishing uses SMS.
</details>

**110.** Redirecting users from a legitimate website to a fake one by **poisoning DNS** or the hosts file is:
- (a) Phishing
- (b) Pharming
- (c) Spoofing an email
- (d) Tailgating

<details><summary>Answer</summary>

**(b) Pharming:** Users can be fooled even after typing the correct URL. HTTPS certificate warnings and DNSSEC help.
</details>

**111.** Using username/password pairs leaked from one site to log into **other** sites is:
- (a) Dictionary attack
- (b) Credential stuffing
- (c) Rainbow table attack
- (d) Replay attack

<details><summary>Answer</summary>

**(b) Credential stuffing:** It works because people reuse passwords. MFA and breached-password checks defeat it.
</details>

**112.** A **replay attack** is prevented mainly by:
- (a) Longer passwords
- (b) Nonces, timestamps or sequence numbers, so a captured message cannot be reused
- (c) Antivirus
- (d) Firewalls only

<details><summary>Answer</summary>

**(b) Nonces, timestamps or sequence numbers, so a captured message cannot be reused:** EMV cards, for example, generate a unique cryptogram per transaction.
</details>

**113.** ⭐ Sending fake ARP replies so that traffic for the gateway goes to the attacker's machine is:
- (a) ARP spoofing (poisoning), enabling man-in-the-middle on a LAN
- (b) DNS tunnelling
- (c) SYN flooding
- (d) Smurfing

<details><summary>Answer</summary>

**(a) ARP spoofing (poisoning), enabling man-in-the-middle on a LAN:** Defences include Dynamic ARP Inspection on switches, static ARP entries and encryption.
</details>

**114.** A **Smurf** attack:
- (a) Floods a server with SYN packets
- (b) Sends ICMP echo requests to a broadcast address with the victim's spoofed source IP, so many hosts reply to the victim
- (c) Sends oversized pings
- (d) Poisons DNS

<details><summary>Answer</summary>

**(b) Sends ICMP echo requests to a broadcast address with the victim's spoofed source IP, so many hosts reply to the victim:** It is an amplification attack. The fix is disabling directed broadcasts on routers.
</details>

**115.** **WannaCry** (2017) spread rapidly by exploiting:
- (a) A browser bug
- (b) The Windows SMBv1 vulnerability (EternalBlue)
- (c) Weak Wi-Fi passwords
- (d) SQL injection

<details><summary>Answer</summary>

**(b) The Windows SMBv1 vulnerability (EternalBlue):** The patch (MS17-010) had been available for two months, which shows the value of patch management.
</details>

**116.** An attack that compromises a trusted **software vendor's update** to reach its customers (e.g. SolarWinds 2020) is a:
- (a) Supply-chain attack
- (b) Brute-force attack
- (c) Watering-hole attack
- (d) Physical attack

<details><summary>Answer</summary>

**(a) Supply-chain attack:** A watering-hole attack infects a website that the targets often visit.
</details>

**117.** Following an employee through a secure door without badging in is:
- (a) Shoulder surfing
- (b) Tailgating (piggybacking)
- (c) Dumpster diving
- (d) Baiting

<details><summary>Answer</summary>

**(b) Tailgating (piggybacking):** Mantraps and security guards prevent it. Shoulder surfing is watching someone type a PIN; baiting leaves infected USB drives for victims to find.
</details>

**118.** A **rainbow table** is:
- (a) A colourful network diagram
- (b) A precomputed table of hash values used to reverse unsalted password hashes quickly
- (c) A firewall rule set
- (d) An encryption key schedule

<details><summary>Answer</summary>

**(b) A precomputed table of hash values used to reverse unsalted password hashes quickly:** A unique salt per password makes precomputed tables useless.
</details>

**119.** An **APT (Advanced Persistent Threat)** is:
- (a) A one-time automated virus
- (b) A skilled, often state-sponsored group that gains access and stays hidden for a long time to steal data or money
- (c) A type of firewall
- (d) A password policy

<details><summary>Answer</summary>

**(b) A skilled, often state-sponsored group that gains access and stays hidden for a long time to steal data or money:** APT groups such as Lazarus have targeted banks and SWIFT systems.
</details>

## B6. Secure Programming (OWASP)

**120.** ⭐ In the **OWASP Top 10 (2021)**, the number-one risk is:
- (a) Injection
- (b) Broken Access Control
- (c) Cross-Site Scripting
- (d) Security Misconfiguration

<details><summary>Answer</summary>

**(b) Broken Access Control:** Injection fell to #3 (XSS is now included in it); Cryptographic Failures is #2.
</details>

**121.** ⭐ The most effective defence against SQL injection is:
- (a) Escaping quotes manually
- (b) Parameterised queries / prepared statements
- (c) Hiding error messages only
- (d) Using POST instead of GET

<details><summary>Answer</summary>

**(b) Parameterised queries / prepared statements:** Input is always treated as data, never as SQL code. Least-privilege database accounts limit the damage if injection does happen.
</details>

**122.** ⭐ The primary defence against XSS is:
- (a) Strong passwords
- (b) Context-aware output encoding (HTML-escaping untrusted data), backed by a Content Security Policy
- (c) HTTPS
- (d) Parameterised SQL

<details><summary>Answer</summary>

**(b) Context-aware output encoding (HTML-escaping untrusted data), backed by a Content Security Policy:** Also set cookies to `HttpOnly` so injected scripts cannot steal session tokens.
</details>

**123.** A malicious script **saved in the database** (e.g. in a comment) and shown to every visitor is:
- (a) Reflected XSS
- (b) Stored (persistent) XSS
- (c) DOM-based XSS
- (d) CSRF

<details><summary>Answer</summary>

**(b) Stored (persistent) XSS:** Reflected XSS bounces off a single request (e.g. a crafted link); DOM-based XSS happens entirely in client-side JavaScript.
</details>

**124.** ⭐ Changing `/account?id=1001` to `/account?id=1002` reveals another customer's data. This is:
- (a) SQL injection
- (b) IDOR (Insecure Direct Object Reference), a form of broken access control
- (c) XSS
- (d) Session fixation

<details><summary>Answer</summary>

**(b) IDOR (Insecure Direct Object Reference), a form of broken access control:** The server must check on every request that the logged-in user owns the requested object.
</details>

**125.** ⭐ For input validation, the preferred approach is:
- (a) Denylist (block known bad characters)
- (b) Allowlist (accept only known-good formats, lengths and ranges)
- (c) No validation, relying on the firewall
- (d) Client-side validation only

<details><summary>Answer</summary>

**(b) Allowlist (accept only known-good formats, lengths and ranges):** Denylists are always incomplete. Client-side checks are for convenience; the server must validate again.
</details>

**126.** Supplying `; rm -rf /` to a field that is passed to a shell command is:
- (a) SQL injection
- (b) OS command injection
- (c) Path traversal
- (d) CSRF

<details><summary>Answer</summary>

**(b) OS command injection:** Avoid calling shells with user input; use safe APIs with argument arrays and allowlists.
</details>

**127.** A request for `download?file=../../etc/passwd` is an attempt at:
- (a) Path (directory) traversal
- (b) XSS
- (c) SSRF
- (d) Buffer overflow

<details><summary>Answer</summary>

**(a) Path (directory) traversal:** Canonicalise the path and check it stays inside the allowed directory, or map IDs to files.
</details>

**128.** Tricking a server into fetching an attacker-chosen URL (e.g. an internal metadata service) is:
- (a) CSRF
- (b) SSRF (Server-Side Request Forgery)
- (c) XSS
- (d) Clickjacking

<details><summary>Answer</summary>

**(b) SSRF (Server-Side Request Forgery):** SSRF is a separate OWASP 2021 category. Defences: allowlist destinations and block internal IP ranges.
</details>

**129.** Hard-coding database passwords or API keys in source code is risky because:
- (a) It slows the program
- (b) Anyone with access to the code or repository (or a decompiler) gets the secret; use a secrets vault or environment configuration
- (c) Compilers reject it
- (d) It breaks encryption

<details><summary>Answer</summary>

**(b) Anyone with access to the code or repository (or a decompiler) gets the secret; use a secrets vault or environment configuration:** Leaked keys on GitHub are a common source of breaches. Rotate any key that has been exposed.
</details>

**130.** Showing full **stack traces and SQL errors** to users is bad because:
- (a) It confuses users only
- (b) It leaks internal details (table names, paths, versions) that help attackers
- (c) It is slow
- (d) It breaks HTTPS

<details><summary>Answer</summary>

**(b) It leaks internal details (table names, paths, versions) that help attackers:** Show generic messages to users and log the details securely on the server.
</details>

**131.** In C, `printf(user_input);` is dangerous because it allows a:
- (a) Format-string attack (e.g. `%x %n` reading or writing memory)
- (b) SQL injection
- (c) CSRF
- (d) Race condition

<details><summary>Answer</summary>

**(a) Format-string attack (e.g. `%x %n` reading or writing memory):** Always write `printf("%s", user_input);`.
</details>

**132.** A **TOCTOU** bug is:
- (a) A type of encryption
- (b) A race condition between checking a condition (Time Of Check) and using the resource (Time Of Use)
- (c) A logging format
- (d) A cookie flag

<details><summary>Answer</summary>

**(b) A race condition between checking a condition (Time Of Check) and using the resource (Time Of Use):** Example: checking file permissions, then opening a file that an attacker swapped in between.
</details>

**133.** ⭐ **SAST** vs **DAST**:
- (a) SAST tests a running application from outside; DAST reads source code
- (b) SAST analyses source or binary code without running it (white-box); DAST attacks the running application (black-box)
- (c) They are the same
- (d) Both need production data

<details><summary>Answer</summary>

**(b) SAST analyses source or binary code without running it (white-box); DAST attacks the running application (black-box):** SAST is "shift left": it finds bugs early, during development. IAST combines the two approaches.
</details>

**134.** ⭐ In the **STRIDE** threat model, the "E" stands for:
- (a) Encryption
- (b) Elevation of privilege
- (c) Exfiltration
- (d) Exposure

<details><summary>Answer</summary>

**(b) Elevation of privilege:** STRIDE: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.
</details>

**135.** To prevent **session fixation**, an application should:
- (a) Keep the same session ID forever
- (b) Issue a new session ID immediately after successful login
- (c) Put the session ID in the URL
- (d) Disable cookies

<details><summary>Answer</summary>

**(b) Issue a new session ID immediately after successful login:** The attacker's pre-set session ID then becomes useless.
</details>

**136.** **Clickjacking** (tricking users into clicking hidden framed buttons) is prevented by the response header:
- (a) `Strict-Transport-Security`
- (b) `X-Frame-Options: DENY` (or CSP `frame-ancestors`)
- (c) `Content-Type`
- (d) `Cache-Control`

<details><summary>Answer</summary>

**(b) `X-Frame-Options: DENY` (or CSP `frame-ancestors`):** These headers stop other sites from embedding your pages in invisible iframes.
</details>

**137.** ASLR, DEP/NX and stack canaries are operating-system and compiler defences against:
- (a) SQL injection
- (b) Memory-corruption exploits such as buffer overflows
- (c) Phishing
- (d) DDoS

<details><summary>Answer</summary>

**(b) Memory-corruption exploits such as buffer overflows:** Memory-safe languages (Java, C#, Rust, Go) avoid most of these bugs by design.
</details>

## B7. Data Security and Privacy

**138.** ⭐ Data is described as being **at rest**, **in transit** and **in use**. TLS protects data:
- (a) At rest
- (b) In transit
- (c) In use
- (d) In all three states

<details><summary>Answer</summary>

**(b) In transit:** Disk/database encryption (e.g. Transparent Data Encryption, TDE) protects data at rest; confidential computing (secure enclaves) protects data in use.
</details>

**139.** **DLP (Data Loss Prevention)** tools:
- (a) Back up data
- (b) Detect and block sensitive data (e.g. card numbers, NIDs) leaving through email, USB, web uploads and similar channels
- (c) Compress databases
- (d) Speed up networks

<details><summary>Answer</summary>

**(b) Detect and block sensitive data (e.g. card numbers, NIDs) leaving through email, USB, web uploads and similar channels:** They work from data classification and content patterns.
</details>

**140.** Replacing a card number (PAN) with a random surrogate value that has no mathematical relationship to it is:
- (a) Encryption
- (b) Tokenisation
- (c) Hashing
- (d) Masking for display only

<details><summary>Answer</summary>

**(b) Tokenisation:** Only the token vault can map tokens back. It shrinks the PCI DSS scope; Apple Pay and Google Pay use tokens.
</details>

**141.** Showing `XXXX-XXXX-XXXX-1234` on a receipt is an example of:
- (a) Data masking
- (b) Encryption
- (c) Tokenisation
- (d) Steganography

<details><summary>Answer</summary>

**(a) Data masking:** Masking hides part of the value for display or test environments.
</details>

**142.** Replacing names with consistent pseudonyms, where a separately protected key can re-identify people, is:
- (a) Anonymisation
- (b) Pseudonymisation
- (c) Encryption at rest
- (d) Data deletion

<details><summary>Answer</summary>

**(b) Pseudonymisation:** Truly anonymised data cannot be re-identified at all and falls outside GDPR; pseudonymised data is still personal data.
</details>

**143.** ⭐ A **Hardware Security Module (HSM)** is used to:
- (a) Store backups
- (b) Generate, store and use cryptographic keys inside tamper-resistant hardware
- (c) Filter spam
- (d) Load-balance servers

<details><summary>Answer</summary>

**(b) Generate, store and use cryptographic keys inside tamper-resistant hardware:** Banks use HSMs for PIN processing, card issuing and payment-system signing keys.
</details>

**144.** The EU regulation that grants rights such as the "right to erasure" (right to be forgotten) is:
- (a) HIPAA
- (b) GDPR
- (c) SOX
- (d) PCI DSS

<details><summary>Answer</summary>

**(b) GDPR:** HIPAA covers US health data; SOX covers US financial reporting controls; PCI DSS is a card-industry standard, not a law.
</details>

**145.** Destroying data by deleting the **encryption key** that protects it is called:
- (a) Degaussing
- (b) Crypto-shredding
- (c) Wiping
- (d) Formatting

<details><summary>Answer</summary>

**(b) Crypto-shredding:** It is useful in the cloud, where physical media cannot be destroyed. Degaussing erases magnetic media with a strong magnetic field.
</details>

**146.** Data classification levels in a bank typically include:
- (a) Red, green, blue
- (b) Public, internal, confidential and restricted (or secret)
- (c) Small, medium, large
- (d) Daily, weekly, monthly

<details><summary>Answer</summary>

**(b) Public, internal, confidential and restricted (or secret):** The classification decides the controls required: encryption, access rules and handling.
</details>

**147.** Requiring that citizens' or customers' data be stored **within the country's borders** is:
- (a) Data sovereignty / data localisation
- (b) Data mining
- (c) Data warehousing
- (d) Data masking

<details><summary>Answer</summary>

**(a) Data sovereignty / data localisation:** Regulators, including central banks, may require local storage or approval for offshore cloud use.
</details>

## B8. Previous-Exam Questions

Questions from the **BB AD (ICT) 2025** papers and the **BB Assistant Programmer 2023** written paper. Already in this bank: what a digital signature provides (Q23) and how it is created (Q84), Diffie-Hellman's purpose (Q17).

**148.** ⭐ 📜 Which algorithm is commonly used for **digital signatures**? *(BB AD ICT 2025)*
- (a) AES
- (b) RSA
- (c) DES
- (d) Diffie-Hellman

<details><summary>Answer</summary>

**(b) RSA:** RSA (or DSA/ECDSA) signs with the private key. AES and DES are symmetric ciphers; Diffie-Hellman only exchanges keys. The 2025 paper asked this twice.
</details>

**149.** ⭐ 📜 Which encryption secures **email in transit** between mail servers and clients? *(BB AD ICT 2025)*
- (a) Symmetric encryption only
- (b) Asymmetric encryption only
- (c) TLS (STARTTLS / SMTPS)
- (d) Hashing

<details><summary>Answer</summary>

**(c) TLS (STARTTLS / SMTPS):** TLS protects the connection (and itself uses both asymmetric and symmetric cryptography). End-to-end email encryption uses S/MIME or PGP.
</details>

**150.** 📜 Which algorithms are used in email security? *(BB AD ICT 2025)*
- (a) AES
- (b) RSA
- (c) SHA
- (d) All of the above

<details><summary>Answer</summary>

**(d) All of the above:** S/MIME and PGP use RSA (key exchange and signatures), AES (encrypting the message) and SHA (hashing for signatures).
</details>

**151.** 📜 In the CIA model, the threat of **interception** mainly attacks: *(BB Asst. Programmer 2023 written)*
- (a) Confidentiality
- (b) Integrity
- (c) Availability
- (d) Non-repudiation

<details><summary>Answer</summary>

**(a) Confidentiality:** Interception → confidentiality; falsification (modification) and masquerade → integrity/authenticity; denial of service → availability. This was asked as a written question.
</details>

**152.** 📜 In a man-in-the-middle attack on plain Diffie-Hellman, the attacker: *(BB Asst. Programmer 2023 written)*
- (a) Breaks the discrete logarithm
- (b) Sets up a separate shared key with each party and relays the traffic
- (c) Reads the private keys from the network
- (d) Factorises the modulus

<details><summary>Answer</summary>

**(b) Sets up a separate shared key with each party and relays the traffic:** Mallory sends her own public values to Alice and Bob, so each shares a key with Mallory. Authenticating the exchange (signatures, certificates, as in TLS) prevents it.
</details>

**153.** 📜 To give a messaging app **end-to-end** encryption at the lowest development and maintenance cost, the encryption should be added at the: *(BB Asst. Programmer 2023 written)*
- (a) Physical layer
- (b) Data link layer
- (c) Network layer
- (d) Application layer

<details><summary>Answer</summary>

**(d) Application layer:** Only the application layer sees the message at both endpoints, so it alone gives true end-to-end protection with no change to network devices.
</details>
