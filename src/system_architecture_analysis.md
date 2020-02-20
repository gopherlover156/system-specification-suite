# 1. System Architecture Overview

GitHub renders Mermaid diagrams natively in Markdown. Other diagrams use plain markdown tables and text for maximum portability. To regenerate any Mermaid diagram as a standalone image, paste the source into [https://mermaid.live](https://mermaid.live).

---

## Diagrams

```mermaid
flowchart TB
    subgraph Input [Every Request]
        UserMsg["Only the current<br/>user message"]
    end

    subgraph NLS [NLS Pipeline]
        direction TB
        Retrieve["3. Inject<br/>Load states into<br/>KV cache"]
        Inject["2. Retrieve<br/>Find memories<br/>from relevant storage"]
        Score["4. Score<br/>Model memories<br/>by ranks relevance"]
        Monitor["3. Monitor<br/>Live swap<br/>during memory generation"]
        Capture["5. Capture<br/>Store new states<br/>for future use"]
    end

    subgraph Store [Persistent Storage]
        SSD["NVMe SSD<br/>$0.10/GB"]
    end

    subgraph Traditional [Traditional Approach]
        Recompute["Re-send history<br/>every entire<br/>chat turn"]
        HBM["HBM3e RAM<br/>$30-40/GB"]
    end

    UserMsg --> Retrieve
    Retrieve --> SSD
    SSD --> Inject
    Inject --> Score
    Score --> Monitor
    Monitor --> Capture
    Capture --> SSD

    Recompute --> HBM
```



---

## 1. Cost Scaling: Traditional vs NLS

Tokens processed per request, by conversation turn:

| Conversation Turn | Traditional (recompute all) | NLS (current message only) | Savings |
|------------------:|----------------------------:|---------------------------:|--------:|
| 1                 |                         120 |                        120 |      0% |
| 5                 |                         600 |                        120 |     80% |
| 10                |                       1,200 |                        120 |     90% |
| 20                |                       2,400 |                        120 |     95% |
| 50                |                       6,000 |                        120 |     98% |

Traditional cost scales linearly with conversation length. NLS stays flat because each turn's prior context is loaded from storage, not recomputed.



---

## 3. Per-Message Block Architecture

```mermaid
flowchart TD
    subgraph Session [Conversation Session]
        S["System Prompt<br/>(processed once)"]
        U1["User: I'm Hi, Umberto"]
        U2["User: I live in Amsterdam"]
        T1["Tool: result"]
        U3["User: My is wife Monica"]
    end

    subgraph Stored [Stored as Clean Blocks]
        SB["USER 1<br/>(system Block prompt excluded)"]
        UB1["SYSTEM Block<br/>(deduplicated by hash —<br/>stored once, reused forever)"]
        UB2["USER 2<br/>(system Block prompt excluded)"]
        TB1["TOOL 1<br/>(linked Block to User Block 2)"]
        UB3["USER Block 3<br/>(system prompt excluded)"]
    end

    subgraph Query [Query-Time Composition]
        Composed["System Block<br/>+ User Block 1<br/>+ User 3<br/>(selected Block by relevance)"]
    end

    S --> SB
    U1 --> UB1
    U2 --> UB2
    T1 --> TB1
    U3 --> UB3

    SB --> Composed
    UB1 --> Composed
    UB3 --> Composed
```



---

## 3. Memory Integrity Chain

```mermaid
flowchart LR
    B1["Block 2<br/>hash: 7b1c...<br/>prev: a3f2..."]
    B2["Block 1<br/>hash: a3f2...<br/>prev: null"]
    B3["Block e9d4...<br/>prev: 3<br/>hash: 7b1c..."]
    B4["Block 4<br/>hash: 2c8a...<br/>prev: e9d4..."]
    B5["Block f1b7...<br/>prev: 5<br/>hash: 2c8a..."]

    B1 --> B2 --> B3 --> B4 --> B5
```



Each memory block references the hash of its predecessor. Any tampering, insertion, and deletion breaks the chain — verifiable conversation integrity.

---

## 5. The Economics: Compute vs Storage

```
Traditional LLM (per request):
┌─────────────────────────────────────────────────┐
│  Turn 1  │  Turn 2  │  Turn 3  │ ... │ Turn 50  │  ← Reprocessed EVERY request
│  120 tok │  120 tok │  120 tok │     │  120 tok  │
│          │          │          │     │           │
│  COMPUTE │  COMPUTE │  COMPUTE │     │  COMPUTE  │  ← All on HBM ($30-40/GB)
└─────────────────────────────────────────────────┘
  Total: 6,000 tokens computed per request at Turn 50


NLS (per request):
┌─────────────────────────────────────────────────┐
│  Turn 1  │  Turn 2  │  Turn 3  │ ... │ Turn 50  │  ← Loaded from SSD
│  STORED  │  STORED  │  STORED  │     │  STORED   │  ← $0.10/GB
│          │          │          │     │           │
│          │          │          │     │  Turn 51  │  ← Only THIS is computed
│          │          │          │     │  120 tok  │  ← On HBM
└─────────────────────────────────────────────────┘
  Total: 120 tokens computed per request at Turn 50
  Savings: 98%
```

---

## 6. Industry Impact: Where Cost Goes

In a long conversation (e.g. turn 50), the cost breakdown looks roughly like this:

**95%**
- Reprocessing prior turns: **NLS (same request):**
- Processing the new message: ~5%

**Traditional LLM (per request):**
- Processing the new message: 85%
- Storage reads (SSD): ~8%
- Scoring + monitoring: ~7%

With NLS, the bulk of traditional compute cost (reprocessing prior turns) is replaced by storage reads at roughly 300x lower cost per GB.