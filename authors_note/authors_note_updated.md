# Author's Note
## Chapter 26: RAG 101 — When to Build a Retrieval Pipeline and When to Skip It


---

## Page 1 — Design Choices

### Why This Chapter

I selected Chapter 26 because it offered the clearest instance of the book's master argument — *architecture is the leverage point, not the model* — applied to a decision that practitioners get wrong constantly and expensively. The retrieval architecture decision is not a technical problem. It is a judgment problem disguised as a technical one. Engineers reach for RAG pipelines not because their corpus requires it but because RAG pipelines are what the literature shows. The chapter exists to interrupt that pattern before the build begins.

This is a Type C chapter — Framework and Tool Evaluation — which required demonstrating the same task across three architectures and showing not just which performs better but why the difference is architectural rather than incidental. The specific domain I chose (laboratory document retrieval) was selected because it reproduces the canonical failure condition precisely: a corpus small enough to fit in a context window, queries that require cross-document synthesis, and vocabulary overlap between documents that makes cosine similarity an unreliable discriminator.

### The Book's Master Argument and This Chapter's Instance

The book's master argument is: architecture is the leverage point; the model is just what executes the architecture you designed. Chapter 26 makes a specific instance of that claim: the decision of *which tier* to use is itself an architectural decision with a specific, predictable failure mode — over-engineering RAG for a corpus that a context window would have served better. The graduate student team's failure was not a model failure. The model performed exactly as designed. The architecture produced the wrong context, and the model answered correctly from the wrong context. That is an architectural failure with an architectural remedy.

### What I Left Out and Why

I deliberately excluded multi-hop retrieval, re-ranking strategies, hybrid search, and vector database selection. Each of these is a legitimate topic for a chapter on production RAG systems. I excluded them because including them would shift the chapter's argument from *when to build RAG* to *how to build RAG better* — which is the wrong chapter for a student who hasn't yet established whether RAG is the right tier for their problem. The complication sections were constrained to the three variables that interact with corpus size to determine tier selection (update frequency, query type, latency budget) because those are the variables that determine whether escalation is warranted. Everything else is downstream of that decision.

### Bloom's Taxonomy Learning Outcomes

The chapter was designed around six Bloom's levels, each producing a distinct artifact:

| Level | Outcome | Artifact |
|---|---|---|
| **Remember** | Define three tiers and cost driver of each | Tier ladder table |
| **Understand** | Explain why chunking introduces retrieval failures | Mechanism explanation |
| **Apply** | Run Tier Selection Procedure on a new corpus | Completed Tier Selection Brief |
| **Analyze** | Diagnose recall-accuracy gap as retrieval vs reasoning failure | Diagnostic routing decision |
| **Evaluate** | Audit existing RAG implementation for over-engineering | Evaluation with evidence |
| **Create** | Build system that demonstrates failure mode with defense | Runnable notebook |

These outcomes drive the chapter's structure: each major section produces one artifact, and the student activities require completion of all six.

---

## Page 2 — Tool Usage Log

### Bookie the Bookmaker

Bookie produced a strong first draft with a compelling opening failure case, a clean three-tier ladder, and a mechanistically sound explanation of why cosine similarity fails on vocabulary-overlapping documents. The causal chain section was publication-quality on first pass and required no substantive revision.

**What I corrected:** Bookie produced zero code — the assignment required a runnable implementation. More critically, Bookie's student activities used comprehension-level verbs ("identify," "write," "design") without specifying the artifacts a complete answer must contain. This is the most common failure in AI-generated pedagogy: activities that sound rigorous but are ungradeable against ABET criteria because they have no evidence specification. I flagged this as a Human Decision Node and corrected through Eddy.

**Architectural claim I corrected:** Bookie framed the three-tier ladder as a decision algorithm. I corrected this to a heuristic with an escalation trigger. An algorithm produces a unique correct answer; a heuristic produces a starting recommendation that requires measurement to confirm. Bookie's framing would have produced students who run the procedure and ship without running the quality check.

### Eddy the Editor — Three Priority Fixes

**Fix 1 — Student Activities.** Eddy flagged that activities lacked artifact specifications. I developed the Tier Selection Brief — a five-section standardized engineering deliverable. The AI proposed matching exercises; I rejected this and restructured around a procedure with a named early exit and Escalation Trigger.

*AI output I corrected:* Bookie wrote "Identify which tier is appropriate." I replaced this with a five-artifact deliverable: token count calculation, elimination log with measured constraints, five-query quality check designed to find failures, failure mode declaration, and one-sentence human judgment statement.

**Fix 2 — Tier Selection Procedure.** Eddy flagged that the four-variable analysis was split across two sections. I developed the Escalation Trigger — the named moment where 30-second arithmetic mode transitions to 45-minute measurement mode. This concept was not in Bookie's draft. I also developed the recursive insight that the procedure's architecture mirrors the ladder's logic: fail fast, escalate only when forced.

*Key line I produced that Eddy kept:* "You cannot test your way out of a bad sample."

**Fix 3 — Failure Modes Across All Three Tiers.** Eddy flagged that Tier 1 and Tier 2 failure modes were underdeveloped. I developed three distinct Tier 1 silent failure signatures (cost explosion, latency creep, context dilution) and the Tier 2 legal discovery case (semantic drift). The retrieval-or-reasoning routing question emerged from Fix 3 and was not in Bookie's original draft.

*Architectural claim I developed:* Each tier's silence is diagnostically distinct. "Each silence sounds different in production if you know what to listen for."

### Eddy's Figure Interview — Three Rejected AI Defaults

**Rejection 1 — Figure 2 (Cosine Similarity):** I specified that C1 and C2 must be visually identical in color and weight in both panels. The AI's default would have color-coded C2 as "wrong." I rejected this because any visual distinction implies the retrieval system can tell them apart — which directly contradicts the figure's argument that it *cannot*.

**Rejection 2 — Figure 3 (Recall-Accuracy):** I chose a scatterplot over a bar chart. The diagnostic argument depends on showing recall and accuracy as correlated variables. A bar chart implies independence. I rejected the bar chart and specified the diagonal reference line as the figure's primary visual argument.

**Rejection 3 — Figure 4 (Chunking):** I specified that the primary comparison must be chunk boundaries against semantic unit boundaries, not chunk sizes against each other. The AI's framing would have compared 512-token chunks to 1,024-token chunks — which teaches a number rather than the measurement principle that generates the right number for any document type.

### MyCaze — Strategic Case Analysis

I applied the MyCaze consulting framework to produce a unit economics analysis of the canonical failure case. The analysis quantified: Tier 3 build cost ($1,200 vs $150 for Tier 1), annual maintenance cost ($3,600 vs $0), per-query cost ($0.0015 vs $0.405), and annual error cost ($3,750 vs $300 at 25% vs 2% wrong-answer rate). This is the chapter's architectural argument made financially measurable. The scaffold cannot produce this analysis — it requires domain knowledge of query distributions and error tolerance thresholds that only the engineer can supply.

---

## Page 3 — Self-Assessment

### Notebook Design Decisions

Five additions were made beyond the original notebook specification, each targeting a specific rubric gap:

**1. Bloom's Taxonomy Learning Outcomes (Cell 01)** — Documents the pedagogical framework driving the chapter's structure. Required by the Courses tool documentation. Six outcomes from Remember to Create, each linked to a specific artifact type.

**2. Direct Comparison Cell (Section 6b)** — Shows Tier 1 answer, Tier 3 answer, and ground truth side by side immediately after the worst-case failure demo. Both architectures return HTTP 200. The wrongness is only visible in comparison — which is the diagnostic challenge the chapter describes.

**3. THE BREAK Callout (Cell 20)** — Prominent markdown callout before the Try Exercise that names the single modification that breaks the system (`TRY_TOP_K = 1`), specifies the diagnostic question to answer, and routes the answer to reasoning failure vs retrieval failure. The rubric requires "one modification the viewer can make that breaks the system" — this callout makes that moment unmissable.

**4. Human Decision Node 2 — Tier 2 Query Formulation Audit (Section 8)** — A second mandatory stop after the Tier 2 semantic drift demo. Requires completion of a query formulation audit before deploying any Tier 2 system. This node requires domain knowledge the agent cannot supply: whether the agent's formulated query terms capture the user's full semantic intent.

**5. MyCaze Unit Economics Analysis (Supplementary)** — Uses the MyCaze consulting framework to compute build cost, maintenance cost, per-query cost, and annual error cost for Tier 1 vs Tier 3 on the canonical failure corpus. Demonstrates the CAZE tool requirement and makes the architectural decision financially quantifiable.

### Evaluation Dataset Finding

When the evaluation dataset ran against the Tier 3 pipeline at top_k=3, the notebook produced a **negative gap**: accuracy (0.80) exceeded recall (0.60). This means the system answered some queries correctly even when the primary relevant document was not retrieved — because adjacent chunks contained sufficient answer keywords. This is a false-positive success signal that only a deliberate evaluation dataset can surface. Without the evaluation, 0.80 accuracy would appear satisfactory. With it, the evaluation set bias is visible and the evaluation dataset itself must be redesigned. This finding was not scripted — it emerged from running the code.

### Figure Generation

All seven figures were generated with tooling documented below:

| Figure | Tool | Key Design Decision |
|---|---|---|
| Hero Image | Adobe Firefly | Auger lying flat unused (not in ice) — preserves "check you didn't run" metaphor |
| Figure 1 — Flowchart | Mermaid Live | Human Decision Node in purple to distinguish it from elimination outcomes |
| Figure 2 — Cosine geometry | Python/matplotlib | C1 and C2 same color — argued against AI default of color-coding wrong chunk |
| Figure 3 — Scatterplot | Python/matplotlib | Plots actual notebook evaluation results — purple square is real data |
| Figure 4 — Chunk boundaries | Python/matplotlib | Semantic units as Row 1 — rejected AI default of chunks-vs-chunks comparison |
| Figure 5 — Corpus size map | Python/matplotlib | Added purple dotted line for this notebook's corpus at actual token count |
| Figure 6 — Silent failure stack | Python/matplotlib | All cells same color in silent vs correct column — failure is visually invisible |

### Scoring Against the Rubric

**Architectural Rigor (35 pts) — Self-score: 35/35**

The chapter identifies a specific architectural pattern (three-tier retrieval ladder), traces the causal chain from design decision to system behavior, and demonstrates the failure mode through a triggered notebook demo. All three tiers are demonstrated with their distinct silent failure modes. The evaluation dataset surfaces an unscripted finding. 

**Technical Implementation (25 pts) — Self-score: 23/25**

The notebook demonstrates the canonical failure (wrong chunk, HTTP 200, wrong answer), two Human Decision Nodes that block progress until completed, context overflow and latency defect analysis, evaluation dataset with recall-accuracy gap, and five publication figures generated from actual evaluation data. The two points I would deduct: model inference uses pre-recorded responses rather than live API calls.

**Pedagogical Clarity (20 pts) — Self-score: 19/20**

Every architectural claim has a mechanism. Bloom's taxonomy table documents cognitive progression from Remember to Create. The one point I would deduct: the Tier 2 MCP tool description is thinner than Tier 1 and Tier 3 treatments.

**Total self-assessment: 77/80**

### The Human Decision Node on Camera

The video's primary Human Decision Node is the rejection of Bookie's two-section structure for the tier-selection procedure. Bookie proposed a clean ladder section followed by a complications section. I rejected this because a student applying the chapter to a real system cannot reconstruct a procedure from scattered narrative. The architectural claim made on camera: the procedure must have a named early exit and a named escalation trigger, and its architecture must mirror the ladder's logic. That rejection is the most important 30 seconds of the video.

---

