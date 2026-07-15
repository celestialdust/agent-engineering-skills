---
name: designing-retrieval-pipelines
description: >-
  Use when the user asks how to design, build, or fix a RAG retrieval pipeline — any "my
  RAG answers are bad", "should I use hybrid search or just embeddings?", "which fusion
  or reranking method?", "do I need a knowledge graph / Graph RAG?", or "how should I
  chunk and index my documents?" question — or when retrieval quality, hallucinations
  from bad context, or messy-document extraction is being scoped. Walks a
  data-quality-first procedure: loaders and extraction before model changes, metadata
  enrichment, hybrid BM25+vector with RRF fusion and cross-encoder reranking defaults,
  query-side optimization, escalation tests for Graph RAG and dynamic
  retrieval, gated on a golden evaluation set. Not for designing the tool/API
  surface an agent calls retrieval through (that is designing-the-tool-surface), and not
  for eval-platform mechanics — harnesses, dashboards, scoring infra (that is
  building-the-eval-platform). Stage Hint: spec-time — apply while specifying the
  pipeline, before implementation.
---

# Designing Retrieval Pipelines

The decision: **what shape the retrieval pipeline takes — where to spend build effort
first, which retrieval core to run, and when to escalate past static retrieval.**

The orienting fact comes from Douwe Kiela (CEO of Contextual AI, credited as a creator of
RAG with his team at Facebook AI Research): in an enterprise deployment the language model is often
only about **20% of the system** — and **a mediocre model with an excellent RAG pipeline
beats an excellent model with a terrible pipeline**. When retrieval quality is bad, the
lever is the pipeline, not the model. Kiela's "context paradox" explains why: putting
information into the right context — which a human specialist does effortlessly — is
exactly what language models still struggle with most, so the retrieval layer that
connects the model to your data is where differentiated value lives. This skill is the
procedure for designing that layer.

One more piece of framing before the procedure. Rajiv Shah (Contextual AI) describes the
production pipeline shape their platform ships: document understanding / extraction →
chunking → a **mixture of retrievers (BM25 plus an embedding model)** → a reranker → a
grounded language model. That skeleton — extract, chunk, hybrid-retrieve, fuse, rerank,
generate — is the default this skill walks you through, stage by stage, in build order.
The final generate stage is a separate decision this skill scopes out; note only that
Contextual argues against general-purpose foundation models as the RAG generator and
trains its own grounded model instead.

## The build order: fix upstream before downstream

The stages below are ordered by dependency, and the sources carry the hard version of
that dependency for the data layer: upstream data defects cannot be compensated
downstream. Shah states it directly — a parsing error that shifts a table, or a
vision-language model hallucinating extra data while reading a chart, "causes downstream
problems you cannot fix later" — and the Graph RAG quality hierarchy (data → graph →
retrieval → response) says the same: a poor foundation cannot be compensated with
downstream improvements. So fix stages 1–2 before tuning stages 3–6. Later stages do
compensate for each other to a degree (reranking cleans up imperfect fusion ordering;
pruning cleans up noisy retrieval) — but nothing downstream repairs bad extraction.

### Stage 1 — Extraction and loading (before any model change)

Shah puts **accurate extraction and parsing of complex documents at the top of the list**
of production RAG challenges, and names the biggest ongoing problems: extraction of
**complex tables and gnarly charts**, **scalability of ingestion**, and **text-to-SQL
over structured data**.

The test for this stage: open the extracted text for your ten ugliest source documents
(multi-column PDFs, scanned tables, charts) and read it. If tables are shifted or chart
values are invented, no retrieval or reranking choice downstream will save you. Fix the
loader first.

A caution against overshooting, from the same company — see Disagreement 2 below: Kiela
names **spending too much time cleaning and scrubbing data** as a common enterprise
mistake; the goal is AI that works on noisy, real-world data at enterprise scale, not a
perfectly scrubbed corpus.

### Stage 2 — Chunking and metadata enrichment

The offline half of a hybrid pipeline chunks sources into passages **with metadata** and
persists that metadata beside the indexes. Metadata is not decoration; it is a
correctness mechanism. Shah's concrete case: when two documents give close, conflicting
values (retrieval passes both to the model), rich **metadata — recency, authoritative
author — at retrieval time** is what mitigates the error. Design the metadata schema at
spec time: at minimum source, date, and authority level, plus whatever fields your
conflict-resolution and filtering queries will need. Enterprise deployments need one more
field designed in now: **document-level entitlements**. Shah's example — HR salary
documents indexed beside customer-support content must not be retrievable by unauthorized
users — so the permissions field belongs in the metadata schema at spec time, not bolted
on after indexing.

LLMs can do the enrichment itself. David Hughes reports that language models do the heavy
lifting of decomposing images into structured components — objects, colors, spatial
relationships — bulk-loaded into a graph database via data frames for multimodal Graph
RAG. By extension the same pattern can enrich text metadata (entities, titles, typed
fields) at ingest time — that extension is this skill's inference, not Hughes's claim.

Do not hand-tune chunking forever: Kiela lists tuning chunking strategies among the
undifferentiated work engineers should be freed from. Pick a reasonable chunking scheme,
measure it (stage 7), and move on.

### Stage 3 — The retrieval core: hybrid BM25 + dense by default

Run **both** lexical and semantic retrieval in parallel. The two methods have
complementary blind spots: BM25 excels at exact keyword matching (codes, IDs,
abbreviations, rare terms) but cannot connect a query to a document that shares no
surface vocabulary; dense vectors capture conceptual meaning across vocabulary gaps but
compress near-identical strings (two different version codes) into the same region of
embedding space. Hybrid retrieval covers both failure modes, and on TREC and MS
MARCO-style benchmark setups consistently outperforms either method alone. Contextual
AI's shipped pipeline uses exactly this mixture — BM25 plus an embedding model — as its
retrieval layer.

Hybrid retrieval also bears on hallucination: empirical work finds hybrid retrievers with
dynamic weighting and RRF fusion significantly reduce hallucination rates, because BM25
anchors results to
documents containing the actual query terms — with the caveat that poorly ordered context
can still cause hallucinations, which is why reranking (stage 5) remains essential.

Mechanics to spec:

- **Dense side:** neural encoders producing vectors of typically 768–1536 dimensions,
  served through an **approximate nearest neighbor** index — HNSW (graph-based, high
  recall, higher memory; tune `ef_search`, `ef_construction`, `M`), IVF (lower memory,
  tune `nprobe`), or IVF-PQ (compressed, lossy, very memory-efficient). These are
  implemented across FAISS, pgvector, Elasticsearch kNN, OpenSearch kNN, and Weaviate.
- **Lexical side:** BM25 combines term-frequency saturation (`k1`), inverse document
  frequency, and document-length normalization (`b`). One property matters for the next
  stage: **BM25 scores are unbounded and non-linear** — a document can score 0.5 or 50 —
  so they are fundamentally incomparable with bounded vector similarities in [0, 1].
- **Infrastructure note:** a complete hybrid system can run inside a single PostgreSQL
  instance — ParadeDB (`pg_search`) for BM25, pgvector for dense, fusion in SQL. You do
  not need a separate search cluster to start.

### Stage 4 — Fusion: RRF as the default

The unbounded-vs-bounded score incomparability is the central problem fusion must solve.
Two families:

- **Reciprocal Rank Fusion (RRF)** sidesteps score normalization entirely by operating
  only on rank positions: `RRF(d) = Σ 1 / (k + rank(d))` across retrievers, with `k`
  conventionally **60**. It is completely scale-independent and is the de facto standard,
  adopted by Weaviate, ParadeDB, OpenSearch, Elasticsearch, and MongoDB Atlas Search.
- **Score-based fusion** normalizes raw scores (min-max, L2) then combines them —
  weighted linear (`alpha * s_bm25 + (1 - alpha) * s_vec`), arithmetic/geometric mean
  (geometric emphasizes retriever agreement), or harmonic mean (penalizes disagreement).
  Amazon OpenSearch ships these as configurable search-pipeline processors.

**Default: RRF.** It is robust, tuning-free beyond the `k` constant, and reliable across
query types. Score-based fusion offers more control but requires careful normalization
and is sensitive to score-distribution drift as the corpus evolves. RRF also extends
cleanly to non-search business signals — popularity, recency — as additional weighted
rankers, each independent and interpretable.

### Stage 5 — Reranking: the stage that sets answer quality

After high-recall hybrid retrieval, a **cross-encoder reranker** scores query-passage
pairs with full attention over both texts — more expensive than bi-encoder similarity but
more accurate. Standard shape: rerank the top **50–200** fused candidates down to the
**5–20** passages handed to the model; those final passages directly determine answer
quality and hallucination rate.

Contextual AI's default configuration is a production instance of the same numbers: the
retriever returns about **100 chunks fast**, then an **instruction-following reranker**
narrows to a default of **~15** high-quality results — and the reranker accepts a prompt
(e.g., "prefer the most recent documents") to steer ranking, which is how metadata from
stage 2 becomes actionable at query time.

### Stage 6 — Optional: context pruning before generation

Even reranked context carries two costs, named by Chirkova, Formal, Nikoulina & Clinchant
(Naver Labs Europe) in the *Provence* paper (ICLR 2025): **computational overhead from
long contexts**, and **propagation of irrelevant retrieved information into generated
responses**. Their fix keeps the fetch-then-generate shape and cleans the fetched context
in between: **context pruning** — reformulated as sequence labeling (keep-or-drop per
unit), **unified with reranking in a single model**, trained on diverse data for
cross-domain robustness. Reported result: negligible-to-no performance drop across
domains and settings, at almost no cost in a standard RAG pipeline. Spec this stage when
context length is a cost/latency problem or when irrelevant passages measurably leak into
answers.

### Stage 7 — Query-side optimization: a ladder, not a switch

Optimal retrieval behavior is query-dependent. Escalate through three rungs, cheapest
first:

1. **Hard-coded routing rules** — e.g., error-code-shaped queries go BM25-heavy.
2. **Per-query strategy selection** — compute query specificity from TF-IDF statistics to
   shift fusion weight toward BM25 for keyword-rich queries, or train a classifier
   (BERT-based meta-models are used in production) to pick the retrieval mode per query.
3. **Agentic / dynamic retrieval** — Anthropic's characterization of the baseline:
   traditional RAG "fetch[es] some set of chunks that are most similar to an input query"
   — static retrieval. Their alternative for open-ended tasks is **dynamic multi-step
   search that adapts to new findings as it searches**, revising queries as evidence
   accumulates. Contextual AI's research direction points the same way: Nina Lopatina
   describes moving away from static RAG pipelines toward fully dynamic flows with model
   routers that decide which tools to use, how many times to retrieve, and how to alter
   retrieval config — "deep research for RAG" (roadmap — not yet shipped in their
   product).

Rung 3 is a genuine architecture change, not a tuning knob — see Disagreement 1 before
committing to it.

### Stage 8 — Gate every change on a fixed evaluation set

No stage change ships without measurement against a fixed test set, at two altitudes:

- **Retrieval-level:** Recall@k, MRR, NDCG. For debugging individual rankings,
  OpenSearch's hybrid explain API and Elasticsearch's explain API expose score
  decomposition.
- **End-to-end:** exact match / F1 on QA pairs, human judgments of helpfulness and
  hallucination, and business KPIs (ticket deflection, time-to-resolution,
  satisfaction).

Set expectations with Kiela's numbers: 100% accuracy is impossible, **~90–95% is
achievable**, and enterprises care most about how you handle the missing **5–10%** —
through observability, careful evaluation, audit trails, attribution (which document an
answer came from), and claim-checking post-processing. Contextual AI operationalizes
claim-checking as a groundedness check: each answer decomposed into claims, each claim
verified sentence-by-sentence against retrieved context, unsupported claims flagged.

Highest-leverage knobs when the gate surfaces failures: **chunk size and overlap, the
BM25-to-vector fusion weight, ANN index parameters (latency vs. recall), and reranker
quality** (the hybrid-search note owner's prioritized list).

Who turns which knobs (Shah): non-technical users can safely tweak the system prompt, but
advanced knobs — **top-K retrieval and query reformulation** — require a developer doing
error analysis to hill-climb from **~80% to ~90%** accuracy. Budget that developer time;
the gate is useless if nobody works the failures it surfaces.

## Escalation test: do you need Graph RAG?

Flat chunk retrieval — even hybrid — optimizes for content similarity. It misses explicit
entity relationships, loses connections between distant but related information at
chunking time, and cannot do multi-hop reasoning across connected entities. Graph RAG
answers this by retrieving over a knowledge graph of `Subject → Predicate → Object`
triplets extracted by LLMs under a domain ontology.

Apply the fit test before paying for it:

- **Entity-heavy, structured data** (retail, financial, CRM-like corpora) where answers
  depend on relationship chains → strong Graph RAG candidate.
- **Simple semantic similarity suffices** → stay with the hybrid pipeline above.
- **Both matter** → hybrid design: keep the vector/BM25 pipeline and add the graph beside
  it.

Nate Herk draws the same boundary from the personal-knowledge side and adds two useful
correctives: a linked wiki is not a knowledge graph — backlinks carry no relation type
("see also" is not "*is endorsed by*") — and **"if you don't need those relationship
chains, you probably don't need a knowledge graph."** He also relocates the bottleneck:
graph software is typically good at building the graph; the hard problem is feeding it
enough data. His position cuts the other way too: for **single-fact lookups a graph can
be more lightweight than a wiki**, because a wiki agent must read a whole page to extract
one fact.

Cost side of the trade: Graph RAG is **compute-heavy** (latency vs. context-quality
trade-off; GPU-accelerated traversal via CuGraph exists for graphs at millions-to-billions
of nodes), multi-hop traversal buys richer context at higher latency so production
requires finding an optimal depth rather than maximizing it, and the dominant build cost
is the **ontology and extraction quality**. The note owner who built one quantifies it:
**80% of development time goes to getting the ontology and triplet extraction right** —
an instance of the 80/20 rule, where 20% of the time builds 80% of the functionality and
the rest goes to production-quality performance. The proven mitigation lever is
extraction-model quality: the owner measured **baseline Llama 3.3 at 71% accuracy,
rising to 87% with LoRA fine-tuning for triplet extraction**. David Hughes independently
holds that production-quality automatic knowledge-graph construction depends mainly on
the ontology piece, with better ontology-understanding agents still needed. Spec Graph
RAG only when the fit test passes; it is an escalation, not a default.

## Deployment variant: on-device retrieval

If the constraint set is latency, privacy, or per-query cost, an MLOps Community seminar
talk makes the case for relocating the whole loop to the edge.
Cloud RAG's four bottlenecks, per that talk: **latency (500ms–2s per round trip)**,
privacy (sensitive data over the network), cost (token and retrieval fees), and
personalization-at-scale limits. The on-device mirror: a local vector index, an embedded
encoder (MiniLM-class), and an on-device LLM — made viable by **quantized 3B–7B models**
plus hardware acceleration (ANE/NPU, WebGPU). Fit: local copilots, apps with hard data
boundaries, deeply personal search. This changes where components run, not the pipeline
design above.

## Tradeoff axes

| Axis | BM25 only | Dense only | Hybrid + rerank | Graph RAG |
|---|---|---|---|---|
| **Exact-match precision** (codes, IDs) | Strong | Weak — embeddings collapse near-identical strings | Strong (BM25 side anchors) | N/A — different retrieval unit |
| **Conceptual recall** (no shared vocabulary) | Weak | Strong | Strong | Strong for relationship queries only |
| **Multi-hop / relationship queries** | No | No | No | The reason it exists |
| **Build & compute cost** | Low | Medium (embedding + ANN infra) | Medium-high (two indexes + fusion + reranker) | High — compute-heavy; ontology dominates build cost |
| **Hallucination pressure** | — | Higher (unanchored) | Lower — RRF-fused hybrid measurably reduces it, given good reranking | Depends on triplet quality; poor triplets → noisy retrieval |

## Where credible sources genuinely disagree

### Disagreement 1: Static retrieval is the workhorse vs a baseline to move beyond

- **Static-is-core camp:** the MLOps Community seminar framing treats
  fetch-similar-chunks retrieval as RAG's load-bearing mechanism — retrieval is what
  grounds the model ("without retrieval, LLMs are just advanced autocomplete"), and
  Anthropic's own cookbook presents similarity-based RAG (vector store + embeddings) as a
  core capability pattern.
- **Move-beyond camp:** Anthropic's multi-agent research team names that same static
  retrieval as the thing to replace for open-ended tasks — dynamic multi-step search that
  adapts its queries as evidence accumulates. Contextual AI's research roadmap (Lopatina)
  is moving the same direction: model routers deciding retrieval strategy per query.
- **A middle position:** Provence (Naver Labs Europe) keeps the static fetch-then-generate
  shape and fixes its noise problem with post-retrieval pruning instead of replacing the
  architecture.

Both camps agree on what static retrieval does; they disagree on whether it is sufficient
for open-ended, path-dependent tasks. Practical consequence: decide by task shape. A
bounded QA workload over a known corpus is the static camp's home turf — spec stages 1–8
and stop. A research-shaped task whose next query depends on prior findings is the
dynamic camp's evidence base — spec rung 3 of stage 7, and expect agent-level cost.

### Disagreement 2: Data-quality-first vs don't over-scrub

- **Quality-first camp:** Shah (Contextual AI) — extraction errors cannot be fixed
  downstream; parsing is the top challenge. David Hughes independently locates the
  dominant cost of graph construction in ontology and extraction quality. Both imply:
  invest in the data layer before anything else.
- **Don't-over-scrub camp:** Kiela (Contextual AI's own CEO) names **spending too much
  time cleaning and scrubbing data as a common enterprise mistake** — the moat is making
  AI work on your unique, *noisy* data at enterprise scale (millions of documents,
  thousands of concurrent users, potentially 20,000+ use-case scenarios), and his
  speed-over-perfection lesson says ship a barely-functional product to real users and
  hill-climb, rather than perfecting inputs first.

These positions come from the same company and are not fully reconciled. The workable
line between them: fix **systematic extraction defects** (shifted tables, hallucinated
chart values — errors that corrupt every downstream stage) before model or retrieval
changes, but do not hand-scrub corpus noise that the pipeline should be robust to. If a
data-cleaning task doesn't move your stage-8 metrics, Kiela's warning applies to it.

## Warning signs you designed it wrong

- **You're swapping models while retrieval is broken.** The model is ~20% of the system
  (Kiela); a model upgrade cannot compensate for a pipeline that retrieves the wrong
  passages.
- **Pure dense retrieval and users report wrong-version/wrong-code answers.** That is the
  embedding blind spot for near-identical strings; you skipped the BM25 side.
- **Score-based fusion that degraded after the corpus grew.** Score distributions
  drifted; this is the known fragility RRF avoids.
- **Good retrieval metrics, bad answers.** Recall@k is fine but final context is noisy or
  poorly ordered — you are missing the reranking stage (or pruning), the stage that
  directly sets answer quality and hallucination rate.
- **A Graph RAG build with no relationship-chain queries in the eval set.** Herk's rule:
  no relationship chains needed → no knowledge graph needed. You are paying
  compute-heavy retrieval and ontology build cost for queries hybrid search answers.
- **A demo that works for ten users being pitched as the production design.** Kiela:
  pilots are easy, production is hard — the pilot does not scale to millions of documents
  and thousands of users unless designed for production from day one.
- **Endless chunking-strategy tuning with no eval gate.** Kiela lists chunk tuning as
  undifferentiated work; if the golden set can't detect the difference, stop tuning.
- **Two conflicting close values in the corpus and no metadata to arbitrate.** Shah's
  failure case; the fix is stage-2 metadata (recency, authority), not a better model.

## Decision summary

1. Read the extracted text of your worst documents. Extraction defects → fix loaders
   before touching anything else (Shah: unfixable downstream) — but only systematic
   defects; don't over-scrub (Kiela).
2. Chunk with a designed metadata schema (source, recency, authority) — metadata is your
   conflict arbiter and your reranker steering input.
3. Default retrieval core: **BM25 + dense in parallel, fused with RRF (k=60), reranked
   by a cross-encoder from the top 50–200 down to 5–20 passages** (Contextual's shipped
   default: ~100 → ~15).
4. Add context pruning (Provence-style, unified with reranking) if long context cost or
   irrelevant-passage leakage shows up in evals.
5. Query-side: hard-coded routing → per-query weighting/classifier → agentic dynamic
   retrieval, escalating only on evidence, and only to rung 3 for genuinely
   path-dependent tasks (Disagreement 1).
6. Run the Graph RAG fit test; build a graph only for relationship-chain workloads, and
   budget most of the effort for ontology and extraction.
7. Gate every change on the fixed eval set — Recall@k/MRR/NDCG plus end-to-end QA and
   human judgment — and plan for the 5–10% you'll never close with accuracy alone:
   attribution, audit trails, claim-checking (Kiela).

Out of scope: how agents *call* retrieval — tool names, schemas, and result formats —
belongs to designing-the-tool-surface; building the evaluation harness itself — scoring
infra, dashboards, labeling flows — belongs to building-the-eval-platform.
