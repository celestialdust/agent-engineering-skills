---
name: structuring-agent-delegation
description: >-
  Use when the user asks how to work with coding agents effectively — "should I
  delegate this to an agent?", "how should I structure or size this task for an
  agent?", "how many agents should I run in parallel?", "how do I set up
  subagents/worktrees for parallel agent work?", "how do I review or trust agent
  output?", "my agent keeps looping / its PRs get abandoned" — or when designing their
  own delegation workflow. Walks through what to delegate vs keep, task shaping and
  sizing, parallelism caps, on-distribution stack choice, staged review, and validating
  agent output as the last quality line. Not for deciding whether the product being
  built should run as a single agent or a multi-agent system (that is
  deciding-single-vs-multi-agent — this is the engineer's own delegation workflow, not
  the product's runtime architecture), and not for whether to build an agent, workflow,
  or plain code at all (that is choosing-agent-architecture). Stage Hint:
  implement-time — apply while executing the build with agents.
---

# Structuring Agent Delegation

The decision: **which work you hand to coding agents, in what shape, at what fan-out,
with what stack underneath, and who checks it.** Addy Osmani ("The Code Agent
Orchestra") frames the shift as moving from **conductor** — one agent, real-time
synchronous guidance in a conversation thread — to **orchestrator**: multiple agents
running asynchronously, each with its own context window, file scope, and area of
responsibility, where "the codebase becomes your canvas, not a conversation thread." He
locates this on Steve Yegge's eight levels of AI-assisted coding: most developers are
stuck at Level 3–4, and the orchestration tier starting at Level 6 "requires a
fundamentally different set of skills than what got you to Level 5."

The constraint that shapes every step below is Osmani's verification diagnosis: agents
produce impressive output at incredible speed, but **knowing whether it is correct is
now the hard part**. Passing tests don't guarantee catching regressions, agents write
tests that miss the cases that matter, and with an army of agents small mistakes
compound faster than you can catch them. Delegation structure exists to keep the
verification bill payable.

Work the tests in order. Each one gates the next.

## Test 1 — Does this task belong with an agent at all?

Osmani's dividing line: **delegate the tasks, not the judgment.** Agents excel at
anything with a **tight evaluation function** — boilerplate, migrations, test
scaffolding. Keep for yourself: architecture and API design, deciding what NOT to
build, and reviewing with full system context — because agents cargo-cult bad
enterprise patterns and only ever have a *local* view.

Three refinements:

- **The script test (affaan-m, long-form Claude Code guide):** if a script can do the
  task, use a script. An agent is not the floor of automation; deterministic code is.
- **The closed-loop test (an anonymous CEO's ten-stage throughput account):** the one
  thing that reliably lifts agent quality is a **closed loop** — an environment where
  the agent can write, run, inspect, and debug. His prediction: anything an AI can get
  end-to-end feedback on in a closed loop eventually becomes an easy task. A task with
  no runnable feedback signal is a poor delegation candidate.
- **The size prior (Osmani's agentic-code-review write-up):** research on **33,707
  agent PRs** found agents excel at small, well-defined changes — **28% merge almost
  instantly** — but **abandon sprawling changes after feedback**. Delegate small and
  well-defined; split or keep the sprawling.

Before reaching for heavier machinery, check menhguin's "Agent Abstractions Tierlist"
(via affaan-m's guide): Tier 1 — subagents (roughly *half as useful* as full
multi-agent but with far less complexity), **metaprompting** (spend 3 minutes prompting
to save a 20-minute task), and simply **asking the user more upfront** — should be
mastered before Tier 2 (long-running agents, parallel multi-agent, role-based
multi-agent, computer use), which he rates high-skill-floor and, for parallel
multi-agent, *very high variance*. Graduate only with a genuine need.

## Test 2 — Shape the task before dispatching

**The spec is the leverage.** Osmani: when orchestrating agents in
parallel, vague requirements **multiply errors across the whole fleet**, while a
precise spec — clear architecture, integration boundaries, edge cases, invariants —
multiplies into precise implementations everywhere. Strong engineers get *more*
leverage from agents, not less.

### Find your unknowns first

Thariq Shihipar (Anthropic, Claude Code team) supplies the pre-dispatch discipline: your
plan and prompt are a **map**; the codebase and its constraints are the **territory**;
every divergence is an unknown — "a decision point that I haven't specified" — which
the agent resolves alone, silently. His claim about the newest model class — the first,
he says, where he *had* to enumerate his unknowns: throughput is "bottlenecked by my
ability to match the map and the territory — to find my unknowns."
The techniques that transfer directly to delegation:

- **Blind-spot pass** — before dispatching into unfamiliar territory, have the agent
  scan it and report the unknown unknowns that would change your prompt.
- **References beat written specs** — "one of the best ways to give Claude a map is to
  give it another map": code in another system or language that represents what you
  want, or an HTML mock-up as the map for a React component.
- **Implementation notes** — ask the agent to log every unknown it hits mid-run, so you
  can see where the deviations happened.
- **Quizzes** — have the agent quiz you on what happened, so you can represent the work
  in a PR. Staying in the loop, he says, is one of the most important parts.

### Cut vertical, size small

One wave-parallel autonomous-coding pipeline design carries concrete shaping rules worth
stealing even for by-hand delegation:

- **Vertical tracer-bullet slices, not layers.** Models left alone plan horizontally —
  all DB, then all API, then all UI — a plan that doesn't work end-to-end until the
  last slice, with nothing to debug from in between. Each slice should be independently
  demoable, cross at least two layers, and end at an *observable* checkpoint.
- **Sizing table:** XS = 1 file, up to M = 3–5 files (one feature slice). L gets broken
  down; XL ("8+ files") always is. Agents perform best on S and M, and a task title
  containing "and" is a sign it's two tasks. Slice diffs cap at ≤400 LOC — a slice that
  can't fit was mis-sliced.
- **No placeholders.** `TBD`, "handle edge cases," "similar to Step N" force the agent
  to invent code that bypasses the spec. Non-trivial steps name the exact file, the
  code that will appear in the diff, and the test.
- **The error cascade** is why shaping is the leveraged stage: a bad line of code is
  one bad line; a bad line in the plan is ~100 bad lines of code; a bad line in the
  research the plan stands on is thousands.

### Dispatch briefs, not history

Jesse Vincent's obra/superpowers (MIT) subagent-driven-development skill supplies the
dispatch discipline, adapted here: a fresh subagent should receive **its task brief,
the interfaces it touches, and the global constraints — nothing else.** It should never
inherit your session's context or history; you construct exactly what it needs, which
also preserves your own context for coordination. His documented anti-pattern: a real
dispatch prompt hit 42k characters, 99% of it pasted prior-task history. Hand bulk
artifacts over as file paths, not pasted text, and have subagents write full reports to
files, returning only status and a summary.

### Keep the standing context human-curated

The one empirical result on context files, from Osmani citing Gloaguen et al. (ETH
Zurich): **LLM-generated `AGENTS.md` files offer no benefit** and can marginally
*reduce* success rates (~3% on average) while **increasing inference costs by over
20%**; developer-written context files provide a modest **~4% improvement**. Agents
should never write `AGENTS.md` directly — the lead approves every line.

## Test 3 — Set the parallelism cap

Every credible source lands on a small number, from different directions:

- **affaan-m: minimum viable parallelization.** He argues explicitly *against* Boris
  Cherny's suggestion of arbitrary fixed terminal counts (e.g. 5 local + 5 upstream):
  add an instance only out of true necessity; in practice he runs **2–4 terminals**.
  His Cascade Method caps active attention at **3–4 tasks** — beyond that, mental
  overhead grows faster than productivity. Newcomers should avoid parallelization
  entirely until comfortable driving one instance.
- **Osmani: WIP limits of 3–5 agents** — don't run more than you can meaningfully
  review — and for Agent Teams a **3–5 teammate sweet spot**: token cost scales
  linearly with team size, and "three focused teammates consistently outperform five
  scattered ones."
- **Osmani's orchestration-tax argument** makes the cap principled: the right number of
  parallel agents is capped at a **low single digit** by the one human's review rate —
  judgment is the serial fraction under Amdahl's Law, and adding agents only deepens
  the queue feeding into it. Note the premise: the cap holds only if you keep reviewing
  the merged code; skipping that is what he calls cognitive surrender.

**Isolation is the precondition for any fan-out.** Osmani's factory-model rule: **one
file, one owner** — never let two agents write the same file. Git worktrees give each
agent its own working directory; when instances touch overlapping code, affaan-m calls
worktrees with a well-defined plan per instance *imperative*. The pipeline
design formalizes this as a disjoint-file guard: same-wave tasks parallelize only if
their declared file ownership is disjoint; on overlap, serialize or merge the tasks.
Jesse Vincent's dispatching-parallel-agents skill (obra/superpowers, MIT) gives the fit
test this section adapts: parallelize only **independent problem domains** — no shared
state, no sequential dependencies, each understandable without the others — and don't
parallelize related failures, exploratory debugging, or anything needing full-system
context. Multiple dispatches in one response run in parallel; his verification step
after they return: read each summary, check for conflicts, run the full suite.

For the mechanism itself, Osmani gives a graduation ladder: **subagents are the
simplest multi-agent pattern and the one to try first** — the parent hand-manages the
dependency graph, with no peer messaging and no shared task list. Agent Teams add the
coordination primitives subagents lack (a shared task list with dependency tracking,
peer-to-peer messaging, file locking). And the tooling scales in three tiers:
in-process subagents/teams in a single terminal; local orchestrators with worktrees,
dashboards, and merge control, best for 3–10 agents on known codebases; and cloud async
agents — assign a task, close the laptop, return to a PR.

Two genuine disagreements to carry into your cap:

- **Is parallel multi-agent coding worth it at all?** Anthropic's multi-agent
  research-system write-up holds that coding is a *poor* fit: "most coding tasks
  involve fewer truly parallelizable tasks than research, and LLM agents are not yet
  great at coordinating and delegating to other agents in real time." Osmani claims the
  opposite — ~3x throughput, and "three focused agents consistently outperform one
  generalist agent working three times as long" — on the strength of worktree isolation
  plus file-scoped specialization. The positions reconcile only if that isolation and
  tight specs are read as exactly the engineering that closes the coordination gap
  Anthropic names. If you skip Tests 2 and 3's discipline, you are on Anthropic's side
  of the evidence.
- **Fixed roles or not?** Osmani builds on role structure — a dedicated read-only
  `@reviewer` teammate auto-triggered on every task completion at ~1 reviewer per 3–4
  builders, and feature leads that spawn their own specialists. menhguin warns against
  role-based multi-agent with hard-coded heuristics: models evolve too fast for
  hand-coded role assignments to keep paying off unless the arbitrage is very high. One
  treats fixed roles as the coordination discipline that makes a team work; the other
  treats them as a maintenance liability that model progress erodes.

## Test 4 — Choose an on-distribution stack

Ryan Lopopolo (OpenAI), reporting on a five-month project where humans wrote zero lines
of code, gives the agent-specific argument for **boring technology**: boring tech is
easier for agents to model because of **composability, API stability, and
representation in the training set**. His team favored dependencies that could be
**fully internalized and reasoned about in-repo**, and found it sometimes **cheaper to
have the agent reimplement subsets of functionality** than to work around opaque
upstream library behavior — e.g. Codex wrote its own map-with-concurrency helper,
integrated with their telemetry and 100% covered, rather than importing a generic
`p-limit`-style package.

Lopopolo inverts a human-first convention: **rigid architecture is an early
prerequisite** for agent work, not something to postpone until you have hundreds of
engineers. Fixed layers with strictly validated forward-only dependency directions
(Types → Config → Repo → Service → Runtime → UI), enforced by custom agent-generated
linters whose **error messages inject remediation instructions directly into agent
context** — constraints are what allow speed without decay. His operating rule when
documentation falls short: **promote the rule into code.** And a corollary he accepts:
agent output need not match human stylistic taste, as long as it is correct,
maintainable, and legible to future agent runs.

## Test 5 — Structure the loop: fresh context, files as interfaces, bounded retries

**Fresh context per task.** The Ralph loop (Osmani, crediting Geoffrey Huntley and Ryan
Carson; independently credited to PingCAP CTO Dongxu in the ten-stage account) breaks
development into small atomic tasks run stateless-but-iteratively: pick task,
implement, validate, commit if pass, **reset context**, repeat — continuity lives in
external memory, not the session. Jesse Vincent's subagent-driven-development
(obra/superpowers, MIT) is the same move inside one session, and this skill adapts its
core loop: **fresh implementer subagent per task, a task-scoped review after each, and
one broad whole-branch review at the end.**

**Route each role to the least powerful model that can do it.** Jesse Vincent's model
selection rules (obra/superpowers): mechanical implementation against a complete spec
(1–2 files) takes a fast, cheap model; multi-file integration, pattern matching, and
debugging take a standard model; architecture, design, and the final whole-branch
review take the most capable model available. Two caveats travel with the rule.
**Always specify the model explicitly when dispatching** — an omitted model silently
inherits your session's model, often the most capable and most expensive. And **turn
count beats token price**: the cheapest models routinely take 2–3× the turns on
multi-step work and cost more overall, so floor reviewers and prose-brief implementers
at mid-tier, and reserve the cheapest tier for transcription-grade work — the plan text
contains the complete code to write, or a single-file mechanical fix. Osmani's version
routes by task in a checked-in `MODEL_ROUTING.md`: planning/architecture to cheaper
models, implementation to Sonnet/Opus/Codex, review to a dedicated security model —
note he sends planning *cheap* where obra/superpowers sends architecture to the *most
capable* model; the disagreement is live.

**Files are the interface between stages.** affaan-m's five-phase orchestrator —
RESEARCH → PLAN → IMPLEMENT (tests first) → REVIEW → VERIFY — works because each agent
gets one clear input and produces one clear output file, phases are never skipped,
`/clear` runs between agents so no phase inherits another's context, and intermediate
outputs live in files, not memory.

**Distrust first summaries.** PerceptualPeak (via affaan-m's guide) names the
sub-agent context problem: you hold semantic context the sub-agent never receives, so
its summary routinely omits the details that mattered — a boss getting a meeting
rundown that misses everything the boss already had in their head. affaan-m's fix is
**iterative retrieval**: evaluate every sub-agent return instead of accepting it, ask
follow-ups and send the agent back to the source, loop **capped at 3 cycles**, and pass
the sub-agent objective context, not just the bare query.

**Bound every retry.** Osmani gives every teammate a hard `MAX_ITERATIONS=8` with a
forced reflection prompt before each retry ("What failed? What specific change would
fix it? Am I repeating the same approach?"), and his factory-model kill criterion stops
an agent stuck 3+ iterations on the same error and reassigns to a fresh one. The
pipeline design formalizes the same instinct: bounded cycles per task plus a
no-progress guard — an identical failure signature or identical diff twice triggers an
early halt rather than another lap.

**Keep a durable ledger.** Both Jesse Vincent's skill and the pipeline
design converge on the same rule from observed failures: track completed tasks in a
ledger file and trust it plus `git log` over your own recollection after any context
loss — **re-dispatching completed work is the single most expensive failure** either
records.

**If you automate the dispatcher, give it observability.** The ten-stage author's
manager agent went from ~20% to ~95% dispatch success by one change: inspecting the
managed agents' JSON stream logs instead of a single opaque return code. His companion
observation: a great IC agent isn't automatically a great manager — the two skills are
distinct.

## Test 6 — Stage the review

Osmani's three quality gates, in order of leverage:

1. **Plan approval** — catch bad architecture before code exists; cheaper to fix a bad
   plan than bad code.
2. **Hooks** — automated checks on lifecycle events (e.g. lint/tests on task
   completion) that keep the agent working until it passes.
3. **Human-curated `AGENTS.md`** for compound learning across sessions (per the ETH
   finding in Test 2).

On top of the gates, structure the review itself in two stages — the shape this skill
adapts from Jesse Vincent's subagent-driven-development: a **task-scoped review after
every task carrying two verdicts (spec compliance AND code quality)**, then a **broad
whole-branch review at the end** on the most capable model available. His rules: never
let the implementer's self-review replace the actual review, never tell a reviewer what
not to flag, and re-review after every fix.

The pipeline design hardens the checker side into **maker≠checker**: the
agent that wrote the code is the worst judge of whether it works, so every gate runs as
a fresh, code-cold pass that sees the spec and the running app but not the
implementer's reasoning. Its reviewer grades **the plan first, then the diff** — "a
diff that faithfully executes the wrong plan is still a fail" — and its oracles are
frozen under retry: a retry that weakens an assertion, deletes a test, or edits a
scenario is gate-erosion and halts to a human. "Fix the code, never the oracle."
Change-sizing thresholds from the same design: ~100 changed lines is good, ~300
acceptable for one logical change, ~1000 must be split. And when you run parallel waves
(Test 3), the same design batches the review fan-out per wave rather than per task: its
review passes run once over the *union* of the wave's verify-green diffs — 4 review
subagents per wave, not 4 per task — a stated token-cost win argued explicitly against
per-slice review as "more thorough," with disjoint file ownership guaranteeing each
finding routes back to exactly one owning task.

Carry the disagreement under this test rather than smoothing it: Microsoft's
17-developer field study of human oversight of agents documents — and endorses —
developers treating passing tests as correctness guarantees, calling the shortcuts "not
lazy shortcuts but necessary adaptations" of bounded rationality. The maker≠checker
position holds the opposite as a design rule: there is no "the maker's tests passed,
trust them" path, because trusting the maker's own grading is the exact failure the
gate exists to prevent. The partial reconciliation: the study describes what
capacity-bounded humans *do*; the rule prescribes what a pipeline's verification gate
must never do. Decide which you are building — a habit or a gate.

## Test 7 — Validate as the last quality line

However much review you automate, the terminal question is what the human still does.
Three genuine, unresolved disagreements define the option space — pick a side
deliberately and write down what evidence would flip you.

**Disagreement A — do you read the code at all?** The ten-stage author's final stage is
to resist reading any code except the agent's instruction file — "context, not
control," servant leadership, with his premise stated openly: basically no one reviews
AI-written code line by line. Dex Horthy reports running that exact experiment: after
six months of "don't read the code," his team had to **rip out and replace large parts
of their system** — his reversal is that the *plan* should be the artifact you don't
re-read, but the code itself must be read. A usable middle from the pipeline
design (citing the same war story): the PR carries a curated checklist of the **3–5
highest-risk files** with one-line rationales — not "all files," and not none.

**Disagreement B — where does your attention sit during the run?** Osmani keeps the
human in the loop *during* execution — async check-ins every 5–10 minutes, WIP limits —
arguing the human bottleneck was a feature: at human pace errors compound slowly, and
with an army of agents small mistakes compound faster than you can catch them. The
pipeline design forbids mid-run contact entirely and relocates human
attention to the boundaries: signed acceptance criteria before the run, risk-banded
draft PRs after it, halt-and-escalate as the only mid-run gate. The disagreement is
where scarce attention buys the most safety: spread continuously, or concentrated at
the ends with structural gates between.

**Disagreement C — who owns the merge?** Lopopolo's team pushes almost all review to
agent-to-agent (his "Ralph Wiggum Loop"), runs minimal blocking merge gates, and lets
agents squash-merge their own PRs — with his own caveat that this depends on that
repository's specific scaffolding and "should not be assumed to generalize." Against
it: Osmani and Foster hold human sign-off non-negotiable ("a computer can never be held
accountable") and warn that a closed loop of correlated AI reviewers agreeing with AI
writers produces **"borrowed confidence"** — shared blind spots and false certainty;
the pipeline design terminates every autonomous run at open **draft** PRs,
the human merge being "the suite's sole independent oracle." If you grant merge
autonomy without Lopopolo's level of scaffolding investment (custom linters, per-worktree
observability, agent-legible QA), you have taken his conclusion without his premise.

## Warning signs you structured it wrong

- You delegated judgment: an agent is making architecture or API-design calls, or
  deciding what not to build — the items Osmani says to keep.
- Sprawling multi-file tasks keep getting abandoned after review feedback — the shape
  the 33,707-PR study says agents fail at; re-slice smaller.
- Your dispatch prompts are accumulating session history instead of a task brief (the
  42k-character anti-pattern from obra/superpowers).
- Two agents wrote the same file — the one-file-one-owner rule was never declared.
- You are running more agents than you can review; the queue into your own judgment is
  deepening (Osmani's orchestration tax).
- An agent has looped 3+ times on the same error with the same approach — kill and
  reassign fresh (Osmani), or halt on an identical failure signature (the no-progress
  guard).
- A retry "fixed" the failure by editing the test or the spec — gate-erosion; the
  contract is the oracle.
- Agents are writing their own `AGENTS.md` — the ETH result says this is worse than
  nothing and 20% more expensive.
- You re-dispatched work a ledger already marked complete — the single most expensive
  recorded failure.
- Fighting the framework or an opaque dependency consumes the agent's runs — the stack
  is off-distribution; consider Lopopolo's move of internalizing the subset you need.

## Out of scope

This skill owns the engineer's own delegation workflow, not the product's runtime.
Whether the system you are *shipping* should be a single agent or a multi-agent
architecture is **deciding-single-vs-multi-agent**; whether to build an agent, a
workflow, or plain code at all is **choosing-agent-architecture** (spec-time).

## Decision summary

1. Delegate only tasks with a tight evaluation function and a closed feedback loop;
   keep architecture, API design, what-not-to-build, and full-context review (Osmani).
   If a script can do it, use a script (affaan-m).
2. Shape before dispatching: find your unknowns (Shihipar), cut vertical slices of 1–5
   files with observable checkpoints and no placeholders, and dispatch a self-contained
   task brief — never session history (obra/superpowers).
3. Cap parallelism at a low single digit — 2–4 (affaan-m) to 3–5 (Osmani) — with one
   file one owner and worktree isolation as preconditions; know that Anthropic doubts
   the whole enterprise for coding and that the discipline is what answers them.
4. Prefer boring, in-repo-reasonable, on-distribution technology; encode structure as
   linters whose errors teach the agent; promote rules into code (Lopopolo).
5. Run the loop fresh-context-per-task with files as interfaces (Ralph loop;
   obra/superpowers; affaan-m), route each role to the least powerful model that can do
   it — specified explicitly at dispatch (obra/superpowers; Osmani's MODEL_ROUTING.md)
   — interrogate sub-agent summaries up to 3 cycles, bound retries, and keep a durable
   ledger.
6. Stage review: plan approval → hooks → per-task spec+quality review → broad final
   review, with a code-cold checker and frozen oracles; decide explicitly whether
   passing tests may ever stand in for verification.
7. Reserve yourself as the last quality line: pick sides on read-the-code,
   attention-placement, and merge-ownership — and record what would flip you.
