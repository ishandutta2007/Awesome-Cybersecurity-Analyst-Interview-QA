# 📊 SIEM, Log Analysis & Monitoring

[← Back to main README](../README.md)

---

### Q: What is a SIEM, and what are its core functions in a SOC?

**Answer:**
A SIEM (Security Information and Event Management) system aggregates, normalizes, and correlates log/event data from many sources (firewalls, endpoints, servers, applications, cloud services) into a centralized platform. Core functions: **log aggregation and normalization** (collecting diverse log formats into a consistent, searchable schema), **correlation** (detecting patterns across multiple events/sources that individually might look benign but together indicate an attack — e.g., a failed login burst followed by a successful login from a new location), **alerting** (triggering notifications when correlation rules or anomaly detection match suspicious patterns), and **retention/reporting** for compliance, forensics, and historical threat hunting. A SIEM is central to a SOC's visibility, but its effectiveness depends heavily on proper log source coverage, rule tuning, and analyst follow-through — a SIEM full of untuned, noisy rules is often worse than a smaller set of well-tuned, high-fidelity detections.

---

### Q: You see a spike of failed login attempts followed by a successful login for the same account. Walk through how you'd investigate this in your SIEM.

**Answer:**
1. **Establish the pattern**: query for the specific account's authentication events over the relevant window — number of failed attempts, source IPs, timing (is this a slow, spread-out pattern suggesting a deliberate slow brute force to evade rate limiting, or a rapid burst?).
2. **Check the successful login's context**: source IP/geolocation compared to the account's normal login patterns (impossible travel, unfamiliar country, unusual time of day, unfamiliar device/user-agent).
3. **Correlate with other signals**: did this account perform any unusual actions immediately after the successful login (privilege escalation attempts, access to sensitive resources it doesn't normally touch, mass file downloads)?
4. **Check for a pattern across accounts**: is this an isolated incident on one account, or part of a broader **password spraying** campaign hitting many accounts with a few common passwords (which often shows up as many accounts each with a small number of failed attempts, rather than one account with many)?
5. **Take action based on findings**: if credential compromise looks likely, force a password reset, review/revoke active sessions, and check for any resulting unauthorized activity — and if it's part of a wider campaign, consider broader mitigations like tightening lockout policies, enforcing MFA, or blocking the source IP/range at the firewall.

---

### Q: What is log normalization, and why is it a necessary step before effective correlation/analysis across multiple log sources?

**Answer:**
Different systems produce logs in wildly different formats, field names, and timestamp conventions (a firewall log looks nothing like a Windows Event Log or a cloud API audit log). **Log normalization** transforms these varied raw formats into a **consistent schema** (e.g., mapping each source's "source IP" field, however it's originally labeled, into a standard `src_ip` field) so that correlation rules and searches can be written **once** and applied consistently across all log sources, rather than needing source-specific logic for every single search/rule. Without normalization, meaningfully correlating events across different systems (e.g., "did this IP that triggered a firewall alert also show up in an authentication log?") becomes far more error-prone and labor-intensive.

---

### Q: Write a basic SIEM query (in a generic style, e.g., Splunk SPL-like syntax) to find all failed login attempts from a single source IP exceeding a threshold within a time window.

**Answer:**
```
index=auth_logs sourcetype=windows_security EventCode=4625
| stats count by src_ip, dest_host
| where count > 10
| sort -count
```
This searches authentication logs for failed login events (Windows Event ID 4625 is "an account failed to log on"), groups by source IP and destination host, and filters to source IPs with more than 10 failed attempts — a simple building block for detecting brute-force or password-spraying activity. In practice you'd also bucket by a specific time window (e.g., `bin _time span=10m`) so the threshold applies within a meaningful window rather than across the entire log retention period, since 10 failed logins spread over 6 months is very different from 10 failed logins in 2 minutes.

---

### Q: What is the difference between signature-based and anomaly-based (behavioral) detection, and what are the tradeoffs of each?

**Answer:**
**Signature-based detection** matches activity against known patterns of malicious behavior (e.g., a specific malware hash, a known exploit's network pattern) — highly accurate (low false positive rate) for known threats, but **cannot detect novel/zero-day attacks** it has no signature for, and requires continuous signature updates as new threats emerge. **Anomaly-based (behavioral) detection** establishes a baseline of "normal" behavior (for a user, host, or network) and flags significant deviations from that baseline — this can catch **previously unseen attacks** without needing a specific signature, but tends to produce **more false positives** (since legitimate but unusual behavior can also deviate from baseline) and requires a sufficient baseline period and careful tuning to be effective. Most mature security programs use both approaches together, since they cover complementary detection gaps.

---

### Q: What is Windows Event ID 4688, and why is process creation logging particularly valuable for detecting malicious activity?

**Answer:**
Event ID 4688 logs **process creation** on Windows — recording the process name, command line arguments (if command-line auditing is enabled), the parent process, and the user context under which it ran. This is particularly valuable for detection because many attack techniques manifest as **unusual process chains or suspicious command-line patterns** — e.g., Microsoft Word (`winword.exe`) spawning PowerShell (`powershell.exe`) is a classic indicator of a malicious macro executing a payload, since legitimate Word usage essentially never involves spawning a scripting interpreter as a child process. Detecting this kind of **parent-child process anomaly** and suspicious command-line content (e.g., heavily obfuscated/base64-encoded PowerShell commands) is a cornerstone of endpoint-based threat detection, which is why process creation logging (often enriched further by EDR tools) is considered one of the highest-value log sources for a SOC.

---

### Q: What is log retention, and what factors determine how long an organization should retain security logs?

**Answer:**
Log retention refers to how long collected logs are stored before being archived or deleted. Key factors: **compliance/regulatory requirements** (e.g., PCI-DSS commonly requires at least 1 year of retention, with 3 months immediately available for analysis; other regulations vary by industry/jurisdiction), **incident detection/investigation needs** (some intrusions go undetected for months — if logs are purged before a breach is discovered, critical forensic evidence of the initial compromise and lateral movement is permanently lost), and **storage cost/performance constraints** (retaining large volumes of raw log data indefinitely at full searchability is expensive, often leading organizations to a tiered approach — e.g., hot/fast storage for recent logs used in active detection, and cheaper cold/archival storage for older logs kept for compliance/rare deep investigations).

---

### Q: What is "alert fatigue," and what are practical ways a SOC can reduce it without simply turning off detections?

**Answer:**
Alert fatigue occurs when analysts are overwhelmed by a high volume of alerts (many of them low-value or false positives), leading to desensitization, slower response times, and a real risk of missing genuinely critical alerts buried in the noise. Practical mitigations (rather than just disabling detections, which risks losing genuine coverage): **tuning detection rules** based on observed false-positive patterns (adding legitimate exclusions/allowlists for known-benign but noisy activity), **alert correlation/aggregation** (grouping related low-fidelity alerts into a single higher-confidence composite alert rather than presenting each individually), **risk-based alert prioritization/scoring** (surfacing the highest-risk alerts first rather than a flat, undifferentiated queue), and **automation (SOAR)** for well-understood, repetitive triage steps (e.g., automatically enriching an alert with threat intel lookups before it reaches an analyst), freeing analyst attention for genuine judgment calls rather than repetitive manual enrichment.

---

### Q: What is the MITRE ATT&CK framework, and how is it used in a SOC to structure detection engineering and threat hunting?

**Answer:**
MITRE ATT&CK is a publicly maintained knowledge base of adversary **tactics** (the "why" — the attacker's goal at a given stage, like "Initial Access" or "Lateral Movement") and **techniques/sub-techniques** (the "how" — specific methods used to achieve that tactic, like "Phishing" or "Pass the Hash"), based on observed real-world adversary behavior. SOCs use it to: **map existing detections** to specific ATT&CK techniques (revealing coverage gaps — e.g., "we have strong detection for initial access phishing but nothing for a specific lateral movement technique"), **structure threat hunting hypotheses** around specific techniques known to be used by threat actors relevant to their industry, and provide a **common vocabulary** for describing and communicating attacker behavior across the security industry (e.g., "this incident involved T1059.001 - PowerShell" is unambiguous in a way a purely prose description might not be).

---

### Q: What is the difference between a SIEM and a SOAR platform, and how do they typically work together?

**Answer:**
A **SIEM** focuses on aggregating, correlating, and alerting on security event data. A **SOAR (Security Orchestration, Automation, and Response)** platform focuses on **automating and orchestrating the response** to alerts/incidents — executing predefined playbooks that can enrich an alert with additional context (threat intel lookups, asset ownership info), take automated containment actions (e.g., isolating an endpoint, disabling a compromised account), and route/escalate to human analysts when needed. They typically work together in a pipeline: the **SIEM detects and generates an alert**, which is passed to the **SOAR platform**, which automatically runs enrichment and low-risk response steps, presenting the analyst with a much richer, partially-actioned alert rather than requiring the analyst to manually perform all that enrichment/triage from scratch — significantly reducing mean time to respond (MTTR) for common alert types.

---

### Q: How would you distinguish legitimate PowerShell usage from malicious PowerShell activity when reviewing logs, given that PowerShell is a normal, widely-used administrative tool?

**Answer:**
Key indicators of suspicious PowerShell activity: **encoded/obfuscated commands** (the `-EncodedCommand` flag with base64-encoded content, or heavy use of string concatenation/character substitution to evade signature-based detection), **execution policy bypass flags** (`-ExecutionPolicy Bypass`), **unusual parent processes** (PowerShell spawned by Office applications, a browser, or another script interpreter rather than a normal admin's interactive session or a known management tool), **network activity from PowerShell** (especially connections to unusual/external IPs, consistent with a download-and-execute or command-and-control pattern), and **the specific cmdlets/modules invoked** (e.g., use of `Invoke-Mimikatz`-style credential dumping functions, or `Invoke-WebRequest`/`DownloadString` patterns fetching remote payloads). Context matters heavily — the same command might be routine for a specific sysadmin's normal workflow but highly suspicious coming from a regular user's workstation or an unusual process chain, which is why behavioral baselining (per-host/per-user normal patterns) significantly improves the signal-to-noise ratio over static rule matching alone.

---

### Q: What is a "living off the land" (LOLBin) technique, and why does it make detection more challenging than traditional malware-based attacks?

**Answer:**
"Living off the land" refers to attackers using **legitimate, pre-installed system tools and binaries** (e.g., PowerShell, WMI, `certutil.exe`, `mshta.exe`) to carry out malicious actions, rather than deploying custom malware executables. This makes detection significantly more challenging because these tools are **already present and trusted** on virtually every system, have legitimate administrative uses, and traditional signature/hash-based antivirus detection (which looks for known-bad files) has essentially nothing malicious to detect — the "malware" in a meaningful sense is the *behavior/usage pattern*, not a distinct file. Effective detection requires focusing on **behavioral context** (unusual argument patterns, unexpected parent-child process relationships, unusual timing/frequency of use for a given host/user) rather than relying on the presence of a malicious file, which is a major driver behind the industry shift toward EDR and behavioral analytics over traditional signature-based antivirus.

---
