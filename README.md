<div align="center">
  <img src="assets/banner.svg" alt="Awesome Cybersecurity Analyst Interview Q&A Banner" width="800">
</div>

# 🛡️ Awesome Cybersecurity Analyst Interview Q&A 🔐

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a> <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

A curated, no-fluff collection of **Cybersecurity Analyst interview questions with answers**, organized by topic. Built for candidates prepping for SOC Analyst, Security Analyst, Incident Responder, Threat Intelligence Analyst, and GRC Analyst roles — and for interviewers building question banks.

Every answer aims to be **concise, correct, and interview-ready** — the kind of answer that would actually land well in a 45-minute technical round, not a textbook chapter.

> ⭐ Star this repo if it helps your prep. PRs adding new questions, fixing answers, or improving explanations are very welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

> ⚠️ **Ethics note:** This repo is for defensive, educational interview prep only. Answers describing attacker techniques (e.g., malware behavior, exploitation concepts) are included at the conceptual level needed for defenders to recognize and respond to them — not as offensive how-to guides. Always operate within the law and with proper authorization.

---

## 📚 Table of Contents 📑

| # | Topic | Questions | Difficulty Mix |
|---|-------|-----------|-----------------|
| 01 | 🌐 [Networking Fundamentals & Protocols](topics/01-networking-fundamentals.md) | 14 | Easy → Hard |
| 02 | 🛡️ [Security Fundamentals & Core Concepts](topics/02-security-fundamentals.md) | 13 | Easy → Medium |
| 03 | 📊 [SIEM, Log Analysis & Monitoring](topics/03-siem-log-analysis.md) | 12 | Medium → Hard |
| 04 | 🚨 [Incident Response & Digital Forensics](topics/04-incident-response-forensics.md) | 12 | Medium → Hard |
| 05 | 🦠 [Malware Analysis & Threat Intelligence](topics/05-malware-threat-intel.md) | 12 | Medium → Hard |
| 06 | ⚔️ [Vulnerability Management & Penetration Testing](topics/06-vulnerability-management-pentesting.md) | 12 | Medium → Hard |
| 07 | 🔑 [Cryptography](topics/07-cryptography.md) | 12 | Easy → Hard |
| 08 | 👤 [Identity & Access Management](topics/08-identity-access-management.md) | 11 | Easy → Medium |
| 09 | ☁️ [Cloud Security](topics/09-cloud-security.md) | 11 | Medium → Hard |
| 10 | 🌍 [Web & Application Security](topics/10-web-application-security.md) | 12 | Medium → Hard |
| 11 | 🛠️ [Security Tools & Scripting (Python/Bash)](topics/11-security-tools-scripting.md) | 11 | Easy → Hard |
| 12 | ⚖️ [GRC, Compliance & Risk Management](topics/12-grc-compliance-risk.md) | 10 | Easy → Medium |
| 13 | 🗣️ [Scenario-based & Behavioral](topics/13-scenario-behavioral.md) | 12 | Medium → Hard |

**Total: 154 questions** in v1, growing with community contributions.📈

---

## 🧭 How to Use This Repo

- **Cramming for an interview next week?** Start with the topic weighted heaviest for your target role (see below), and read the "Follow-up" notes — interviewers almost always dig deeper.
- **Deep prep over weeks?** Work through every file top to bottom — for hands-on topics (log analysis, forensics, scripting), try the concepts against a home lab or a platform like TryHackMe/HackTheBox rather than just reading the answer.
- **Interviewing candidates?** Use these as a base question bank — mix easy/medium/hard per round, and use the follow-ups and scenario questions to gauge real-world judgment, not just memorized definitions.

### 🎯 Suggested focus by role

| Role | Prioritize |
|------|------------|
| 🕵️ SOC Analyst (Tier 1/2) | SIEM/Log Analysis, Networking Fundamentals, Security Fundamentals, Scenario-based |
| 🚒 Incident Responder | Incident Response/Forensics, Malware Analysis, Networking, Scenario-based |
| 🧠 Threat Intelligence Analyst | Malware Analysis/Threat Intel, Networking, Security Fundamentals |
| 🥷 Penetration Tester / Red Teamer | Vulnerability Management/Pentesting, Web App Security, Networking, Scripting |
| ☁️ Cloud Security Analyst | Cloud Security, IAM, Networking, GRC |
| 📋 GRC / Compliance Analyst | GRC/Compliance/Risk, Security Fundamentals, IAM |
| 🏗️ Security Engineer | Security Tools/Scripting, Cloud Security, Cryptography, Web App Security |

---

## 🗂️ Repo Structure

```
Awesome-Cybersecurity-Analyst-Interview-QA/
├── README.md                 ← you are here
├── CONTRIBUTING.md
├── LICENSE
└── topics/
    ├── 01-networking-fundamentals.md
    ├── 02-security-fundamentals.md
    ├── 03-siem-log-analysis.md
    ├── 04-incident-response-forensics.md
    ├── 05-malware-threat-intel.md
    ├── 06-vulnerability-management-pentesting.md
    ├── 07-cryptography.md
    ├── 08-identity-access-management.md
    ├── 09-cloud-security.md
    ├── 10-web-application-security.md
    ├── 11-security-tools-scripting.md
    ├── 12-grc-compliance-risk.md
    └── 13-scenario-behavioral.md
```

## 🛣️ Roadmap (v2+)

- [ ] Add "Company/certification tags" (which questions map to CompTIA Security+/CySA+, GCIH, OSCP-adjacent topics, etc.)
- [ ] Add a `/mock-interviews` folder with full simulated SOC-analyst and IR tabletop scenarios
- [ ] Add difficulty badges per question
- [ ] Add sample log snippets / packet captures for hands-on log-analysis practice questions
- [ ] Add a companion cheat-sheet repo for common ports/protocols, MITRE ATT&CK tactic summaries, and Windows/Linux forensic artifact locations
- [ ] Community-submitted "how I answered this in a real interview" notes

## 🤝 Contributing

This is meant to be a living, community-curated resource. See [CONTRIBUTING.md](CONTRIBUTING.md) for the format to follow when submitting a question.

## 📄 License

Content is released under the [MIT License](LICENSE) — free to use, fork, and adapt.

##  Star History
<div align="center">
<a href="https://www.star-history.com/?repos=ishandutta2007/Awesome-Cybersecurity-Analyst-Interview-QA&type=date&legend=bottom-right">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-Cybersecurity-Analyst-Interview-QA&type=date&theme=dark&legend=bottom-right" />
<source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-Cybersecurity-Analyst-Interview-QA&type=date&legend=bottom-right" />
<img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-Cybersecurity-Analyst-Interview-QA&type=date&legend=bottom-right" />
</picture>
</a>
</div>

---

*Maintained by [@ishandutta2007](https://github.com/ishandutta2007). Part of a series of "Awesome" curated technical resources.*
