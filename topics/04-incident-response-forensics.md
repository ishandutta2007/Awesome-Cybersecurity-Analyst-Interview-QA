# 🚨 Incident Response & Digital Forensics

[← Back to main README](../README.md)

---

### Q: Walk through the standard incident response lifecycle phases.

**Answer:**
The commonly referenced (NIST-based) phases: (1) **Preparation** — having tools, playbooks, trained staff, and communication plans ready *before* an incident occurs. (2) **Detection & Analysis** — identifying that an incident is occurring and understanding its scope/nature. (3) **Containment** — limiting the spread/impact (often split into short-term containment to stop immediate damage and long-term containment while a full remediation is prepared). (4) **Eradication** — removing the root cause (malware, unauthorized access, vulnerabilities exploited). (5) **Recovery** — restoring affected systems to normal operation, with monitoring for signs of recurrence. (6) **Lessons Learned (Post-Incident Review)** — documenting what happened, what worked, what didn't, and updating processes/controls accordingly. Skipping the preparation or lessons-learned phases is a common real-world failure — organizations often treat IR as purely reactive rather than building genuine preparedness or feeding incidents back into improved defenses.

---

### Q: What is the order of volatility, and why does it matter for evidence collection during an incident?

**Answer:**
The order of volatility describes the sequence in which digital evidence should be collected, from **most volatile (collect first) to least volatile (collect last)**, because volatile evidence is lost quickest: **CPU registers/cache** → **RAM (memory)** → **network state/connections** → **running processes** → **disk data** → **logs on remote/archived systems** → **physical configuration/network topology** → **archival media/backups**. This matters because if you image a hard drive first and only later think to capture RAM, you may have already lost critical volatile evidence (e.g., an in-memory-only malware payload, active network connections, decryption keys held only in memory) — and in some cases, the very act of investigating (e.g., simply powering off a machine before collecting memory) can permanently destroy the most valuable evidence.

---

### Q: You've confirmed a workstation is compromised with active malware. What are your immediate containment considerations, and why might you NOT simply power it off immediately?

**Answer:**
Immediate considerations: **isolate the host from the network** (e.g., disabling its network port/disconnecting Wi-Fi, or using EDR-based network isolation) to stop further lateral movement or data exfiltration, while ideally keeping the machine **powered on** if forensic value matters — powering off immediately destroys **volatile evidence in RAM** (active malware processes, network connections, potentially unencrypted data or keys that only exist in memory and would never be recoverable from disk alone) and can also trigger anti-forensic behaviors in some malware designed to wipe disk evidence specifically on shutdown. The typical approach is network isolation (containing the threat) while preserving system state for a memory capture and full forensic disk image, only powering down after volatile evidence has been properly collected — though this must be balanced against the specific incident's urgency (e.g., active, ongoing data exfiltration might justify immediate, more disruptive containment even at some forensic cost).

---

### Q: What is chain of custody, and why is it critical for evidence collected during a security incident, especially if legal action might follow?

**Answer:**
Chain of custody is the **documented, unbroken record** of who collected a piece of evidence, when, how it was handled/stored, and who accessed it at every point from collection through any eventual legal proceeding. It's critical because if the chain of custody is broken or poorly documented, opposing counsel in a legal proceeding can argue the evidence may have been **tampered with, mishandled, or is not authentically what it's claimed to be** — potentially getting it excluded entirely, regardless of how technically sound the original forensic analysis was. Practically, this means using **write-blockers** when imaging drives (to guarantee original evidence isn't altered), maintaining detailed collection/handling logs, using **cryptographic hashes** (e.g., MD5/SHA256) of forensic images to prove they haven't been altered since collection, and storing evidence securely with access logging.

---

### Q: What is the difference between a forensic disk image and simply copying files from a drive?

**Answer:**
A **forensic (bit-for-bit/bitstream) image** captures an **exact copy of every bit** on the storage medium, including deleted files (until overwritten), file slack space, unallocated space, and metadata — not just the visible, currently-existing files a normal file copy would capture. This matters forensically because critical evidence often lives in exactly the data a normal copy would miss — deleted files an attacker tried to remove, remnants in slack space, or metadata revealing timestamps/access patterns. Forensic images are also created using **write-blockers** and verified with cryptographic hashes to prove the image is an exact, unaltered, complete copy of the original media — a standard file copy provides none of these evidentiary guarantees and would alter metadata (like access timestamps) on the source in the process.

---

### Q: What is memory forensics, and what kind of evidence can you find in a memory (RAM) capture that you couldn't find on disk?

**Answer:**
Memory forensics analyzes a captured snapshot of a system's RAM to recover evidence that exists only transiently in memory. This can reveal: **running/hidden processes** (including malware that never writes itself to disk, running purely in memory — "fileless malware"), **network connections active at capture time**, **encryption keys or decrypted data** that exist unencrypted only in memory even though the corresponding disk data is encrypted at rest, **injected code** in legitimate process memory (a common malware evasion technique — process injection), and **command history/clipboard contents**. Tools like Volatility are commonly used to parse and analyze memory captures, extracting these artifacts systematically from the raw memory dump.

---

### Q: What is the difference between containment, eradication, and recovery in incident response, and why is it a mistake to skip straight to eradication before proper containment/investigation?

**Answer:**
**Containment** stops the incident from spreading/causing further damage without necessarily removing the threat entirely yet. **Eradication** removes the root cause (malware, backdoors, compromised accounts) from the environment. **Recovery** restores affected systems to trusted, normal operation and monitors for recurrence. Skipping straight to eradication (e.g., immediately wiping/reimaging a compromised machine) before proper containment and investigation is a mistake because: you may **destroy evidence** needed to understand the full scope of the compromise (how did they get in, what did they access, are there other compromised systems), and you risk **incomplete eradication** if you haven't first fully understood the attacker's foothold — e.g., cleaning one compromised machine while missing a persistence mechanism the attacker planted on three other machines, only to have the "resolved" incident recur days later because the true scope was never determined.

---

### Q: What is a tabletop exercise, and why is it a valuable part of incident response preparation even though no real technical work happens during it?

**Answer:**
A tabletop exercise is a **discussion-based simulation** of a hypothetical security incident, walking a cross-functional team (security, IT, legal, communications, executive leadership) through how they'd respond to a scripted scenario, without any actual live systems being touched. It's valuable because it **surfaces gaps in the incident response plan, unclear roles/responsibilities, and communication breakdowns** in a low-stakes setting — far better to discover during a tabletop that "nobody actually knows who has authority to take a production system offline" than to discover it for the first time during an actual live breach, when confusion and delay directly translate into worse outcomes. It also builds familiarity and muscle memory across teams that may rarely interact outside of an actual incident, improving real coordination when a genuine incident occurs.

---

### Q: What is the difference between IoCs (Indicators of Compromise) and IoAs (Indicators of Attack), and why has security detection increasingly shifted focus toward IoAs?

**Answer:**
**IoCs** are static, after-the-fact artifacts of a known compromise — specific file hashes, malicious IP addresses/domains, or registry keys associated with a known attack. **IoAs** focus on the **behaviors and techniques** an attacker uses during an active attack, regardless of the specific tools/indicators involved (e.g., "a process is attempting to dump credentials from LSASS memory" is an IoA describing malicious *behavior*, independent of which specific malware family is doing it). The shift toward IoA-based detection reflects that IoCs are **easily changed by attackers** (a new file hash, a new C2 domain defeats a purely IoC-based detection instantly) while the underlying **techniques/behaviors change far more slowly**, since attackers are constrained by what actually works technically — detecting the behavior itself (credential dumping, process injection, lateral movement patterns) provides more durable, harder-to-evade detection than chasing an ever-changing list of specific known-bad indicators.

---

### Q: How would you determine the initial access vector (how an attacker first got in) during an incident investigation when there's no obvious phishing email or exploited vulnerability immediately apparent?

**Answer:**
Systematic approach: (1) Establish the **earliest known timestamp of malicious activity** from available evidence (process creation logs, EDR alerts, unusual authentication events) to bound the search window. (2) Review **authentication logs** around that window for anomalies (unusual source IPs/geolocations, off-hours logins, use of dormant/service accounts). (3) Check for **exploitation of internet-facing services** (web server logs for unusual requests/exploit patterns, VPN/remote access logs for suspicious connections) around the timeframe. (4) Review **email security logs** for delivered-but-not-yet-clicked phishing that might have been missed by initial review, or attachments/links that weren't flagged as malicious at delivery time (a very common gap, since malicious payloads/domains are sometimes weaponized *after* initial delivery). (5) Check for **supply chain/third-party access** (a compromised vendor account, a malicious software update) if internal vectors don't explain the timeline. This process often requires cross-referencing multiple log sources methodically rather than expecting a single obvious "smoking gun," since sophisticated attackers specifically try to blend initial access into normal-looking activity.

---

### Q: What is the difference between a "known-good" baseline comparison approach and a purely signature/anomaly-based approach when investigating whether a system has been tampered with?

**Answer:**
A **known-good baseline comparison** involves comparing the current state of a system (file hashes, configuration, installed software, running processes) against a **previously captured trusted baseline** of that same system (e.g., from before deployment, or from a known-clean gold image) to identify any unauthorized changes — this can catch subtle, unknown tampering that wouldn't match any known malware signature and wouldn't necessarily look anomalous in isolation (e.g., a single modified system file that blends in perfectly with its surroundings). This complements signature/anomaly-based detection (which look for known-bad patterns or statistical deviations from typical behavior) by instead asking "has *this specific system* changed from its own known-trusted state," which is especially valuable for detecting sophisticated, low-and-slow tampering (like a supply-chain compromise or a rootkit modifying system binaries) that's specifically designed to blend in and avoid triggering anomaly-based alerts.

---

### Q: After remediating a significant incident, what should a good post-incident review (lessons learned) process actually produce, beyond just a narrative report of what happened?

**Answer:**
A good post-incident review should produce **concrete, actionable outputs**, not just a retrospective narrative: (1) **specific control gaps identified** and owners assigned to remediate them (e.g., "MFA wasn't enforced on this legacy VPN — action: enforce by [date], owner: [team]"), (2) **detection gaps** mapped to what should be added or tuned (e.g., "we had no alert for this specific lateral movement technique — action: build detection rule, owner: detection engineering"), (3) **process/communication issues** surfaced during the response (e.g., "there was a 2-hour delay because on-call escalation paths were unclear — action: update the on-call runbook"), and (4) a **timeline of the incident** validated against available evidence, useful both for the current incident's documentation and as a reference/training case for future tabletop exercises. The key differentiator from a weak post-incident review is that a strong one produces **tracked, assigned action items with follow-up**, rather than a report that's read once and filed away without driving actual improvement.

---
