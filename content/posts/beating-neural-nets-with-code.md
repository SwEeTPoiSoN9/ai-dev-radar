---
title: "Beating Neural Nets with Code: Why Deterministic Algorithms Outperform Deep Learning on Complex Logic"
date: 2026-12-30T11:24:35Z
slug: "beating-neural-nets-with-code"
description: "Learn how programmatic logic and heuristic search outperform massive neural networks in deterministic reasoning, latency, and sample efficiency."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

The modern artificial intelligence narrative asserts that scaling compute, parameters, and training tokens will eventually resolve all computational challenges. When faced with reasoning failures, the standard industry response has been to increase test-time compute, expand model context windows, or layer reinforcement learning on top of multi-billion parameter transformer architectures. 

Jiayi Weng's project, *Beating Neural Nets with Code*, challenges this brute-force consensus. By dissecting high-complexity, discrete reasoning benchmarks—most notably domains similar to the Abstraction and Reasoning Corpus (ARC)—the project demonstrates that compact, handcrafted algorithms and program synthesis techniques can systematically outperform massive neural networks. 

Developers and systems architects are paying close attention because the project highlights a critical structural flaw in modern AI deployments: deep learning models struggle with exact algorithmic synthesis, strict combinatorial generalization, and zero-shot logical guarantees. Where massive models produce probabilistic approximations requiring costly GPU clusters, deterministic code provides verifiable precision in milliseconds on commodity CPUs.

---

## Key Technical Features & Architecture

The architecture behind *Beating Neural Nets with Code* relies on programmatic formulation, search-guided program synthesis, and symbolic domain representations rather than gradient descent over continuous weight matrices.

```
+--------------------------------------------------------------+
|                Deterministic Synthesis Engine                |
|                                                              |
|   +-------------------+              +-------------------+   |
|   | Input-Output Pair |              |  DSL Primitives   |   |
|   +---------+---------+              +---------+---------+   |
|             |                                  |             |
|             v                                  v             |
|   +------------------------------------------------------+   |
|   |         Beam / A* Search Tree Exploration            |   |
|   +--------------------------+---------------------------+   |
|                              |                               |
|                              v                               |
|   +------------------------------------------------------+   |
|   |       Interpreter Feedback & Branch Pruning          |   |
|   +--------------------------+---------------------------+   |
|                              |                               |
|                              v                               |
|   +------------------------------------------------------+   |
|   |   Synthesized Executable Program (100% Deterministic)|   |
|   +------------------------------------------------------+   |
+--------------------------------------------------------------+
```

### 1. Domain-Specific Language (DSL) Formulation
Instead of forcing a model to map high-dimensional raw pixel or token sequences directly to outputs, the problem space is mapped into an expressive, restricted Domain-Specific Language (DSL). 
* **Atomic Primitives:** Functions include geometric transformations (rotations, reflections), topological operations (flood fill, connected-component analysis), and semantic filtering (selecting objects by color, size, or bounding box symmetry).
* **Strong Typing:** Restricting input and output types prevents invalid state combinations, dramatically shrinking the state space before execution begins.
* **Composability:** Primitives are pure functions, allowing them to be chained sequentially or nested hierarchically without side effects.

### 2. Search-Guided Program Synthesis
Rather than predicting tokens autoregressively, the framework treats problem-solving as a program synthesis task across the DSL:
* **Pruned State Spaces:** The system explores candidate programs using goal-directed search strategies such as $A^*$ or beam search, evaluating partial execution results against intermediate target properties.
* **Execution-Guided Pruning:** If a candidate sub-program produces an intermediate state that violates topological invariants of the target output, that entire search branch is pruned immediately. Neural networks, lacking an execution engine inside their feedforward passes, cannot natively perform this pruning without external scaffolding.
* **Cost Functions:** Search queues prioritize candidates that minimize Kolmogorov complexity—favoring shorter, more general programs over long, overfitted sequences of operations.

### 3. Symbolic Object Representation
While vision-language models process inputs as continuous token embeddings, this programmatic approach parses grid worlds into discrete objects:
* **Connected Component Parsing:** Contiguous colored cells are extracted as discrete graph nodes possessing attributes (color, coordinates, mass, bounding box).
* **Relational Graphs:** Spatial relationships (e.g., *adjacent_to*, *enclosed_by*, *aligned_with*) are represented as explicit edges, turning reasoning problems into standard graph transformation queries.

---

## Technical Comparison: Algorithmic Synthesis vs. Deep Learning

| Evaluation Metric | Program Synthesis & Heuristic Search | Large Language Models (e.g., GPT-4o) | Deep Reinforcement Learning (e.g., PPO/RL) |
| :--- | :--- | :--- | :--- |
| **Ease of Use** | Moderate to High complexity; requires domain-specific primitive engineering. | Extremely high; natural language prompting with minimal setup. | Low; requires reward shaping, environment setup, and tuning. |
| **Performance & Latency** | Sub-second execution on CPUs ($< 50\text{ms}$); zero GPU dependency. | High latency ($1\text{s} - 15\text{s}$ per turn); prone to token generation bottlenecks. | Fast inference ($< 10\text{ms}$), but requires millions of environment steps to train. |
| **Pricing & Compute Cost** | Near-zero run cost; runs on standard commodity microprocessors. | High API or infrastructure costs; scales linearly with output tokens. | Massive upfront compute for policy convergence; low per-inference cost. |
| **Reasoning Accuracy** | Exact and deterministic; 100% verifiable against constraints. | Probabilistic; prone to hallucination and brittle logic failures. | Brittle out-of-distribution; prone to policy collapse outside trained state space. |
| **Best Use Case** | Closed-loop logic puzzles, discrete planning, formal verification, compilers. | Open-ended text, fuzzy matching, creative tasks, ambiguous user intents. | Continuous control, physics simulations, long-horizon adversarial games. |

---

## Practical Implementation: Building a Miniature Synthesis Engine

To understand how code beats neural nets on structured tasks, consider a common reasoning primitive: identifying discrete shapes within an array, isolating the smallest component, and translating it to align with the canvas origin.

Below is a self-contained Python implementation showing how programmatic primitives and an execution-guided search solve this deterministic transformation without continuous optimization or training data.

```python
from typing import List, Tuple, Optional
import numpy as np

Grid = np.ndarray

def get_objects(grid: Grid) -> List[Tuple[int, List[Tuple[int, int]]]]:
    """Extracts connected components of identical non-zero values."""
    visited = set()
    objects = []
    rows, cols = grid.shape

    for r in range(rows):
        for c in range(cols):
            val = grid[r, c]
            if val != 0 and (r, c) not in visited:
                component = []
                queue = [(r, c)]
                visited.add((r, c))
                while queue:
                    curr_r, curr_c = queue.pop(0)
                    component.append((curr_r, curr_c))
                    for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
                        nr, nc = curr_r + dr, curr_c + dc
                        if 0 <= nr < rows and 0 <= nc < cols:
                            if grid[nr, nc] == val and (nr, nc) not in visited:
                                visited.add((nr, nc))
                                queue.append((nr, nc))
                objects.append((val, component))
    return objects

# DSL Primitives
def isolate_smallest_object(grid: Grid) -> Optional[Grid]:
    objs = get_objects(grid)
    if not objs:
        return None
    smallest = min(objs, key=lambda item: len(item[1]))
    output = np.zeros_like(grid)
    for r, c in smallest[1]:
        output[r, c] = smallest[0]
    return output

def translate_to_origin(grid: Grid) -> Optional[Grid]:
    coords = np.argwhere(grid != 0)
    if coords.size == 0:
        return None
    min_r, min_c = coords.min(axis=0)
    output = np.zeros_like(grid)
    for r, c in coords:
        output[r - min_r, c - min_c] = grid[r, c]
    return output

# Synthesis Pipeline
PRIMITIVES = [isolate_smallest_object, translate_to_origin]

def solve(input_grid: Grid, target_grid: Grid, depth: int = 2) -> Optional[List[str]]:
    """Simple BFS program synthesizer over the primitive DSL."""
    queue = [(input_grid, [])]
    
    while queue:
        current_state, program = queue.pop(0)
        
        if np.array_equal(current_state, target_grid):
            return program
        
        if len(program) >= depth:
            continue
            
        for prim in PRIMITIVES:
            next_state = prim(current_state)
            if next_state is not None:
                queue.append((next_state, program + [prim.__name__]))
                
    return None

if __name__ == "__main__":
    # Test task: 5x5 grid containing two objects; extract smallest and shift to (0,0)
    example_input = np.array([
        [0, 0, 0, 0, 0],
        [0, 1, 1, 0, 0],
        [0, 1, 1, 0, 2],
        [0, 0, 0, 0, 0],
        [0, 0, 0, 0, 0]
    ])
    
    # Expected: Object '2' moved to top-left (0,0)
    expected_output = np.array([
        [2, 0, 0, 0, 0],
        [0, 0, 0, 0, 0],
        [0, 0, 0, 0, 0],
        [0, 0, 0, 0, 0],
        [0, 0, 0, 0, 0]
    ])

    solution = solve(example_input, expected_output)
    print(f"Synthesized Program: {' -> '.join(solution)}")
```

This simple search discovers the sequence `isolate_smallest_object -> translate_to_origin` within milliseconds. It produces zero token costs, guarantees perfect numerical consistency, and requires zero training runs.

---

## Limitations and Trade-offs

While programmatic solutions run circles around neural models on deterministic logic benchmarks, this approach has specific architectural trade-offs:

* **Combinatorial Explosion:** If the target sequence demands a composition depth greater than 5 or 6 primitives without strict heuristic guidance, the search space grows exponentially ($O(B^d)$, where $B$ is the branching factor and $d$ is depth). Without narrow pruning rules, synthesis quickly becomes intractable.
* **DSL Brittleness:** A programmatic synthesizer cannot solve a problem if the underlying solution requires an operation absent from its DSL. If an unseen problem requires a topological convex hull calculation and the DSL only defines axis-aligned bounding boxes, the search space will fail completely.
* **Inability to Handle Perceptual Noise:** Neural networks excel at fuzzy, unstructured environments (natural language, noisy audio, complex real-world scenes). Algorithmic synthesis requires clean, discretized inputs; attempting to run graph-based program synthesis on raw sensor or camera data introduces massive failure modes during the discretization step.
* **High Human Engineering Overhead:** Authoring robust, composable DSLs requires deep domain expertise. While neural nets learn representations implicitly, programmatic synthesis requires humans to design the expressive primitives up front.

---

## Frequently Asked Questions (FAQ)

### Does program synthesis replace the need for neural networks entirely?
No. Program synthesis and neural networks are complementary. Neural networks excel at perception, fuzzy pattern recognition, and parsing ambiguous natural world inputs. Program synthesis handles verifiable reasoning, structured planning, and exact algorithmic transformations. State-of-the-art architectures increasingly pair neural nets as heuristic proposal engines with deterministic execution engines.

### Why do large language models fail at simple visual-spatial logic grids?
LLMs are autoregressive models trained on sequence prediction across tokenized representations. They lack an internal spatial canvas or simulation engine. Spatial reasoning requires bidirectional constraint propagation and global coordinate awareness, properties that flat sequential attention heads struggle to maintain without explicit external scratchpads or code execution.

### How does execution-guided search improve search efficiency?
In conventional search, all possible function combinations are enumerated blindly. In execution-guided search, partial programs are executed immediately against the input. If an intermediate state violates fundamental invariants of the target (such as producing wrong colors, impossible coordinates, or incorrect object counts), the search algorithm prunes the entire branch instantly, preventing wasted exploration of billions of invalid candidate programs.

## Related Technical Guides
- [Claymation with Three.js](/posts/claymation-with-three-js/)
- [Removing a fraud prevention test from Claude](/posts/removing-a-fraud-prevention-test-from-claude/)
- [Google says attacker copied Gemini 4 Hydrogen and Carbon code](/posts/google-says-attacker-copied-gemini-4-hydrogen-and-carbon-code/)
- [A 26-year-old glibc bug that gives you root without a password](/posts/a-26-year-old-glibc-bug-that-gives-you-root-without-a-password/)
