# 🔑 Security Fundamentals & Core Concepts

[← Back to main README](../README.md)

---

### Q: Explain the CIA triad and give a concrete example of a security control that primarily addresses each pillar.

**Answer:**
**Confidentiality** ensures information is accessible only to authorized parties — e.g., **encryption** of data at rest/in transit. **Integrity** ensures information isn't altered without authorization/detection — e.g., **cryptographic hashing/digital signatures** to verify a file or message hasn't been tampered with. **Availability** ensures systems/data are accessible when needed by authorized users — e.g., **redundancy, load balancing, and DDoS protection**. Most real security decisions involve trade-offs between these three (e.g., very strict access controls improve confidentiality but can hurt availability/usability), so framing a security decision explicitly in terms of which pillar(s) it serves helps clarify the actual goal and acceptable trade-offs.

---

### Q: What is the difference between authentication, authorization, and accounting (AAA)?

**Answer:**
**Authentication** verifies **who you are** (e.g., a password, MFA, a certificate). **Authorization** determines **what you're allowed to do** once authenticated (e.g., role-based permissions, ACLs). **Accounting** (or auditing) tracks and logs **what was actually done** — which resources were accessed, what actions were taken, by whom, and when — providing the audit trail needed for detection, forensics, and compliance. A common real-world failure mode is conflating authentication with authorization — successfully logging in (authentication) doesn't mean a user should have access to everything (authorization is a separate, subsequent check) — privilege escalation vulnerabilities often exploit exactly this gap.

---

### Q: Explain the principle of least privilege, and describe a real consequence of not following it.

**Answer:**
Least privilege means granting users, processes, and systems **only the minimum access/permissions needed** to perform their function, nothing more. A real consequence of violating it: if an employee's account has broad admin rights "just in case," and that account is compromised via phishing, the attacker inherits all of those excessive privileges — turning what could have been a contained, low-impact compromise (limited to that employee's actual job function) into a much larger breach (e.g., domain-wide access, ability to access sensitive systems entirely unrelated to that employee's role). This is why least privilege is a foundational control underlying defense-in-depth — it directly limits the **blast radius** of any single compromised credential or process.

---

### Q: What is defense in depth, and why is relying on a single strong security control (e.g., "we have a really good firewall") considered poor practice?

**Answer:**
Defense in depth is the strategy of layering **multiple, independent security controls** so that if one control fails or is bypassed, others still provide protection — e.g., a firewall, plus endpoint detection, plus network segmentation, plus user awareness training, plus MFA, rather than relying on any single one. Relying on a single strong control is poor practice because **every control eventually fails or is bypassed** (a zero-day vulnerability, a misconfiguration, a phishing email that gets past the email filter, an insider threat) — a single point of failure means that one bypass results in a complete compromise, whereas layered defenses mean an attacker has to defeat multiple independent barriers, each of which also increases the chance of detection somewhere along the way.

---

### Q: What is the difference between a vulnerability, a threat, and a risk?

**Answer:**
A **vulnerability** is a weakness in a system that could potentially be exploited (e.g., unpatched software, a misconfiguration). A **threat** is a potential danger that could exploit a vulnerability (e.g., a specific attacker group, a piece of malware, a natural disaster for availability). **Risk** is the combination of the **likelihood** a threat will exploit a vulnerability and the **impact** if it does — risk is what organizations actually prioritize and manage, since not every vulnerability paired with every conceivable threat represents equal risk (e.g., a critical vulnerability on an internet-facing server represents much higher risk than the same vulnerability on an air-gapped, physically secured internal system with no plausible threat actor able to reach it).

---

### Q: Explain social engineering and describe the difference between phishing, spear phishing, and whaling.

**Answer:**
Social engineering manipulates people (rather than exploiting technical vulnerabilities) into performing actions or divulging information that compromises security, exploiting psychological factors like urgency, authority, or trust. **Phishing** is a broad, untargeted attack sent to many recipients (e.g., a generic "your account has been suspended" email). **Spear phishing** is a targeted attack customized for a specific individual or organization, using researched, personalized details to increase credibility. **Whaling** is spear phishing specifically targeting high-value individuals (executives, finance officers) — often impersonating another executive to request urgent wire transfers or sensitive data, exploiting organizational hierarchy and urgency.

---

### Q: What is the difference between a false positive and a false negative in a security detection context, and why is the trade-off between them a genuine operational challenge for a SOC?

**Answer:**
A **false positive** is an alert flagging something as malicious/suspicious when it's actually benign. A **false negative** is a failure to detect genuinely malicious activity, letting it go unflagged. Tuning detection rules more aggressively (to catch more true threats) typically increases false positives; tuning conservatively (to reduce noise) risks missing genuine threats (false negatives). This is a genuine operational challenge because **excessive false positives cause alert fatigue** — analysts become desensitized or overwhelmed and may miss or deprioritize a genuine alert buried among many false ones — while too many false negatives mean real intrusions go undetected; SOC teams continuously tune detection thresholds/rules and invest in enrichment/correlation to try to shift this trade-off favorably rather than treating it as a one-time setting.

---

### Q: What is the difference between a security policy, a standard, a guideline, and a procedure?

**Answer:**
A **policy** is a high-level statement of management intent and requirements (e.g., "all sensitive data must be encrypted at rest"), typically mandatory and broad. A **standard** specifies mandatory, specific technical requirements that implement a policy (e.g., "all sensitive data at rest must be encrypted using AES-256"). A **guideline** offers recommended (not mandatory) best-practice advice for achieving policy/standard objectives, allowing flexibility. A **procedure** is a detailed, step-by-step set of instructions for performing a specific task (e.g., "steps to configure disk encryption on a new laptop"). This hierarchy matters for governance because it separates **what must be done and why** (policy) from **how it's precisely measured/enforced** (standard) from **optional best practices** (guideline) from **exact execution steps** (procedure) — conflating these levels is a common source of unclear or unenforceable security documentation.

---

### Q: Explain the difference between a Type 1 and Type 2 hypervisor, and why this matters for security in virtualized/cloud environments.

**Answer:**
A **Type 1 (bare-metal) hypervisor** runs directly on the physical hardware without an underlying host operating system (e.g., VMware ESXi, Microsoft Hyper-V, Xen) — this is the standard for data center/cloud virtualization, with a smaller attack surface (no separate general-purpose OS underneath to compromise) and generally better performance/isolation. A **Type 2 (hosted) hypervisor** runs as an application on top of a conventional host OS (e.g., VirtualBox, VMware Workstation) — convenient for desktop/development use, but its security depends on the underlying host OS's security as well, adding an additional layer that could be compromised. In cloud/enterprise virtualization security, understanding hypervisor type matters for reasoning about **VM escape** risks (an attacker breaking out of a guest VM to compromise the hypervisor or other tenants' VMs) — a critical, though rare, class of vulnerability with severe implications in multi-tenant cloud environments.

---

### Q: What is the CVE, CVSS, and CWE system, and how do they relate to each other?

**Answer:**
**CVE (Common Vulnerabilities and Exposures)** is a standardized identifier and public catalog for individual, specific known vulnerabilities (e.g., CVE-2024-XXXXX) — it identifies *what* a specific vulnerability is. **CVSS (Common Vulnerability Scoring System)** provides a standardized numeric score (0-10) and severity rating for a given CVE, based on factors like exploitability and impact — it helps prioritize *how severe/urgent* a vulnerability is. **CWE (Common Weakness Enumeration)** is a taxonomy of general *types/categories* of software weaknesses (e.g., CWE-79 for Cross-Site Scripting) that a specific CVE might fall under — it classifies the *underlying root-cause pattern*, useful for understanding recurring weakness classes across many different specific CVEs. Together, they let security teams identify a specific flaw (CVE), understand its general weakness category (CWE) for broader remediation patterns, and prioritize response based on severity (CVSS).

---

### Q: What is the difference between "security through obscurity" and legitimate security controls, and is hiding information ever a valid part of a security strategy?

**Answer:**
"Security through obscurity" refers to relying on **secrecy of design/implementation details** as the *primary or sole* security mechanism (e.g., believing a system is safe simply because attackers don't know it exists or don't know its internal workings) — this is considered poor practice as a primary defense because obscurity is fragile (information leaks, gets discovered through scanning/reconnaissance, or is reverse-engineered) and provides a false sense of security if it's the only protection in place. However, **secrecy can be a legitimate supplementary layer** within defense in depth (e.g., not publicly advertising internal network architecture, or using non-default ports as one of many hardening measures) — the key distinction is whether obscurity is relied upon as the fundamental security guarantee (bad practice) versus used as one additional, non-load-bearing layer alongside genuinely robust controls like strong authentication and encryption (acceptable).

---

### Q: What is the concept of "assume breach," and how does it change security architecture and operational priorities compared to a purely perimeter-focused security model?

**Answer:**
"Assume breach" is a mindset/architectural philosophy that assumes an attacker **will eventually gain some foothold** inside the network (via phishing, an unpatched vulnerability, an insider, or a supply chain compromise) rather than betting everything on preventing initial access. This shifts priorities from a purely **perimeter-focused model** (strong outer defenses, implicit trust once inside) toward **internal segmentation, continuous monitoring, and rapid detection/response** capabilities — e.g., micro-segmentation to limit lateral movement even after initial compromise, robust internal logging/monitoring (not just perimeter logging) to detect post-compromise activity, and well-rehearsed incident response processes assuming detection will happen *during* an active intrusion rather than only being able to prevent intrusions entirely. This philosophy underlies modern **Zero Trust** architecture, which explicitly designs for the assumption that any network location (internal or external) could be hostile.

---

### Q: What is the difference between a Zero Trust architecture and a traditional "castle-and-moat" network security model?

**Answer:**
The traditional **"castle-and-moat" model** establishes a strong perimeter (firewall, VPN) and implicitly trusts traffic/users once they're inside that perimeter — the underlying assumption is that internal network location itself confers a degree of trust. **Zero Trust** rejects that assumption entirely — it requires **continuous verification of identity and device posture for every access request**, regardless of whether the request originates from inside or outside the traditional network perimeter, following the principle of "never trust, always verify." This typically involves strong identity verification (MFA) for every resource access, micro-segmentation limiting what any single verified identity/device can reach, and continuous monitoring/re-evaluation of trust (e.g., re-checking device health, unusual behavior) rather than a one-time perimeter check at login — reflecting the reality that modern threats (remote work, cloud services, compromised internal accounts) make a hard perimeter increasingly unreliable as the sole security boundary.

---
