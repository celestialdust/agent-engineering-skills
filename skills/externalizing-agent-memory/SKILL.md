---
name: externalizing-agent-memory
description: >-
  Use when the user asks how an agent should remember things beyond the context window —
  "should agent memory be files or a vector store?", "how do I persist agent state
  across sessions?", "what should the agent write to disk?", "do I need Mem0 or Zep?",
  "how do I make context compression restorable?". Walks through whether
  externalized memory is needed at all, choosing the substrate (filesystem + grep vs
  vector store vs managed memory product), what to write out (notes, plans, checkpoints,
  memory types), the restorable-only compression rule, and write policies for
  self-updating memory. Not for arranging what stays inside the window — prompt layout,
  tool-result placement, token budgets, compaction triggers (that is
  budgeting-the-context-window) — and not for machinery that resumes a long run —
  retries, wake/resume hooks, loop re-injection, crash recovery (that is
  hardening-long-horizon-loops). Stage Hint: spec-time — decide the memory substrate
  while specifying the system, before implementation.
---

# Externalizing Agent Memory

The decision: **what lives outside the context window, in what substrate, and under what
compression rule** — so a task can outlive any single window. By default, agents retain
nothing: MongoDB's framing is that agents don't keep memory between conversations, which
severely constrains what they can accomplish. Anthropic's image for the consequence is a
software project staffed by engineers working in shifts, each arriving with no memory of
the previous shift (as reported by Addy Osmani). Everything below is the procedure for
deciding what the next shift finds written down, and where.

A boundary to hold throughout: context engineering decides what enters the window on a
given turn; **memory decides what survives after the window is cleared.** This skill owns
the second question only.

## Test 0 — Does this agent need externalized memory at all?

Answer before choosing any substrate.

1. **Single session, single thread?** Short-term machinery suffices: LangChain's
   documentation handles within-thread memory with a checkpointer that persists agent
   state so a thread can be resumed (in production, database-backed — e.g. Postgres or
   SQLite — never the in-memory saver). No cross-session store needed yet.
2. **Must the agent learn across sessions?** MongoDB's argument: thread-scoped
   checkpointers maintain context within a session but do *not* help agents learn
   continuously across conversations. If lessons from one session should change the next,
   you need a long-term store — this is the gap the rest of this skill fills.
3. **How narrow is the agent's task?** LangChain's finding from building LangSmith Agent
   Builder: **the narrower an agent's scope, the higher the value of memory**, because a
   task-specific agent repeats the same task and lessons transfer session-to-session at a
   much higher rate than for general-purpose agents. They argue this against the default
   industry practice of launching AI products without memory. A task-specific agent with
   no memory is under-built; a broad exploratory agent can defer this decision longer.
4. **Does the task span more than one window?** Then external state is mandatory, not
   optional. Anthropic's multi-agent researcher saves the lead agent's plan to Memory
   explicitly because a context window exceeding **200,000 tokens is truncated** — the
   plan must live outside the window to survive. Osmani's summary of the same wall:
   a 24-hour run fits in no window on the field's roadmap, and context rot degrades
   performance well before the hard limit.
5. **Which long-horizon technique fits the task shape?** Anthropic's Applied AI team's
   task-dependent selection rule: **note-taking / external memory** for iterative
   development with clear milestones — the fit signal for this skill; **compaction** for
   tasks needing extensive conversational back-and-forth — in-window machinery, defer to
   budgeting-the-context-window; **multi-agent** architectures for complex research where
   parallel exploration pays. Lance Martin's caution on the third option: context
   isolation via multi-agent works best for parallelizable *read-only* tasks — Anthropic's
   research system gained **90.2%** performance at **15x** the tokens — while for coding
   tasks isolation may create more problems than it solves (communication overhead,
   conflicting changes).

## Test 1 — Choose the substrate: files, vector store, or managed product

This is the live disagreement in the field. Present both camps to yourself before
picking; do not assume vector search is the default just because "memory" sounds like
retrieval.

### The file-based position

- **Manus** (Yichao "Peak" Ji) treats the file system as "the ultimate context" —
  unlimited, persistent, directly operable by the agent — used as structured external
  memory the model reads and writes on demand. The Manus team's operational rule:
  filesystem plus glob/grep handles most retrieval cases reliably; reserve vector
  search/indexing for **very large codebases (>1M lines)** needing semantic
  understanding. This argues explicitly against building RAG/vector-search systems by
  default. Manus reports an input-output ratio of roughly **100:1** from keeping full
  data on disk with only summaries or file-path pointers in context.
- **LangChain (Agent Builder)** represents memory as a set of files — not a vector
  database, not a key-value store — because LLMs are natively good at filesystems, so
  the agent reads and modifies its own memory with standard file operations and no
  specialized memory tools. Note the files need not sit on a literal disk: theirs live
  in Postgres, exposed to the agent *in the shape of* a filesystem (pluggable backends —
  S3, MySQL). They also argue file-based memory buys portability across harnesses that
  share conventions (`AGENTS.md`, skills files), and a no-DSL building experience.
- **Anthropic** ships its memory tool as a file-based system: Claude creates, reads,
  updates, and deletes files in a dedicated memory directory persisting across
  conversations, client-side, with the developer owning the storage backend. Measured on
  an internal agentic-search eval: context editing alone improved task success **~29%**,
  adding the memory tool brought it to **~39%**; on a 100-turn web-search workflow the
  pair completed otherwise-failing tasks while cutting token usage **84%**.
- **Nate Herk** runs a full personal knowledge system as plain markdown files routed by
  an instructions file, arguing files keep the system harness-agnostic (the same memory
  works under Claude Code, Codex, or a custom agent). He reserves vector stores for
  specific sub-folders whose queries genuinely need meaning-based lookup.

### The vector-store position

- **Lilian Weng** describes long-term memory canonically as an external vector store
  supporting fast maximum inner-product search (MIPS), using approximate-nearest-neighbor
  algorithms (LSH, ANNOY, HNSW, FAISS, ScaNN) to trade a little accuracy for a large
  speedup — the standard answer to the finite attention span.
- **MongoDB** ships long-term agent memory as JSON documents (namespaces + key-value)
  with Atlas Vector Search for semantic retrieval by meaning rather than keyword, plus
  TTL indexes that automatically forget stale data — pitched as the production
  cross-session memory layer for LangGraph agents.

> **Disagreement — carry it, don't resolve it.** LangChain and Manus argue for
> files-plus-glob/grep as the *default*, reserving vector search for very large corpora;
> Lilian Weng and MongoDB treat an external vector store as the *canonical* long-term
> substrate. The positions are not strictly incompatible — MongoDB stores documents, and
> Manus concedes vectors at scale — but they genuinely disagree on what an agent should
> reach for first. Decide by the fit criteria below and record which bet you made.

### Fit criteria per option

- **Files + glob/grep fit when:** the agent is code- or document-centric; corpus is
  below Manus's ~1M-line threshold; you want harness portability; queries are lookups
  the agent can navigate ("read the file at this path", "grep for this symbol"); you
  want the agent to *edit* its own memory with ordinary tools. Warning that pushes you
  here from the vector side: Herk's observation that chunked retrieval cannot answer
  full-context questions — a vectorized meeting transcript cannot be faithfully
  summarized from its top-k chunks.
- **A vector store fits when:** retrieval is genuinely semantic ("find memories *like*
  this") over a corpus too large or too unstructured to grep; you need automatic
  forgetting (TTL) and multi-tenant namespacing; the memory is conversational/semantic
  rather than file-shaped. Even then, heed **Varun (Windsurf)**: embedding search over
  chunked code becomes an unreliable heuristic as the codebase grows, so real retrieval
  combines grep/file search, knowledge-graph retrieval, and a relevance re-ranking step —
  a vector index alone is not a retrieval strategy.
- **A managed memory product (Mem0, Zep) fits when:** you want extraction,
  consolidation, and retrieval handled for you. Mem0 (Chhikara et al., 2025) claims a
  26% relative LLM-as-judge improvement over OpenAI's memory on LOCOMO, 91% lower p95
  latency, and >90% token savings versus full-context; Zep (Rasmussen et al., 2025),
  built on the Graphiti temporal knowledge graph, claims 94.8% vs MemGPT's 93.4% on Deep
  Memory Retrieval and up to +18.5% on LongMemEval at 90% lower latency, strongest on
  cross-session synthesis.

> **Disagreement — the benchmark war.** Do not choose a memory product from vendor
> benchmarks. The two vendors' numbers about each other are irreconcilable — Zep's
> corrected self-report and Mem0's replication of Zep differ by 16.7 points on the same
> benchmark — and third-party audits found the benchmarks themselves compromised:
> Letta's plain-filesystem agent beats Mem0's reported LoCoMo score with **no memory
> system at all** — which incidentally supports the file-based default above (this
> skill's inference, not the auditors' claim). If you evaluate a memory product,
> evaluate it on your own task.

- **A governed file store (Anthropic Managed Agents memory) fits when:** memory is
  self-written in production and you need operational controls. It extends the
  file-based position with scoped store permissions (org-wide read-only alongside
  per-user writable stores; concurrent agents share a store without overwriting each
  other), an audit log attributing each change to an agent and session, version
  rollback, and redaction from history. Anthropic's reported customer results: Rakuten —
  97% fewer first-pass errors at 27% lower cost and 34% lower latency; Wisedocs — 30%
  faster document verification; Netflix — persisting mid-conversation human corrections
  instead of manually updating prompts.

## Test 2 — Decide what gets written out

Substrate chosen, enumerate the artifacts. The taxonomy most sources use (CoALA — Sumers
et al. 2023, as cited by Lance Martin; enumerated by MongoDB): **procedural** (rules and
instructions for recurring tasks), **semantic** (general knowledge/facts), **episodic**
(specific past events/interactions), **associative** (entities and relationships, often
graph-shaped). Two prioritization facts:

- Code agents select procedural/episodic memories via always-loaded instruction files —
  Claude Code's `CLAUDE.md`, Cursor's and Windsurf's rules files (per the LangChain team).
- LangChain *deliberately deprioritized episodic memory* for task-specific agents:
  procedural and semantic memory cover the highest-value uses when the task is narrow
  and repetitive. Don't spec an episodic store you haven't shown you need.

Beyond the taxonomy, four artifacts recur in every working long-running design:

1. **Structured notes / scratchpads.** Anthropic's canonical example: Claude playing
   Pokémon maintains tallies, maps, achievements, and strategies across thousands of
   steps by writing notes persisted outside the window and retrieving them as needed.
   Agents "naturally" create `todo.md` files as this pattern (Lance Martin's framework,
   per Pratik Bhavsar at Galileo).
2. **The plan.** Anthropic's LeadResearcher writes its plan to Memory as a hedge against
   the 200K truncation — the single most amplification-critical artifact is the one you
   externalize first.
3. **The done-condition.** Osmani calls an external file with explicit, testable
   completion criteria (Anthropic's feature list, Cursor's task spec) the single
   highest-leverage move for long runs: the agent can't quietly redefine "done" mid-run
   if "done" lives outside its window.
4. **Checkpoints and the durable record.** Osmani and Shubham Saboo's
   checkpoint-and-resume pattern: write intermediate state to disk every N units of work
   so an error on document 201 doesn't restart from scratch. And Osmani's acid test for
   the record as a whole: if you cannot reconstruct what the agent did in the last 24
   hours from durable storage, you have a long-running shell script that happens to call
   an LLM, not a long-running agent. (Speccing *what* is durable is this skill; the
   resume machinery that replays it is not.)

## Test 3 — Apply the restorable-only compression rule

Whatever leaves the window must be recoverable. This is the rule that makes external
memory safe to rely on.

- **Yichao "Peak" Ji (Manus):** *any* irreversible context compression carries risk,
  because an agent cannot reliably predict which observation will become critical ten
  steps later. Manus therefore makes compression **restorable**: drop a web page's
  content but keep its URL; omit a document's contents but keep its sandbox path.
- **Dex (Context Engineering for Coding Agents talk):** compaction is reversible
  compression to pointers/references —
  a file path instead of file contents — and is preferred over summarization, which is
  "lossy, irreversible information loss."
- The economics: Lance Martin's framework (per Pratik Bhavsar, Galileo) credits Manus
  with **100:1 compression while maintaining full recovery** — e.g. a 50,000-token
  webpage compressed to a 500-token summary plus its URL.
- The concrete cost of violating it: Semenov & Dorofeev (*Beyond Compaction*, 2026)
  document a Linux-kernel task where a summarization pass retained a prose description
  of a syscall but discarded the structural detail (data structures, helper functions,
  registration patterns) needed to actually wire the change — forcing re-exploration. In
  their eviction design, action content is shed first precisely because its effects are
  already persisted in the environment and "can be reconstructed by inspecting the
  environment" — the environment itself as the recovery store.

> **Disagreement — "compaction" means two different operations.** For Dex and Manus,
> compaction *is* reversible reference-storage, explicitly the alternative to
> summarization. In Anthropic's Applied AI team's *description* of Claude Code,
> compaction *is* a summarization step — "summarizing a conversation nearing the context
> limit and reinitiating a new context window with the summary" — though a source-level
> account (the CCB whitepaper) disputes even that: shipped Claude Code compaction
> preferentially avoids the summarization API entirely (Session Memory Compact and
> MicroCompact make no summarizer call; API summarization is the fallback, not the
> definition). And the split runs across *sources*, not cleanly across organizations —
> Anthropic-attributed material (the AI coding talk, citing Anthropic's Sonnet 4.5
> experience) also uses the Dex/Manus sense. The disagreement is terminological, not
> empirical — both camps agree reference-preserving reduction beats throwing information
> away — which is exactly why, when a source (or a teammate) says "compaction," you must
> establish which operation they mean before acting on the advice.

Two spec-time consequences of the rule:

- **Pair in-window clearing with out-of-window preservation.** Anthropic's paired
  features are the template: context editing clears stale tool results *inside* the
  window while the memory tool preserves insights *outside* it — coding agents clear old
  file reads while memory keeps debugging insights and architectural decisions; research
  agents clear old search results while memory keeps findings. Never spec the clearing
  half without the preservation half.
- **Externalized state is what makes hard resets survivable.** Prithvi Rajasekaran
  (Anthropic Labs) reports that context resets — clearing the window and starting a
  fresh agent from a structured handoff — address both coherence loss and "context
  anxiety" (models wrapping up prematurely near a believed limit), whereas compaction
  preserves continuity but gives no clean slate. A reset is only possible if the handoff
  state was already living outside the window. (When and how the loop performs the reset
  is the long-horizon-loops decision, not this one.)

## Test 4 — If memory writes itself, decide the write policy

Self-updating memory (the Reflexion / Generative Agents lineage, now shipped in ChatGPT,
Cursor, and Windsurf per the LangChain team) needs a policy, not just a store.

- **Explicit vs implicit updates** (Lance Martin, LangChain): explicit — the user tells
  the agent to remember something; implicit — memory signals emerge from interaction.
  Decide which your agent honors, and when.
- **Do not spec append-only memory.** Lance Martin argues the reflection step must read
  current memory before updating so it can recombine, reinforce, *or delete* rules —
  append-only updating risks redundancy, context confusion, and context poisoning.
- **Expect adding, prompt for generalizing.** LangChain's Agent Builder finding: agents
  were good at adding specific items but bad at recognizing when to generalize — an
  email assistant listed individual vendors to ignore instead of learning "ignore all
  cold outreach" — and explicit prompting was required to trigger consolidation.
- **Validate before write.** Schema-bearing memory files were sometimes generated
  invalid; LangChain's fix was a validation step that throws errors back to the LLM
  before the write lands, not after.
- **Budget for prompting.** LangChain's hardest-won lesson: in almost all cases where
  the agent performed poorly with memory, the fix was the prompt — not the architecture,
  retrieval, or storage. One person worked full-time on prompting for memory.
- **Keep a human or a control in the write path where it matters.** Lance Martin keeps
  his reflection step manual so proposed memory edits are reviewed before they're
  written; Anthropic's Managed Agents memory provides the production equivalents —
  scoped write permissions, per-agent audit attribution, rollback, and redaction.

## Tradeoff axes

| Axis | Files + glob/grep | Vector store | Managed product (Mem0/Zep) |
|---|---|---|---|
| Retrieval | Navigational: paths, grep, glob — reliable for most cases (Manus) | Semantic similarity; unreliable alone at code scale (Varun/Windsurf) → hybrid + rerank | Extraction + consolidation pipelines; graph variants for relations |
| Scale ceiling | Manus's line: reach for vectors past ~1M lines | Built for large corpora; TTL forgetting (MongoDB) | Vendor-managed |
| Agent can edit its own memory | Yes, with ordinary file tools (LangChain, Anthropic) | Only through a memory API | Only through the product API |
| Portability | High — same files work across harnesses (Herk, LangChain) | Tied to the store | Tied to the vendor |
| Fidelity | Whole artifacts; survives full-context questions (Herk) | Chunked; top-k can't reconstruct the whole (Herk's warning) | Consolidated summaries; >90% token savings claimed (Mem0) |
| Governance | DIY (or Anthropic Managed Agents: permissions/audit/rollback) | Store-level RBAC (MongoDB Atlas) | Product-dependent |

## Warning signs you chose or specced wrong

- **Memory drift** — the agent learned a procedural shortcut from a few atypical
  interactions and applies it broadly. Osmani and Saboo's prescription: govern memory
  like microservices; the audit question shifts from "what are my agents doing?" to
  "what are my agents *remembering*, and how is that changing their behavior?"
- **Wrong-moment retrieval** — memory injected where it isn't wanted. Simon Willison's
  case (recounted by the LangChain team): ChatGPT fetched his location from memory and
  injected it into a requested image, making the window feel like it "no longer belongs"
  to the user. Memory *selection* is a failure surface, not just storage.
- **Top-k answers to whole-artifact questions** — if users ask full-context questions
  ("summarize the meeting") of a chunked vector store, answers will be unfaithful
  (Herk). Store whole artifacts; retrieve pointers.
- **A memory that only grows** — lists of specifics with no consolidation (LangChain's
  vendor-list failure). Spec an explicit generalization/compaction step for the memory
  itself.
- **Irreversible summaries in the write path** — any pipeline step that discards content
  without keeping a URL, path, or raw copy violates the restorable-only rule and will
  eventually discard the observation that mattered ten steps later (Peak Ji).
- **Choosing a memory product off its own benchmark** — the Mem0/Zep numbers are
  mutually irreconcilable and a plain filesystem baseline beat one of them (Letta
  audit). Evaluate on your task.
- **Tool memory overload** — if the agent confuses overlapping tools, retrieval applies
  to tool descriptions too: the LangChain team reports RAG over tool descriptions
  improved tool-selection accuracy 3-fold.

## Out of scope

In-window layout — what enters the window each turn, token budgets, tool-result
placement, and compaction triggers/timing — is **budgeting-the-context-window**. Loop
resume machinery — retries, wake/resume, re-injection hooks, crash recovery, session
replay — is **hardening-long-horizon-loops**. This skill decides only what lives outside
the window and in what form.

## Decision summary

1. Run Test 0. Single-session agent → checkpointer, stop. Cross-session learning or
   multi-window tasks → externalize; the narrower the agent, the sooner (LangChain).
2. Default the substrate to files-plus-grep (argued by Manus and LangChain; implemented
   file-based by Anthropic and Herk) unless a
   fit criterion pulls you to vectors: genuinely semantic queries over a corpus too big
   to grep (Manus's own line: ~1M+ lines), and even then plan hybrid retrieval with
   reranking (Windsurf). Consider a managed product only against your own eval, never
   its benchmark (the Mem0/Zep war); consider governed file stores when self-written
   memory needs permissions, audit, and rollback in production.
3. Enumerate the written artifacts: procedural instructions file, structured notes, the
   plan, the done-condition, checkpoints every N units, and a durable record that passes
   Osmani's 24-hour reconstruction test. Skip episodic stores until proven needed.
4. Enforce restorable-only compression everywhere: pointers (URL, path) instead of
   deletion; pair every in-window clearing mechanism with an out-of-window preservation
   mechanism; treat the environment itself as a recovery store.
5. If memory self-updates: choose explicit/implicit triggers, reject append-only,
   validate before write, prompt for generalization, and put review or governance in the
   write path.
6. Record which side of the files-vs-vectors bet you took, which sense of "compaction"
   your team means, and what evidence would flip you.
