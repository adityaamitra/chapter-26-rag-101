# Chapter 26: RAG 101 — When to Build a Retrieval Pipeline and When to Skip It

**Design of Agentic Systems with Case Studies**  
INFO 7375: Prompt Engineering for Generative AI

---

## The Master Claim

> Architecture is the leverage point. The model is just what executes the architecture you designed.

This chapter demonstrates that the decision to build a RAG pipeline is itself an architectural choice — one with a specific, predictable, and **silent** failure mode. The wrong architecture produces confident wrong answers with HTTP 200, no stack trace, and no error signal. The right architecture requires a single token count calculation.

---

## Repository Structure

```
chapter-26-rag-101/
├── README.md                        ← You are here
├── notebook/
│   └── chapter26_rag101_final.ipynb ← Book-ready demo (no API key required)
├── chapter/
│   └── chapter26_rag101.md          ← Full chapter prose
└── authors_note/
    └── authors_note.md              ← 3-page Author's Note
```

---

## The Demo Notebook

**No API key required.** All retrieval, chunking, and cosine similarity runs live. Model inference uses pre-recorded responses for demo reliability.

### What It Demonstrates

| Section | Content |
|---|---|
| Corpus | 25 synthetic lab reports — three glucose metabolism protocols with identical vocabulary but different centrifuge speeds |
| Tier 1 | Full context window — all 25 docs in one prompt, correct answer, zero infrastructure |
| Tier 3 failure | RAG pipeline — chunking breaks semantic units, cosine similarity returns wrong protocol version, HTTP 200, wrong answer, no error signal |
| Side-by-side | Same corpus, same query, same model — two architectures, two outcomes |
| Worst case | `top_k=1` — single chunk retrieved, canonical failure triggered |
| Tier 2 demo | MCP tool functions — semantic drift failure mode demonstrated |
| Real-world defects | Context overflow analysis + live latency measurement |
| Evaluation dataset | Retrieval recall vs answer accuracy gap diagnostic |
| AI Scaffold | Tier proposal with flagged assumptions — halts for human judgment |
| Human Decision Node | Mandatory stop — five-section Tier Selection Brief must be completed before architecture is finalized |
| Try Exercise | Change `TRY_TOP_K` and `TRY_CHUNK` — live retrieval shows which protocol versions are retrieved |

### How to Run

**On Kaggle (recommended):**
1. Upload `chapter26_rag101_final.ipynb` to Kaggle
2. No secrets or API keys needed
3. Run all cells top to bottom
4. Total runtime: under 30 seconds

**Locally:**
```bash
pip install numpy scikit-learn jupyter
jupyter notebook chapter26_rag101_final.ipynb
```

### The Deliberate Failure

The canonical failure is triggered in Section 6. To reproduce it yourself:

```python
TRY_TOP_K = 1       # Change to 1
TRY_CHUNK = 60      # Keep at 60
```

Run the Try Exercise cell. Observe which protocol version is retrieved. Check whether it matches the current standard (GM-2023-007, 6,200 RPM). Answer the diagnostic question:

> *Was the information needed to answer correctly present in what the system actually saw?*

- **Yes** → Reasoning failure. The right chunk arrived but the model failed to use it.
- **No** → Retrieval failure. The current protocol never reached the model.

---

## The Three-Tier Ladder

| Tier | Architecture | Use When | Failure Mode |
|---|---|---|---|
| **Tier 1** | Large context window | Corpus fits in window | Context dilution (silent above 70% utilization) |
| **Tier 2** | MCP tool functions | Real-time data or lookup queries | Semantic drift (silent — valid query, wrong intent) |
| **Tier 3** | Full RAG pipeline | Large unstructured corpus, static | Wrong chunk retrieved (silent — HTTP 200, wrong answer) |

**The Escalation Trigger:** fires when a hard constraint eliminates a lower tier. Until then — stay simple. Earn your complexity.

**The Tier Selection Procedure:**
1. Token check (30 seconds): `words × 0.75` vs context window → binary fits/doesn't fit
2. Update frequency check: real-time updates eliminate Tier 1 and Tier 3
3. Query type check: lookup queries eliminate Tier 3
4. Latency check: hard budget violations eliminate failing tiers

The procedure tells you where to start. The quality check tells you where to stop. You cannot test your way out of a bad query sample.

---

## The Human Decision Node

The notebook contains a mandatory Human Decision Node in Section 7. It blocks progress until all five sections of the **Tier Selection Brief** are completed:

1. **Corpus Measurement** — token count vs specific model window
2. **Elimination Log** — one sentence per tier, measured constraint or not eliminated
3. **Quality Check** — five queries including synthesis, contradiction, and failure-mode queries
4. **Failure Mode Declaration** — specific mechanism + observable detection signal
5. **The Decision I Made That the Procedure Could Not** — the judgment call requiring human assessment

The notebook will print `STOP — MANDATORY HUMAN DECISION NODE NOT COMPLETE` until all sections are filled in.

---

## The AI Scaffold

The AI Scaffold (Section 11) performs one bounded enumeration task: given corpus parameters, it proposes tier candidates and flags the assumptions embedded in each proposal. It then **halts explicitly**:

```
SCAFFOLD HALTED — HUMAN DECISION NODE REQUIRED
The scaffold has proposed candidates and flagged assumptions.
You must verify each AI assumption and complete the
Tier Selection Brief before architecture is finalized.
```

The scaffold does not finalize the architecture. That decision belongs to the engineer.

---

## Key Evaluation Finding

When the evaluation dataset was run against the Tier 3 pipeline at top_k=3, the notebook produced a **negative gap** (accuracy 0.80 > recall 0.60). This means the system answered some queries correctly even when the primary relevant document was not retrieved — because adjacent chunks contained sufficient keywords. This is a false-positive success signal that only an evaluation dataset can surface. It is exactly the kind of measurement the chapter argues must be built before the pipeline ships.

---

## The Canonical Failure Case

The chapter's opening case: a graduate research team built a RAG pipeline over 180,000 words of lab reports. The corpus fit inside a 200,000-token context window. They never ran the token count calculation. The pipeline produced confident wrong answers — correct vocabulary, wrong experiment — with no error signal. The same query over full context answered correctly. The Tier 1 approach cost $0.03 more per query. The Tier 3 approach cost a weekend of engineering and produced worse answers.

The one calculation that would have prevented it: `180,000 × 0.75 = 135,000 tokens`. Compare to the context window. Done in 30 seconds.

---

## Tools Used

| Tool | Purpose | Output |
|---|---|---|
| Bookie the Bookmaker | Chapter prose generation | Full chapter draft |
| Eddy the Editor | Pedagogical audit and revision | 3 priority fixes, 6 figure prompts |
| Eddy the Storyboarder | Video storyboard | 15-scene CapCut production guide |
| Figure Architect (via Eddy) | Figure prompt generation | Hero Image + 6 publication-quality figure prompts |

---

## Human Decision Nodes (Documented)

Three AI outputs were rejected during production:

1. **Bookie's narrative structure** — proposed splitting the four decision variables across two sections. Rejected because students would treat the second section as supplementary and skip the update frequency, query type, and latency checks. Restructured into a single four-step procedure with a named Escalation Trigger.

2. **Figure 2 color coding** — Eddy's default figure design would have color-coded the wrong chunk (C2) in red. Rejected because visual distinction implies the retrieval system can tell them apart — which contradicts the figure's argument. C1 and C2 must be visually identical except for angle.

3. **Figure 3 chart type** — bar chart was the natural default for recall vs accuracy. Rejected because a bar chart implies the two metrics are independent. A scatterplot with a diagonal reference line makes the correlation — and the gap — the primary visual argument.

---

## Video

[Link to be added after recording]

**Video structure (10 minutes):**
- **Explain (Scenes 1–4):** The graduate student failure, what RAG actually solves, the three-tier ladder, why chunking breaks semantic context
- **Show (Scenes 5–12):** The Tier Selection Procedure step by step, the notebook demo, the Human Decision Node on camera, failure mode routing
- **Try (Scenes 13–15):** Change `TRY_TOP_K = 1`, observe which protocol version is retrieved, answer the diagnostic question

---

## Author

INFO 7375: Prompt Engineering for Generative AI  
Chapter 26 — Design of Agentic Systems with Case Studies
