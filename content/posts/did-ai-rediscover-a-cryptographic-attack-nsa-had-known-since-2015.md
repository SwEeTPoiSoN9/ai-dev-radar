---
title: "Did AI Rediscover a Classified NSA Cryptographic Attack?"
date: 2026-12-04T19:59:27Z
slug: "did-ai-rediscover-a-cryptographic-attack-nsa-had-known-since-2015"
description: "An analysis of Andy Wang's experiment testing whether LLMs can independently unearth algebraic vulnerabilities in standard elliptic curve cryptography."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

In August 2015, the United States National Security Agency (NSA) issued an abrupt, unexpected update to its Commercial National Security Algorithm (CNSA) suite. Without prior public debate, the agency advised government vendors and contractors to halt migrations to Suite B elliptic curve standards—specifically NIST P-256 and P-384—and prepare directly for quantum-resistant algorithms. The cryptographic community was unsettled. Had the NSA detected an undisclosed, classical weakness in standard Weierstraß curves, or was this merely premature post-quantum planning?

A technical post by security researcher Andy Wang sparked renewed scrutiny into this decade-old mystery. By pairing frontier reasoning models with symbolic algebra systems, Wang examined whether modern language models could autonomously synthesize subtle algebraic attacks against standard elliptic curves—attacks that mirror what intelligence agencies may have identified privately years earlier. 

The discussion struck a chord across the engineering ecosystem, generating hundreds of comments and intense debate. For systems engineers and cryptographers, the core issue is not simply speculative intelligence history; it is whether reasoning-focused AI architectures have advanced to the point where they can audit fundamental mathematical primitives and unearth zero-day algebraic vectors without human intervention.

---

## Key Technical Features & Architecture

To evaluate claims that an AI unearthed a forgotten or classified attack, we have to look closely at how modern reasoning models interact with computational algebra. The system outlined in Wang's research relies on an interactive verification pipeline rather than raw language generation.

```
       +---------------------------------------------+
       |           Frontier Reasoning Model          |
       |    (Hypothesis Generation & Proof Logic)    |
       +----------------------+----------------------+
                              |
               Proposed Attack Formulation
               (e.g., Endomorphism Mapping)
                              |
                              v
       +---------------------------------------------+
       |         Symbolic Execution Engine           |
       |        (SageMath / Pari-GP / Python)        |
       +----------------------+----------------------+
                              |
               Verification & Trace Results
               (Group Order, Twist Factors)
                              |
                              v
       +---------------------------------------------+
       |           Automated Proof Auditor           |
       |     Accept / Reject Lemma -> Next Iteration |
       +---------------------------------------------+
```

### 1. The Target: Weierstraß Curve Anomalies

Standard elliptic curve cryptography (ECC) over prime fields relies on the assumed difficulty of the Elliptic Curve Discrete Logarithm Problem (ECDLP):

$$y^2 \equiv x^3 + ax + b \pmod p$$

NIST curves like P-256 use specific pseudo-Mersenne primes to optimize reduction arithmetic, alongside arbitrary seed constants chosen to produce coefficients $a$ and $b$. Cryptographers have long highlighted structural vectors against these constructions:

* **Invalid Curve Attacks:** If an implementation fails to verify that an incoming public key lies strictly on the designated curve $E$, an attacker can force computations onto a weaker twist $E'$ with small prime factors, resolving private scalar components via the Chinese Remainder Theorem.
* **Complex Multiplication (CM) and Endomorphism Rings:** Curves possessing non-trivial, easily computable endomorphisms allow attackers to map point operations into smaller sub-fields or faster index calculus regimes (similar to Gallant-Lambert-Vanstone acceleration, which can inverted into an exploit under anomalous parameter selections).
* **Transfer Attacks (MOV / Frey-Rück):** Mapping ECDLP instances into the multiplicative group of an extension field $\mathbb{F}_{p^k}$ via Weil or Tate pairings. If the embedding degree $k$ is small, the discrete logarithm is solvable in sub-exponential time.

### 2. Dual-Engine LLM and Symbolic Verification

A common failure mode of pure LLMs in mathematics is their tendency to generate plausible-sounding "pseudo-proofs" containing subtle algebraic missteps. To eliminate this issue, the research architecture pairs the LLM with an isolated symbolic runtime:

* **Reasoning Loop:** The model formulates an attack hypothesis (for example, finding an unrecognized transfer mechanism from NIST P-256 to a vulnerable low-degree trace curve).
* **Dynamic Code Execution:** The LLM generates executable verification scripts targeted at [SageMath](https://www.sagemath.org/) or Pari/GP.
* **Error Backpropagation:** The Python execution engine evaluates whether the generated point mappings preserve the group law. If a contradiction or unexpected order is returned, the trace is passed back to the model context to refine the mathematical lemma.

### 3. Synthesis vs. Novel Rediscovery

The resulting analysis demonstrated that the AI did not discover an entirely new branch of mathematics. Instead, it surfaced an obscure composition of known academic attacks published in disparate papers between 2000 and 2014. 

The AI demonstrated an ability to connect academic research on *twist-security deficits* and *small-subgroup confinement* directly to specific parameter choices within the NSA Suite B profiles. While standard P-256 is twist-insecure—a property known to cryptographers like Daniel J. Bernstein and Tanja Lange—the AI systematically mapped how subtle implementation flaws in legacy hardware security modules (HSMs) could allow an adversary with state-level computing capacity to run partial-key recovery at scale.

---

## Comparison of Cryptanalytic Tooling Approaches

Modern engineering teams auditing cryptographic protocols rely on distinct classes of tools. The table below places AI-assisted symbolic reasoning in context with established formal methods.

| Feature / Metric | AI-Assisted Symbolic Loop (Wang Approach) | Traditional Computer Algebra (SageMath / Magma) | Automated Protocol Provers (ProVerif / Tamarin) |
| :--- | :--- | :--- | :--- |
| **Ease of Use** | **High:** Accepts natural language hypotheses; generates its own test routines. | **Low:** Requires specialized mathematical domain expertise and exact script authorship. | **Moderate:** Demands proficiency in process calculi (applied $\pi$-calculus) and security models. |
| **Performance** | Non-deterministic; high compute latency per iteration cycle. | Deterministic; computationally fast for exact algebraic operations. | Highly optimized for combinatorial state-space exploration. |
| **Pricing / License** | Commercial API costs (token usage) + Open Source execution sandbox. | Open Source (SageMath, GPL) / Commercial proprietary (Magma). | Completely Open Source (GPL / BSD licenses). |
| **Best Use Case** | Broad exploratory auditing, hypothesis generation, and parameter vulnerability synthesis. | Exact mathematical verification, point counting, and formal group structure computation. | Proving high-level protocol properties (confidentiality, authentication, replay prevention). |

---

## Practical Implementation: Building an Automated Curve Auditor

Engineers can construct a minimal verification pipeline that uses automated scripts to audit arbitrary elliptic curve definitions for basic structural weaknesses (such as twist insecurity or low embedding degrees).

Below is a self-contained Python script using standard tools to test if a curve's quadratic twist contains smooth, easily decomposable orders—the very vector the LLM loop highlighted when examining legacy curve deployments.

```python
#!/usr/bin/env python3
"""
Simple Twist Security and Order Factorization Check
Verifies whether a prime-field Weierstraß curve has a secure quadratic twist.
"""

from sympy import isprime
from sympy.ntheory import factorint

def audit_curve_structure(p: int, a: int, b: int, order: int):
    print(f"[*] Auditing Curve Modulo Prime (bits: {p.bit_length()})")
    
    # Trace of Frobenius: t = p + 1 - #E(F_p)
    trace = p + 1 - order
    
    # Quadratic Twist Order: #E'(F_p) = p + 1 + t
    twist_order = p + 1 + trace
    
    print(f"[*] Base Curve Order: {order}")
    print(f"[*] Twist Order:      {twist_order}")
    
    # Test 1: Is the base curve order prime?
    if isprime(order):
        print("[+] PASS: Base curve order is prime.")
    else:
        print("[-] FAIL: Base curve order is composite! Vulnerable to Pohlig-Hellman.")

    # Test 2: Examine twist security (small factors indicate twist vulnerability)
    print("[*] Factoring small components of twist order...")
    # Limiting factorization effort to small prime bounds
    twist_factors = factorint(twist_order, limit=2**24)
    
    smooth_component = 1
    for factor, power in twist_factors.items():
        if isinstance(factor, int) and factor < 2**24:
            smooth_component *= (factor ** power)
            
    print(f"[*] Identified smooth sub-factors on twist: {twist_factors}")
    
    if smooth_component.bit_length() > 64:
        print("[-] WARNING: Twist has a large smooth component.")
        print("    If implementations fail to validate public keys, an attacker")
        print("    can leak scalar bits using invalid curve attacks.")
    else:
        print("[+] PASS: No large smooth components found within check bound.")

if __name__ == "__main__":
    # Example: Small toy curve y^2 = x^3 - 3x + 41 over F_233
    # Demonstrating the algebraic calculation routine
    P_SAMPLE = 233
    A_SAMPLE = -3
    B_SAMPLE = 41
    ORDER_SAMPLE = 244  # Deliberately composite for demonstration
    
    audit_curve_structure(P_SAMPLE, A_SAMPLE, B_SAMPLE, ORDER_SAMPLE)
```

To run this workflow against production-grade parameters, replace the sample inputs with the NIST P-256 constants:

* $p = 2^{256} - 2^{224} + 2^{192} + 2^{96} - 1$
* $a = -3$
* $b = \text{0x5ac635d8aa3a93e7b3ebbd55769886bc651d06b0cc53b0f63bce3c3e27d2604b}$

In production workflows, this script is executed inside an automated container whenever an LLM generates a novel candidate parameter set or suggests a transformation vector.

---

## Limitations & Trade-offs

While the prospect of AI-driven mathematical discovery is compelling, integrating LLMs into low-level cryptographic engineering introduces clear constraints:

### 1. Hallucinatory Proof Paths
Reasoning models remain probabilistic predictors of mathematical tokens. In complex algebraic geometry, an LLM will frequently propose an isogeny or field embedding that holds for small toy examples but collapses under full-scale 256-bit parameters due to unconsidered obstruction classes. Without strict programmatic verification via engines like SageMath, these models produce convincing but mathematically false attack profiles.

### 2. Context Window Degradation Under Symbolic Traces
Automated cryptanalysis produces massive, high-entropy outputs: polynomial division remainders, torsion group matrices, and factorization trees. As these outputs flood the model's context window, instruction fidelity degrades. The model often loses track of earlier algebraic assumptions, leading to cyclical, unproductive search loops.

### 3. Re-derivation vs. Novel Insight
The assertion that an AI "rediscovered a classified NSA vector" overlooks the breadth of published research. What appears to be an autonomous discovery is often the latent synthesis of obscure papers from the late 1990s and 2000s that discussed invalid curve weaknesses, anomalous reductions, and point validation oversights. The LLM acts as an exceptional literature correlation engine, but it is not generating new mathematical paradigms from first principles.

---

## Frequently Asked Questions (FAQ)

### Did AI actually break NIST P-256 elliptic curve encryption?
No. Standard implementations of NIST P-256 that execute complete point validation on the correct curve and use constant-time scalar multiplication remain secure against known classical attacks. The AI highlighted known structural properties—specifically twist insecurity and the risks of omitted input sanitization—rather than deriving a sub-exponential classical algorithm to solve the ECDLP directly on the curve.

### Why did the NSA deprecate Suite B in 2015 if the curves were not broken?
The NSA’s public rationale centered on the approaching timeline for practical quantum computing, which rendered intermediate upgrades to larger elliptic curves (such as transitioning from P-256 to P-384) economically inefficient compared to moving directly to post-quantum standards (such as ML-KEM and ML-DSA). However, concerns regarding standard Weierstraß curves with unexplained rigid seed generation (NUMS properties) also contributed to widespread industry wariness.

### Can development teams use LLMs to audit custom crypto code today?
Yes, but only as hypothesis-generation assistants integrated with formal symbolic engines. LLMs excel at spotting missing checks (such as omitted public key validation, point-at-infinity edge cases, and non-constant-time branching). They should never be treated as authoritative verifiers of mathematical soundness on their own.

## Related Technical Guides
- [Pegasus spyware maker registers as a Canadian lobby](/posts/pegasus-spyware-maker-registers-as-a-canadian-lobby/)
- [Amazon Ergo: A fast, cost-effective open-weights model](/posts/amazon-ergo-a-fast-cost-effective-open-weights-model/)
- [Stop It. Just Stop It](/posts/stop-it-just-stop-it/)
- [Keeping HTTPS Connections Safe in Chrome](/posts/keeping-https-connections-safe-in-chrome/)
