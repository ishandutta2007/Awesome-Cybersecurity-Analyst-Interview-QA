# 🌐 Networking Fundamentals & Protocols

[← Back to main README](../README.md)

---

### Q: Walk through what happens, step by step, when you type a URL into a browser and hit enter.

**Answer:**
At a high level: (1) **DNS resolution** — the browser resolves the domain name to an IP address (checking local cache, then a recursive resolver, then the DNS hierarchy if needed). (2) **TCP connection** — a three-way handshake (SYN, SYN-ACK, ACK) establishes a connection to the server's IP on port 443 (or 80). (3) **TLS handshake** (for HTTPS) — client and server negotiate a cipher suite, the server presents its certificate, and they establish a shared session key. (4) **HTTP request/response** — the browser sends an HTTP GET request, the server processes it and returns a response (HTML, status code, headers). (5) **Rendering** — the browser parses the HTML/CSS/JS and renders the page, making additional requests for embedded resources as needed. From a security lens, each step is a potential point of interest: DNS spoofing/hijacking, TCP session hijacking, TLS downgrade/MITM attacks, and malicious/injected content in the response.

---

### Q: What is the difference between TCP and UDP, and why does this matter for security monitoring?

**Answer:**
**TCP** is connection-oriented, providing reliable, ordered delivery via handshakes, sequence numbers, and acknowledgments — used where reliability matters (HTTP, DNS zone transfers, SSH). **UDP** is connectionless and unreliable (no guaranteed delivery/ordering) but has lower overhead — used where speed matters more than guaranteed delivery (DNS queries, VoIP, streaming). For security monitoring, this matters because TCP's handshake process makes certain attacks (like SYN flooding) detectable through characteristic patterns (many half-open connections), while UDP's connectionless nature makes it easier to **spoof source addresses** (no handshake to validate the source), which is why UDP-based protocols like DNS are commonly abused for **reflection/amplification DDoS attacks**.

---

### Q: Explain the three-way TCP handshake, and how a SYN flood attack abuses it.

**Answer:**
The handshake: (1) client sends **SYN** to initiate a connection, (2) server responds with **SYN-ACK** and allocates resources for the half-open connection, (3) client responds with **ACK**, completing the connection. A **SYN flood** attack sends a large volume of SYN packets (often with spoofed source IPs) without ever completing the handshake with the final ACK — the server keeps allocating resources for each half-open connection while waiting for ACKs that never arrive, eventually exhausting its connection table/memory and denying service to legitimate clients. Defenses include **SYN cookies** (the server encodes connection state into the SYN-ACK sequence number instead of storing it, so it doesn't commit resources until the handshake actually completes) and rate-limiting/firewalling at the network edge.

---

### Q: What is the OSI model, and why do security practitioners find it useful even though most real-world networking is described in terms of TCP/IP?

**Answer:**
The OSI model divides networking into 7 conceptual layers (Physical, Data Link, Network, Transport, Session, Presentation, Application). Security practitioners find it useful as a **shared vocabulary and mental model for reasoning about where a given attack or control operates** — e.g., a firewall filtering by IP/port operates primarily at Layers 3-4, an IDS inspecting payload content operates more at Layer 7, and a MAC spoofing/ARP poisoning attack operates at Layer 2. Even though TCP/IP's simpler 4-layer model more accurately reflects how real protocol stacks are implemented, the OSI model's finer granularity is still widely used in security discussions and vendor documentation to precisely describe the scope of a given control or attack technique.

---

### Q: What is ARP, and how does ARP spoofing/poisoning enable a man-in-the-middle attack on a local network?

**Answer:**
ARP (Address Resolution Protocol) maps IP addresses to MAC addresses on a local network segment, with devices broadcasting ARP requests ("who has this IP?") and caching the replies. **ARP spoofing** exploits the fact that ARP has **no built-in authentication** — an attacker sends forged ARP replies claiming their own MAC address corresponds to another device's IP (e.g., the default gateway's IP), causing victim devices to update their ARP cache and send traffic intended for the gateway to the attacker instead. The attacker can then relay the traffic on to the real destination (invisible to the victim) while intercepting/modifying it in transit — a classic Layer 2 man-in-the-middle attack. Detection/mitigation includes static ARP entries for critical devices, dynamic ARP inspection on managed switches, and monitoring for unexpected ARP cache changes/duplicate MAC-to-IP mappings.

---

### Q: What is the difference between a stateless and stateful firewall?

**Answer:**
A **stateless (packet-filtering) firewall** evaluates each packet independently against a static rule set (source/destination IP, port, protocol) with no memory of prior packets — simple and fast but can't distinguish a legitimate response packet from an unsolicited one without an overly broad rule allowing that traffic direction generally. A **stateful firewall** tracks the state of active connections (e.g., recognizing that an inbound packet is part of an already-established outbound-initiated TCP session) and can automatically allow return traffic for connections it has seen initiated, without needing a separate broad rule for it — this provides more precise and secure filtering, since return traffic is only allowed when it genuinely corresponds to a tracked, legitimate session, at the cost of somewhat more resource usage to maintain connection state tables.

---

### Q: Explain how DNS works, and describe DNS tunneling as a data exfiltration technique.

**Answer:**
DNS resolves human-readable domain names to IP addresses through a hierarchical, distributed system (root servers → TLD servers → authoritative name servers), typically via UDP port 53. **DNS tunneling** abuses the fact that DNS queries are often allowed through firewalls with minimal inspection (since DNS is essential for normal operation) by **encoding data within DNS query/response fields** (e.g., encoding exfiltrated data as a subdomain in a query like `<base64-chunk>.attacker-domain.com`) — the attacker controls the authoritative server for that domain and can decode the smuggled data from the queries it receives, or encode command-and-control instructions in the responses sent back. Detection focuses on anomalies like unusually long/high-entropy subdomain names, abnormally high volumes of DNS queries to a single domain, and queries to newly-registered or suspicious domains.

---

### Q: What is the difference between a VPN and a proxy, from a security architecture standpoint?

**Answer:**
A **VPN** creates an encrypted tunnel for **all network traffic** between a device and a remote endpoint, operating typically at the network layer — it protects traffic confidentiality/integrity across the whole connection and can extend a private network's addressing/access to a remote device. A **proxy** operates at a higher layer (often application-layer, e.g., an HTTP proxy) and forwards **specific application traffic** on behalf of the client, which can rewrite/filter/cache that traffic and often masks the client's IP from the destination server — but a basic proxy typically doesn't encrypt the traffic itself between client and proxy (unless combined with TLS) and only affects the specific protocol/application it's configured for, not all network traffic like a VPN. Security-wise, VPNs are used for comprehensive, protected remote access (e.g., corporate VPN), while proxies are often used for content filtering, caching, or anonymization of specific traffic types.

---

### Q: What is a VLAN, and how does VLAN segmentation improve network security?

**Answer:**
A VLAN (Virtual LAN) logically partitions a single physical switched network into multiple isolated broadcast domains, so devices on different VLANs can't communicate directly at Layer 2 even though they share the same physical switching infrastructure — inter-VLAN traffic must pass through a Layer 3 device (router/firewall) where it can be inspected and controlled. This improves security by **limiting lateral movement** — if an attacker compromises a device on one VLAN (e.g., a guest network or an IoT device segment), they can't directly reach devices on a different VLAN (e.g., the corporate finance network) without passing through a controlled routing/filtering point, which significantly reduces the blast radius of a single compromised device compared to a flat, unsegmented network.

---

### Q: What is the difference between an IDS and an IPS?

**Answer:**
An **IDS (Intrusion Detection System)** passively monitors network or host activity and **alerts** on suspicious/malicious patterns, without taking direct action to block the traffic — it operates out-of-band (often via a network tap or SPAN port) so it doesn't introduce latency or become a single point of failure for the traffic path. An **IPS (Intrusion Prevention System)** sits **inline** in the traffic path and can actively **block or drop** malicious traffic in real time based on detected patterns, providing more immediate protection but introducing latency and the risk that a false positive could block legitimate traffic (or, more seriously, that inline placement makes it a potential availability bottleneck/single point of failure if it fails or is overwhelmed).

---

### Q: What is a reflection/amplification DDoS attack, and why are protocols like DNS and NTP commonly abused for this?

**Answer:**
A reflection attack spoofs the victim's IP address as the source of requests sent to third-party servers, so the servers' **responses** are sent to the victim instead of back to the attacker — the attacker never directly sends traffic to the victim, making the attack harder to trace and allowing the attacker to leverage many third-party servers as unwitting traffic sources. **Amplification** compounds this by choosing protocols/queries where the **response is much larger than the request** (e.g., a small DNS query can trigger a much larger DNS response, especially with DNSSEC records or a query type designed to return large data), letting an attacker with modest bandwidth generate a disproportionately large volume of traffic at the victim. DNS and NTP (and memcached, in some notable incidents) are commonly abused because they're UDP-based (spoofable source, no handshake) and can be configured/queried in ways that produce a very high response-to-request size ratio.

---

### Q: What is Network Address Translation (NAT), and does it provide meaningful security, or is that a common misconception?

**Answer:**
NAT translates private, internal IP addresses to a public IP address (typically at a router/firewall) so multiple internal devices can share a single public IP for outbound internet access. It's a **common misconception that NAT itself is a security control** — NAT exists primarily to solve IPv4 address scarcity, not for security. It does provide an **incidental security-adjacent benefit**: because internal devices aren't directly addressable from the internet without an explicit port-forwarding rule, unsolicited inbound connections to internal devices are generally blocked by default — but this is really a side effect of how NAT (combined with a stateful firewall, which most NAT gateways also perform) handles connection state, not a deliberate security mechanism, and it provides no protection against outbound-initiated attacks, malware phoning home, or any threat that doesn't rely on unsolicited inbound connectivity.

---

### Q: Explain what a man-in-the-middle (MITM) attack is, and list a few different techniques attackers use to position themselves as a MITM.

**Answer:**
A MITM attack occurs when an attacker secretly intercepts and potentially alters communication between two parties who believe they're communicating directly with each other. Common positioning techniques: **ARP spoofing** (on a local network, as described above), **rogue Wi-Fi access points** (tricking victims into connecting through an attacker-controlled AP), **DNS spoofing/cache poisoning** (redirecting a victim's DNS resolution to an attacker-controlled server), and **SSL/TLS stripping or downgrade attacks** (forcing a connection to fall back to unencrypted HTTP or a weaker cipher suite the attacker can more easily intercept/decrypt). Modern defenses like HSTS (HTTP Strict Transport Security), certificate pinning, and DNSSEC specifically target closing off several of these positioning vectors.

---

### Q: What is the difference between symmetric and asymmetric routing, and why might asymmetric routing complicate security monitoring (e.g., for a stateful firewall or IDS)?

**Answer:**
**Symmetric routing** means traffic between two endpoints takes the same path (through the same devices) in both directions. **Asymmetric routing** means outbound and return traffic take **different paths** — common in networks with multiple internet connections/ISPs or complex routing policies. This complicates security monitoring because a **stateful firewall or IDS positioned on only one of the paths** might see only one direction of a given connection's traffic (e.g., seeing the outbound SYN but never the returning SYN-ACK, since it took a different path) — a stateful device tracking connection state can incorrectly flag/drop legitimate traffic it perceives as incomplete/anomalous, and an IDS trying to reconstruct a full session for analysis may only ever see half the conversation, missing threats that are only visible when both directions are correlated together.

---
