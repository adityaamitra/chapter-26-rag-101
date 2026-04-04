# Chapter 26: RAG 101 — When to Build a Retrieval Pipeline and When to Skip It

**Design of Agentic Systems with Case Studies**
INFO 7375: Prompt Engineering for Generative AI

---

## Video

Video along with storyboard is present in the video directory of this repository

**Structure:** Explain (Scenes 1–4) → Show (Scenes 5–12) → Try (Scenes 13–15) | 10 minutes

---

## The Master Claim

> Architecture is the leverage point. The model is just what executes the architecture you designed.

**Core claim sentence:** After reading this chapter, a student will understand when retrieval pipelines introduce unnecessary complexity and will be able to decide when to use a large context window instead — avoiding the most common and expensive mistake in knowledge-intensive agentic systems: prematurely building a RAG pipeline.

---

## Repository Structure

```
chapter-26-rag-101/
│
├── README.md
│
├── notebook/
│   └── chapter26_maxpoints.ipynb       ← 37-cell demo notebook (no API key required)
│
├── chapter/
│   └── chapter26_final.pdf             ← 9-page chapter with figures + code blocks
│
├── authors_note/
│   └── authors_note.md                 ← 3-page pedagogical report
│
├── video/
│   └── video_script.md                 ← 15-scene word-for-word production script
│
└── images/
    ├── hero_image.jpg                  ← Adobe Firefly — frozen lake, unused auger
    ├── figure1_tier_selection.png      ← Mermaid Live — Tier Selection flowchart
    ├── figure2_cosine_similarity.png   ← matplotlib — expected vs real geometry
    ├── figure3_diagnostic_space.png    ← matplotlib — recall-accuracy diagnostic space
    ├── figure4_chunk_boundaries.png    ← matplotlib — chunk vs semantic unit boundaries
    ├── figure5_corpus_size.png         ← matplotlib — corpus size decision map
    └── figure6_silent_failure.png      ← matplotlib — three paths through the stack
```

---

## The Notebook

**File:** `notebook/chapter26_maxpoints.ipynb`
**Runtime:** Kaggle (free) | No API key required | ~30 seconds end-to-end

### What It Demonstrates

| Section | Content |
|---|---|
| 00 | Title + master claim |
| 01 | Bloom's Taxonomy learning outcomes (6 levels, Remember → Create) |
| 02–03 | Setup — numpy, sklearn only |
| 04–05 | Corpus — 25 synthetic lab reports with built-in corpus trap |
| 06–07 | Test query + ground truth |
| 08–09 | Tier 1 — full context window, correct answer |
| 10–11 | Tier 3 — RAG pipeline, deliberate failure |
| 12–13 | Side-by-side comparison — same corpus, same query, same model, two outcomes |
| 14–15 | Worst-case failure — `top_k=1`, canonical failure triggered |
| 16–17 | Direct comparison — Tier 1 vs Tier 3 vs ground truth |
| 18–19 | **Human Decision Node 1** — Tier Selection Brief (5 sections, blocks progress) |
| 20 | **THE BREAK** — the one modification that breaks the system |
| 21–22 | Try Exercise — live retrieval with `TRY_TOP_K` and `TRY_CHUNK` parameters |
| 23–24 | Tier 2 — MCP tool functions, semantic drift failure mode |
| 25–26 | **Human Decision Node 2** — Query Formulation Audit |
| 27–28 | Real-world defects — context overflow analysis + live latency measurement |
| 29–30 | Evaluation dataset — retrieval recall vs answer accuracy gap diagnostic |
| 31–32 | MyCaze unit economics — Tier 1 vs Tier 3 cost analysis |
| 33–34 | Publication figures — generates Figures 2–6 from actual evaluation data |
| 35 | Chapter summary |
| 36 | AI Scaffold — tier proposal with mandatory HALT |

### How to Run

**On Kaggle (recommended):**
1. Upload `chapter26_maxpoints.ipynb`
2. No secrets or API keys needed
3. Run All Cells
4. Total runtime: under 30 seconds

**Locally:**
```bash
pip install numpy scikit-learn matplotlib jupyter
jupyter notebook chapter26_maxpoints.ipynb
```

---

## The Three-Tier Ladder

| Tier | Architecture | Use When | Failure Mode |
|---|---|---|---|
| **Tier 1** | Large context window | Corpus fits in window | Context dilution — silent above 70% utilization |
| **Tier 2** | MCP tool functions | Real-time data or lookup queries | Semantic drift — valid query, wrong intent |
| **Tier 3** | Full RAG pipeline | Large unstructured static corpus | Wrong chunk retrieved — HTTP 200, silent |

**The Escalation Trigger:** fires when a hard constraint eliminates a lower tier.
Before the trigger: 30-second arithmetic. After: 45-minute measurement and judgment.

**The ordering is not arbitrary.** Tier 1 produces loud failures (HTTP 413, execution stops). Tier 3 produces silent failures (HTTP 200, wrong answer, no signal). Every time you choose Tier 3 for a problem Tier 1 can solve, you are trading a detectable failure for an undetectable one.

---

## The Corpus Trap

The notebook's 25 synthetic lab reports include three glucose metabolism protocols:

| Document | Date | Speed | Status |
|---|---|---|---|
| GM-2021-001 | March 2021 | 3,200 RPM | Outdated — v1 |
| GM-2022-003 | October 2022 | 4,500 RPM | Outdated — v2 |
| **GM-2023-007** | **June 2023** | **6,200 RPM** | **Current standard — v3** |

Same vocabulary. Different centrifuge speeds. The query asks for the current speed. Tier 1 sees all three simultaneously and reasons about which is current. Tier 3 retrieves whichever chunk scores highest on cosine similarity — which may be an outdated version.

---

## The Break

Change one parameter in Section 7 of the notebook:

```python
TRY_TOP_K = 1    # change from 3 to 1
```

Run the cell. Observe which protocol version is retrieved. Then answer:

> *Was the information needed to answer correctly present in what the system actually saw?*

- **Yes** → Reasoning failure. Chunk arrived, model failed to use it correctly.
- **No** → Retrieval failure. Current protocol never reached the model.

---

## The Human Decision Nodes

**Node 1 — Tier Selection Brief (Sections 18–19)**
Five required sections: Corpus Measurement, Elimination Log, Quality Check, Failure Mode Declaration, and the Decision the Procedure Could Not Make. The notebook refuses to confirm the architecture until all five sections are completed.

**Node 2 — Query Formulation Audit (Sections 25–26)**
Required before deploying any Tier 2 system. Verifies that agent-formulated query terms capture the user's full semantic intent including implicit qualifiers and domain-specific indirect language.

---

## The AI Scaffold

The AI Scaffold (Section 36) proposes tier candidates, flags its own assumptions, and halts:

```
SCAFFOLD HALTED — HUMAN DECISION NODE REQUIRED
Complete the Tier Selection Brief before architecture is finalized.
```

---

## Key Evaluation Finding

At `top_k=3` the notebook produced a **negative gap** (accuracy 0.80 > recall 0.60). Adjacent chunks contained answer keywords even when the primary relevant document was not retrieved — a false-positive success signal only visible through deliberate evaluation.

---

## Three Documented AI Rejections

| # | AI Proposed | Rejected Because | Fix |
|---|---|---|---|
| 1 | Split decision variables across two narrative sections | Students skip the second section — the escalation checks | Single four-step procedure with named Escalation Trigger |
| 2 | Color-code C2 red in Figure 2 | Visual distinction implies retrieval can distinguish them — contradicts the argument | C1 and C2 same color in both panels |
| 3 | Bar chart for recall vs accuracy | Implies metric independence — diagnostic depends on correlation | Scatterplot with diagonal reference line |

---

## MyCaze Unit Economics

| Metric | Tier 3 (RAG) | Tier 1 (Context) |
|---|---|---|
| Build cost | $1,200 (16 hrs) | $150 (2 hrs) |
| Annual maintenance | $3,600 | $0 |
| Wrong answer rate | ~25% | ~2% |
| Annual error cost | $3,750 | $300 |

For a corpus that fits the context window, Tier 3 costs more to build, more to maintain, and produces worse answers.

---

## Causal Chain

The failure follows a fixed six-step sequence:

1. Document divided into fixed-size chunks — design decision before any query is seen
2. Each chunk compressed into embedding vector encoding co-occurrence patterns
3. Cosine similarity selects chunk closest to query vector — vocabulary overlap, not semantic relevance
4. Selected chunk assembled as if it were the complete relevant passage
5. Model generates confident answer from incomplete information
6. HTTP 200 returned

**The failure is complete by Step 3. Steps 4–6 propagate it silently.**
This is not a model failure. It is an architectural failure.

---

## Figure Index

| Figure | Tool | What It Shows |
|---|---|---|
| Hero Image | Adobe Firefly | Frozen lake, unused ice auger |
| Figure 1 | Mermaid Live | Tier Selection Procedure flowchart |
| Figure 2 | matplotlib | Cosine similarity geometry — expected vs actual |
| Figure 3 | matplotlib | Recall-accuracy diagnostic space with four regions |
| Figure 4 | matplotlib | Chunk boundaries vs semantic unit boundaries |
| Figure 5 | matplotlib | Corpus size decision map with 70% guardrail |
| Figure 6 | matplotlib | Three paths through the stack — correct, loud, silent |

---

## Tools Used

| Tool | Purpose |
|---|---|
| Bookie | Chapter prose |
| Eddy the Editor | 3 priority fixes + 6 figure prompts |
| Eddy the Storyboarder | 15-scene video script |
| MyCaze | Unit economics analysis |
| Adobe Firefly | Hero image |
| Mermaid Live | Figure 1 flowchart |
| matplotlib/Python | Figures 2–6 (generated in notebook) |

---

*Chapter 26 — Design of Agentic Systems with Case Studies | INFO 7375: Prompt Engineering for Generative AI*
