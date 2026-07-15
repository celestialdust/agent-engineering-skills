---
name: budgeting-the-context-window
description: >-
  Use when the user asks how to lay out or budget what goes *inside* an agent's context window —
  "why is my KV-cache hit rate so low?", "should I put a timestamp in the system prompt?", "can
  I add or remove tools mid-task?", "my agent gets dumber as the conversation grows", "how full
  can I let the context window get?", "how many instructions can one prompt reliably carry?", or
  "how do I stop the agent drifting off-plan on long tasks?" Walks an ordered in-window layout
  procedure — utilization ceiling, cache-stable prefix, append-only history, tool masking over
  removal, plan recitation, instruction-count ceiling — with cost numbers and degradation
  thresholds. Strictly in-window: not for external memory design (scratchpad or plan files on
  disk, compacting old turns out to a persistent store, cross-session memory formats) and not
  for detecting or breaking repeated-action loops on long runs — separate decisions. Stage Hint:
  spec-time — apply while designing the agent's prompt and loop layout, before implementation.
---

# Budgeting the Context Window

The decision: **how to lay out the tokens inside the window** — what sits in the stable
prefix, what may mutate, how full the window is allowed to get, which tools are visible, and
where the plan lives. The governing rule comes from Anthropic's Applied AI team: "good
context engineering means finding the smallest possible set of high-signal tokens that
maximize the likelihood of the desired outcome." The Manus team states the anti-goal as a
slogan: **"More context does not equal more intelligence."**

Why a budget exists at all: the Anthropic team describes a limited **attention budget**
analogous to human working memory — every new token depletes it. The scarcity is
architectural: in a transformer every token attends to every other token, producing n²
pairwise relationships, so as context grows the model's ability to capture those
relationships is stretched thin. The result is a **performance gradient, not a hard cliff**.
The same team warns against the tempting shortcut of waiting for bigger windows: windows of
all sizes "will remain subject to context pollution and relevance concerns for the
foreseeable future."

## Test 0 — Does this decision matter for your system yet?

Pratik Bhavsar (Galileo) gives thresholds for when context-budget work pays off:

- context regularly above **~30,000 tokens** (where distraction sets in),
- tasks needing **more than ~10 tool calls**,
- **above ~1,000 sessions/day** (where the ~10x cached-vs-uncached cost gap becomes material).

Simple single-turn queries don't benefit. Agents almost always cross these lines: Yichao
"Peak" Ji (Manus) reports a typical Manus task runs **~50 tool calls**, the loop appends every
action and observation, and the average **input-to-output token ratio is ~100:1** — prefill
dominates, which is why the layout decisions below are worth real money.

## The decision procedure

Run the steps in order. Each is a spec-time layout choice; each has a test.

### Step 1 — Set the utilization ceiling (the dumb zone)

Decide, before building, how full the window is *allowed* to get — and treat utilization as a
metric, not an accident.

- Dex Horthy (HumanLayer): performance degrades in a **"dumb zone" past roughly 40–60%
  context utilization** — beginners should stay **under 40%**; experienced users can push to
  **60%** on familiar tasks. In his Claude Code example (window ~168K tokens), degraded tool
  calling and reasoning begin past **~40% ≈ ~67K tokens**, and loading too many MCP servers
  puts you "entirely in the dumb zone" from the start. Jeff Huntley, quoted by Dex: "The more
  you use the context window, the worse outcomes you'll get."
- Bhavsar (Galileo): agent performance typically drops after **~30k tokens**, model-dependent.
- A Databricks study (cited by Drew Breunig): correctness began falling around **32k tokens
  for Llama 3.1 405b** — and earlier for smaller models.
- The NoLiMa paper: **Gemini 1.5 Pro, advertised at 2M tokens, fell from ~90% to ~50%
  between 1K and 32K tokens** — advertised windows are marketing numbers, not usable capacity.
- A context-rot study cited by Galileo: **GPT-4o accuracy cratered from 98.1% to 64.1%**
  based solely on how information was presented — presentation, not any hard limit.

**Test:** if your planned prompt + tools + expected history routinely exceeds ~40% of the
window at mid-task, the layout fails before you ship. Enforce the ceiling proactively — Dex's
rule is to act around ~40% utilization, not when you hit limits. (The *mechanics* of shedding
— compaction, offloading, memory files — belong to the sibling skill; this skill owns the
ceiling itself.)

### Step 2 — Stabilize the prefix (design for the KV-cache)

Ji's claim: "the KV-cache hit rate is the single most important metric for a production-stage
AI agent," because it directly drives latency and cost. The economics: on Claude Sonnet,
cached input tokens cost **$0.30/MTok vs $3/MTok uncached — a 10x difference** — and cache
hits drastically cut time-to-first-token. A single-token difference invalidates the cache
from that token onward, so:

1. **Keep the prompt prefix stable.** The canonical mistake is a timestamp — especially one
   precise to the second — at the start of the system prompt: it lets the model report the
   time and kills the hit rate.
2. **Cache the stable prefix, keep a mutable suffix.** System prompt and tool schemas up
   front and frozen; recent observations and current state at the end.
3. **Mark cache breakpoints explicitly** where the provider lacks automatic incremental
   prefix caching — at minimum at the end of the system prompt. Self-hosted setups (e.g.
   vLLM) must enable prefix caching and use session IDs to route requests consistently
   across workers.

**Boundary (Bhavsar, Galileo):** caching is an efficiency lever, not a quality fix — it
"does not resolve context rot or quality degradation … it just makes the problems cheaper and
faster." And whether a cache hit is even behaviorally identical to a miss is disputed — see
Disagreement 1 below before betting correctness on it.

### Step 3 — Make history append-only, and serialize deterministically

- **Never modify prior actions or observations.** Bhavsar names modifying previous context as
  a top anti-pattern: it invalidates the KV-cache from that point forward and multiplies cost.
- **Deterministic serialization.** Many languages and libraries do not guarantee stable JSON
  key ordering, which Ji warns "can silently break the cache."
- **Keep the wrong stuff in.** Ji argues failed actions and their stack traces should be
  *left* in context, not erased — hiding failure removes the evidence the model needs to
  update its beliefs and avoid repeating the mistake; he calls error recovery "one of the
  clearest indicators of true agentic behavior." This default is contested — see
  Disagreement 2.
- **Don't get few-shotted by your own history.** Ji: a context full of uniform
  action-observation pairs creates behavioral ruts — drift, overgeneralization, hallucination
  (his example: mechanically reviewing 20 resumes the same way). The fix is *controlled
  variation*: different serialization templates, alternate phrasing, minor noise in order and
  formatting. "The more uniform the context, the more brittle the agent." Note the tension
  with Step 2: vary phrasing in the mutable suffix, never in the cached prefix.

### Step 4 — Fix the tool surface: mask, don't remove

Decide the visible tool set once per task, and constrain availability by masking rather than
by editing definitions mid-task.

Why tool count is a budget item at all (evidence via Drew Breunig and Galileo):

- The Berkeley Function-Calling Leaderboard (v3) shows **every model performs worse when
  given more than one tool**, and all models occasionally call irrelevant tools even when
  none should be called.
- A GeoEngine benchmark: a quantized **Llama 3.1 8B failed a query with 46 tools — well
  within its 16k window — but succeeded with 19**. The problem was complexity, not length.
- Breunig's mechanism: if you put something in the context, the model has to pay attention
  to it.

Why removal mid-task is the wrong fix (Ji, from Manus trying dynamic tool loading):

1. Tool definitions live near the front of the context, so any change **invalidates the
   KV-cache for every subsequent action and observation**.
2. When earlier turns reference tools no longer defined, the model gets confused — without
   constrained decoding this produces schema violations or hallucinated actions. The Manus
   team's blunt version: "expanding the action space makes agents 'dumber' despite giving
   them more capabilities."

The alternative Manus adopted: a context-aware state machine that **masks token logits during
decoding**, keeping every tool definition in place. Implemented via the response-prefill
mechanism most providers support, in three function-calling modes — **Auto** (may call),
**Required** (must call something), **Specified** (must call from a subset). To make
"Specified" cheap, Manus gives action names **consistent prefixes** — all browser tools start
`browser_`, all shell tools `shell_` — so a whole tool family can be constrained without
stateful logit processors.

**Sizing test:** Manus reports modern models handle **50–100 tools well without a retrieval
layer**; the BeOne AI-agent white paper reports that beyond that, retrieving over tool
*descriptions* (RAG on tools) improved selection roughly **3x**. Under ~100 tools, a fixed,
masked set is the simpler and cache-safer layout.

### Step 5 — Recite the plan into recent attention

For long tasks, decide where the objective lives in the layout: Manus's answer is the *end*.
Over an average task's ~50 tool calls the model drifts off-objective and suffers
"lost-in-the-middle" attention degradation. Manus's fix is **recitation**: continuously
rewriting a `todo.md` whose contents are appended at the end of the context, pushing the
global plan into the model's recent attention span. It uses natural language to bias focus
and requires no architectural changes. Note it composes with Step 3: the recited file is
part of the mutable suffix, not an edit to history.

### Step 6 — Count instructions, not just tokens

Tokens are one budget; *instructions* are a second, tighter one.

- Dex Horthy (citing instruction-following research): frontier LLMs reliably follow only
  **~150–200 instructions across the entire context window**; beyond that, behavior turns
  nondeterministic.
- The arithmetic fills fast: system prompt ~20 + instruction files ~30 + tools/MCP ~40–60 +
  task prompt ~50 ≈ **~160 instructions — leaving nothing for reasoning**. An MCP server's
  twenty tool definitions cost *adherence*, not just tokens.
- When the budget is exceeded, **the model silently skips instructions** — and tends to skip
  the high-leverage ones (asking questions, iterating with the user) buried inside a
  monolith. Dex's original 85-instruction planning prompt alone consumed over half the
  budget.
- The fix: decompose monolithic prompts into **single-purpose prompts under ~40 instructions
  each**, using code (`if` statements, classifiers) for control flow — "don't use prompts for
  control flow when you can use control flow for control flow" — and distribute complexity
  across multiple context windows, each stage seeing only what it needs.

## Tradeoff axes

| Axis | Pay one way | Pay the other |
|---|---|---|
| **Prefix stability vs freshness** | Frozen prefix → 10x cheaper input, fast TTFT (Ji) | Dynamic content up front (timestamps, mutated tools) → every token after the change re-prefilled |
| **Tool breadth vs selection quality** | More tools visible → more capability on paper | Every model degrades past 1 tool (BFCL v3); 46-vs-19 failure within window (GeoEngine); mask or retrieve past ~100 (Manus) |
| **History fidelity vs headroom** | Verbatim append-only history → cache-safe, model sees its own errors (Ji) | Window fills toward the 40–60% dumb zone (Dex); uniform history breeds ruts (Ji) |
| **Recitation vs token spend** | Rewriting the todo each step costs suffix tokens | Skipping it → drift and lost-in-the-middle over ~50 calls (Manus) |
| **Prompt sophistication vs instruction density** | One rich prompt "covers everything" | Past ~150–200 instructions the model silently drops the high-leverage ones (Dex) |

## Where credible sources genuinely disagree

Carry both positions into your decision; do not smooth them.

### Disagreement 1: Is the cache-hit path a pure win, or its own correctness surface?

- **Pure cost/latency lever (Manus):** Ji treats KV-cache hit rate as the single most
  important production metric and maximizing hits as a straight win — the whole of Step 2.
- **Correctness/degradation surface (newer systems evidence):** a vLLM issue on AMD MI355X
  documented **temperature-0 requests returning different tokens on prefix-cache hits vs
  misses**; Thinking Machines' work on defeating nondeterminism in LLM inference shows the
  numeric-invariance condition for cached-vs-uncached attention is structurally hard to
  satisfy; and ServiceNow's bisection-hygiene parity configuration **disables prefix caching
  outright** because "a prefix-cache hit can reuse state computed before a weight update."

Practical consequence: design for cache hits (Step 2 stands on cost grounds), but when
debugging quality regressions, treat the cache-hit path as a distinct code path to rule in or
out — do not assume hit ≡ miss.

### Disagreement 2: Do error traces belong in the window?

- **Keep them in (Manus):** failed actions and stack traces stay; hiding failure removes the
  evidence the model needs to adapt, and error recovery is a hallmark of real agentic
  behavior.
- **They degrade performance (Letta, citing RecoveryBench):** an agent's performance
  *degrades* when previous errors are in-context — an argument against retaining prior
  errors.

The positions are not perfectly symmetric — Manus argues for live error traces so the model
can recover *within the current task*, while RecoveryBench measures degradation from
*carried-over prior* errors — but they give opposite answers to the same layout default:
whether error traces stay in the window. Record which bet you're taking and what evidence
would flip you.

## Warning signs the budget is broken

Drew Breunig's four in-window failure modes (echoed by the LangChain team and Galileo) are
the diagnostic vocabulary:

- **Poisoning** — a hallucination enters the context and gets referenced repeatedly. The
  documented case: a Pokémon-playing Gemini agent whose poisoned "goals" section drove
  nonsensical strategies that took "a very long time to undo" (Gemini 2.5 technical report).
- **Distraction** — the context grows so long the model over-focuses on its own history and
  neglects training. The same Gemini agent, past **100k tokens**, favored repeating actions
  from its history over synthesizing novel plans.
- **Confusion** — superfluous content (typically excess tools) shapes the response; the
  BFCL/GeoEngine evidence in Step 4.
- **Clash** — parts of the context contradict each other. A Microsoft/Salesforce paper found
  sharding prompt information across turns dropped performance an **average 39% across all
  tested models** (o3: 98.1 → 64.1); once an LLM takes a wrong turn it "gets lost and does
  not recover," because the early wrong answers stay in context.

Layout-specific tells:

- **Cache hit rate low or falling** → look for a timestamp in the prefix, non-deterministic
  JSON key ordering, or tool definitions mutating mid-task (Ji's three killers).
- **Schema violations or calls to nonexistent tools** → you removed tools that earlier turns
  still reference; switch to masking (Step 4).
- **The agent repeats actions from its history instead of planning** → distraction; you are
  past the dumb-zone ceiling (Step 1).
- **Mid-task drift off the original objective** → the plan is buried mid-context; add
  recitation (Step 5).
- **The model ignores instructions you know are in the prompt** → count them; past ~150–200
  it skips silently, and it skips the high-leverage ones first (Step 6).
- **Stereotyped, rut-like behavior on batch work** → uniform action-observation history;
  add controlled variation (Step 3).

## Decision summary

1. Check Test 0 — under ~30k tokens, ~10 tool calls, and ~1,000 sessions/day, don't
   over-engineer the layout (Bhavsar).
2. Set the utilization ceiling: plan for **<40% of the window** at mid-task (Dex Horthy);
   remember advertised window ≠ usable window (NoLiMa).
3. Freeze the prefix: system prompt + tool schemas stable, no timestamps, deterministic
   serialization, explicit cache breakpoints — the 10x lever (Ji).
4. History is append-only; errors stay in (record your side of Disagreement 2); vary the
   suffix's phrasing to avoid ruts (Ji).
5. Fix the tool set per task; constrain by logit masking with prefixed tool names, not by
   add/remove — up to ~100 tools needs no retrieval layer (Manus).
6. On long tasks, recite the objective at the end of context (Manus).
7. Keep total instructions under ~150–200 and each prompt under ~40; move control flow into
   code (Dex Horthy).
8. Treat the cache-hit path as a separate code path when debugging quality (Disagreement 1).

## Out of scope

This skill owns only the in-window layout. What lives *outside* the window — file-system
offloading, memory tools, compaction/summarization mechanics — is the
**externalizing-agent-memory** skill; which instructions go in which instruction file (and
how they're scoped per directory or project) is the **scoping-instruction-files** skill.
