# 🪪 Identity & Access Management

[← Back to main README](../README.md)

---

### Q: What is multi-factor authentication (MFA), and why is SMS-based MFA generally considered weaker than an authenticator app or hardware security key?

**Answer:**
MFA requires proving identity through **two or more independent factor categories** — something you know (password), something you have (a phone, hardware token), or something you are (biometrics) — since compromising multiple independent factors is significantly harder for an attacker than compromising just one. **SMS-based MFA** is considered weaker because it's vulnerable to **SIM swapping** (an attacker socially engineers a mobile carrier into transferring the victim's phone number to an attacker-controlled SIM) and **SS7 protocol vulnerabilities** (allowing interception of SMS messages at the telecom infrastructure level) — the "something you have" factor (the phone number) can be compromised through channels entirely outside the victim's control or awareness. **Authenticator apps** (TOTP-based) and especially **hardware security keys** (like FIDO2/WebAuthn keys) are stronger because they don't depend on the telecom network at all and, in the case of hardware keys, are also resistant to phishing (since the cryptographic challenge-response is bound to the legitimate site's actual domain, making it useless if replayed against a phishing site).

---

### Q: What is the difference between authentication protocols like SAML, OAuth, and OpenID Connect, and when is each used?

**Answer:**
**SAML (Security Assertion Markup Language)** is an XML-based standard primarily used for enterprise **Single Sign-On (SSO)**, allowing an Identity Provider to assert a user's authenticated identity to a Service Provider — common in corporate/enterprise application SSO scenarios. **OAuth 2.0** is an **authorization** framework (not authentication) that allows a user to grant a third-party application limited access to their resources on another service **without sharing their password** (e.g., granting a photo printing app access to your cloud photo storage) — it's about delegated access, not proving identity. **OpenID Connect (OIDC)** is built **on top of OAuth 2.0**, adding a standardized **authentication** layer (an ID token containing verified identity information) — this is why OIDC is commonly used for consumer-facing "Login with Google/Facebook" style flows, combining OAuth's delegation mechanics with an actual, standardized way to verify user identity, which plain OAuth alone doesn't provide.

---

### Q: What is Role-Based Access Control (RBAC), and how does it differ from Attribute-Based Access Control (ABAC)?

**Answer:**
**RBAC** assigns permissions to defined **roles** (e.g., "Finance Manager," "IT Admin"), and users are granted access by being assigned to one or more roles — simple to administer and audit for organizations with relatively stable, well-defined job functions, but can become unwieldy ("role explosion") in complex organizations needing many fine-grained permission combinations. **ABAC** grants access based on evaluating **attributes** of the user, resource, action, and environment at access time (e.g., "allow access if the user's department matches the document's department AND the request originates from a corporate-managed device AND it's during business hours") — this provides much more flexible, fine-grained, context-aware access control than RBAC's relatively static role assignments, at the cost of more complex policy definition and potentially harder-to-audit access decisions, since the actual access outcome depends on a combination of dynamically evaluated conditions rather than a simple, static role membership list.

---

### Q: What is Privileged Access Management (PAM), and why do organizations treat privileged/administrative accounts as requiring special controls beyond standard user account security?

**Answer:**
PAM refers to the tools and practices for securing, controlling, and monitoring accounts with **elevated privileges** (domain admins, root/superuser accounts, service accounts with broad access). Privileged accounts warrant special controls because they represent **disproportionately high risk** — a compromised privileged account can cause far greater damage than a compromised standard user account (potentially full domain/system compromise rather than access limited to one user's own resources), making them a primary target for attackers seeking to escalate an initial foothold. Common PAM controls include: **just-in-time access** (privileges granted only for a limited time window when actually needed, rather than standing/permanent elevated access), **credential vaulting** (privileged passwords stored/rotated automatically by a PAM system rather than known/memorized by administrators), and **session recording/monitoring** for privileged sessions, providing both a stronger deterrent and better forensic visibility if a privileged account is ever misused or compromised.

---

### Q: What is Kerberos, and what is a "Golden Ticket" attack in the context of Active Directory environments?

**Answer:**
Kerberos is a network authentication protocol (used extensively in Active Directory) that uses **tickets** issued by a trusted Key Distribution Center (KDC) to allow users to authenticate to services without repeatedly transmitting their password — a user authenticates once to obtain a Ticket Granting Ticket (TGT), then uses that TGT to request service tickets for specific resources without re-entering credentials. A **Golden Ticket attack** occurs when an attacker compromises the **krbtgt account's password hash** (the account used to encrypt/sign all TGTs in the domain) — with this hash, the attacker can forge **arbitrary, fully valid TGTs** for any user (including highly privileged accounts) that the domain will trust as legitimate, essentially granting the attacker persistent, near-undetectable domain-wide access that survives even a full password reset of the compromised original account, since the forged ticket is independently valid and doesn't rely on any specific user's actual current password. This is why the krbtgt account's hash is considered one of the most sensitive secrets in an Active Directory environment, and remediating a Golden Ticket compromise typically requires resetting the krbtgt password **twice** (due to how ticket validity/replication works) as part of full domain recovery.

---

### Q: What is the difference between identity federation and directory synchronization in a hybrid on-premises/cloud identity environment?

**Answer:**
**Directory synchronization** (e.g., Azure AD Connect syncing on-premises Active Directory to Azure AD) copies/replicates identity data (accounts, group memberships, sometimes password hashes) from an on-premises directory to a cloud directory, so both directories maintain consistent user data, but **authentication can still happen independently** in either system depending on configuration. **Identity federation** (e.g., using SAML or WS-Federation with ADFS) allows a user to authenticate against their **on-premises identity provider directly**, with the cloud service trusting an assertion from that on-premises IdP rather than maintaining/validating its own separate copy of the credential — the actual authentication decision and credential validation remains centralized at the on-premises IdP. The practical security distinction matters for incident response: with federation, disabling an account or forcing a re-authentication at the on-premises IdP immediately affects cloud access; with pure sync-only setups (without federation), cloud authentication might occur independently against the synced (but not necessarily perfectly real-time) cloud copy of the account's credentials.

---

### Q: What is credential stuffing, and why is it a distinct threat from traditional brute-force password guessing?

**Answer:**
Credential stuffing uses **lists of real username/password pairs leaked from previous, unrelated data breaches** and automatically attempts to log into other, different services with those same credentials — exploiting the extremely common (and risky) practice of **password reuse** across multiple accounts/services. This is distinct from traditional brute-force attacks (which try many random or dictionary-based password guesses against a single account without prior knowledge of a real password) because credential stuffing uses **already-valid, real password/username combinations** stolen from elsewhere — making each individual login attempt far more likely to succeed than a random guess would be, and often evading simple rate-limiting or lockout defenses since the attacker may spread attempts across many different accounts/services using large botnets, rather than hammering a single account repeatedly. This is a primary reason security guidance strongly emphasizes **unique passwords per service** (ideally via a password manager) and enabling MFA, since MFA specifically defeats credential stuffing even when the underlying password itself is correctly guessed/known.

---

### Q: What is Single Sign-On (SSO), and what's the key security tradeoff it introduces even as it improves user experience and reduces password fatigue?

**Answer:**
SSO allows a user to authenticate once with a central Identity Provider and gain access to multiple connected applications/services without re-authenticating separately for each — improving user experience (fewer passwords to manage/remember) and giving IT centralized visibility and control over authentication (e.g., a single point to enforce MFA, revoke access instantly across all connected apps). The key tradeoff: SSO creates a **single point of compromise** — if an attacker compromises a user's central SSO identity/session, they potentially gain access to **every connected application/service** that user has SSO access to, rather than the blast radius being contained to just one compromised individual service account. This is exactly why organizations implementing SSO should treat protecting the central identity provider (strong MFA enforcement, careful session management, robust monitoring) as an especially high-priority security investment, since it becomes a uniquely high-value target once it becomes the gateway to broad organizational access.

---

### Q: What is the principle behind "just-in-time" (JIT) access provisioning, and how does it reduce risk compared to standing (always-on) privileged access?

**Answer:**
JIT access grants elevated/privileged permissions **only for a limited, specific time window** when actually needed for a specific task, automatically expiring/revoking afterward — rather than a user holding standing (permanent, always-available) privileged access indefinitely. This reduces risk because standing privileged access represents a **continuously available target** for an attacker — if that account/session is ever compromised at any point in time, the attacker inherits full privileged access immediately, regardless of whether the legitimate user actually needed or was using those privileges at that moment. JIT dramatically shrinks this **window of exposure** — even if an attacker compromises the underlying account's credentials, they can't necessarily obtain elevated privileges unless they specifically trigger and are approved through the JIT elevation process, and any successfully compromised elevated session is naturally time-bounded and automatically revoked rather than persisting indefinitely.

---

### Q: What is the difference between authentication factors "something you know," "something you have," and "something you are," and why is a password plus a security question typically NOT considered true multi-factor authentication?

**Answer:**
"Something you know" includes passwords and PINs. "Something you have" includes physical possessions like a phone, hardware token, or smart card. "Something you are" includes biometrics (fingerprint, facial recognition). A password plus a security question ("what's your mother's maiden name?") is **not true MFA** because **both factors fall into the same category** — "something you know" — providing only marginal additional security rather than the meaningfully independent protection true multi-factor authentication is designed to provide, and security question answers are often **discoverable through social engineering, public records, or social media research** (frequently making them significantly weaker than even a mediocre password), which is a major reason security guidance has moved away from recommending security questions as a meaningful authentication factor at all.

---

### Q: What is a service account, and what specific security risks/challenges do service accounts introduce compared to standard human user accounts?

**Answer:**
A service account is a non-human account used by an application, script, or automated process to authenticate and access resources (e.g., a scheduled task's account, an application's database connection account). They introduce distinct risks: **credentials are often long-lived/static** (since automated processes can't easily respond to interactive MFA prompts, and password rotation can be operationally disruptive if not carefully automated, service account passwords often go unchanged for extended periods, sometimes years, increasing the value/risk of a leaked credential), **excessive standing privileges** are common (service accounts are frequently over-provisioned "just to make sure it works," violating least privilege), **poor ownership/accountability** (service accounts can become orphaned when the person who originally created them leaves the organization, with nobody clearly responsible for monitoring or rotating them), and **difficulty applying MFA** (since there's no human present to respond to an interactive MFA challenge, requiring alternative controls like certificate-based authentication or tightly scoped network/IP restrictions instead).

---
