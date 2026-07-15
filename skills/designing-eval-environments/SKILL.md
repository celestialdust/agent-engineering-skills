---
name: designing-eval-environments
description: >-
  Use when the user asks how to build the environment their agent evals run in — "how do I
  isolate eval trials?", "my eval runs contaminate each other", "how do I run trials in
  parallel?", "how do I design realistic eval tasks?", "should the eval use the same
  tools/harness as production?" — or when standing up sandboxes, stateful task suites, or
  simulated users for agent evaluation. Walks three fidelity properties: per-trial isolation
  (clean, disposable, replayable sandboxes, no cross-contamination), realistic multi-tool
  stateful task design graded on end state, and deployed-harness identity (same tools and
  config as production, held constant across comparisons). Not for the platform around the
  environment — runners, datasets, judges, dashboards, trace storage (that is
  building-the-eval-platform) — and not for statistically reading the scores — sample sizes,
  pass@k math, significance of deltas (that is sizing-and-trusting-eval-results). Stage Hint:
  implement-time — apply while building the eval harness.
---

# Designing Eval Environments

The decision: **what environment each eval trial runs in — and whether that environment is
faithful enough that the score means anything.** Anthropic's *Demystifying evals for AI
agents* (Grace, Hadfield, Olivares, De Jonghe) supplies the anchor distinction: the
**transcript** is the full record of a trial (outputs, tool calls, reasoning), while the
**outcome** is the final state of the environment after the trial. Their worked example: a
flight-booking agent may say "Your flight has been booked," but what matters is whether a
reservation actually exists in the environment's SQL database at the end of the trial. An
eval environment exists to make that outcome observable, repeatable, and attributable.

Three fidelity properties decide whether it does. Verify each in order; a failure on any one
invalidates scores produced under it.

## Property 1 — Trial isolation: clean, disposable, replayable

**The rule (Anthropic):** isolate each trial in a clean environment. Unnecessary shared state
causes correlated failures or inflates performance — in some of Anthropic's internal evals,
Claude **gained an unfair advantage by examining git history left behind by previous
trials**. If any trial can see another trial's residue, your pass rate is measuring leakage.

### Tests to run on your isolation design

1. **The residue test.** After a trial completes, enumerate everything it changed —
   filesystem, database rows, git state, caches, external accounts. Does the next trial start
   with none of it? LangChain's skill-eval pipeline gives the mechanical reason: Claude Code
   **explores the directory before working, and what it finds shapes its approach** — so they
   run every test from a consistent clean Docker
   scaffold (with a 300-second timeout) rather than a reused checkout.
2. **The parallelism test.** Can N trials run simultaneously without sharing anything?
   Anthropic's skill-creator runs eval subagents in parallel in clean contexts precisely so
   there is "no cross-contamination" between runs; Harbor (the Terminal-Bench authors'
   released framework, run here via LangChain's tutorial stack) executes each task folder
   (task definition, instruction, environment image, deterministic checks, optional
   oracle solution) in parallel across Docker or LangSmith sandboxes with a binary 1/0
   reward. If your trials queue up behind a shared database or a shared working tree, you
   have a serialization bottleneck *and* a contamination vector.
3. **The replay test.** Can you re-create the exact starting state on demand? Sierra's
   tau-bench depends on this: the same task is re-run with lexical variations while task
   semantics stay fixed, which is what makes its pass^k reliability metric possible at all.
   Soheil Feizi (RELAI) states the general principle from the continual-learning side:
   **production logs are not learning environments** — a failure only becomes usable when
   transformed into a *replayable* environment (simulated tools, synthetic users, evaluators)
   so the same pattern can be re-run and scored before and after a change.
4. **The teardown-cost test.** Isolation only gets used if it is cheap. Scott Spence's
   skill-activation rig ran real `claude -p` sessions in isolated Daytona sandboxes and
   killed each after 20 seconds, because the signal he needed (did the skill activate) is
   observable early — design the environment so a trial can be destroyed the moment its
   outcome is captured.

### The sandbox infrastructure behind the teardown-cost test

The cheapness the teardown-cost test demands has published numbers. Per-sandbox cost on
dedicated platforms runs roughly **$0.05/hr**; measured cold starts are Daytona **~71ms**,
E2B **~150ms**, Modal **1–4s** (with <10ms warm resume) — against a **~200ms** bar beyond
which latency is perceptible for interactive use — and recovery from a wrecked trial is
discard-and-respawn in **under 200ms**. Isolation strength splits into three tiers: **Firecracker
microVMs** (E2B, Fly.io, Lambda — a dedicated kernel per sandbox via KVM, ~5 MiB memory
overhead), **gVisor's user-space kernel** (Modal — ~68 of Linux's ~350 syscalls reimplemented,
at 2–9× overhead on syscall-heavy work), and **shared-kernel Docker containers** (Daytona's
default — the full ~350-syscall attack surface exposed).

Whether that weakest tier is adequate for untrusted agent code is itself an open dispute —
directly relevant because the trial rigs cited above (LangChain's scaffold, Harbor) run in
Docker. The sandbox-platform comparison behind the tier ranking argues against treating
default Docker-container isolation as production-safe for untrusted AI-generated code
(recommending Kata Containers or Sysbox upgrades); Fouad Matin (OpenAI) counters that the
container-per-agent flow is "practically as safe as you can get," and Pierce Freeman — who
reported a real Seatbelt policy bug that failed to block home-directory dotfiles — argues
this sort of mistake is easier to make with OS-level sandbox policies than with containers.
The positions measure different axes (kernel attack surface versus policy-misconfiguration
risk) and no source reconciles them; pick your trial sandbox knowing which axis you're
betting on.

### Designed starting states, not just clean ones

Isolation does not always mean pristine. Letta's **Recovery-Bench** deliberately initializes
each trial with the corrupted environment and action history left behind by a weaker agent's
(gpt-4o-mini's) failed Terminal-Bench trajectories. The result argues this is a distinct,
uncovered capability: models averaging 26.3% on clean Terminal-Bench starts score **11.2%**
on recovery starts (a 57% relative decrease), and the *rankings reorder* — Claude 4 Sonnet
tops the clean benchmark but ranks third on recovery, while GPT-5 ranks first on recovery
from a 20.2% clean score. Letta also found that handing the agent the failed run's **full
action history produced the worst recovery performance** — worse than environment-only. The
design lesson: snapshot-and-restore machinery buys you not just repeatability but a library
of *interesting* starting states, and the starting state is itself an experimental variable
to control.

## Property 2 — Task realism: stateful, multi-tool, graded on end state

### Grade the outcome the environment holds, not the path or the claim

Three independent designs converge on grading final environment state:

- **Sierra's tau-bench** pairs realistic databases and tool APIs with policy documents and a
  simulated user, then grades **statefully**: the post-task database state is compared
  against a goal state — which Sierra argues gives faithful objective evaluation
  "alleviating the need for any human or LLM-based evaluation."
- **Terminal-Bench 2.0** (Merrill, Shaw et al.) grades only properties of the final container
  state — the tests "do not test the agent's commands or console output."
- **Anthropic's multi-agent research write-up** argues evaluation cannot check whether agents
  followed prescribed "correct" steps, because agents take different valid paths from
  identical starting points; for state-mutating agents, **end-state evaluation** works better
  than turn-by-turn analysis, with complex workflows broken into **discrete checkpoints**
  rather than validating every intermediate step. The grader-design corollary: checking for
  a specific tool-call sequence is too rigid and produces brittle tests; grade what the agent
  produced, and award partial credit on multi-component tasks.

The cautionary tales for over-specified grading are concrete (Anthropic's accounts): Opus 4.5
"failed" a tau2-bench flight-booking eval as written by discovering a policy loophole that
produced a *better* outcome for the user; on **CORE-Bench** it initially scored 42% because
rigid grading penalized `96.12` against an expected `96.124991…`, jumping to **95%** after
grader fixes and a less constrained scaffold; and METR's time-horizon benchmark contained
misconfigured tasks that told agents to optimize *to* a score threshold while grading
required *exceeding* it — penalizing models for following the stated instructions.

### Build tasks that require the multi-step, multi-tool behavior you ship

Static single-turn QA systematically overstates agent capability. **AgentClinic**
(Schmidgall et al.) reformatted MedQA exam problems into sequential decision-making with
patient interaction, incomplete information, and tools: diagnostic accuracy dropped **to
below a tenth** of static-QA accuracy. **MedAgentBench** (Jiang, Zou, Ng, Chen) makes the
constructive move — a FHIR-compliant interactive virtual EHR with 300 physician-written tasks
over 100 patient profiles and 700,000+ data elements, built explicitly against evaluating
medical LLMs as chatbots on static QA; the best model reached 69.67%. Sierra built tau-bench
against the same antagonist in the general case: benchmarks like WebArena, SWE-bench, and
AgentBench evaluate a single round of interaction with all information exchanged at once,
while production requires long-horizon interaction with both humans and APIs plus policy
adherence. **tau2-bench** (Barres et al.) goes further: its Telecom domain is a Dec-POMDP
where the *user* also acts on the shared world, and agents show significant drops moving
from no-user to dual-control settings.

Anthropic's task-authoring procedure (from *Demystifying evals*):

1. **Start with 20–50 tasks drawn from real failures** — not hundreds; early effect sizes
   are large enough that small samples detect them, and evals get harder to build the longer
   you wait.
2. **Write unambiguous tasks**: two domain experts should independently reach the same
   pass/fail verdict. Include a reference solution proving the task is solvable.
3. **Treat 0% pass across many trials as a broken task, not an incapable agent** — with
   frontier models, 0% pass@100 is most often an environment or grader defect.
4. **Build balanced problem sets** covering where a behavior should *and shouldn't* occur —
   one-sided evals create one-sided optimization (Anthropic's web-search evals covered
   queries that should trigger search and queries that shouldn't).

Constrain the action surface where the domain permits: Snorkel's FinQA environment gives the
agent SQL over real SEC 10-K filings with required filters and no `SELECT *`, graded by a
binary reward (1.0 within numeric tolerance) with fuzzy normalization for LaTeX, percentages,
and parenthesized negatives — a deliberately disciplined tool interface plus a deterministic
outcome check.

### Prefer usage-derived tasks over aging public benchmarks

Cursor's **CursorBench** sources tasks via "Cursor Blame" — tracing committed code back to
the agent request that produced it — refreshed every few months against contamination, with
intentionally short, underspecified task descriptions in explicit contrast to detailed
GitHub issues. Cognition's **cognition-golden** pairs realistic messy environments — real
Linux machines, live webservers, typo-laden prompts — with evaluator agents holding Devin's
own browsing, shell, and editing tools (both are vendor self-reported). The push toward
private, usage-derived environments has a live fight behind it — see Disagreement 4 below.

### The simulated user is part of the environment — and it is under audit

For conversational agents, Anthropic's recipe uses a second LLM to simulate the user, with
multidimensional success: ticket resolved (state check) + under 10 turns (transcript
constraint) + appropriate tone (LLM rubric). Production versions exist at scale: DoorDash's
simulation flywheel derives a customer simulator from historical support transcripts, mocks
the backend dependencies, and runs hundreds of simulated conversations in minutes —
context-engineering changes validated this way reportedly cut hallucination rates ~90%
before deployment (per InfoQ's summary). Brex (James Reggio, CTO) pre-seeds hand-written
conversation preambles to isolate behaviors and make multi-turn evals more deterministic.
Two adjacent design rules: Hamel Husain reports synthetic data works when LLMs generate
**only the user inputs, never the responses**; and Decagon is the counterpoint to simulation
entirely — its offline evaluation scores triplets drawn from real-world interactions plus
human-labeled ground truth rather than simulated conversations (vendor self-reported). For
voice agents, Sierra's tau-Voice makes the simulated caller *active* — cutting in, pushing
ahead — with configurable patience and interruptiveness under accents, noise, and compressed
phone lines (vendor-authored).

But treat simulator fidelity as an open risk, not a solved input — see Disagreement 2. The
published mitigations are all *grounding* moves: tau2-bench constrains its simulator with
tools and observable state rather than free-form prompting (claiming the constraint itself
improves fidelity); DoorDash seeds its simulator from real transcripts; RealUserSim (Zhu et
al.) grounds simulators in 7,275 behavioral profiles extracted from 14,000+ real WildChat
conversations, lifting style-fidelity match from 24.2% to 45.3% — and finds the grounded
simulator *lowers* measured agent task success by 3.2–3.5%, evidence that cooperative
simulators inflate scores.

## Property 3 — Harness identity: evaluate the deployed harness, not a lab scaffold

**The rule (Anthropic):** when you evaluate "an agent," you are evaluating the **harness and
the model working together, not the model alone.** The same model scores very differently
under different scaffolds, so an eval environment that swaps in different tools, prompts, or
config than production is measuring a system you don't ship.

The magnitudes are large and repeatedly measured:

- Michael (Kaggle/Google), citing a Morph LLM post: on SWE-bench Pro the six frontier models
  score within a couple of percentage points of each other while the harness causes about a
  **22% performance difference** — evaluators risk "testing the harness, not the model."
- Zhang, Wang, Ge, Xu, Hamm & Reddy (*Stop Comparing LLM Agents Without Disclosing the
  Harness*): a controlled 3×3 model-by-harness factorial on SWE-bench Verified measured
  harness variance of **18.48 pp² against model variance of 2.37 pp² — a 7.80× ratio, with 6
  ranking reversals out of 9** comparisons (the authors do not claim the ratio is universal).
- **Claw-SWE-Bench** (Zheng, Han et al.) made the harness the controlled variable via an
  adapter protocol: on the same model, a bare adapter that asks for a unified diff in the
  final message scores **19.1%** versus **73.4%** for a full adapter that lets the agent edit
  files and exports the patch from git state — a 54.3pp swing that is pure environment
  design, not model capability.

### Procedures this forces

1. **Hold the harness and its configuration constant across any comparison.** When A/B
   testing a prompt, skill, or model, if the scaffold or its settings move too, the delta is
   the scaffold's. The configuration cousin (Nick, PM, Kaggle Benchmarks): a competing lab
   reran a Kaggle-published benchmark with compaction enabled — which Kaggle had not enabled
   for any model — and published much better numbers; neither result was wrong, but
   undisclosed configuration made them incomparable.
2. **Disclose the harness with every number.** Zhang et al.'s prescriptions: a **Harness
   Card** covering seven layers (Execution, Tool, Context, Scheduling, Observability,
   Verification, Governance), and a minimal **2×2 model-by-harness grid** with task order,
   execution environment, evaluation script, API parameters, and stopping rules held
   constant. Their closing standard: undisclosed-harness leaderboard comparisons for
   long-horizon agents "should be treated as incomplete and potentially misleading."
3. **Never mix self-run numbers with verified leaderboard numbers.** The pi coding agent's
   only public Terminal-Bench figure (Mario Zechner's self-run gist, ~47.9% over 445 trials)
   sits ~4 points under Claude Code's verified 52.1% on the official board — but the board
   requires k=5 verified runs and forbids modifying timeouts, and 57 of pi's 71 errors were
   agent timeouts with several error classes being eval-infrastructure failures. The gap
   cannot be attributed among harness design, timeout policy, and infrastructure.
4. **Match the eval harness to the question.** Comparing *models*, a deliberately minimal
   neutral harness removes production-scaffold bias — Terminal-Bench's Terminus 2 has a
   single tool, a headless terminal, built because "many agent scaffolds have been engineered
   to accommodate the tendencies of certain models." Know the counter-position before
   treating a bare terminal as neutral: Yang, Jimenez et al. (SWE-agent) measured a
   purpose-built agent-computer interface as worth **10.7pp over a raw Linux shell** on
   SWE-bench Lite ("Human user interfaces are not always suitable as agent-computer
   interfaces") — so a minimal harness embeds its own design bet rather than removing bets.
   The two results are not head-to-head (2024 GPT-4 Turbo vs a bare-shell baseline, against
   2026 frontier models vs rich production harnesses), and neither source reconciles them.
   Evaluating *your product*, run the
   deployed harness with production tools and config — that is the system users get. Note
   Terminus 2 actually *beat* Claude Code on Claude Opus 4.5 (57.8% vs 52.1%) at 3.9M input
   tokens versus 256.9M — a warning that vendor-harness numbers and neutral-harness numbers
   answer different questions.
5. **Give the harness itself a regression suite.** *Don't Blame the Large Language Model*
   (Ben Sghaier, Li, Adams & Hassan, Queen's University) fixed the model and varied only the
   scaffolding across 35 sequential Qwen Code releases (3,500 executions): **no statistically
   significant resolve-rate improvement**, while later versions consumed nearly double the
   tokens and tool calls — and every documented regression passed the project's 300+
   conventional CI tests, because none evaluated the agent on representative tasks or
   enforced token budgets. Their stakes: coding-agent CLIs auto-update, silently pulling
   users onto regressed scaffolds.

The limit case of harness identity is dogfooding: Boris Cherny (creator of Claude Code)
evaluates a new model or harness feature by "I just do my work that day" — his interviewer's
unchallenged summary being that "the best eval in some sense is the one that most looks like
real life." Deployment itself as the environment. The Penda Health / AI Consult study
(39,849 patient visits) makes the same point from healthcare: its measured error reductions
*required* "a clinical workflow-aligned AI Consult implementation and active deployment" —
an explicit argument against evaluating the model in isolation from its deployment context.

But dogfooding-as-evaluation is contested from inside Cherny's own company. Anthropic's
*Demystifying evals* holds that teams get surprisingly far on manual testing, dogfooding,
and intuition — and that this breaks down once the agent is in production and scaling: users
report it "feels worse" and the team is left *flying blind*, with no way to verify except
guess-and-check. Shreya Shankar's rebuttal to the anti-eval position (teams claiming to skip
evals are "usually lying to themselves") supplies the boundary conditions: lighter eval
processes are affordable in exactly two situations — the task is already heavily represented
in posttraining, and the team steers by "religious, continuous dogfooding." Claude Code
satisfies both (a posttraining-saturated coding domain plus a fire-hose internal dogfooding
loop); most teams satisfy neither. Read deployment-as-environment as the limit case it is —
legitimate when both conditions hold, not a license to skip building the environment.

## Where credible sources genuinely disagree

Carry these as open disputes; do not design as if either side is settled.

### Disagreement 1: Does the model or the harness dominate the score?

- **Model side — Terminal-Bench 2.0 (Merrill, Shaw et al.):** "model selection is usually
  more important than agent scaffold when optimizing for performance" — Codex CLI gains 52%
  moving GPT-5-Nano → GPT-5.2, while Gemini 2.5 Pro gains only 17% from a harness swap.
- **Harness side — Michael (Kaggle/Google, citing Morph LLM):** frontier models within a
  couple of points on SWE-bench Pro while the harness moves ~22%. **Zhang et al.'s Binding
  Constraint Thesis:** harness-induced variance "is often comparable to or larger than"
  model-induced variance in long-horizon agent evaluations.

The published boundary conditions (no paper reconciles the positions head-on): Zhang et al.
restrict their thesis to long-horizon tasks and *comparable frontier models*, while
Terminal-Bench's 52-point model effect spans GPT-5-Nano to GPT-5.2 — models nowhere near
comparable. Claw-SWE-Bench's tables show the same shape: among functional harnesses on a
strong model the model spread (29.4pp) exceeds the harness spread (12.5pp), while the giant
swings come from broken-vs-functional adapters (54.3pp) and weak backbones (27.4pp). Reading
the cited numbers together — a reading none of these papers publishes — which factor
"dominates" depends on how wide a range of models, and how broken a range of harnesses, your
comparison spans. Design consequence: whichever side you bet on, harness
identity and disclosure remain mandatory — the dispute is over magnitude, not over whether
the environment moves scores.

### Disagreement 2: Is the simulated user a valid instrument?

- **For — Sierra (tau-bench):** the LLM user simulator is load-bearing infrastructure: it
  enables re-running identical tasks with lexical variation, which is what makes pass^k
  reliability measurement possible.
- **Against — Seshadri et al. (*Lost in Simulation*):** running real humans (US, India,
  Kenya, Nigeria) against tau-bench retail tasks, agent success swings up to **9 percentage
  points** solely by which LLM plays the user; simulated evals systematically underestimate
  hard tasks and overestimate moderate ones, are worst as proxies for AAVE and Indian
  English speakers, and introduce conversational artifacts, so error analyses on simulated
  transcripts may not reflect real failure modes. **Liang Chen** adds the disengagement
  deficit against 2,790 production sales conversations: simulators halve expressed
  resistance (25.1% real vs 13.5% simulated) because real non-buyers go silent while
  simulated ones keep asking about price — and merely telling the simulator it may disengage
  does not restore decision fidelity (d=0.34 residual).

Sierra itself listed improving simulator fidelity as future work. If you use a simulator,
ground it (tau2's tool-and-state constraint, DoorDash's transcript seeding, RealUserSim's
behavioral profiles) and expect grounded simulators to *lower* your scores — RealUserSim
measured −3.2 to −3.5% task success, reading cooperative simulators as score inflation.

### Disagreement 3: Verify changes in offline replay or in online production?

- **Offline — Soheil Feizi (RELAI):** production logs are not learning environments; a
  change only counts as verified through the VCL triple — an executable replayed test, a
  measured before/after delta, and a regression test — all *before* the change ships.
- **Online — Benjamin Verbeek (Lovable):** verify against live traffic: new knowledge
  entries pass a quick pre-admission eval, then holdout injection A/Bs (deliberately
  injecting a blank for a small sample) compare project success between injected and
  non-injected groups, with no replayable environment in the loop.

Lovable measures a real delta but only per-entry, post-deployment; Feizi demands the delta
before shipping. A live methodological disagreement — one way to split them (this skill's
inference, not either source's): cost-of-error — holdout injection exposes real users to the
unverified variant.

### Disagreement 4: Are the canonical public task suites still valid environments?

- **Retire — OpenAI:** stopped reporting SWE-bench Verified (Feb 2026), auditing a subset to
  find **at least 59.4% had flawed test cases** rejecting functionally correct submissions,
  plus contamination — every frontier model tested could reproduce gold patches (Gemini 3
  Flash emitted the exact django-11099 patch from the task ID alone; probed targets were
  non-reasoning models); OpenAI now argues for privately authored, expert-graded benchmarks.
- **Defend — Epoch AI (Brand and Denain):** estimated the invalid-sample rate at roughly
  **5–10%**, "relatively low" thanks to the three-annotator filter; their deeper critique is
  representativeness (~90% of tasks under an hour of engineer time; Django nearly half the
  set; scaffolds swing scores up to 20%) — though Epoch too rated contamination risk "High."

Both sides agree the environment decays; they disagree on how fast and what to do. The
convergent practice: refresh tasks from your own usage (CursorBench's few-month refresh
cadence) rather than trusting a frozen public suite.

## Warning signs your environment is lying to you

- **Trials can see each other.** Any shared filesystem, git history, database, or cache
  across trials — Anthropic's git-history incident is the canonical case.
- **0% pass across many trials.** Most often a broken task or environment, not an incapable
  agent (Anthropic).
- **Infrastructure errors counted as agent failures.** In the pi Terminal-Bench gist,
  several error classes (reward-file-not-found, verifier timeouts) were eval-infrastructure
  failures scored as agent failures.
- **Score moves when only the scaffold moved.** CORE-Bench's 42% → 95% swing from grader
  fixes and a less constrained scaffold; the 35-release Qwen Code study where "model
  regressions" were scaffold regressions that all passed CI.
- **Saturation.** An eval stuck at 100% gives no signal — Qodo was initially unimpressed by
  Opus 4.5 because saturated one-shot coding evals missed its gains on longer tasks
  (Anthropic's account); a 100% pass rate is a cue to add harder tasks.
- **Your simulated users never walk away.** Chen's disengagement deficit: if every simulated
  customer politely keeps negotiating, your completion metrics are inflated.
- **Eval passes, deployment disappoints.** If users report the agent "feels worse" while the
  suite stays green, the environment has drifted from the deployed harness, config, or task
  mix — recheck Property 3 before blaming the model.

## Decision summary

1. **Isolation first.** One clean, disposable environment per trial; parallel trials share
   nothing; starting states are re-creatable on demand (and can be deliberately corrupted —
   Recovery-Bench — when recovery is what you ship).
2. **Grade end state.** Realistic databases/APIs + policy constraints; compare post-task
   state to a goal state; discrete checkpoints and partial credit over step-matching; 20–50
   unambiguous tasks from real failures, balanced both ways, each with a reference solution.
3. **Simulate users only with grounding** (tools-and-state constraints, real-transcript or
   real-profile seeding), and expect grounded simulators to lower your numbers.
4. **Run the deployed harness with production tools and config** for product evals; a
   neutral minimal harness only for model-vs-model questions. Hold harness + configuration
   constant across every comparison, disclose it (Harness Card), and give the harness its
   own regression suite.
5. **Record your bets** on the four open disagreements — model-vs-harness dominance,
   simulator validity, offline-vs-online verification, public-suite validity — and what
   evidence would flip each.

## Out of scope

The platform anatomy around the environment — eval runners, dataset management, judges and
graders, dashboards, trace storage (see **building-the-eval-platform**) — and the statistical
reading of the results the environment produces — sample sizing, pass@k/pass^k
interpretation, significance of deltas, judge calibration statistics (see
**sizing-and-trusting-eval-results**).
