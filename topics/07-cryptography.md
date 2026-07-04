# 🔐 Cryptography

[← Back to main README](../README.md)

---

### Q: What is the difference between symmetric and asymmetric encryption, and why do most real-world systems (like TLS) use both together?

**Answer:**
**Symmetric encryption** uses the **same key** for both encryption and decryption (e.g., AES) — it's computationally fast and efficient for encrypting large amounts of data, but requires securely sharing that same secret key between both parties beforehand, which is a significant logistical challenge (the "key distribution problem"). **Asymmetric encryption** uses a **mathematically related key pair** — a public key (freely shareable) for encryption and a private key (kept secret) for decryption (e.g., RSA, ECC) — solving the key distribution problem since the public key can be shared openly, but it's computationally much slower/more expensive than symmetric encryption. TLS uses both together (**hybrid encryption**): asymmetric cryptography is used briefly during the handshake to securely establish/exchange a shared symmetric session key, and then all the actual bulk data for the rest of the session is encrypted using fast symmetric encryption with that negotiated key — getting the security benefits of asymmetric key exchange with the performance of symmetric encryption for the bulk of the communication.

---

### Q: What is a cryptographic hash function, and what properties must it have to be considered secure?

**Answer:**
A hash function takes an input of arbitrary size and produces a fixed-size output (digest), and a **cryptographic** hash function must additionally satisfy: **pre-image resistance** (given a hash output, it should be computationally infeasible to find any input that produces it), **second pre-image resistance** (given a specific input, it should be infeasible to find a *different* input producing the same hash), and **collision resistance** (it should be infeasible to find *any two different inputs* that produce the same hash output). These properties are what make hashes useful for integrity verification (detecting if data has been altered) and password storage — algorithms like MD5 and SHA-1 are now considered **cryptographically broken** for security purposes because practical collision attacks have been demonstrated against them, which is why modern systems use SHA-256 or stronger.

---

### Q: Why should passwords never be stored as plain hashes (even with a strong algorithm like SHA-256), and what should be used instead?

**Answer:**
A plain cryptographic hash (even a strong, fast one like SHA-256) is **too fast to compute**, making it practical for an attacker who obtains the hash database to attempt **brute-force or dictionary attacks** at billions of guesses per second using modern GPU hardware, and identical passwords across users will produce identical hashes, making **precomputed rainbow table attacks** feasible without a per-user random element. Proper password storage should use a **purpose-built, slow, memory-hard password hashing algorithm** (e.g., bcrypt, scrypt, or Argon2) combined with a **unique random salt per user** — the deliberate slowness/computational cost makes brute-forcing dramatically more expensive per guess, and the unique salt ensures identical passwords across different users produce completely different stored hashes, defeating rainbow table attacks and preventing an attacker from immediately identifying which users share the same password.

---

### Q: What is a digital signature, and how does it provide both authenticity and non-repudiation (unlike a simple hash alone)?

**Answer:**
A digital signature is created by taking a hash of a message and **encrypting that hash with the signer's private key**; anyone with the signer's corresponding public key can decrypt the signature and compare it against an independently computed hash of the received message to verify it matches. This provides **authenticity** (only the holder of the private key could have created a signature that validates correctly with the corresponding public key — proving the message genuinely came from that specific party) and **non-repudiation** (the signer can't later credibly deny having signed the message, since only they possess the private key that could have produced a valid signature) — properties a plain hash alone doesn't provide, since anyone could compute a hash of a message; only possession of the specific private key allows creating a valid *signature* over that hash.

---

### Q: What is the TLS handshake process, and what role does the certificate chain of trust play in it?

**Answer:**
During the TLS handshake, the client and server negotiate a cipher suite and TLS version, the server presents its **digital certificate** (containing its public key, identity information, and a digital signature from a Certificate Authority), and the client validates that certificate before proceeding to establish a shared session key. The **chain of trust** works by the client's operating system/browser maintaining a built-in list of trusted **root Certificate Authorities** — the server's certificate is typically signed by an intermediate CA, which is itself signed/certified by a trusted root CA, forming a **chain** the client can verify link by link back to a root it already trusts. If any link in this chain is invalid (expired certificate, signature mismatch, an untrusted/unknown root, or a hostname mismatch between the certificate and the site being accessed), the client should reject the connection (or warn the user) — this chain of trust is what allows a browser to verify a server's identity without having a pre-established direct trust relationship with every individual website's certificate.

---

### Q: What is a man-in-the-middle attack against TLS, and why does certificate validation (not just encryption) matter for preventing it?

**Answer:**
Even though TLS encrypts traffic, encryption alone doesn't prevent a MITM attack if the client doesn't properly **validate the server's certificate** — an attacker positioned between the client and server could present their *own* certificate (perhaps self-signed, or issued for a different domain) and, if the client doesn't verify it, establish encrypted TLS connections with both the real client and real server separately, decrypting and re-encrypting traffic in between while both endpoints believe they have a direct, secure connection to each other. This is why proper **certificate validation** (checking the certificate is signed by a trusted CA, matches the expected hostname, and hasn't expired/been revoked) is just as critical as the encryption itself — encryption without genuine identity verification only protects against passive eavesdropping, not an active attacker willing to interpose themselves and present fraudulent (but still technically "encrypted") connections to both sides.

---

### Q: What is Perfect Forward Secrecy (PFS), and why does it matter even if an attacker eventually obtains a server's long-term private key?

**Answer:**
Perfect Forward Secrecy ensures that **session keys used for past communications cannot be derived even if the server's long-term private key is later compromised**, typically achieved using ephemeral Diffie-Hellman key exchange (a fresh, temporary key pair generated for each session, discarded afterward, rather than deriving session keys directly and deterministically from the server's static long-term key). This matters because without PFS, an attacker who **records encrypted traffic now** and later obtains the server's private key (through a future breach, legal compulsion, or a disclosed vulnerability) could **retroactively decrypt all previously captured traffic** — with PFS, even full compromise of the long-term key provides no way to decrypt sessions from the past, since each session's actual encryption key was never derivable from the long-term key in the first place, only from ephemeral values that were discarded after each session ended.

---

### Q: What is the difference between encryption at rest and encryption in transit, and why does an organization need both?

**Answer:**
**Encryption in transit** protects data while it's being transmitted across a network (e.g., TLS for web traffic), defending against interception/eavesdropping during transmission. **Encryption at rest** protects data while it's stored (e.g., on disk, in a database, in cloud storage), defending against unauthorized access if the physical storage medium or backups are stolen, improperly accessed, or a system is compromised at the storage layer. An organization needs both because they defend against **different threat scenarios** — data could be perfectly protected in transit via TLS but sit as unencrypted plaintext on a compromised or physically stolen server's disk, and conversely, data could be strongly encrypted at rest but be intercepted in plaintext while being transmitted to/from that storage if transit encryption isn't also enforced — comprehensive data protection requires addressing both states.

---

### Q: What is a Public Key Infrastructure (PKI), and what role does a Certificate Revocation List (CRL) or OCSP play within it?

**Answer:**
A PKI is the overall system of policies, roles, hardware, and procedures needed to create, manage, distribute, and revoke digital certificates and manage public-key encryption — including Certificate Authorities, registration authorities, and certificate repositories. A **Certificate Revocation List (CRL)** is a published list of certificates that have been revoked before their natural expiration (e.g., because the private key was compromised, or the certificate was issued in error) — clients can check a certificate against the CRL to ensure it hasn't been revoked. **OCSP (Online Certificate Status Protocol)** provides a more real-time alternative — a client can directly query a responder for the current revocation status of a specific certificate, rather than downloading and checking against a potentially large, less frequently updated CRL. Both mechanisms address the same fundamental need: a certificate being unexpired doesn't guarantee it's still trustworthy, since the underlying private key or issuing conditions could have been compromised at any point after issuance.

---

### Q: What is the difference between hashing and encoding (e.g., Base64), and why is it a security mistake to treat encoding as if it provides confidentiality?

**Answer:**
**Hashing** is a one-way transformation designed to be computationally infeasible to reverse, used for integrity/verification purposes. **Encoding** (like Base64) is a **reversible transformation** designed purely to represent data in a different format (e.g., converting binary data into ASCII-safe text for transmission over text-based protocols) — it provides **no confidentiality whatsoever**, since anyone can trivially decode it back to the original data using freely available, standard tools; there's no secret key or computational barrier involved at all. Treating Base64 (or similar encoding) as if it provides security is a common and serious mistake — e.g., storing "obfuscated" credentials as Base64-encoded text provides essentially zero protection against anyone who obtains that data, since decoding it is a single trivial, publicly-documented operation, not a cryptographic attack requiring any meaningful effort.

---

### Q: What is a side-channel attack against a cryptographic implementation, and give an example (e.g., timing attacks).

**Answer:**
A side-channel attack extracts secret information not by breaking the underlying cryptographic algorithm's mathematics directly, but by observing **indirect physical or behavioral characteristics of its implementation** — such as timing, power consumption, electromagnetic emissions, or cache access patterns. A **timing attack** example: if a password comparison function checks characters one at a time and returns as soon as it finds a mismatch, comparing an incorrect guess that matches the first few correct characters will take **measurably longer** to return "incorrect" than a guess that's wrong from the very first character — an attacker who can measure these tiny timing differences precisely enough can incrementally guess the correct password/key character by character, far faster than a brute-force attack against the underlying cryptography itself. This is why security-critical comparisons (e.g., verifying a MAC or password hash) should use **constant-time comparison functions** that take the same amount of time regardless of where or whether a mismatch occurs.

---

### Q: What is quantum computing's threat to current cryptographic standards, and what is "post-quantum cryptography" as a response?

**Answer:**
Sufficiently powerful quantum computers running **Shor's algorithm** could efficiently solve the mathematical problems (large integer factorization, discrete logarithm) that current widely-used **asymmetric** cryptography (RSA, ECC/Diffie-Hellman) relies on for security — potentially breaking these systems in a practical timeframe, whereas they're currently computationally infeasible to break with classical computers. Symmetric cryptography (like AES) is considered less severely threatened, requiring only moderately larger key sizes to remain secure against known quantum attack algorithms (Grover's algorithm provides a smaller speedup than Shor's algorithm does against asymmetric schemes). **Post-quantum cryptography** refers to new cryptographic algorithms being standardized (e.g., by NIST) that are designed to remain secure even against an adversary with a large-scale quantum computer, based on different underlying mathematical problems believed to be resistant to both classical and quantum attacks — organizations handling long-lived sensitive data are increasingly beginning migration planning now, partly due to "harvest now, decrypt later" concerns where encrypted data captured today could be stored and decrypted once sufficiently powerful quantum computers become available in the future.

---
