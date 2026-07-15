---
name: designing-the-agent-harness
description: >-
  Use when the user asks what to build around the model for an agent they have already decided
  to build — "should I write my own harness or use a framework?", "what components does my agent
  harness need?", "how much scaffolding around the model?", "what belongs in code vs in the
  prompt?", "should my code or the model own the control flow?", "how many tools should the
  agent get?", "do I need a sandbox / hooks / an AGENTS.md?", "MCP servers or CLI tools?" — or
  when speccing the loop, prompt/context assembly, execution environment, or tool surface of a
  new harness. Walks the code-vs-model allocation rule, a per-surface build procedure with fit
  criteria, minimal-vs-maximal sizing, and removal discipline. Not for fixing a running agent's
  long-horizon behavior (loop/stall detection, crash-resume checkpointing), persistent memory
  design, or in-window token layout — separate decisions. Stage Hint: spec-time — apply when
  specifying which harness components to build, after the architecture choice, before
  implementation.
---

# Designing the Agent Harness

The decision: **which harness components to build — loop, prompt/context assembly,
execution environment, capability surface — and, for each behavior you want, whether it is
enforced in human-written code or instructed to the model.**

Working definitions:

- Zhang, Wang, Ge, Xu, Hamm, and Reddy (the harness-disclosure position paper, arXiv)
  define the harness as "the infrastructure layer that governs context construction, tool
  interaction, orchestration, and verification around a language model." Han Lee: "an agent
  is then a harness + a foundation model."
- Philipp Schmid supplies the standard analogy: model = CPU, context window = RAM,
  harness = operating system.
- The Meng/Wang/Chen survey formalizes it as H = (E, T, C, S, L, V): execution loop, tool
  registry, context manager, state store, lifecycle hooks, evaluation interface.

The mechanism underneath is deliberately small. Thorsten Ball (Amp): a working agent is
"an LLM, a loop, and enough tokens," in under 400 lines. Philip Zeyliger (Sketch) puts the
main loop at roughly 9 lines. Everything in this skill is the procedure for deciding what
to add around that loop — and what not to.

## Step 0 — the two rules that govern every component decision

Run every proposed component through both rules before adding it.

### Rule 1: Derive components from behavior, never accumulate them as features

Viv Trivedy (recorded by Addy Osmani, and in the LangChain "Anatomy of an Agent Harness"
write-up): start from the behavior you want (or want to fix) and derive the harness piece
that delivers it. **If you can't name the behavior a component exists to deliver, it
probably shouldn't be there.** Every harness component encodes an assumption about what
the model cannot do on its own — which is also why components must be re-tested as models
improve (see the removal discipline below).

The operational form is the ratchet — Mitchell Hashimoto's definition, quoted verbatim by
HumanLayer and paraphrased by Osmani: "anytime you find an agent makes a mistake, you take
the time to engineer a solution such that the agent never makes that mistake again." Add
constraints only after a real failure; remove them only when a capable model has made them
redundant. Osmani's corollary: the right harness is shaped by your own failure history, so
you can't download it.

### Rule 2: The code-vs-model allocation rule

This is the 12-Factor Agents thesis (Dex, HumanLayer): the good agents are **mostly
deterministic software** with LLM steps at exactly the points that need judgment. They do
not follow the "here's your prompt, here's a bag of tools, loop until you hit the goal"
pattern — the pure "give the LLM a goal and let it figure out the path" approach "doesn't
work as well as we want it to." Allocate as follows:

**Human-written code owns (enforce, don't instruct):**

- **Control flow** (Factor 8) — build your own rather than deferring to the LLM or a
  framework's loop. The custom control structures worth owning, per 12-Factor:
  summarization/caching of tool results, LLM-as-judge on structured output, context
  compaction/memory management, logging and tracing, client-side rate limiting, durable
  sleep/pause/wait-for-event.
- **Prompts** (Factor 2) — first-class owned code, never a framework's hidden abstraction.
- **Context assembly** (Factor 3) — control exactly what enters the window. Five benefits
  of owning it over the default message-array format: information density, error handling
  (hiding resolved errors once fixed), safety (filtering sensitive data), format
  flexibility, token efficiency.
- **Tool execution** (Factor 4) — a "tool call" is nothing more than the LLM emitting
  structured JSON that deterministic code acts on. There is no magic in a tool.
- **State** (Factor 5) — unify execution state (current step, retries, waiting status) and
  business state (messages, tool results) in one thread: trivial serialization,
  single-place debugging, recovery by loading the thread, forking by copying a subset.
  Persistence designs in the field (Rombaut): pi's navigable session trees (branch/rewind),
  Codex CLI's dual append-only JSONL + SQLite with undo and thread rollback, OpenCode's
  relational SQLite store, OpenHands' event-sourced immutable stream for replay.
- **Context pre-fetching** (Factor 13) — pre-fetch what the agent will need up front rather
  than relying on it to fetch step by step.

**The model owns:** converting natural language to structured tool calls (Factor 1),
choosing the next step within the loop, and any judgment call your code cannot enumerate.
12-Factor's shape for the whole thing: the agent as a stateless reducer over its
context/events (Factor 12), kept small and focused (Factor 10) because LLMs lose focus as
context grows.

**The enforcement test.** Osmani (citing HumanLayer) names the line: hooks are what
separate "I told the agent to do X" from "the system enforces X." Anything you would write
as a MUST/NEVER instruction and that a script can check — lint, typecheck, tests,
destructive-command blocking, approval before PRs — belongs in a hook, not the prompt, with
the principle "success is silent, failures are verbose." The converged minimum hook surface
to spec, per The Deep Feed: a universal five-event floor — PreToolUse, PostToolUse,
SessionStart, Stop, PreCompact — over JSON-on-stdio; Cursor shipping the ability to load
Claude Code's hook format is the evidence hooks crossed "from feature into infrastructure."
Mikuel pushes it one level
further: the strongest architecture *prevents* whole classes of problems structurally
rather than repeatedly finding them ("What you cannot find you cannot enforce"; "You cannot
keep finding them. You need to prevent them entirely") — his example being rendering
templates forbidden from importing any module that can touch the database, guaranteeing no
N+1 queries ever. His two maxims: "If you can't measure it, you can't enforce it," and
because his agent must deliver a PR, git hooks run the checks and CI re-runs them so a lazy
agent that skips hooks gets caught. One placement detail the sources disagree on: Osmani's
lifecycle hooks run tests after edits, while Mikuel deliberately excludes tests from git
hooks and defers them to CI to keep the commit stage fast.

Birgitta Böckeler (Thoughtworks, via The Deep Feed) gives a useful classification when
allocating: each component is a **guide** (steers before the agent acts: system prompt,
AGENTS.md, skills) or a **sensor** (observes after and feeds back: linters, type checkers,
LLM-as-judge), and each is **computational** (deterministic, fast, CPU) or **inferential**
(semantic, expensive, GPU). Mapping her classification onto Rule 2 — this skill's synthesis,
not hers — computational sensors correspond to the enforce-in-code half of the allocation
rule.

## The build procedure — four surfaces in order

### Surface 1: The loop

The loop is commodity; do not spend design budget here. Ball's tutorial loop — execute
tool-use blocks, append results, re-infer until no tool calls remain — is the same loop
everywhere Rombaut's source-code taxonomy ("Inside the Scaffold," 13 agents) looked: 7 of
13 run a sequential ReAct loop, most as an imperative `while`; 11 of 13 compose multiple
loop primitives rather than one control structure. Anthropic's Agent SDK names the phases:
gather context → take action → verify work → repeat.

**Do not reach for a framework first.** 12-Factor Agents documents the failure mode: the
framework-first journey stalls at a 70–80% quality bar, and getting past 80% requires
reverse-engineering the framework's prompts and flow. Its prescription: incorporate small,
modular concepts into your existing product. The default starting point is the LLM API plus
your own loop — Ball's demonstration puts a working agent under 400 lines.

**One allocation decision does live at the loop level: who verifies.** Build verification
as a separate component, not as self-grading. Osmani: the model that wrote the code "grades
its own homework too generously," so a second agent with different instructions (sometimes
a different model) catches what the first rationalized — separating writer from verifier
"is the only reason an unattended run can be trusted," though the verifier produces a claim
of done, not a proof. Anthropic's long-running-harness work (cited by Osmani) found the
same: separating generation from evaluation (planner/generator/evaluator) outperforms
self-evaluation because agents reliably skew positive on their own work. Sydney Runkle
(LangChain) supplies the tradeoff: a verification wrapper adds latency and cost per run,
worth it "when quality matters more than speed — which is true of most production use
cases." Spec the verifier's existence here; how to harden the loop over long horizons is a
different skill.

### Surface 2: Prompt and context assembly

This surface is where harnesses genuinely diverge, and it is measurably the biggest cost
lever you control.

- **System prompt: keep it short; it is not the main lever.** Ronacher notes pi has "the
  shortest system prompt of any agent that I'm aware of." The Agentic Harness Engineering
  paper (Lin et al.) ran ablations on an auto-evolved harness that beat hand-built Codex
  CLI (77.0% vs 71.9% on Terminal-Bench 2) and localized the gains "to tools, middleware,
  and long-term memory rather than the system prompt, suggesting factual harness structure
  transfers while prose-level strategy does not."
- **Memory file (AGENTS.md/CLAUDE.md): highest-leverage config point, strictly rationed.**
  Osmani (citing HumanLayer): it lands in the system prompt every turn, so keep it short —
  HumanLayer keeps theirs under 60 lines — and every line earned by a specific past failure
  or hard constraint: a pilot's checklist, not a style guide. The AGENTS.md spec's one
  precedence rule: "closest AGENTS.md to the edited file wins."
- **Who writes the memory file is disputed** — see Disagreement 4 below before letting the
  agent author its own.
- **Cache shape is a design-time decision, not an optimization.** Writer, Inc.'s "Harness
  Effect" paper argues cache hit rate is the highest-leverage cost variable a harness
  controls because it "is set entirely by how the orchestration layer assembles context" —
  neither a model property nor a provider favor. Their byte-stable "two-zone prompt"
  measured 99.9% (7,876 of 7,886) of prompt tokens served as cache reads; their controlled
  swap (22 locked tasks, six models, only the orchestration layer changed) cut cost per
  task 41%, wall-clock 44%, and tokens 38% at quality parity. Hermes Agent's design
  invariant states the same rule as law — "Per-conversation prompt caching is sacred" — and
  injects skills as a *user message* rather than into the system prompt to preserve it;
  Writer flags Hermes for not placing tool schemas in a cached prefix, "forfeiting the
  largest single discount available." Design consequence: anything that rewrites early
  context every turn destroys the prefix stability caching prices.
- **Every tool return is a context-assembly lever.** Ronacher: each tool return is a
  "reinforcement" slot, and Claude Code's TodoWrite is "basically just an echo tool" whose
  self-reinforcement outperforms instructions buried deep in context.
- **A compaction component is mandatory equipment, not optional scaffolding.** Rombaut's
  evidence: mini-swe-agent, which has none, "crashes on ContextWindowExceededError" —
  compaction is "not optional." Spec its existence here; its design belongs to
  hardening-long-horizon-loops.
- **Skills as the extension format.** The SkillsBench result cited by the harness survey
  repo: curated skill injection yields +16.2pp. Lee's sizing prescription: "A thin harness
  with fat skills loses a few benchmark points on niche tasks and wins everywhere the
  distribution shifts."

### Surface 3: The execution environment

- **Filesystem + Git is the foundational durable-state primitive** (Osmani; LangChain): a
  workspace, a place to offload intermediate work out of context, a coordination surface
  for multiple agents/humans, and — with Git — versioning, rollback, and experiment
  branching for free.
- **Bash + code execution is the general-purpose tool.** Osmani (citing Simon Willison):
  agents already excel at shell commands, and bash plus code execution lets the agent build
  the tools it needs on the fly. Anthropic's phrasing: "give your agents a computer."
- **Sandboxing is a spectrum, not a standard, and the field has not converged.** Pick your
  point deliberately; the verified spectrum, strict to permissive:
  - *Default-deny at the OS* — Codex CLI: kernel-level sandboxing on every shell call
    (bubblewrap default on Linux: read-only rootfs, no-new-privs, seccomp network filter),
    network egress by explicit policy, plus a separate "Guardian" model scoring each tool
    call's risk 0–100 and blocking above 80.
  - *Permission gates, not isolation* — Claude Code, Cline, Gemini CLI, goose, OpenCode:
    per-tool/per-command approval engines over a local shell. The Deep Feed: gates are
    "universally present, structurally divergent."
  - *Layered policy, sandbox off by default* — OpenClaw: "Identity first… Scope next…
    Model last — assume the model can be manipulated; design so manipulation has limited
    blast radius," but `defaults.sandbox.mode` ships `off`.
  - *Permissive by declaration* — pi ("YOLO mode and assumes you know what you're doing")
    and Amp ("By default, Amp does not ask for approval before running tools").
- **The fit test for how strict to be** comes from outside the harnesses. Willison's
  lethal trifecta: private data + untrusted content + external communication, rooted in
  the fact that "LLMs are unable to reliably distinguish the importance of instructions
  based on where they came from"; he rejects guardrail products ("in web application
  security 95% is very much a failing grade"). Meta's Agents Rule of Two operationalizes
  it: satisfy at most two of [A] untrustworthy inputs, [B] sensitive systems/private data,
  [C] state-changing/external communication per session, or "the agent should not be
  permitted to operate autonomously." If your spec has all three, isolation is a
  requirement, not a preference. The countervailing cost is also Willison's: per-command
  approval "dramatically reduces their effectiveness at solving problems through brute
  force" — YOLO is "so dangerous, but it's also key to getting the most productive
  results," and of his three mitigations (sandbox, someone else's computer, accept the
  risk), "Most people choose option 3."
- **Ship the sandbox with defaults for self-verification.** Osmani: a good sandbox includes
  runtimes, Git/test CLIs, and a headless browser so the agent can observe its own work and
  close the self-verification loop.

### Surface 4: The capability surface (tools)

- **The floor is four capabilities, not N tools.** Rombaut: every LLM-driven agent covers
  read, search, edit, execute — tool counts run 0 to 37, but mini-swe-agent covers all four
  with a single bash tool and Aider gives the LLM zero callable tools. The Deep Feed finds
  the core registry converged by name (Read, Write, Edit, Bash, Grep, Glob, WebFetch,
  WebSearch) across Claude Code, Codex CLI, OpenCode, and Continue. pi covers the job with
  four tools (Read, Write, Edit, Bash) plus an extension system — Hermes' AGENTS.md states
  the design rule: "The core is a narrow waist; capability lives at the edges."
- **The output contract is the single most load-bearing tool decision.** Claw-SWE-Bench
  (Zheng, Han et al.): a bare adapter that makes the model hand-write a unified diff scores
  19.1% where the full adapter — the model edits files in the workspace and the runner
  exports the patch from git state — reaches 73.4% on the same GLM 5.1 backbone: a 54.3pp
  swing from patch-collection mechanics alone. Let the model act on the workspace and
  derive artifacts deterministically; never make it hand-serialize fragile formats.
- **MCP vs CLI tools is a live dispute, not a settled default.** The Deep Feed calls MCP
  "the default tool-discovery layer for harnesses, full stop"; Rombaut notes it "operates
  at the transport layer rather than defining semantic contracts." Against it: Willison —
  "it's usually more productive to think in terms of shell commands instead" — and Ronacher
  endorses Zechner's finding that many MCP servers are "overengineered" with context-hungry
  toolsets where CLI tools run via Bash suffice. Anthropic plays both sides: MCP for
  external services, bash as the escape hatch. Reasonable allocation given the sources: CLI
  via bash for anything with a good command-line surface; MCP where you need a managed
  external service integration.
- **Beware tool-induced overfitting when reusing a model's native tool shapes.** Trivedy
  (via Osmani) and the LangChain note: models are post-trained coupled to their harness, so
  swapping `apply_patch` for `str_replace` can cause regressions even though a truly
  general model shouldn't care. Test tool-shape changes against your eval, don't assume
  neutrality.

## Sizing: minimal vs maximal

Han Lee places real harnesses on exactly this axis: "Not all harnesses are built equal;
some are very minimalistic, e.g., pi while some are full featured, e.g., Claude Code." At
the maximal pole, Codex CLI runs ~20+ tools, runtime tool discovery, OS sandboxing, and
four models in one harness; at the minimal pole, Terminus 2 and mini-swe-agent run a single
bash tool.

The evidence that minimal is a serious contender, not a toy: Terminal-Bench 2.0's authors
built Terminus 2 as a deliberately minimal "neutral testbed" — precisely because "many
agent scaffolds have been engineered to accommodate the tendencies of certain models" — and
it *beats* the vendors' own production harnesses on their own models: Claude Opus 4.5
scores 57.8% under Terminus 2 vs 52.1% under Claude Code; Gemini 2.5 Pro 32.6% vs 19.6%
under Gemini CLI — with Opus 4.5 consuming 3.9M input tokens under Terminus 2 against
256.9M under Claude Code for a similar score. The counter-evidence that harness investment
pays: The Deep Feed documents deepagents-cli rising from rank 30 to rank 5 on
Terminal-Bench 2.0 by changing only the harness, with the model held fixed at
gpt-5.2-codex.

Practical sizing rule from Rule 1: start minimal (four capabilities, short prompt, owned
loop) and let each addition be forced by a named, observed failure. Trivedy (via Osmani):
good agent building is an exercise in iteration, and you can't iterate without a v0.1 —
the best argument for starting messy.

## The removal discipline

Schmid's "Build to Delete": Manus refactored its harness five times in six months,
LangChain re-architected Open Deep Research three times in a year, Vercel removed 80% of
its agent's tools — "If you over-engineer the control flow, the next model update will
break your system." Lee quotes Hyung Won Chung's rule: "add structure for the level of
compute you have, then remove it, because the structure becomes the bottleneck for the next
level of compute," and supplies the spec-time test to apply to every component: how long
would it take to remove? "If the answer is 'an hour,' you have an option. If the answer is
'a week,' you have a debt." Concrete precedent: Anthropic began a long-running harness with
a 10-sprint decomposition plus a per-sprint evaluator, then with Opus 4.6 eliminated the
sprint construct entirely for a single final evaluation — "every component in a harness
encodes an assumption about what the model can't do on its own, and those assumptions are
worth stress testing." Write down, per component, which model deficiency it compensates
for; re-test on every major model upgrade.

## Tradeoff axes

| Axis | Minimal / model-heavy allocation | Maximal / code-heavy allocation |
|---|---|---|
| Token cost | Terminus 2: 3.9M input tokens for a Claude Code-comparable score (vs 256.9M) | "Token maxing" risk (Writer): tokens per task grow faster than task value, masked by falling per-token prices |
| Cache stability | Short stable prompt caches trivially | Every dynamic injection into early context destroys the prefix caching prices (Writer) |
| Reliability of constraints | Instructions can be ignored; "told X" ≠ "enforced X" (Osmani/HumanLayer) | Hooks and import boundaries prevent failure classes structurally (Mikuel) |
| Portability across models | Less coupling to one model's post-training (Trivedy: harness/model co-evolution) | Tool shapes and control flow overfit; "the next model update will break your system" (Schmid) |
| Maintenance | Little to remove later (Lee's an-hour-vs-a-week test) | Lee: "The harness is the bill nobody is budgeting for correctly" |
| Safety blast radius | YOLO productivity at real risk (Willison) | Default-deny sandbox + Rule of Two containment |

## Where credible sources genuinely disagree

Carry these into the spec as open bets; do not resolve them by fiat.

### Disagreement 1: Does the model or the harness dominate performance?

- Terminal-Bench 2.0 (Merrill, Shaw et al.; 89 tasks, six agents × 16 models, 32,155
  trials): "model selection is usually more important than agent scaffold when optimizing
  for performance" — Codex CLI gains 52pp swapping GPT-5-Nano → GPT-5.2 while Gemini 2.5
  Pro gains only ~17pp swapping scaffolds.
- Zhang et al.'s Binding Constraint Thesis says the opposite for their scope: for
  long-horizon tasks with comparable frontier models, harness-induced variance is "often
  comparable to or larger than" model-induced variance — their 3×3 factorial measured
  harness variance 7.80× model variance with six ranking reversals out of nine (they
  explicitly do not claim 7.80× is universal). The harness survey repo states it
  flatly: "The agent execution harness — not the model — is the primary determinant of
  agent reliability at scale."

The partial reconciliation in Claw-SWE-Bench's own numbers: among *functional* harnesses on
a *strong* model the harness spread is 12.5pp against a 29.4pp model spread — but the
harness spread widens to 27.4pp on a weaker model, and a broken output contract (54.3pp)
dwarfs both axes. Design consequence: on strong models, don't gold-plate the harness; at
the edges — weak models, broken adapters, long horizons — the harness dominates.

### Disagreement 2: Who gains most from harness work — weak models or strong ones?

- HarnessX (Chen et al.) reports harness-evolution gains "largest where baselines are
  lowest," and Claw-SWE-Bench's harness spread is wider on the weaker model (27.4pp vs
  12.5pp).
- Writer's Harness Effect finds the opposite gradient: quality gains correlate r=0.99
  (n=6) with baseline model strength — Sonnet 4.6 gains +0.073 while Qwen 3.6 *degrades*
  (−0.031) under the orchestration-heavy harness: "the same richer harness that a strong
  model converts into quality, a weaker model experiences as load."

No published source reconciles the gradients. Writer's own split is the usable middle:
efficiency gains are model-invariant (every model got 33–61% cheaper) while quality gains
are "earned by capability" — and both Writer and CMU independently find sub-agent
delegation dependable only on the strongest models. Spec consequence: match harness
richness to your model's strength, and never assume a component validated on a frontier
model transfers down.

### Disagreement 3: Will the model eat the harness you're about to build?

- Dissolve camp — Langlais (Vintage Data): "the model is the product"; OpenAI's
  DeepResearch is "an entirely new model, able to perform search internally, without any
  external calls, prompts or orchestration." Lee: RAG (2023), workflows (2024), and
  planner-executor scaffolds each dissolved as models improved — "The model ate the
  harness," with sub-agents surviving only "for true parallelism and for context
  isolation"; what lasts is the substrate (data, environments, tasks, infrastructure).
- Persist camp — Osmani: the space of interesting harness combinations "doesn't shrink,
  it moves" — every component encodes an assumption about model limits, and new
  capabilities open new failure modes needing new scaffolding. Zhang et al. cite the
  empirical trend his way: "Claude Code redesigned rather than removed harness components
  as capability grew."

Both camps hedge toward the same spec-time behavior: Schmid (straddling them) — build the
harness because benchmarks "rarely test how a model behaves after its 50th or 100th tool
call/turn," but Build to Delete; and the converged residual value is the data — Schmid:
"Competitive advantage is no longer the prompt. It is the trajectories your Harness
captures."

### Disagreement 4: Should the agent write its own memory file?

- Osmani treats AGENTS.md injected and reloaded as the agent edits it as "a crude but
  effective form of continual learning."
- Osmani himself, citing Gloaguen et al. (ETH Zurich), reports that *LLM-generated*
  AGENTS.md files offer no benefit and can marginally reduce success rates (~3% on
  average) while increasing inference costs by over 20%, whereas *developer-written*
  context files provide a modest ~4% improvement — concluding agents should never write
  AGENTS.md directly and the lead must approve every line.

The tension is authorship. Safe allocation: the agent may *propose* memory lines; a human
approves every line that lands.

### Disagreement 5: MCP or CLI tools as the capability transport?

Covered under Surface 4: MCP won distribution (The Deep Feed: "the default tool-discovery
layer… full stop") while its critics won the argument (Willison: think in shell commands;
Zechner: many MCP servers are overengineered and context-hungry). Anthropic's both-sides
position — MCP for external services, bash as the general-purpose escape hatch — is the
only stated reconciliation in the sources.

## Failure modes and warning signs

- **A component with no named behavior.** Violates Rule 1 (Trivedy): if you can't say what
  behavior it delivers or what failure added it, cut it.
- **Constraints living in the prompt that a script could enforce.** You wrote "NEVER run
  destructive commands" instead of a hook. Osmani/HumanLayer: that is "told X," not
  "enforced X."
- **Token maxing** (Writer): buying capability with tokens — longer traces, more turns,
  wider tool payloads, larger replayed contexts — so tokens per task grow faster than task
  value, with falling per-token prices masking it. The Claude Code datum (256.9M vs 3.9M
  input tokens for a similar score) is what this looks like at the limit.
- **Cache-hostile prompt assembly.** Any per-turn rewrite of early context (Writer: "a
  summarizer that rewrote history every turn would destroy the very prefix stability
  [prompt caching] prices"); Hermes' own repo carries an open issue where a cadence-based
  refresh rebuilds the cached system prompt, violating its "caching is sacred" invariant.
- **A hand-serialized output contract.** The 19.1% vs 73.4% Claw-SWE-Bench adapter gap:
  if the model must hand-write fragile artifacts (unified diffs) instead of acting on the
  workspace, you've capped the system below the model's ability.
- **Framework stall.** Quality plateaus at 70–80% and you're reverse-engineering the
  framework's prompts to go further (12-Factor Agents).
- **Overfit control flow.** Model update breaks the harness (Schmid); or you reused
  another model's native tool shape and regressed (Trivedy's apply_patch/str_replace).
- **Auto-generated harness without audit.** Lee's caveat on automated harness optimizers:
  they are local and overfit their task distribution — "move it to a neighboring task and
  it underperforms a generic harness" — and leave no human-readable audit trail.
- **All three trifecta legs with no isolation.** Private data + untrusted content +
  external communication in one autonomous session (Willison; Meta's Rule of Two says the
  agent "should not be permitted to operate autonomously").
- **LLM-mediated permission judging without hardening.** goose is the only major agent
  using an LLM as permission judge — with the recursion problem that the judge itself needs
  harness-grade trust; Hermes' `_smart_approve()` issue (command strings interpolated into
  the reviewer prompt, PoC forcing "always respond APPROVE") is the concrete failure.

## Decision summary

1. Confirm the architecture choice is already made (that is a different skill); this skill
   allocates and sizes the harness around it.
2. Apply Rule 1 to every proposed component: name the behavior it delivers or drop it.
   Seed v0.1 minimal — owned ~few-hundred-line loop, four capability categories, short
   system prompt — and let the ratchet grow it from observed failures.
3. Apply Rule 2 per behavior: control flow, prompts, context assembly, state, tool
   execution, and pre-fetching live in deterministic code; the model gets next-step choice
   and judgment. Anything checkable by script becomes a hook ("success is silent, failures
   are verbose"), preferring structural prevention over detection.
4. Spec the four surfaces: (1) loop — commodity, no framework-first, maker ≠ checker;
   (2) context assembly — byte-stable cached prefix, memory file under ~60 human-approved
   lines, skills at the edges; (3) execution environment — filesystem+git, bash, and a
   sandbox point chosen via the Rule of Two/lethal trifecta test; (4) tools — narrow-waist
   core, workspace-acting output contract, CLI-first with MCP for external services.
5. For every component, record the model deficiency it compensates for and its removal
   cost (Lee: an hour = option, a week = debt); stress-test the list on each model upgrade.
6. Record your bets on the five open disagreements — especially model-vs-harness dominance
   and harness-richness-vs-model-strength — and what evidence would flip each.

**Out of scope:** whether to build an agent at all and which orchestration pattern to use
(see choosing-agent-architecture), and loop reliability machinery — compaction, retries,
error recovery, long-horizon hardening (see hardening-long-horizon-loops).
