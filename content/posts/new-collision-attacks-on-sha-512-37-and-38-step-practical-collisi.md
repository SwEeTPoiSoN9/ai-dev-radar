---
title: "Practical 37- and 38-Step Collision Attacks on SHA-512: What Engineers Need to Know"
date: 2026-12-27T17:35:09Z
slug: "new-collision-attacks-on-sha-512-37-and-38-step-practical-collisi"
description: "Cryptanalysts have demonstrated practical 37- and 38-step collision attacks on SHA-512. Here is a technical breakdown of the attack and its impact."
tags: ["Cryptography", "Security", "Open Source", "Developer Tools"]
draft: false
---

Recent research published on the IACR Cryptology ePrint Archive (Report 2026/3595) has pushed the boundaries of SHA-2 cryptanalysis. Researchers demonstrated practical collision attacks on reduced-round variants of SHA-512, specifically achieving real-world collisions for 37-step and 38-step configurations. 

SHA-512 has served as a foundational building block for digital signatures, TLS certificates, password hashing, and integrity verification since its standardization in NIST FIPS 180-2. While full SHA-512 utilizes 80 steps (rounds), finding collisions at 38 steps represents the deepest penetration into the cipher's compression function achieved under practical compute budgets.

This technical breakdown explains how researchers achieved these collisions, analyzes the mathematical mechanisms behind the differential characteristics, evaluates the real-world implications for production systems, and provides practical guidance on cryptographic agility.

---

## Executive Overview

A hash collision occurs when two distinct input messages, $M$ and $M'$, produce an identical output hash digest: $H(M) = H(M')$ where $M \neq M'$. In an ideal $n$-bit hash function, finding a collision requires approximately $2^{n/2}$ evaluations due to the birthday paradox. For SHA-512, an ideal attack requires $2^{256}$ operations—far beyond human computational capacity.

Cryptanalysts test the security margin of a hash function by attacking reduced-step variants. Full SHA-512 executes 80 steps per 1024-bit block. For over a decade, practical collisions against SHA-512 were limited to the low 30s, with 38-step attacks remaining strictly theoretical due to the complexity of 64-bit modular addition and diffusion. 

The paper published at ePrint 2026/3595 changes this dynamic. By combining automated Mixed Integer Linear Programming (MILP) differential path search strategies with modernized high-step neutral bit modification techniques, the researchers generated actual message pairs that collide at steps 37 and 38 using standard GPU clusters.

Despite the breakthrough, **full 80-step SHA-512 remains unbroken and practically secure**. However, reducing the remaining safety margin from 43 steps down to 42 steps (over 47.5% of the total round count compromised) triggers standard reassessments for long-lifecycle cryptographic deployments.

---

## Key Technical Features & Architecture

The attack exploits the internal structure of the SHA-512 compression function, targeting its message expansion schedule and working variable state updates.

### 1. SHA-512 Compression Function Mechanics

The compression function updates eight 64-bit working variables ($A, B, C, D, E, F, G, H$) initialized with intermediate values from the previous block or initialization vectors ($IV$). For each step $t \in [0, 79]$, the internal variables update via:

$$T_1 = H + \Sigma_1(E) + \text{Ch}(E, F, G) + K_t + W_t$$
$$T_2 = \Sigma_0(A) + \text{Maj}(A, B, C)$$

The working state shifts every step:
- $H \leftarrow G$
- $G \leftarrow F$
- $F \leftarrow E$
- $E \leftarrow D + T_1$
- $D \leftarrow C$
- $C \leftarrow B$
- $B \leftarrow A$
- $A \leftarrow T_1 + T_2$

Where:
- $\text{Ch}(E, F, G) = (E \wedge F) \oplus (\neg E \wedge G)$
- $\text{Maj}(A, B, C) = (A \wedge B) \oplus (A \wedge C) \oplus (B \wedge C)$
- $\Sigma_0(A) = \text{ROTR}^{28}(A) \oplus \text{ROTR}^{34}(A) \oplus \text{ROTR}^{39}(A)$
- $\Sigma_1(E) = \text{ROTR}^{14}(E) \oplus \text{ROTR}^{18}(E) \oplus \text{ROTR}^{41}(E)$

The message block consists of sixteen 64-bit words ($W_0$ to $W_{15}$), which expand into 80 words ($W_0$ through $W_{79}$) via linearized shift-rotation functions ($\sigma_0, \sigma_1$).

```
        Message Input (1024 bits: W_0 ... W_15)
                         │
                         ▼
        ┌──────────────────────────────────┐
        │     Message Schedule Expansion   │
        └──────────────────────────────────┘
                         │
       W_0 ... W_37 (Differential Injections)
                         │
                         ▼
  State Variables ───► [ Step 0 ] ───► [ Step 1 ] ───► ... ───► [ Step 38 ]
 (A,B,C,D,E,F,G,H)         │              │                         │
                           ▼              ▼                         ▼
                     Modular Add    Modular Add               Output State
                     + Bitwise Ch   + Bitwise Ch               Collision!
```

### 2. Automated Differential Path Search Using MILP and SAT Solvers

Finding a differential characteristic across 38 steps involves identifying a difference vector $\Delta = M \oplus M'$ that cancels itself out by step 38. The researchers addressed two primary hurdles:

*   **Non-linear Carry Propagation:** In 64-bit word additions, bit-level differences expand unpredictably due to arithmetic carries.
*   **Message Schedule Constraints:** Differences introduced in $W_0 \dots W_{15}$ recursively generate differences in $W_{16} \dots W_{37}$.

The authors modeled the non-linear bitwise operations ($\text{Ch}, \text{Maj}$) and modular additions as a system of boolean and linear constraints. By using SAT and MILP solvers, they discovered a low-weight differential path where differences introduced in step 14 cancel cleanly around step 37/38.

### 3. Advanced Message Modification and Neutral Bits

A valid differential trail has an extremely low random probability of success ($2^{-60}$ to $2^{-80}$). To make the collision practical:

*   **Step 0 to 22 (Deterministic Assignment):** Basic message modification directly assigns values to $W_0 \dots W_{15}$ to force the execution trace to follow the differential path without searching.
*   **Step 23 to 31 (Neutral Bits Strategy):** The researchers identified sets of bits in the input block—called *neutral bits*—that do not disrupt the differential conditions up to step 23 when inverted.
*   **Step 32 to 38 (Targeted Random Walk):** By flipping combinations of 2-bit and 3-bit neutral structures, the team amortized the cost of searching the remaining non-deterministic steps, bringing the runtime within range of modern compute farms.

---

## Comparison Table

To put this cryptanalytic breakthrough into perspective, the following table compares this attack to previous milestone collision discoveries.

| Feature / Metric | 38-Step SHA-512 Attack (ePrint 2026/3595) | SHAttered (Full SHA-1 Break, 2017) | 31-Step SHA-256 Collision (Standard SMT/MILP) |
| :--- | :--- | :--- | :--- |
| **Target Function** | SHA-512 (Reduced to 38/80 steps) | Full SHA-1 (80/80 steps) | SHA-256 (Reduced to 31/64 steps) |
| **Attack Complexity** | $\approx 2^{41.5}$ compression evaluations | $\approx 2^{63.1}$ evaluations | $\approx 2^{37}$ evaluations |
| **Required Compute** | Modest GPU cluster (~few days) | ~6,500 CPU years + 110 GPU years | Commercial workstation / cloud VM |
| **Practical Impact** | Academic proof of concept; zero direct exposure for standard implementations | Fatal. Allowed weaponized PDF forging and digital certificate spoofing | Academic baseline; validates security margin models |
| **Best Use Case** | Benchmarking margin decay; informing protocol longevity decisions | Case study for emergency deprecation of legacy hashes | Researching automated differential path generators |

---

## Practical Implementation: Validating and Auditing Hash Agility

Because the attack applies to 38 out of 80 steps, immediate emergency patching of production systems using standard SHA-512 is unnecessary. However, software architectures must maintain cryptographic agility. Hardcoded assumptions about hash lengths or fixed algorithms make future transitions painful.

Below is an implementation of a hash-agnostic verification interface in Python, illustrating how applications should abstract hashing routines to decouple core logic from specific primitives.

```python
import hashlib
from typing import Protocol, Dict, Type

class HashEngine(Protocol):
    def update(self, data: bytes) -> None: ...
    def digest(self) -> bytes: ...
    def hexdigest(self) -> str: ...

class CryptographicService:
    """Demonstrates hash agility across enterprise services."""
    
    SUPPORTED_ALGORITHMS: Dict[str, str] = {
        "legacy_fast": "sha256",
        "standard_secure": "sha512",
        "modern_robust": "sha3_512",
        "high_throughput": "blake2b"
    }

    def __init__(self, algorithm_tier: str = "standard_secure"):
        if algorithm_tier not in self.SUPPORTED_ALGORITHMS:
            raise ValueError(f"Algorithm tier '{algorithm_tier}' not supported.")
        self.algo_name = self.SUPPORTED_ALGORITHMS[algorithm_tier]

    def compute_hash(self, payload: bytes) -> str:
        """Dynamically instantiates the engine via standard library."""
        hasher = hashlib.new(self.algo_name)
        hasher.update(payload)
        return hasher.hexdigest()

# Example usage:
if __name__ == "__main__":
    data_payload = b"Verify transaction: ID=904128, AMT=5000"
    
    # Standard deployment (Current)
    prod_service = CryptographicService("standard_secure")
    print(f"SHA-512 Output: {prod_service.compute_hash(data_payload)}")

    # Future-proof migration path (Post-Quantum / Long-term archive)
    future_service = CryptographicService("modern_robust")
    print(f"SHA3-512 Output: {future_service.compute_hash(data_payload)}")
```

### Auditing Your Codebase for Vulnerable Patterns

To ensure security architectures remain resilient against future margin degradation, conduct the following audits:

1. **Search for Hardcoded Round Configurations:** Some internal performance-optimized implementations strip rounds from SHA-512 or use round-reduced variants for non-cryptographic checksumming. Identify and remove any reduced-round variants operating in security contexts.
2. **Review Truncated Variants:** Algorithms like SHA-512/224 and SHA-512/256 share the 80-round compression pipeline but alter initial state constants and truncate the output. They remain secure, but systems relying on custom truncation should verify they are adhering to NIST FIPS 180-4 specifications rather than homegrown padding.
3. **Audit Long-Term Signature Archives:** Digital signatures on contracts or legal documents meant to remain valid for 20+ years should evaluate upgrading to SHA-3 (Keccak) or hybrid schemes.

---

## Limitations & Trade-offs

While achieving a 38-step collision is an impressive achievement in mathematical cryptanalysis, technical teams should understand the limits of this work:

*   **Massive Remaining Margin:** Full SHA-512 requires 80 steps. Step 38 represents less than half the total hashing sequence ($47.5\%$). The computational complexity of the differential paths grows exponentially with each additional round. 
*   **The Message Schedule Barrier:** After step 16, the message schedule $W_t$ thoroughly mixes previously independent input words. At step 40 and beyond, the density of differential conditions becomes too high for current SAT/MILP tools to resolve without running into combinatorial explosions.
*   **No Impact on Preimage Resistance:** This research produces collisions ($H(M) = H(M')$), not preimages. It remains computationally impossible to generate a matching message for an existing target hash ($H(M) = Y$).
*   **No Chosen-Prefix Collisions for Protocols:** Unlike the attacks that retired MD5 and SHA-1, which allowed malicious actors to inject arbitrary headers (like malicious TLS certificate identities), this attack produces random-looking bit collisions across reduced rounds, which are not currently weaponizable against structured data formats.

---

## Frequently Asked Questions (FAQ)

### Does this practical 38-step collision mean SHA-512 is broken?
No. Standard SHA-512 executes 80 steps. The attack only compromises an experimental version of the function cut off prematurely at step 38. Full SHA-512 retains 42 uncompromised steps, providing an ample security buffer against real-world cryptanalysis.

### How does this result compare to the deprecation of SHA-1?
SHA-1 was broken on its full 80-round implementation (the SHAttered attack). In contrast, SHA-512 has only been attacked up to round 38. The security situation of SHA-512 today is healthy, whereas SHA-1 was broken due to structural design flaws that allowed full-round collapse.

### Should we migrate immediately to SHA-3 or BLAKE3?
Immediate emergency migration is not required. However, for greenfield development and systems with validation lifetimes exceeding two decades, adopting hash-agile interfaces that allow seamless migration to SHA-3-512 or BLAKE3 is an engineering best practice.

## Related Technical Guides
- [End of an Era](/posts/end-of-an-era/)
- [Frontier AI arrives in laptop-sized open models approximately 11 months later](/posts/frontier-ai-arrives-in-laptop-sized-open-models-approximately-11-/)
- [UK Pirate Radio – Archive of British pirate radio stations](/posts/uk-pirate-radio-archive-of-british-pirate-radio-stations/)
- [Dav1d 1.6.0 Concorde](/posts/dav1d-1-6-0-concorde/)
