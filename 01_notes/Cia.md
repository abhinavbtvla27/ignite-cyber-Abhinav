## W1-M2-S: Security Foundations – CIA, Risk & Frameworks

### 1. CIA Triad
The CIA Triad is the foundation of information security.

- **Confidentiality:** Ensures information is accessible only to authorized users. Example: Password-protected files.
- **Integrity:** Ensures information remains accurate and is not modified without authorization. Example: File hashing.
- **Availability:** Ensures systems and information are accessible when needed. Example: Backups and redundant servers.

### 2. Security Concepts
- **Authentication:** Verifies who a user is.
- **Authorization:** Determines what an authenticated user can access.
- **Accounting:** Records and monitors user activities.
- **Non-repudiation:** Ensures someone cannot deny an action they performed.

### 3. Asset, Threat, Vulnerability and Risk
- **Asset:** Anything valuable that needs protection (data, devices, networks).
- **Threat:** Something that can cause damage to an asset (hackers, malware).
- **Vulnerability:** A weakness that can be exploited (weak passwords, outdated software).
- **Risk:** The possibility of a threat exploiting a vulnerability and causing damage.

**Risk assessment:**
- Inherent Risk: Risk before security controls are applied.
- Residual Risk: Risk remaining after security controls are applied.

### 4. Risk Treatment Methods
1. Avoid – Eliminate the activity causing the risk.
2. Mitigate – Reduce the likelihood or impact using security controls.
3. Transfer – Shift some financial consequences to another party, such as insurance.
4. Accept (Tolerate) – Acknowledge and accept the remaining risk.
5. Terminate – Stop the risky activity where applicable.

Risk is commonly evaluated using:
Risk = Likelihood × Impact.

### 5. Security Principles
- **Defense in Depth:** Multiple layers of security to protect systems.
- **Least Privilege:** Give users only the permissions required for their work.
- **Attack Surface:** All possible entry points an attacker could exploit.
- **Zero Trust:** Never automatically trust users or devices; continuously verify access.

### 6. Cyber Kill Chain and MITRE ATT&CK
- **Cyber Kill Chain:** Describes the stages of a cyberattack, from reconnaissance to actions on objectives.
- **MITRE ATT&CK:** A knowledge base of real-world adversary tactics and techniques.

Important distinction:
- Tactics = Why an attacker performs an action (their objective).
- Techniques = How an attacker achieves that objective.

### 7. Security Frameworks – Overview
- **NIST CSF 2.0:** Provides six functions – Govern, Identify, Protect, Detect, Respond and Recover.
- **ISO/IEC 27001:2022:** Standard for establishing and maintaining an Information Security Management System (ISMS).
- **CIS Controls v8.1:** Prioritized set of practical cybersecurity safeguards.
- **OWASP Top 10:** Highlights major web application security risks.
- **OWASP WSTG:** Guide for testing web application security.
- **OWASP ASVS:** Standard for verifying web application security requirements.
- **PTES:** Framework describing the phases of penetration testing.
- **NIST SP 800-115:** Technical guide for information security testing and assessment.
- **NIST SP 800-61 Rev. 3:** Guide for cybersecurity incident response.

### 8. Security Control Classification
- Preventive: Stops incidents before they happen (firewalls, access controls).
- Detective: Identifies suspicious activity (IDS, monitoring).
- Corrective: Helps recover or fix problems after an incident (patching, restoring backups).

### Conclusion
Security foundations help organizations protect their assets, identify threats, assess risks and implement appropriate security controls. Frameworks provide structured guidance for managing and improving cybersecurity.
