---
title: "Weights as Code: Compressing LLM Initialization into Executable Logic"
date: 2026-11-30T14:40:36Z
slug: "i-built-an-llm-where-gemini-4-wrote-the-initial-weights-as-code-9"
description: "Discover how synthesizing LLM parameters as procedural code eliminates 97% of binary checkpoint storage while redefining parameter initialization."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

Distributing modern language models has long required passing multi-gigabyte binary blobs between remote registries and local clusters. Whether shipping a 7-billion parameter foundation model or a fine-tuned edge checkpoint, engineering workflows treat neural network weights as dense, opaque floating-point arrays (`.safetensors`, `.bin`, or `.pt`).

The project **Weights-as-Code (WaC)** challenges this pattern. By directing a frontier model (Gemini 4) to generate the structural initialization of a language model not as numerical arrays, but as algorithmic code routines, the author replaced 97% of the raw byte volume typically required to store and initialize model parameters. Instead of storing billions of static IEEE-754 floats on disk, the repository distributes compact Python and C++ generator scripts that construct, project, and calibrate model matrices deterministically at boot time.

The engineering community is paying close attention because this project bridges symbolic programming and empirical deep learning. It proves that weight space contains massive structural redundancy that standard matrix serialization methods fail to exploit.

---

## Architectural Mechanics: How Weights-as-Code Operates

Standard weight initialization schemes rely on crude pseudo-random sampling—such as Kaiming normal or Xavier uniform distributions—followed by hundreds of billions of gradient steps to carve out structural features. Conversely, distributing a fully trained model freezes these matrices into static values.

Weights-as-Code introduces an intermediate layer: parameterizing weight manifolds as executable functions.

```
Traditional Distribution:
[Disk: 4.2 GB .safetensors] ---> [Host RAM] ---> [VRAM Allocation]

Weights-as-Code Workflow:
[Disk: ~120 MB Code/AST] ---> [JIT Expansion / Matrix Kernels] ---> [Instantiated Weights in VRAM]
```

Gemini was tasked with treating the model's weight matrices not as arbitrary floating-point coordinates, but as continuous mathematical manifolds that can be approximated using structural equations, harmonic bases, and compact coefficient matrices.

### 1. Functional Matrix Synthesis

Rather than recording an explicit $4096 \times 4096$ projection matrix for an attention block, the generator model writes a programmatic kernel. The matrix is represented through composed functional primitives:

$$W_{i,j} = \sum_{k=1}^{R} \alpha_k \cdot \phi_k(i, j) + \epsilon(i, j)$$

Where:
* $\phi_k(i, j)$ represents low-frequency geometric patterns (such as Rotary Position Embedding adaptations or orthogonal query-key alignments) computed via closed-form trigonometric or polynomial code.
* $\alpha_k$ is a small vector of floating-point scalars.
* $\epsilon(i, j)$ is a deterministic pseudo-random residual generated via a seed-stable PRNG.

By writing algorithms that synthesize these components directly into GPU memory, the code acts as an extreme, lossy-to-near-lossless procedural compression format.

### 2. Attention and Feed-Forward Layer Construction

In standard Transformer layers, the Query-Key-Value ($W_q, W_k, W_v$) and Feed-Forward Network ($W_{gate}, W_{up}, W_{down}$) projections contain distinct spectral signatures:

* **SVD-Structured Code Generators**: Gemini 4 generated procedural scripts that store only low-rank singular vectors explicitly, while constructing remaining singular values via analytical decay curves (e.g., power-law distributions observed empirically in trained networks).
* **Block-Circulant Approximations**: For projection matrices that exhibited spatial invariance, the model wrote programmatic Toeplitz or circulant operators, reducing parameter complexity from $\mathcal{O}(N^2)$ to $\mathcal{O}(N \log N)$ directly within the initialization script.
* **Deterministic Tie-Breaking**: Sparse outliers are encoded inside compact lookup tables embedded directly within the Python abstract syntax tree (AST), bypassing the need for flat tensor serialization.

---

## Technical Comparison: Distribution Strategies

To understand where procedural weight generation fits into modern deployment stacks, we must evaluate it against conventional binary serialization and post-training compression.

| Evaluation Metric | Standard Binary Checkpoint (`safetensors`) | Quantized Weights (`GGUF` / AWQ 4-bit) | Weights-as-Code (Procedural Generation) |
| :--- | :--- | :--- | :--- |
| **Ease of Use** | **High**: Supported out of the box by Hugging Face, vLLM, and PyTorch. | **High**: Native execution inside llama.cpp, Ollama, and specialized runtimes. | **Moderate**: Requires a deterministic compilation step before inference or training. |
| **Memory on Disk** | **Poor**: 2 bytes per parameter (FP16) or 1 byte (FP8). Gigabytes to tens of gigabytes. | **Good**: 0.5 to 0.6 bytes per parameter (3-bit to 4-bit integer packing). | **Exceptional**: ~97% reduction over FP16 baseline; models store as text/source modules. |
| **Instantiation Latency** | **Fast**: Direct memory-mapped I/O (`mmap`) into RAM/VRAM. | **Fast**: Streamed directly into memory with zero compilation delay. | **Variable**: CPU/GPU compute required to materialize matrices prior to execution. |
| **Fidelity / Loss** | **Lossless**: Preserves original trained parameters exactly. | **Controlled Loss**: Minor perplexity degradation depending on quant bit-depth. | **Bounded Loss**: Depends on functional approximation accuracy; acts as regularized init. |
| **Best Use Case** | Production foundation training and zero-loss enterprise serving. | Edge inference, local desktop models, mobile hardware deployment. | Edge distribution over low-bandwidth links, embedded devices, novel architecture initialization. |

---

## Practical Implementation: Instantiating Models via Code

Below is a simplified architecture demonstrating how a Weights-as-Code pipeline instantiates an attention projection layer at runtime without loading flat binary checkpoints from disk.

### Step 1: Define the Procedural Weight Generator

Instead of downloading a 32MB weight tensor for a single projection layer, the application executes this Gemini-synthesized procedural generator:

```python
import torch
import math

class ProceduralLinear(torch.nn.Module):
    """
    A linear layer whose weights are synthesized procedurally at runtime
    using spectral reconstruction and deterministic harmonic functions.
    """
    def __init__(self, in_features: int, out_features: int, rank: int = 16, seed: int = 42):
        super().__init__()
        self.in_features = in_features
        self.out_features = out_features
        self.rank = rank
        self.seed = seed
        
        # Compact parameter representation: only store spectral scales
        self.spectrum_scale = torch.nn.Parameter(torch.ones(rank))
        self.bias = torch.nn.Parameter(torch.zeros(out_features))
        
        # Materialize weights into memory
        self.weight = torch.nn.Parameter(self._synthesize_weights())

    def _synthesize_weights(self) -> torch.Tensor:
        generator = torch.Generator().manual_seed(self.seed)
        
        # 1. Procedural geometric carrier wave (structural prior)
        i_coords = torch.arange(self.out_features).unsqueeze(1).float()
        j_coords = torch.arange(self.in_features).unsqueeze(0).float()
        
        # Harmonic basis generated via code
        carrier = torch.sin(i_coords / 13.0) * torch.cos(j_coords / 17.0)
        
        # 2. Low-rank factorized structural matrices generated algorithmically
        u_base = torch.randn(self.out_features, self.rank, generator=generator)
        v_base = torch.randn(self.rank, self.in_features, generator=generator)
        
        # Apply QR decomposition to enforce orthogonality
        u_ortho, _ = torch.linalg.qr(u_base)
        v_ortho, _ = torch.linalg.qr(v_base.t())
        v_ortho = v_ortho.t()
        
        # Scaled low-rank projection
        structured_core = (u_ortho @ torch.diag(self.spectrum_scale) @ v_ortho)
        
        # 3. Combine deterministic macro structure with procedural detail
        weight_matrix = (structured_core * 0.7) + (carrier * (1.0 / math.sqrt(self.in_features)) * 0.3)
        return weight_matrix

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return torch.nn.functional.linear(x, self.weight, self.bias)
```

### Step 2: Runtime Bootstrapping

To instantiate a complete module composed of these layers, the client environment executes the build script directly.

```python
def materialize_model():
    print("Synthesizing model architecture and parameters from code...")
    
    # Layer parameters defined purely in code logic
    d_model = 2048
    layer = ProceduralLinear(in_features=d_model, out_features=d_model, rank=32)
    
    dummy_input = torch.randn(8, 128, d_model)
    output = layer(dummy_input)
    
    print(f"Layer successfully materialized.")
    print(f"Output shape: {output.shape}")
    print(f"Allocated memory for weights: {layer.weight.element_size() * layer.weight.nelement() / (1024**2):.2f} MB")

if __name__ == "__main__":
    materialize_model()
```

Executing this code requires zero external checkpoint downloads. The parameters expand directly into system memory with exact numerical reproducibility across any machine that enforces deterministic IEEE-754 floating-point execution.

---

## Limitations and Trade-offs

While achieving a 97% reduction in serialized file size offers immense advantages for storage and delivery, the methodology introduces distinct technical liabilities that make it unsuitable for every workload.

### 1. High Boot-Time Computational Overhead
Traditional model loading is bottlenecked almost entirely by disk read speeds and PCI-Express transfer rates. With `mmap`, a 14 GB model can be initialized across GPUs in seconds. 

In contrast, Weights-as-Code trades network/disk I/O for client-side compute. The target machine must run procedural expansion loops, matrix multiplications, QR factorizations, and trigonometric evaluations to synthesize the weight values. On lower-end host CPUs, boot times can increase from seconds to several minutes before the model can accept its first forward pass.

### 2. Lossy Approximation vs. Exact Convergence
Procedural weight synthesis operates as an aggressive lossy projection. While the Gemini 4 generation step successfully retains architectural coherence and functional language priors, it cannot mirror the exact point-convergence of a model trained over trillions of tokens using AdamW. 

Consequently, models initialized this way require either:
* Rapid subsequent fine-tuning (e.g., via low-rank adapters or brief warm-up phases).
* Acceptance of higher baseline perplexity relative to raw native-precision floating-point equivalents.

### 3. Cross-Platform Determinism Hazards
Floating-point arithmetic is not inherently associative across disparate hardware architectures. A procedural script executed on an x86 host using AVX-512 vector extensions can produce minor rounding divergences compared to the same script run on an ARM-based Apple Silicon chip or an NVIDIA CUDA kernel. 

In deep networks, small floating-point variations in early layers cascade through repeated non-linearities, resulting in non-trivial behavioral deviations in down-stream token generation.

---

## Frequently Asked Questions

### Can Weights-as-Code completely replace traditional fine-tuning?
No. Weights-as-Code acts as an advanced initialization and radical compression framework, not an outright replacement for gradient descent. It provides models with structured mathematical and semantic priors without downloading massive tensor files, but fine-tuning or secondary adaptation remains necessary for task-specific accuracy.

### How does this differ from standard model quantization like GGUF or AWQ?
Quantization formats (like 4-bit GGUF or AWQ) take an existing, fully trained matrix and map blocks of floats into lower-bit integers. Weights-as-Code replaces the storage of the matrix entirely by distributing the *mathematical program* that builds the matrix. This yields significantly higher compression ratios (up to 97%) than quantization can achieve alone.

### Does executing procedural weights require specialized hardware?
No. The procedural generation code is written in standard Python, C++, or CUDA using common mathematical operations like trigonometric functions, pseudorandom number generators, and matrix operations. Any system capable of running standard PyTorch, JAX, or C++ deep learning frameworks can execute the generation routines.

## Related Technical Guides
- [Farewell](/posts/farewell/)
- [PocketBase has moved off GitHub](/posts/pocketbase-has-moved-off-github/)
- [Google Antigravity ACP using "custom-agent" consumes 4x quota per token](/posts/google-antigravity-acp-using-custom-agent-consumes-4x-quota-per-t/)
- [Claude and I found a dwarf planet candidate](/posts/claude-and-i-found-a-dwarf-planet-candidate/)
