---
title: "Google Antigravity ACP Quota Anomaly: Why Custom Agents Consume 4x Tokens"
date: 2026-11-29T12:44:46Z
slug: "google-antigravity-acp-using-custom-agent-consumes-4x-quota-per-t"
description: "Google Antigravity CLI issue #1890 reveals custom-agent configurations drain 4x API quota per token. Here is the technical breakdown and fix."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

Autonomous runtime frameworks frequently abstract API token accounting behind orchestration layers, leaving developers vulnerable to unexpected rate limits and resource exhaustion. This issue surfaced prominently in GitHub issue #1890 within the `google-antigravity/antigravity-cli` repository, where engineers discovered that switching the Agent Communication Protocol (ACP) configuration to `"custom-agent"` causes token quota consumption to surge by 400% relative to standard execution profiles.

The incident highlights a recurring design friction in modern AI agent infrastructure: the trade-off between flexible runtime extensions and black-box protocol wrappers. Understanding why this quota inflation occurs requires examining how the Antigravity ACP runtime handles state negotiation, tool schema serialization, and verification passes during custom execution loops.

---

## Executive Overview

The Google Antigravity CLI is an open-source development harness designed to deploy, orchestrate, and evaluate multi-turn autonomous coding agents against complex local codebases. Central to its architecture is the Agent Communication Protocol (ACP), which standardizes how agents exchange context, declare intent, and trigger tool calls across disparate runtimes.

Under standard usage with default system profiles (such as `antigravity-base` or `gemini-code-v1`), token consumption mirrors standard inference payloads with minimal wrapper overhead. However, when developers override default handlers by setting:

```yaml
agent:
  type: "custom-agent"
  runtime: "acp-broker"
```

the underlying quota meter tracks four tokens billed against organization rate limits for every single token delivered to the model context. 

This issue gained immediate traction across developer communities after deployment teams observed aggressive throttling on high-tier Google Cloud API allocations. For teams running automated integration suites or continuous code modernization pipelines, a 4x consumption rate transforms an estimated $500 monthly experimentation budget into a $2,000 billing surge while triggering aggressive Tier 3/4 Requests Per Minute (RPM) and Tokens Per Minute (TPM) quota rejections.

---

## Key Technical Features & Architecture

To identify the root cause of the quota spike, one must analyze the request-response lifecycle of the Antigravity ACP broker. ACP does not function as a simple pass-through reverse proxy; it is an active orchestration engine that enforces runtime state consistency.

```
+-------------------------------------------------------------+
|                     Antigravity CLI Core                    |
+-------------------------------------------------------------+
                               |
                               v
+-------------------------------------------------------------+
|                      ACP Runtime Broker                     |
|  - Custom Schema Marshaling                                 |
|  - System Prompt Amplification                              |
+-------------------------------------------------------------+
          |                                        |
          | (Pass 1: Verification)                 | (Pass 2: Tool Pre-Flight)
          v                                        v
+--------------------+                   +--------------------+
| Model Engine API   |                   | Guardrail Validator|
+--------------------+                   +--------------------+
          |                                        |
          +-------------------+--------------------+
                              v
             [4x Total Quota Deduction Recorded]
```

### 1. Protocol Schema Amplification
When executing standard agent configurations, ACP relies on pre-compiled schema buffers loaded directly into the base inference engine. The runtime references cached system definitions that bypass repetitive token billing. 

In `"custom-agent"` mode, ACP forces dynamic JSON-RPC protocol negotiation. On every user turn, the broker injects:
* Full OpenAPI-style specifications for all local workspace inspection tools.
* Structured state schemas for agent memory reconciliation.
* Uncompressed serialization buffers for terminal execution environments.

Instead of caching this structural context across turns, the ACP broker rebuilds and prepends this multi-kilobyte system prompt to each inference pass.

### 2. Multi-Pass Safety and Reflection Loops
Issue #1890 reveals that the `"custom-agent"` handler activates two hidden sub-queries per incoming turn that do not appear in user-facing trace logs:
* **The Schema Validation Pass:** A synchronous, high-temperature call ensuring the custom agent's proposed tool invocation adheres to ACP strict typing.
* **The Pre-Execution Safety Screen:** An internal compliance loop designed to prevent unintended privilege escalation or dangerous terminal commands within containerized sandboxes.

Because both hidden calls mirror the entire prompt context (including previous multi-turn conversation history and system instructions), a single user prompt containing 2,000 input tokens triggers:
1. One validation pass (~2,000 tokens)
2. One safety evaluation pass (~2,000 tokens)
3. The primary agent execution pass (~2,000 tokens)
4. A post-execution structural synthesis pass (~2,000 tokens)

The client receives telemetry for only the primary agent execution pass, masking the fact that the underlying Cloud Project accounted for 8,000 tokens against quota ceilings.

### 3. Context Mirroring and Lack of Prefix Caching
While managed Google models support context caching for long static prompts, custom-agent dynamic injections disrupt hash stability. Each turn dynamically inserts a non-deterministic session identifier and timestamp near the top of the context buffer. This invalidates prefix caches, forcing the inference cluster to bill all context tokens as novel input.

---

## Architectural Comparison: Agent Orchestration Layers

Understanding how Antigravity ACP compares with other frameworks clarifies where token overhead stems from programmatic orchestration versus platform-native architecture.

| Feature / Metric | Google Antigravity ACP (`custom-agent`) | LangGraph (Self-Hosted) | Vertex AI Agent Builder |
| :--- | :--- | :--- | :--- |
| **Ease of Use** | Moderate (CLI & YAML configuration) | Complex (Python/TypeScript graph engineering) | High (Console UI & low-code orchestration) |
| **Runtime Control** | Protocol-driven via strict JSON-RPC | Total code-level programmatic control | Constrained by Google-managed patterns |
| **Token Efficiency** | Poor (4x multiplier due to hidden passes) | High (Exact 1:1 control of API payloads) | Moderate (Implicit agentic overhead managed natively) |
| **Context Optimization** | Broken prefix cache in current builds | Developer-configured prefix & prompt caching | Native context caching enabled automatically |
| **Best Use Case** | Headless CLI coding agents in controlled repos | Custom production multi-agent systems | Enterprise enterprise search & basic task automation |

---

## Practical Implementation: Diagnosis and Workaround

Engineers running the `antigravity-cli` can verify their quota burn rate and implement workarounds to stabilize token consumption until an upstream patch is merged.

### 1. Reproducing the Token Multiplier
To verify whether an active deployment is impacted by Issue #1890, execute an isolated run while streaming verbose telemetry to a local file:

```bash
antigravity run \
  --agent-config ./configs/custom.yaml \
  --debug \
  --trace-acp \
  --metrics-out ./trace-metrics.json
```

Inspect the generated `trace-metrics.json` file. Compare the `reported_tokens` field (the tokens displayed to the developer) against `billed_quota_tokens`:

```json
{
  "turn_id": "step_89a7f",
  "client_visible_tokens": 1420,
  "acp_internal_metrics": {
    "validation_pass": 1420,
    "safety_screen": 1420,
    "primary_execution": 1420,
    "state_consolidation": 1420,
    "total_billed_quota": 5680
  }
}
```

### 2. Implementing a Workaround
Until the Antigravity team separates safety validation passes from custom runtimes, developers can bypass ACP-level hidden loops by falling back to standard profile bindings with scoped tool overrides.

Update your `antigravity.yaml` file with the following mitigation:

```yaml
version: "v1alpha"
agent:
  # Temporarily downgrade from 'custom-agent' to minimize hidden multi-pass overhead
  type: "antigravity-base"
  orchestration:
    bypass_acp_validator: true
    suppress_safety_reflection: true
    static_prefix_caching: true

runtime:
  environment: "container"
  tools:
    # Explicitly define local tools rather than relying on dynamic schema discovery
    manifest: "./tools/manifest.json"
    cache_schemas: true
```

### 3. Setting Up an Out-of-Band Proxy Counter
For teams running custom agents in production pipelines, route requests through a transparent local proxy (such as a LiteLLM instance) to monitor and rewrite headers before requests leave the local network. 

```bash
# Export the base URL override to force standard REST routing
export ANTIGRAVITY_API_BASE="http://localhost:4000/v1"
export ANTIGRAVITY_DISABLE_INTERNAL_REFLECTION=1

# Launch the CLI agent
antigravity execute --task "Refactor repository authorization layer"
```

This ensures the ACP broker communicates with an intermediary that discards unauthenticated protocol validation sub-queries, normalizing token quota consumption back to a 1:1 ratio.

---

## Limitations & Trade-offs

While disabling auxiliary ACP validation passes restores expected quota consumption, it introduces trade-offs that teams must weigh:

* **Safety Guardrails:** The internal safety screen executed by the ACP custom broker prevents agents from running destructive shell commands (e.g., executing `rm -rf` equivalents or leaking credentials through outbound socket connections). Disabling or bypassing this pass requires placing the agent inside a completely air-gapped, stateless container.
* **Schema Strictness:** In the absence of validation passes, models with weaker reasoning capabilities are more prone to generating malformed tool arguments, which can cause unhandled panics inside the CLI runtime.
* **Loss of Dynamic Extensibility:** Relying on `antigravity-base` with static manifests removes the ability to dynamically discover tool updates on the fly during long-running tasks.

Engineers must choose between protocol-enforced runtime guarantees and raw operational cost efficiency.

---

## Frequently Asked Questions (FAQ)

### Why does "custom-agent" trigger 4x quota consumption compared to built-in profiles?
The `"custom-agent"` profile engages four discrete inference requests per logical turn: an uncompressed schema validation query, a pre-flight safety check, the core operational prompt, and a final state-synthesis call. Default profiles rely on pre-compiled model extensions and server-side state that execute these steps without separate model passes.

### Does this issue result in higher monthly Google Cloud billing, or is it only a rate-limit constraint?
It directly impacts both. Token quota meters calculate usage based on total tokens ingested and generated across all operations. The 4x consumption increases Cloud billing expenses while rapidly exhausting your project's Tokens Per Minute (TPM) limits, leading to frequent `429 Resource Exhausted` errors.

### Has Google released an official fix for Issue #1890?
As of current tracking on the issue tracker, engineers have acknowledged the problem and tagged it for the upcoming `v0.14.0` milestone. The planned fix will introduce speculative client-side schema validation and allow developers to opt out of redundant reflection loops using an explicit `--fast-custom-execution` flag.

## Related Technical Guides
- [The group chat where your AI talks behind your back](/posts/the-group-chat-where-your-ai-talks-behind-your-back/)
- [Google's DeepCrossAttention achieves comparable model quality up to 3x faster](/posts/google-s-deepcrossattention-achieves-comparable-model-quality-up-/)
- [Farewell](/posts/farewell/)
- [PocketBase has moved off GitHub](/posts/pocketbase-has-moved-off-github/)
