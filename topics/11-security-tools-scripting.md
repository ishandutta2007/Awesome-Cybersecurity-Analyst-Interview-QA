# 🛠️ Security Tools & Scripting (Python/Bash)

[← Back to main README](../README.md)

---

### Q: Why is scripting (Python/Bash) an important skill for a security analyst, even in roles that aren't explicitly "security engineering"?

**Answer:**
Scripting lets an analyst **automate repetitive investigative and operational tasks** that would otherwise consume significant manual time — e.g., parsing and correlating large log files, automating IoC lookups against threat intel APIs, bulk-processing alerts for enrichment, or quickly prototyping a detection logic check before formalizing it as a SIEM rule. Beyond pure efficiency, scripting ability lets analysts **build custom tooling for gaps that off-the-shelf tools don't cover well** (a specific enrichment step, a custom report format, a one-off investigation script for an unusual incident), and it enables genuinely understanding what security tools are doing under the hood rather than treating them as black boxes — which matters significantly when troubleshooting why a detection isn't firing as expected or when validating a tool's output during an investigation.

---

### Q: Write a Python script to extract all unique IP addresses from a log file using a regular expression.

**Answer:**
```python
import re

def extract_unique_ips(log_file_path):
    ip_pattern = re.compile(r'\b(?:\d{1,3}\.){3}\d{1,3}\b')
    unique_ips = set()

    with open(log_file_path, 'r') as f:
        for line in f:
            matches = ip_pattern.findall(line)
            unique_ips.update(matches)

    return unique_ips

if __name__ == "__main__":
    ips = extract_unique_ips("access.log")
    print(f"Found {len(ips)} unique IP addresses:")
    for ip in sorted(ips):
        print(ip)
```
Note: this basic regex matches the general dotted-quad *shape* of an IPv4 address but doesn't validate that each octet is actually ≤255 — for rigorous validation you'd either add that logic explicitly or use Python's built-in `ipaddress` module to validate each match before including it, which matters if the log could contain similarly-shaped but invalid strings.

---

### Q: Write a Bash one-liner to find the top 10 most frequent source IP addresses from an Apache/Nginx access log.

**Answer:**
```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10
```
This extracts the first field of each line (typically the client IP in standard access log formats), sorts them so identical IPs are adjacent (`sort`), counts consecutive duplicate lines (`uniq -c`), sorts by that count in descending numeric order (`sort -rn`), and takes the top 10 (`head -10`) — a very common, quick pattern for basic log analysis directly from the command line without needing to load the file into a full analysis tool, useful for a fast initial look during an investigation.

---

### Q: Write a Python function that queries a public threat intelligence API (conceptually) to check if an IP address has been reported as malicious, and explain how you'd handle rate limiting in a real implementation.

**Answer:**
```python
import requests
import time

def check_ip_reputation(ip_address, api_key, max_retries=3):
    url = f"https://api.threatintel-example.com/v1/ip/{ip_address}"
    headers = {"Authorization": f"Bearer {api_key}"}

    for attempt in range(max_retries):
        response = requests.get(url, headers=headers, timeout=10)
        if response.status_code == 200:
            return response.json()
        elif response.status_code == 429:  # rate limited
            retry_after = int(response.headers.get("Retry-After", 5))
            time.sleep(retry_after)
        else:
            response.raise_for_status()

    raise RuntimeError(f"Failed to get reputation for {ip_address} after {max_retries} retries")
```
For rate limiting in a real bulk-lookup implementation, you'd typically also add: a **proactive delay/throttle** between requests based on the API's documented rate limit (rather than only reacting after hitting a 429), **local caching** of recent lookup results (avoiding redundant API calls for IPs already checked recently), and **batching** if the API supports bulk lookup endpoints, since making one request per individual IP is often far less efficient than a single batched request for many IPs at once when investigating a large IoC list.

---

### Q: What is the purpose of tools like tcpdump/Wireshark, and describe a basic tcpdump filter to capture only DNS traffic on a specific interface.

**Answer:**
`tcpdump` (command-line) and Wireshark (GUI) capture and inspect network packets, letting an analyst examine raw traffic for troubleshooting, threat hunting, or forensic analysis of network-based activity that log-based tools alone might not fully reveal. A basic filter for DNS traffic (UDP port 53) on interface `eth0`:
```bash
tcpdump -i eth0 udp port 53 -w dns_capture.pcap
```
This captures only UDP traffic on port 53 (standard DNS) and writes it to a `.pcap` file for later analysis (e.g., in Wireshark for a more detailed, GUI-based view) — useful, for instance, when investigating a suspected DNS tunneling exfiltration attempt, where you'd want to examine query patterns, frequency, and payload characteristics of DNS traffic specifically, filtered out from the broader noise of all other network traffic.

---

### Q: Write a Python script that computes the SHA-256 hash of a file, and explain why this is a common first step in malware triage/analysis.

**Answer:**
```python
import hashlib

def compute_sha256(file_path):
    sha256_hash = hashlib.sha256()
    with open(file_path, "rb") as f:
        for chunk in iter(lambda: f.read(8192), b""):
            sha256_hash.update(chunk)
    return sha256_hash.hexdigest()

if __name__ == "__main__":
    print(compute_sha256("suspicious_file.exe"))
```
Computing a file's hash is a common first triage step because it provides a **unique, verifiable fingerprint** that can be quickly checked against **threat intelligence sources** (e.g., VirusTotal, internal IoC databases) to see if this exact file has already been identified as known-malicious (or known-benign) by other analysts/vendors — potentially resolving the triage question in seconds without needing full manual analysis, if the hash matches a previously well-documented threat. Reading the file in chunks (rather than loading it entirely into memory at once) is a practical consideration for handling potentially large files efficiently without excessive memory usage.

---

### Q: What is the purpose of YARA rules, and write a simple example YARA rule to detect a suspicious string pattern in a file.

**Answer:**
YARA is a pattern-matching tool widely used in malware research to identify and classify files based on textual or binary patterns (strings, byte sequences, or combinations of conditions) characteristic of specific malware families or suspicious behaviors — allowing analysts to write reusable, shareable detection rules rather than relying purely on exact file hashes (which change with even trivial modifications to the malware).
```yara
rule Suspicious_PowerShell_Download
{
    strings:
        $s1 = "DownloadString" nocase
        $s2 = "IEX" nocase
        $s3 = "-EncodedCommand" nocase

    condition:
        2 of ($s1, $s2, $s3)
}
```
This example rule flags a file/sample as suspicious if it contains at least 2 of the 3 listed strings commonly associated with malicious PowerShell download-and-execute patterns — YARA rules like this can be run across large file repositories or integrated into EDR/sandboxing pipelines to automatically flag samples matching known-suspicious patterns without needing an exact hash match.

---

### Q: Write a Bash script to check whether a list of IP addresses (one per line in a file) are currently reachable, logging the results.

**Answer:**
```bash
#!/bin/bash
input_file="ip_list.txt"
output_file="reachability_results.log"

while IFS= read -r ip; do
    if ping -c 1 -W 2 "$ip" > /dev/null 2>&1; then
        echo "$(date '+%Y-%m-%d %H:%M:%S') - $ip - REACHABLE" >> "$output_file"
    else
        echo "$(date '+%Y-%m-%d %H:%M:%S') - $ip - UNREACHABLE" >> "$output_file"
    fi
done < "$input_file"
```
This reads each IP from the input file, sends a single ping with a 2-second timeout, and logs the reachability result with a timestamp — a simple building block that might be used, for example, to periodically verify that a list of known-malicious IPs is still being effectively blocked at the network perimeter, or as part of asset discovery/health checking during an investigation.

---

### Q: What is the purpose of an EDR (Endpoint Detection and Response) agent's query/hunting language (e.g., a KQL-like query in Microsoft Defender), and write a conceptual example query to find suspicious process execution.

**Answer:**
EDR query languages let analysts search across rich, detailed endpoint telemetry (process execution, network connections, file/registry modifications) collected continuously by the EDR agent, supporting both reactive investigation of specific alerts and **proactive threat hunting** across the whole fleet for patterns not yet caught by existing automated detection rules.
```kql
DeviceProcessEvents
| where FileName =~ "powershell.exe"
| where ProcessCommandLine has "-EncodedCommand"
| where InitiatingProcessFileName in ("winword.exe", "excel.exe", "outlook.exe")
| project Timestamp, DeviceName, AccountName, ProcessCommandLine, InitiatingProcessFileName
```
This conceptual query looks for PowerShell processes launched with an encoded command, specifically where the *parent* process was an Office application — a strong indicator of a malicious macro executing an obfuscated payload, illustrating how EDR query languages let analysts express precise behavioral hunting hypotheses (like the parent-child process anomaly discussed in the SIEM/log analysis section) directly against rich endpoint telemetry.

---

### Q: What is the purpose of Nmap, and explain the difference between a TCP SYN scan and a TCP connect scan.

**Answer:**
Nmap is a widely-used network scanning tool for host/port discovery and service enumeration, commonly used in both authorized penetration testing and legitimate network inventory/asset discovery. A **TCP connect scan** (`-sT`) completes the **full three-way TCP handshake** with each target port, which is reliable and doesn't require special privileges, but is **more easily logged/detected** by the target (since it results in a fully-established, logged connection) and is somewhat slower. A **TCP SYN scan** (`-sS`, often called a "half-open" scan) sends only the initial SYN packet and analyzes the response (SYN-ACK indicates open, RST indicates closed) **without completing the handshake** — faster and historically stealthier/less likely to be logged by less sophisticated logging (since no full connection is ever established), though modern IDS/IPS and firewall logging commonly detect SYN scans just as readily as connect scans; it also requires raw socket privileges (typically root/administrator) to construct the crafted packets.

---

### Q: Write a Python script snippet that parses a CSV of user accounts and flags any accounts that haven't logged in within the last 90 days, as part of an access review.

**Answer:**
```python
import csv
from datetime import datetime, timedelta

def find_stale_accounts(csv_path, days_threshold=90):
    stale_accounts = []
    cutoff_date = datetime.now() - timedelta(days=days_threshold)

    with open(csv_path, newline='') as f:
        reader = csv.DictReader(f)
        for row in reader:
            last_login = datetime.strptime(row['last_login'], '%Y-%m-%d')
            if last_login < cutoff_date:
                stale_accounts.append(row['username'])

    return stale_accounts

if __name__ == "__main__":
    stale = find_stale_accounts("user_accounts.csv")
    print(f"Found {len(stale)} stale accounts:")
    for account in stale:
        print(f" - {account}")
```
This kind of script is a common building block for **periodic access reviews** — a standard security/compliance control that identifies dormant accounts (a common target for attackers, since dormant accounts are less likely to be actively monitored by their legitimate owner and often get overlooked during routine security awareness) so they can be disabled or investigated as part of regular access hygiene, rather than relying on someone remembering to manually check account activity.

---
