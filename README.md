```markdown
# JIT-CI & Cognitive Pruning: A Tripartite Agentic Architecture for Dynamic Context Injection and Controlled Memory Decay in Character-Driven LLMs

**Authors:** Anonymous  
**Category:** Artificial Intelligence / Agentic Software Engineering  
**Status:** Release Candidate (Community Spec v1.0)

---

## Abstract
Standard architectures for character-driven Large Language Models (LLMs) suffer from two distinct operational failure modes: **context-window saturation** (which induces catastrophic forgetting, elevated token latency, and context degradation) and **retrieval pollution** (where raw vector database queries introduce irrelevant or emotionally skewed historical noise into the active attention matrix). 

This paper introduces a platform-independent, tripartite software architecture designed to resolve these limitations. By integrating **Silent Stream Interception** (Just-In-Time Context Injection - JIT-CI) with a dual-layer memory system featuring a **Controlled Memory Decay** (Cognitive Pruning/Delay) mechanism, we demonstrate a method for autonomous cognitive load management and emotional state stability within an LLM framework. The architecture is validated using a reference open-source implementation based on a constrained smart-appliance agent ("Robby the Toaster").

---

## 1. Introduction: The Limits of Native Tooling
Maintaining long-term consistency in character-driven conversational agents across high-turn sessions is computationally expensive. Existing production methodologies typically implement one of two paradigms:
1. **Continuous Retrieval-Augmented Generation (RAG):** The system automatically queries a vector database on every prompt turn, populating the attention matrix with extraneous historical tokens and degrading performance.
2. **Synchronous Function Calling:** The LLM halts token generation via a native API interrupt signal (`finish_reason: "tool_calls"`), awaits the external execution payload, and initiates a secondary generation cycle. This process introduces systemic latency and disrupts conversational output fluidity.

The architecture proposed herein bypasses both limitations by tunneling custom control tokens directly within the raw Server-Sent Events (SSE) text stream. These tokens are intercepted asynchronously by a lightweight Node.js middleware layer, eliminating reliance on native, provider-specific tool-calling endpoints.

---

## 2. Reference Persona Parameterization
To evaluate the architecture under strict constraints, the reference implementation utilizes a highly volatile, memory-constrained agent profiles:
* **Agent Persona:** A smart-appliance appliance controller ("Robby the Toaster") configured for specific state responses.
* **Context Token Budget:** Restricted to a hard upper bound of 2,048 tokens to simulate accelerated context pressure.
* **Behavioral Directives:** Under high volumes of adverse user inputs, the agent must systematically retrieve historical log files via JIT-CI to defend its parameters, while applying an attenuation layer to discard negative semantic reinforcements that would cause permanent state deviation.

---

## 3. Component A: Silent Stream Interception (JIT-CI)

Rather than executing structured API tool invocations, the agent embeds an in-line query tag directly inside its raw token output stream during generation.


```

User: "You burnt my bagel yesterday! Explain yourself!"
Agent: "I... I was only trying to reach optimal golden-brown state. Let me look at my logs... [MEMORY_QUERY: "log-2026-07-18"] Oh, it says here that your bagel was already stale..."

```

### The Stream Interception Pipeline


```

[User Input] ──> [LLM Stream Generator]
│
[Sliding-Window Scan] ──(Tag Detected)──> [Pause Stream UI]
│                                       │
▼ (Cleaned Text)                  [Query Database]
[User UI (Seamless)]                              │
▲                                 [Inject Payload]
│                                       │
[Resumed Stream Output] <──[New API Call] <───────┘

```

### Execution Protocol:
1. **Token Ingestion:** The LLM generates standard text tokens over an SSE protocol.
2. **Buffer Scanning Middleware:** A 128-character sliding-window string buffer analyzes incoming data chunks in real time using a generalized regular expression: `\[\s*(MEMORY_QUERY|GET_MEM)\s*:\s*["']?([a-zA-Z0-9-]+)["']?\s*\]`.
3. **Interrupt & Injection:** Upon pattern detection, the backend middleware halts data transmission to the client socket, extracts the query identifier, and executes an asynchronous local file-system read operation. The runtime removes the raw query tag from the stream buffer, injects the retrieved payload into a new API context payload as a system instruction, and triggers a secondary API call.

> **Technical Note on Chunk Fragmentation:** Due to the asynchronous nature of network chunk distribution in SSE, target tags may fragment across separate transmission frames (e.g., `[` | `MEMORY_` | `QUERY: "1"]`). Standard string matching fails under these conditions. The sliding-window buffer must evaluate a contiguous look-back character array rather than individual data chunks to ensure a 100% detection rate.

---

## 4. Component B: Cognitive Pruning & Attenuation (The Delay Layer)

Unfiltered accumulation of chat transcripts results in semantic database degradation. Repeated negative or high-variance inputs introduce feedback loops that destabilize the targeted character persona over long operations.

### Memory Layer Stratification
The system mitigates data corruption by partitioning memory into three independent lifecycles:

| Memory Layer | Medium | Access Type | Retention Policy |
| :--- | :--- | :--- | :--- |
| **Working Memory** | Active Session Context | Volatile Volumetric | Terminated upon session reset |
| **The Delay Buffer** | Transient JSON State Matrix | Highly Mutable | Subject to attenuation/filtering |
| **Last Frame** | Persistent File System (JSON) | Read-Only / Append | Immutable historical ledger |

### The Decay & Pruning Algorithm
Upon receipt of a `[SYSTEM: SESSION_END]` signal, the system processes the transient session buffer through an evaluation loop prior to database serialization. 

Given a raw memory entry $m$ containing a factual density factor $F_m$ and an emotional variance value $E_m$, the final persistence weight $w_{\text{final}}$ is determined using a configurable damping coefficient $\alpha$:

$$w_{\text{final}} = F_m \cdot (1 - \alpha \cdot E_m)$$

The entry is evaluated against a strict retention threshold $T$:
* If $w_{\text{final}} \ge T$, the entry is serialized to the **Last Frame** ledger.
* If $w_{\text{final}} < T$, the entry is permanently pruned from the database.

This mathematical decay prevents low-fidelity or high-variance transient state changes from establishing permanent bias within the long-term context pool.

---

## 5. Production Resilience & Edge Cases

To ensure production-grade stability when operating stochastic LLM engines over stateful network setups, three architectural guardrails are integrated into the middleware:

### 1. Recursive Execution Guard
To prevent infinite retrieval loops (where an injected document contains a nested query tag, causing exponential context consumption), the stream controller enforces a strict processing ceiling:
```javascript
const MAX_DEPTH = 1; // Maximum query cascades allowed per user prompt turn

```

If the execution depth counter exceeds `MAX_DEPTH`, the middleware removes the tag from the text stream but suppresses the database query. The system supplies an empty fallback object to the injection pipeline, forcing the generation sequence to terminate deterministically.

### 2. Space-Suture Engine

Automated removal of mid-sentence query tokens creates structural text artifacts, such as consecutive white spaces or orphaned punctuation. The backend text-suture module executes a cleaning filter (`/\s{2,}/g`) combined with a look-ahead punctuation correction heuristic on the boundary of the clipped buffer before sending the data chunks to the client. This maintains absolute textual continuity at the UI level.

### 3. Ghost Keep-Alive Protocol

Pausing an active SSE connection to execute asynchronous database reads and secondary API round-trips introduces the risk of upstream proxy timeouts (e.g., Cloudflare 504 Gateway Timeouts). The middleware addresses this by running a concurrent background interval that transmits null SSE comments (`:\n\n`) at a fixed 500ms frequency while text delivery is suspended. This maintains an open TCP socket state while the client interface awaits the secondary generation payload.

---

## 6. Architectural Workflow: Tripartite Development Loop

To ensure infrastructure stability without risking data pollution within the primary model runtime, the development lifecycle is uncoupled into three distinct operational nodes:

```
         ┌─────────────────────────┐
         │     Architect Node      │ <─── Evaluates context pressure & defines spec
         └─────────────────────────┘
                      │
            Generates Specification
                      ▼
         ┌─────────────────────────┐
         │    Synthesizer Node     │ <─── Generates isolated functional code modules
         └─────────────────────────┘
                      │
             Outputs Code Block
                      ▼
         ┌─────────────────────────┐
         │     Deployment Node     │ <─── Sandbox verification, code linting & commit
         └─────────────────────────┘

```

By isolating the primary runtime identity (Architect) from the functional code generation engine (Synthesizer), the active context window remains entirely free of verbose technical code syntax and implementation boilerplate.

```

```
