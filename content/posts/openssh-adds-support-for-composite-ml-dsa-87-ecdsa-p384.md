---
title: "OpenSSH Adds Composite ML-DSA 87 and ECDSA P-384 Authentication"
date: 2026-12-06T12:43:34Z
slug: "openssh-adds-support-for-composite-ml-dsa-87-ecdsa-p384"
description: "OpenSSH introduces composite ML-DSA 87 and ECDSA P-384 signatures, merging post-quantum lattice security with battle-tested NIST curves."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

The transition to post-quantum cryptography (PQC) across core Internet infrastructure has shifted from theoretical discussions to concrete protocol implementations. OpenSSH commit `fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94` delivers native support for a hybrid, composite signature scheme: ML-DSA-87 combined with ECDSA over the NIST P-384 curve.

This update directly addresses user and host authentication. While OpenSSH addressed quantum-vulnerable session encryption years ago through hybrid key exchange mechanisms (such as Streamlined NTRU Prime combined with X25519, and later ML-KEM), persistent public key authentication remained reliant on classical asymmetric algorithms: RSA, ECDSA, and Ed25519. The introduction of the composite ML-DSA 87 / ECDSA P-384 algorithm establishes a defense-in-depth posture against future cryptanalytic advances and cryptanalytically relevant quantum computers (CRQCs).

## Executive Overview

Cryptanalytic attacks powered by Shor's algorithm threaten to break discrete logarithm and elliptic curve cryptography. If an adversary stores an encrypted session today, they can decrypt it once a quantum computer arrives—a threat known as "Harvest Now, Decrypt Later." OpenSSH mitigated this for key exchange in version 9.0 by defaulting to hybrid KEX. 

Authentication, however, operates under a different threat profile. An attacker cannot retroactively impersonate a server or client using a quantum computer years after an SSH session terminates; authentication happens strictly in real time. The urgency for post-quantum digital signatures stems from long-term hardware deployments, embedded systems, automated root-of-trust provisioning, and regulatory mandates (such as CNSA 2.0 guidelines published by the NSA).

By pairing ML-DSA-87 (standardized under NIST FIPS 204, derived from CRYSTALS-Dilithium) with ECDSA P-384, OpenSSH engineers avoid placing singular trust in newly standardized lattice mathematics. The system remains secure as long as *either* ML-DSA-87 or ECDSA P-384 remains unbroken.

## Key Technical Features & Architecture

The composite implementation adheres to emerging IETF specifications for dual-algorithm signatures within the SSH transport layer, standardizing key generation, wire serialization, and verification logic.

### 1. Cryptographic Mechanics: Dual Primitives
The implementation marries two distinct mathematical foundations into a single logical identity:

*   **ML-DSA-87 (Post-Quantum Primitive):** Operating at NIST Security Category 5 (equivalent to AES-256 brute-force resistance), ML-DSA-87 relies on the hardness of the Module Learning With Errors (M-LWE) and Module Short Integer Solution (M-SIS) problems over structured lattices.
*   **ECDSA P-384 (Classical Primitive):** Operating over the standard NIST `secp384r1` curve, ECDSA provides ~192 bits of classical security, historically approved for top-secret data handling under Suite B / CNSA standards.

### 2. Composite Verification Logic
The authentication flow follows an "AND" dependency model. When the client or host presents a composite signature:

1.  The SSH parser deserializes the payload into two distinct components: the classical ECDSA signature `(r, s)` and the lattice-based ML-DSA signature vector.
2.  The verification engine passes the session hash and public key components to the respective cryptographic routines.
3.  Verification succeeds **if and only if** both components validate independently. If an attacker discovers a structural algebraic flaw in lattice-based cryptography, ECDSA P-384 prevents forgery. Conversely, when a quantum computer solves the elliptic curve discrete logarithm problem, ML-DSA-87 preserves authentication integrity.

```
       Incoming SSH Auth Payload
                  │
     ┌────────────┴────────────┐
     ▼                         ▼
[ECDSA P-384 Sig]      [ML-DSA-87 Sig]
     │                         │
     ▼                         ▼
 verify_p384()          verify_mldsa87()
     │                         │
     └────────────┬────────────┘
                  ▼
          Logical AND Gate
                  │
       ┌──────────┴──────────┐
       ▼                     ▼
[Pass: Auth OK]     [Fail: Drop Conn]
```

### 3. Wire Format and Packet Serialization
Post-quantum signatures require significantly larger payloads than classical curves. The composite public key and signature structures introduce noticeable data expansion into the SSH protocol:

*   **ML-DSA-87 Public Key:** 2,592 bytes
*   **ECDSA P-384 Public Key:** 97 bytes (uncompressed point format)
*   **ML-DSA-87 Signature:** 4,627 bytes
*   **ECDSA P-384 Signature:** ~96 to 104 bytes (DER/raw format)

Accounting for framing headers, type identifiers, and algorithm strings (e.g., `ecdsa-sha2-nistp384-ml-dsa-87`), an OpenSSH composite signature packet exceeds 4.7 KB. This is orders of magnitude larger than an Ed25519 signature (64 bytes).

## Comparison: Signature Options in Modern OpenSSH

| Feature / Metric | Ed25519 (RFC 8709) | ML-DSA-87 / ECDSA P-384 Composite | Pure ML-DSA-87 (Draft) |
| :--- | :--- | :--- | :--- |
| **Classical Security Level** | ~128 bits | ~192 bits | Theoretical / Unknown |
| **Post-Quantum Security** | None (Broken by Shor's) | NIST Category 5 (~256 bits) | NIST Category 5 (~256 bits) |
| **Combined Public Key Size** | 32 bytes | ~2.7 KB | ~2.6 KB |
| **Combined Signature Size** | 64 bytes | ~4.7 KB | ~4.6 KB |
| **CPU Verification Cost** | Extremely low (~30-50 µs) | Moderate (~150-250 µs) | Low-to-Moderate (~120 µs) |
| **Ease of Adoption** | Universal (Default since 6.5) | Requires updated OpenSSH build | Experimental / Limited Support |
| **Best Use Case** | Low-bandwidth, internal nodes | High-compliance, zero-trust roots | Future pure-PQC transitions |

## Practical Implementation

Engineers compiling OpenSSH portable with this commit can test key generation and daemon enforcement directly.

### Step 1: Compiling with Post-Quantum Support
Ensure your build environment contains an OpenSSL branch or cryptographic library exposing the finalized FIPS 204 ML-DSA APIs:

```bash
git clone https://github.com/openssh/openssh-portable.git
cd openssh-portable
git checkout fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94

autoreconf
./configure --with-ssl-dir=/usr/local/opt/openssl-fips204
make -j$(nproc)
```

### Step 2: Generating Composite Keys
Generate an identity file using the composite algorithm identifier:

```bash
# Generate the client identity
./ssh-keygen -t ecdsa-sha2-nistp384-ml-dsa-87 -f ~/.ssh/id_mldsa87_p384 -N ""

# Inspect generated sizes
ls -lh ~/.ssh/id_mldsa87_p384*
# id_mldsa87_p384     ~7.4 KB (private key containing both seeds/matrices)
# id_mldsa87_p384.pub ~2.8 KB (public composite key)
```

### Step 3: Configuring the Daemon (`sshd_config`)
To enforce composite signatures for host authentication, update the host server configuration:

```text
# /etc/ssh/sshd_config
HostKey /etc/ssh/ssh_host_mldsa87_p384_key

# Enforce composite signature algorithms for client authentication
PubkeyAcceptedAlgorithms +ecdsa-sha2-nistp384-ml-dsa-87
HostKeyAlgorithms +ecdsa-sha2-nistp384-ml-dsa-87
```

### Step 4: Connecting and Verifying Handshakes
Run the client in verbose mode to verify algorithm negotiation:

```bash
./ssh -vvv -i ~/.ssh/id_mldsa87_p384 -o HostKeyAlgorithms=ecdsa-sha2-nistp384-ml-dsa-87 user@target-host.internal
```

The debug output reveals the composite exchange:
```text
debug1: kex: algorithm: sntrup761x25519-sha512@openssh.com
debug1: Host key: ecdsa-sha2-nistp384-ml-dsa-87 SHA256:abc123...
debug3: send packet: type 50 (SSH2_MSG_USERAUTH_REQUEST)
debug1: Offering public key: ~/.ssh/id_mldsa87_p384 ecdsa-sha2-nistp384-ml-dsa-87
debug3: send packet: type 50 (signature size: 4742)
debug1: Authentication succeeded (publickey).
```

## Limitations & Trade-offs

Deploying composite authentication introduces architectural constraints that network administrators must evaluate before upgrading fleets.

*   **Network Fragmentation and MTU Boundaries:** Standard Ethernet networks configure maximum transmission units (MTU) to 1,500 bytes. Because the composite signature payload spans ~4.7 KB, an authentication request splits across at least four standard TCP segments. Networks with strict middleboxes, deep packet inspection (DPI) engines, or misconfigured MTU clamps may drop fragmented SSH packets during the user authentication stage.
*   **Memory Footprint in Constrained Environments:** Storing a 2.8 KB public key inside `authorized_keys` is manageable on cloud servers, but in environments containing thousands of authorized keys per system, memory and filesystem consumption increase by an order of magnitude compared to 32-byte Ed25519 keys.
*   **Lattice Vulnerability Discoveries:** While Module-LWE has survived substantial cryptanalysis, post-quantum math remains younger in operational contexts than prime-field discrete logarithms. If an attack reduces the security margin of ML-DSA, reliance falls entirely on the ECDSA P-384 component.
*   **CPU Overhead on High-Frequency Concurrency:** Systems establishing hundreds of fresh SSH connections per second (such as continuous integration runners or distributed automation pipelines) will observe elevated CPU utilization due to the polynomial arithmetic required for ML-DSA verification.

## Frequently Asked Questions

### Does this replace the existing post-quantum key exchange in OpenSSH?
No. Key exchange (such as `mlkem768x25519-sha256`) and signature authentication serve distinct purposes. Hybrid key exchange protects your ephemeral sessions from eavesdroppers storing traffic for future quantum decryption. The composite ML-DSA 87 / ECDSA P-384 mechanism provides quantum-resistant identity verification, ensuring neither the server nor the connecting user can be impersonated during the handshake.

### Will these large public keys break existing network firewalls?
They can reveal misconfigurations. Because the public key and signature exceed 4 KB, the SSH handshake can no longer fit in a single TCP packet. State-checking firewalls or intermediate load balancers that improperly handle TCP segmentation during the SSH authentication exchange (`SSH2_MSG_USERAUTH_REQUEST`) may reset connections or time out.

### When should production engineering teams migrate to composite keys?
Most production workloads do not require immediate migration away from Ed25519 for standard user access. You should begin evaluating composite keys if you manage systems subject to regulatory compliance guidelines like CNSA 2.0, or if you maintain long-lived infrastructure (such as satellite firmware, industrial controllers, or root CA keys) that cannot be easily updated when quantum computers reach operational parity.

## Related Technical Guides
- [Did AI rediscover a cryptographic attack NSA had known since 2015?](/posts/did-ai-rediscover-a-cryptographic-attack-nsa-had-known-since-2015/)
- [My OpenAI Dot made a discovery without me asking](/posts/my-openai-dot-made-a-discovery-without-me-asking/)
- [Attention Costs $100k](/posts/attention-costs-100k/)
- [Joint statement from Anthropic and OpenAI on recent advances in cryptography](/posts/joint-statement-from-anthropic-and-openai-on-recent-advances-in-c/)
