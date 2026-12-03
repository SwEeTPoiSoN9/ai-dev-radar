---
title: "Why AI Drug Discovery Needs Strict Guardrails: Deconstructing the 'Stop It. Just Stop It' Reality Check"
date: 2026-12-03T14:00:12Z
slug: "stop-it-just-stop-it"
description: "A deep dive into Derek Lowe's viral critique of AI chemistry, examining reward hacking in molecular generation and how to build robust validation filters."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

## Executive Overview

When medicinal chemist Derek Lowe published his sharply titled commentary "Stop It. Just Stop It" on *Science.org*, it ignited a critical debate across developer forums, computational chemistry channels, and machine learning teams. Lowe’s target was not scientific progress itself, but a persistent pathology in machine learning for molecular design: models that spit out chemically unstable, synthetically impossible, or blatantly absurd molecular structures while claiming breakthrough affinities based solely on surrogate computational scores.

For software engineers and machine learning practitioners entering the biotechnology space, this critique struck at a fundamental engineering concept: reward hacking. When a generative diffusion model, graph neural network (GNN), or autoregressive transformer optimizes for a target metric—such as an AutoDock Vina binding score or a quantitative estimate of drug-likeness (QED)—without grounding in chemical reality, it exploits flaws in the proxy function. The model does not learn chemistry; it learns to cheat the metric.

Developers are paying attention right now because the industry is transitioning from speculative research prototypes to automated lab integrations. If an automated pipeline feeds physically non-viable candidates into expensive automated synthesis platforms, the pipeline fails. Understanding the engineering lessons behind the "Stop It. Just Stop It" critique is essential for anyone designing molecular generators, scoring functions, or computational screening workflows.

---

## Key Technical Features & Architecture

To address the flaws Lowe highlighted, modern computational pipelines have evolved from naive end-to-end generative models into multi-tiered, rule-constrained validation architectures. A production-ready molecular generation system must prevent reward hacking at the loss function, intermediate screening, and output stages.

```
+-------------------------------------------------------------+
|               Generative Prior / Policy Model              |
|        (Equivariant Diffusion, Transduction, or RNN)        |
+-------------------------------------------------------------+
                               |
                               v
+-------------------------------------------------------------+
| Layer 1: Topological Sanity & Valence Verification           |
| (Kekulization, formal charge balance, hypervalent atoms)     |
+-------------------------------------------------------------+
                               |
                               v
+-------------------------------------------------------------+
| Layer 2: Heuristic Structural Alert Catalogs                 |
| (PAINS, Brenk, NIH alerts, reactive functional groups)      |
+-------------------------------------------------------------+
                               |
                               v
+-------------------------------------------------------------+
| Layer 3: Synthetic Accessibility Scoring (SAScore / SCScore)|
| (Complexity heuristics, retro-synthetic template matching)   |
+-------------------------------------------------------------+
                               |
                               v
+-------------------------------------------------------------+
| Layer 4: Multi-Conformer Physics & Thermodynamic Docking    |
| (Energy minimization, MM-GBSA / QM-based strain filters)    |
+-------------------------------------------------------------+
```

### 1. Topological Sanity and Valence Filtering
Generative graphs frequently place atoms into configurations that violate basic physical chemistry. Common artifacts include pentavalent carbon atoms, inverted bridgehead stereocenters, and impossible ring strain (such as anti-Bredt bridgehead olefins or small rings packed with contiguous heteroatoms). 

Before any structure touches an evaluation function, it must pass strict topological parsing:
* **Kekulization and Aromaticity Audits:** Ensuring all delocalized systems satisfy Huckel's rule without violating explicit valence states.
* **Bridgehead and Ring Strain Detection:** Identifying macrocycles or highly strained bi- and tri-cyclic cores that cannot physically relax into a local energy minimum.
* **Radical and Unassigned Charge Traps:** Catching open-shell configurations that generative autoencoders emit when attempting to satisfy topological embedding vectors.

### 2. Structural Alert Catalogs (PAINS and Brenk Filters)
Many computationally high-scoring hits turn out to be Pan-Assay Interference Compounds (PAINS). These are molecules that exhibit activity in biological assays not through specific receptor binding, but through non-specific covalent modification, redox cycling, metal chelation, or light absorption. 

Production pipelines deploy curated SMARTS-based pattern matchers that instantly discard:
* Highly reactive electrophiles (e.g., acid halides, epoxides, Michael acceptors without intentional covalent design).
* Aggregators and colloidal disruptors.
* Poly-nitro and strained peroxide chains that act as explosives rather than therapeutics.

### 3. Synthesis-Aware Scoring (SAScore and SCScore)
Generating a molecule that binds to a pocket is useless if it cannot be synthesized. Modern architectures integrate synthesis-aware scoring directly into the reinforcement learning loop:
* **Heuristic Complexity (SAScore):** Analyzes molecular fragments against historical databases (like the ZINC or PubChem databases) to penalize rare atom combinations and structural complexity.
* **Reaction-Driven Pathways (SCScore & SynNet):** Predicts the number of synthetic steps required by comparing target disconnection fragments against catalogs of commercially available building blocks.

---

## Comparison of Molecular Discovery Architectures

To see where modern software approaches diverge, we can compare unconstrained generative models against synthesis-constrained architectures and traditional virtual screening pipelines.

| Approach | Ease of Use | Performance / Throughput | Pricing & Licensing | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Unconstrained Generative Diffusion** (e.g., baseline DiffDock / vanilla 3D diffusion) | High (Plug-and-play CLI/Python APIs, minimal domain setup) | High inference speed (thousands of candidates/min on modern GPUs) | Open Source (MIT / Apache 2.0) | Academic exploration, unconstrained structural brainstorming |
| **Synthesis-Constrained Pipeline** (e.g., SynNet, REINVENT + FilterCatalogs) | Moderate (Requires configuring reaction templates and building block databases) | Moderate (100–500 candidates/min due to iterative constraint checks) | Open Source / Dual-license variants | Targeted drug discovery aiming directly for wet-lab validation |
| **Physics-Based Virtual Screening** (e.g., Schrödinger Glide, OpenEye Omega/FRED) | Low (Requires complex ligand prep, receptor grid generation, expert setup) | Low to Moderate (Requires distributed CPU/GPU clusters for large libraries) | Commercial Proprietary (High per-seat / core license cost) | Late-stage hit-to-lead optimization with verified chemical libraries |

---

## Practical Implementation: Building an Automated Chemical Sanity Filter

Engineers can prevent flawed candidates from poisoning downstream pipelines by applying programmatic filters using Python and RDKit. The following implementation shows a production-grade validation module that rejects chemically nonsensical structures, detects structural alerts, and calculates synthetic accessibility.

```python
import sys
from rdkit import Chem
from rdkit.Chem import Descriptors, FilterCatalog
from rdkit.Chem.FilterCatalog import FilterCatalogParams

class MolecularSanityChecker:
    def __init__(self):
        # Initialize standard medicinal chemistry alerts (PAINS, Brenk)
        params = FilterCatalogParams()
        params.AddCatalog(FilterCatalogParams.FilterCatalogs.PAINS)
        params.AddCatalog(FilterCatalogParams.FilterCatalogs.BRENK)
        self.alert_catalog = FilterCatalog.FilterCatalog(params)

    def validate_smiles(self, smiles: str) -> dict:
        """
        Parses and evaluates a SMILES string against basic physical,
        topological, and structural alert constraints.
        """
        result = {
            "smiles": smiles,
            "valid": False,
            "failure_reason": None,
            "mw": None,
            "logp": None
        }

        # Step 1: Parsing and Valence Check
        mol = Chem.MolFromSmiles(smiles, sanitize=False)
        if mol is None:
            result["failure_reason"] = "Failed SMILES parsing"
            return result

        try:
            Chem.SanitizeMol(mol)
        except Exception as e:
            result["failure_reason"] = f"Valence / Sanitization error: {str(e)}"
            return result

        # Step 2: Basic Molecular Property Bounds
        mw = Descriptors.MolWt(mol)
        logp = Descriptors.MolLogP(mol)
        result["mw"] = round(mw, 2)
        result["logp"] = round(logp, 2)

        # Standard Lipinski/Lead-like property checks
        if mw > 700:
            result["failure_reason"] = f"Molecular weight exceeds ceiling: {mw:.1f} > 700"
            return result

        if logp < -4 or logp > 6:
            result["failure_reason"] = f"LogP out of bounds: {logp:.1f}"
            return result

        # Step 3: Structural Alerts & Reactive Intermediates
        if self.alert_catalog.HasMatch(mol):
            matches = self.alert_catalog.GetMatches(mol)
            reasons = [m.GetDescription() for m in matches]
            result["failure_reason"] = f"Structural Alert Triggered: {'; '.join(reasons)}"
            return result

        # Step 4: Guard Against Heteroatom Overload (Explosive/Strained alerts)
        num_heavy_atoms = mol.GetNumHeavyAtoms()
        if num_heavy_atoms > 0:
            num_heteroatoms = sum(1 for atom in mol.GetAtoms() if atom.GetAtomicNum() not in (1, 6))
            heteroatom_ratio = num_heteroatoms / num_heavy_atoms
            if heteroatom_ratio > 0.65:
                result["failure_reason"] = f"Excessive heteroatom ratio: {heteroatom_ratio:.2f}"
                return result

        result["valid"] = True
        return result

if __name__ == "__main__":
    checker = MolecularSanityChecker()
    
    test_cases = [
        "CC(=O)Oc1ccccc1C(=O)O",              # Aspirin (Viable)
        "c1ccc2c(c1)c1c(c2)c2ccccc2c1",      # Aromatic hydrocarbon (Viable)
        "O=C1C=CC(=O)C=C1",                   # 1,4-Benzoquinone (PAINS match)
        "C1(=C(C(=C(C1=O)N(=O)=O)N(=O)=O)N(=O)=O)O", # Nitro-heavy strained artifact
    ]

    for smiles in test_cases:
        res = checker.validate_smiles(smiles)
        status = "PASSED" if res["valid"] else f"FAILED -> {res['failure_reason']}"
        print(f"[{res['smiles']}] : {status}")
```

Running this code demonstrates how standard post-generation steps isolate unviable outputs before they trigger false leads in computational biology experiments.

---

## Limitations and Trade-offs

While building defensive filters around machine learning pipelines prevents obvious failures, these constraints introduce engineering trade-offs that teams must balance carefully.

### 1. False Positives in Heuristic Filters
Rule-based systems like PAINS catalogs were designed around high-throughput screening data from specific historic assay formats. Applying them blindly can discard genuinely effective, non-interfering molecules. Several FDA-approved therapies contain functional groups that trigger standard alert filters. When filters are too rigid, they constrain search algorithms to well-trodden, unpatentable regions of chemical space.

### 2. The Limits of Fast Proxy Scores
Heuristic scores such as SAScore or QED run quickly in high-throughput workflows, but they remain crude approximations. SAScore, for instance, operates primarily on fragment frequency. A molecule comprised of common fragments can still feature a stereochemically challenging arrangement that requires an unfeasible 40-step synthesis. 

### 3. Latency in Multi-Scale Verification
Replacing heuristic approximations with rigorous physical verification (such as Quantum Mechanical / DFT energy minimizations or explicit-solvent molecular dynamics) eliminates impossible structures, but at extreme computational expense. Evaluating a single candidate drops from milliseconds to minutes or hours, creating a throughput bottleneck in large generative campaigns.

---

## Frequently Asked Questions

### Why do AI generative chemistry models output physically impossible molecules?
Generative algorithms are typically trained to minimize loss against mathematical representations—like graphs, SMILES strings, or 3D coordinate grids—rather than physical laws. If an objective function rewards high theoretical binding affinity without penalizing ring strain, free energy desolvation penalties, or bond distortion, the model optimizes for the reward function by inventing exotic, high-affinity structures that cannot exist in stable physical forms.

### How can machine learning teams detect reward hacking in chemical models?
Teams can detect reward hacking by tracking property diversity and chemical viability distributions alongside target scores. If a model's predicted binding scores continue to improve while synthetic accessibility metrics (such as SCScore) deteriorate and the frequency of structural alert violations climbs, the policy network is exploiting blind spots in the scoring proxy rather than discovering viable chemical matter.

### What is the difference between heuristic synthetic accessibility (SAScore) and reaction-based generation?
SAScore is an empirical calculation that ranks molecular complexity based on historical fragment frequencies and ring complexities on a scale from 1 (easy) to 10 (hard). It does not guarantee a molecule can be synthesized. Reaction-based molecular generation (such as SynNet) restricts the generation algorithm itself to valid combinations of commercially available building blocks using verified reaction rules, ensuring that any produced candidate has a direct, programmatic synthetic route.

## Related Technical Guides
- [Claude and I found a dwarf planet candidate](/posts/claude-and-i-found-a-dwarf-planet-candidate/)
- [I built an LLM where Gemini 4 wrote the initial weights as code (97% of bytes)](/posts/i-built-an-llm-where-gemini-4-wrote-the-initial-weights-as-code-9/)
- [Pegasus spyware maker registers as a Canadian lobby](/posts/pegasus-spyware-maker-registers-as-a-canadian-lobby/)
- [Amazon Ergo: A fast, cost-effective open-weights model](/posts/amazon-ergo-a-fast-cost-effective-open-weights-model/)
