# ☁️ Cloud Security

[← Back to main README](../README.md)

---

### Q: What is the Shared Responsibility Model in cloud security, and how does the division of responsibility change across IaaS, PaaS, and SaaS?

**Answer:**
The Shared Responsibility Model divides security obligations between the **cloud provider** (security "of" the cloud — physical data centers, host infrastructure, and, depending on service type, more of the underlying stack) and the **customer** (security "in" the cloud — how they configure and use the services). In **IaaS** (e.g., raw virtual machines), the customer is responsible for nearly everything above the physical/virtualization layer — OS patching, network configuration, application security, and data. In **PaaS** (e.g., a managed database or application platform), the provider additionally manages the OS and runtime, leaving the customer responsible mainly for application-level configuration, access control, and data. In **SaaS** (e.g., a fully managed application like Office 365), the provider manages nearly the entire stack, and the customer's primary responsibility narrows to **identity/access management, data classification, and how they configure the application's security settings**. A huge proportion of real-world cloud breaches stem from organizations misunderstanding this boundary — assuming the provider handles something that's actually the customer's responsibility (most commonly, access control misconfigurations).

---

### Q: What is a misconfigured S3 bucket (or equivalent cloud storage), and why has this been such a persistently common cause of real-world data breaches?

**Answer:**
Cloud object storage (like AWS S3, Azure Blob Storage) can be configured with **public read/write access**, either intentionally (for legitimately public content) or accidentally (through overly permissive default settings, unclear UI/policy language, or copy-pasted configuration templates that weren't properly reviewed). This has been a persistently common breach cause because: cloud storage is **easy to provision quickly** (sometimes bypassing normal change-review processes), **default/legacy settings and unclear permission inheritance** have historically made it easy to accidentally grant broader access than intended, and **publicly accessible buckets are trivially discoverable** by automated internet-wide scanning tools that attackers (and security researchers) routinely run looking for exactly this misconfiguration. Mitigations include cloud provider features that explicitly **block public access by default** (requiring deliberate override), automated **cloud security posture management (CSPM)** tooling that continuously scans for exactly this class of misconfiguration, and treating storage bucket policies as code subject to the same review process as application code changes.

---

### Q: What is the cloud instance metadata service, and why is restricting/protecting access to it (e.g., via IMDSv2 on AWS) a significant security consideration?

**Answer:**
Most cloud providers expose an internal-only HTTP endpoint (e.g., AWS's `169.254.169.254`) accessible only from within a running instance, providing configuration data and, critically, **temporary IAM credentials** associated with the instance's assigned role — allowing applications running on the instance to access other cloud resources without hardcoding long-lived credentials. This becomes a significant security consideration because a **Server-Side Request Forgery (SSRF) vulnerability** in an application running on that instance can be exploited to make the *server itself* query this metadata endpoint on the attacker's behalf, exfiltrating those temporary credentials and potentially escalating a web application vulnerability into a much broader cloud account compromise. **IMDSv2** (AWS's improved version) mitigates this specific attack pattern by requiring a session-oriented, token-based interaction (including specific HTTP headers not achievable through most simple SSRF payloads that just fetch a URL) rather than a simple, easily-forged GET request, significantly raising the bar for exploiting this pathway via a basic SSRF vulnerability.

---

### Q: What is a Cloud Access Security Broker (CASB), and what problem does it solve for organizations adopting multiple SaaS applications?

**Answer:**
A CASB sits **between an organization's users and the cloud services they use** (as a proxy, API integration, or both), providing centralized visibility and policy enforcement across potentially many different SaaS applications that IT and security teams might otherwise have limited direct control or visibility over. It addresses the problem of **"shadow IT" and fragmented cloud security policy** — as organizations adopt dozens or hundreds of different SaaS tools (often adopted informally by individual teams without central IT involvement), a CASB can provide consistent, centralized capabilities like **data loss prevention** (detecting/blocking sensitive data being uploaded to unsanctioned cloud services), **access control enforcement** consistent across multiple cloud apps, and **discovery of unsanctioned/unknown SaaS usage** (identifying cloud services employees are using that IT wasn't even aware of) — functions that would otherwise require separately configuring and monitoring each individual SaaS application's own, often limited, native security controls.

---

### Q: What is Infrastructure as Code (IaC) security scanning, and why is it valuable to catch misconfigurations at this stage rather than after deployment?

**Answer:**
IaC (e.g., Terraform, CloudFormation) defines cloud infrastructure declaratively as code rather than manual console configuration. **IaC security scanning** analyzes these configuration files *before deployment* for known-risky patterns (e.g., a security group rule allowing unrestricted inbound access from `0.0.0.0/0`, an unencrypted storage resource, overly permissive IAM policies). Catching these issues at the IaC stage (in a CI/CD pipeline, before the infrastructure is actually provisioned) is valuable because it's dramatically **cheaper and safer to fix a misconfiguration in code review than after it's live in production** — a misconfigured, publicly-exposed resource that only gets caught by a runtime security scan days or weeks after deployment has already been exposed to potential exploitation for that entire window, whereas catching it at the IaC review/scan stage prevents the vulnerable configuration from ever actually being deployed in the first place ("shift-left" security).

---

### Q: What is the difference between a security group (or NSG) and a network ACL in cloud networking (e.g., AWS), and when would you use both together?

**Answer:**
A **security group** operates at the **instance level**, is **stateful** (automatically allowing return traffic for connections it permitted outbound, or vice versa, without needing an explicit separate rule for the response), and only supports **allow rules** (implicitly denying anything not explicitly allowed). A **Network ACL** operates at the **subnet level**, is **stateless** (requiring explicit rules for both inbound and outbound/return traffic separately), and supports both **allow and explicit deny rules**, evaluated in numbered order. Using both together provides **defense in depth**: security groups give fine-grained, instance-specific control (the primary, day-to-day mechanism most teams manage), while network ACLs provide a broader, subnet-wide backstop — useful, for example, to explicitly and immediately block a specific malicious IP range at the subnet level across every instance in that subnet at once, without needing to individually update every instance's security group.

---

### Q: What is cloud IAM privilege escalation, and give an example of how an overly permissive IAM policy (e.g., allowing `iam:PassRole` combined with certain other permissions) could allow a low-privilege user to escalate to a much higher-privileged role.

**Answer:**
Cloud IAM privilege escalation occurs when a combination of permissions, individually seeming reasonable, together allow a user to gain privileges beyond what was intended. A classic AWS example: if a user has permission to **create/modify a compute resource (e.g., a Lambda function or EC2 instance) AND `iam:PassRole`** permission to attach an existing, more-privileged IAM role to that resource, the user can create a new resource, attach a highly privileged role to it, and then execute code through that resource to effectively **act with the permissions of the attached, more-privileged role** — even though the user's own directly assigned permissions never explicitly granted them those elevated privileges. This illustrates why cloud IAM policy review needs to consider **permission combinations and chains**, not just individual permissions in isolation — automated cloud security tools that specifically model these escalation paths (rather than just checking each permission grant individually) have become an important part of mature cloud security posture management.

---

### Q: What is container security, and what are a few key differences between securing containerized workloads versus traditional virtual machines?

**Answer:**
Containers share the **host OS kernel** (unlike VMs, which each run their own full OS on top of a hypervisor), which changes the security model in a few key ways: **weaker isolation boundary** — a kernel-level vulnerability or container escape can potentially compromise the shared host and other containers on it, whereas a VM escape (while possible) generally requires defeating a more robust hypervisor-level isolation boundary. **Image security** becomes a first-class concern — containers are built from **layered images** often pulled from public registries, so vulnerable/malicious base images or dependencies baked into an image are a significant, distinct attack surface requiring image scanning as part of the build pipeline. **Ephemeral, immutable infrastructure** patterns are common with containers (frequently redeployed from a fixed image rather than patched in place), shifting security practice toward **rebuilding and redeploying** patched images rather than traditional in-place patching workflows common with long-lived VMs. Container-specific security tooling (image scanning, runtime behavioral monitoring for container escapes, and Kubernetes-specific access control/network policy) has emerged specifically to address these differences.

---

### Q: What is Cloud Security Posture Management (CSPM), and what specific problem does it solve that traditional on-premises security tools don't address well?

**Answer:**
CSPM tools continuously scan cloud environments (across one or multiple cloud providers) for **misconfigurations, compliance violations, and risky settings** — comparing actual deployed configuration against security best-practice baselines and compliance frameworks (e.g., CIS Benchmarks). This addresses a problem that's distinctly acute in cloud environments compared to traditional on-premises infrastructure: cloud environments change **extremely rapidly** (resources are created/modified/destroyed constantly, often by many different teams independently via self-service, without centralized change control), making point-in-time manual security reviews (which might work reasonably for a relatively static on-premises network) fundamentally inadequate — a misconfiguration introduced this morning by any team, anywhere across a large cloud environment, needs to be detected quickly, not caught only during an infrequent periodic audit. CSPM provides the **continuous, automated visibility** needed to keep pace with this rate of change across potentially thousands of cloud resources.

---

### Q: What is a "confused deputy" problem in cloud IAM, and how does the practice of using External IDs (e.g., in AWS cross-account role assumption) help mitigate it?

**Answer:**
A confused deputy problem occurs when a trusted, privileged entity (the "deputy," e.g., a cloud role that one organization allows a third-party SaaS vendor to assume for legitimate integration purposes) is **tricked into misusing its legitimate privileges on behalf of an unintended, malicious party** — e.g., if Vendor A is granted permission to assume a role in Customer X's AWS account, and that same trust relationship pattern/role ARN structure is guessable or discoverable, a malicious Vendor B might attempt to assume that same role, impersonating a legitimate integration. **External IDs** mitigate this by requiring the assuming party to also present a **unique, secret, pre-shared value** (known only to the legitimate vendor and the specific customer) as part of the role assumption request — even if an attacker knows or guesses the role ARN itself, without also knowing the specific External ID value tied to that specific legitimate customer-vendor relationship, the role assumption request will be rejected, closing off this specific class of confused-deputy exploitation.

---

### Q: An organization is migrating a legacy on-premises application to the cloud with a "lift and shift" approach. What are common security gaps this approach tends to introduce if security isn't specifically re-evaluated for the cloud environment?

**Answer:**
"Lift and shift" migrates an application largely as-is, without redesigning it to take advantage of (or properly account for) the cloud environment's different security model. Common resulting gaps: **overly broad network exposure** (replicating the on-premises assumption of a trusted internal network perimeter, but now within a cloud VPC where the actual network boundary and default exposure assumptions are different, potentially leaving management interfaces or internal-only services more exposed than intended), **hardcoded or long-lived credentials** carried over from an on-premises design pattern, instead of leveraging cloud-native features like IAM roles with temporary, automatically-rotated credentials, **missed opportunity to leverage cloud-native security tooling** (CSPM, cloud-native WAF, managed key management services) since the migration treated the cloud purely as "someone else's data center" rather than re-architecting to use these available, often more robust, built-in security capabilities, and **unclear ownership of the shared responsibility boundary**, since a team accustomed to full on-premises control might incorrectly assume the cloud provider now handles security aspects that actually remain the customer's responsibility under the shared responsibility model.

---
