---
name: running-trace-error-analysis
description: >-
  Use when the user asks how to do error analysis on agent traces — "my agent fails in
  production and I don't know why," "how many traces should I read," "how do I cluster
  agent failures," "which failures should I fix first," "should an LLM triage my
  traces," or "how do I turn production failures into tests." Walks the recurring
  trace-reading cycle: reading full traces with a saturation stopping rule, clustering
  failures into a taxonomy (derive vs import), attributing clusters to environment vs
  grader vs model, prioritizing fixes by frequency and impact, and promoting one
  representative case per cluster into regression tests. Not for localizing a specific
  live regression to a stack layer after a deploy or model swap (that is
  bisecting-production-degradation), and not for setting up tracing itself — spans,
  instrumentation, OTel conventions (that is instrumenting-agent-traces). Stage Hint:
  implement-time — run as a recurring cycle once the agent has real traffic.
---

# Running Trace Error Analysis

The decision: **how to run the recurring discipline of reading your agent's traces —
how many to read, when to stop, how to cluster what you find, and which clusters to fix
first.** This is not optional hygiene. LangChain's framing: with normal software the code
is the source of truth; with agents **the traces are the source of truth** — "you don't
know what your agent will do until your users use it." And the empirical base rate says
the reading is still done by people: 74.2% of deployed agents rely primarily on
human-in-the-loop evaluation (Measuring Agents in Production, ICML 2026), and in the
largest real-session coding-agent study (Notre Dame/Vanderbilt/Google; 20,574 sessions),
**91.5% of visible failure resolutions required explicit developer pushback** — today
the human is the de facto anomaly detector. The research consensus across the trace-
analysis literature (Transluce's Docent report and its peers): observability's
highest-value output is not dashboards but **systematic trace analysis that attributes
failures to scaffold vs model vs environment**.

## Step 0 — Decide who reads: you, not an LLM (yet)

The tempting shortcut is pointing a long-context model at raw traces and asking it to
find the failures. TRAIL (Patronus AI) tested exactly this on 148 human-annotated
GAIA/SWE-Bench traces (1,987 spans, 841 errors): the best model (Gemini-2.5-Pro) reached
**18.3% joint localization+categorization accuracy on GAIA and 5% on SWE-Bench**; o3
managed 9.2%; 3 of 8 models overflowed their context on full traces; and performance
anticorrelates with trace length (Spearman −0.508). Whole-trace LLM triage does not
work yet. This is also why the 51.6% of teams running LLM-as-judge in production is not
counter-evidence — they judge *single outputs and observations*, not whole trajectories.

What LLM assistance *is* good for is narrowing what you read: Transluce's Docent (March
2025 report) uses summarization of key moments, LM-powered search, and clustering
(LLM-proposed centroids optimized for mutual exclusivity) to make transcripts that run
to hundreds of thousands of tokens navigable. The human-judgment line is this skill's
own: use LLMs as a reading aid; do not outsource the verdicts.

One caveat keeps that line honest. TRAIL's negative result covers *open-ended
whole-trace triage*; shipped production pipelines do run agent-driven clustering over
already-flagged signals with human gates. Cisco's pipeline hands the clustering to a
triage agent (LangSmith MCP + Jira MCP) that groups thousands of thumbs-down/errored
signals into 3–10 real issues, with a coding agent drafting fixes and humans approving
only the writes; LangSmith Engine (public beta May 2026) is the productized version —
it audits traces, clusters failures into named issues, and drafts PRs, human-gated at
every merge. The humans-cluster default in steps 1–7 below is the conservative reading
of the evidence; Cisco's pattern moves the human from doing the clustering to gating
its outputs.

## The cycle

### 1. Assemble the reading queue

Draw from three pools, not one:

- **Flagged traces** — user reports, thumbs-downs, errored runs. Cisco's production
  pipeline starts here: every thumbs-down or errored trace enters triage.
- **Cheap-signal hits** — Raindrop's workshop position is that signals (tool error
  rate, latency spikes, user regenerations, regex-detected frustration, trained binary
  classifiers for refusal/task failure) become useful "as soon as you have a few
  hundred events and can no longer read all of them"; they point you at which traces
  to read. Uber's example signal (via Arize Observe conference notes, secondhand):
  average turns per session jumped from ~4 to 15–20 when their agent broke.
- **A random sample** — this skill's own hedge, not a sourced procedure: flagged
  traces sample only the failures users bother to report, so include unflagged
  traffic in the queue. The nearest sourced habit is Anthropic's grader-design
  guidance ("Demystifying evals for AI agents"): **you won't know if your graders
  work unless you read many transcripts and grades**, and Anthropic does not take
  eval scores at face value until someone digs into the details — an argument for
  reading beyond whatever a single flag or score surfaces.

### 2. Read whole traces; grade the outcome, not the transcript's claim

Anthropic's definitional line: the **transcript** is the full record of the trial —
outputs, tool calls, reasoning — while the **outcome** is the final state of the
environment. A flight-booking agent may say "Your flight has been booked"; the outcome
that matters is whether a reservation exists in the database. The base rate that makes
this non-negotiable: in the 20,574-session coding-agent study, **inaccurate
self-reporting (false success claims) is 22.6% of misalignment episodes**. A trace that
declares success is not evidence of success — verify end state before labeling.

### 3. Cadence and stopping rule

The published numbers for the reading cadence come from Hamel Husain and Shreya
Shankar's LLM-evals FAQ:

- **Review 100+ traces per analysis cycle.**
- **Stop at saturation: ~20 consecutive traces yielding no new failure category.**

The stopping rule is the load-bearing part: it converts "read some traces" into a
procedure with a defined end. If you hit 100 traces and new categories are still
appearing every few traces, keep going — you have not mapped the failure surface.
The same FAQ's antagonist position: generic prefab metrics (hallucination scores,
toxicity dashboards bought off the shelf) are "an illusion of confidence" — the
categories must come from *your* traces.

### 4. Cluster the failing traces into failure modes

Group the failing traces into named failure modes. Two quality bars from the sources:

- **Clusters must be mutually exclusive** — Docent's clustering explicitly optimizes
  LLM-proposed centroids for mutual exclusivity, because overlapping categories make
  frequency counts meaningless.
- **Aim for a handful of real problems, not a ticket per trace.** Cisco's triage
  pipeline clusters thousands of thumbs-down signals into **3–10 real issues** — their
  phrasing: 3–10 problems, not a thousand Jiras. (In Cisco's pipeline that clustering
  is done by a triage agent with humans gating the writes — see Step 0's caveat; the
  3–10 target holds whichever side of that line you sit on.)

**Derive your own taxonomy or import a published one?** The published taxonomies are
useful as a starting vocabulary, with a documented caveat:

- **MAST** (Berkeley; Cemri, Pan, Yang et al.) — 14 failure modes in 3 categories,
  built from 1,600+ annotated traces across 7 multi-agent frameworks (taxonomy
  developed at inter-annotator Cohen's kappa 0.88). Measured shares: System Design
  Issues 43.8% (step repetition 15.7%, unaware of termination conditions 12.4%,
  disobey task specification 11.8%), Inter-Agent Misalignment 32.0% (reasoning-action
  mismatch 13.2%, task derailment 7.4%), Task Verification 23.5% (incorrect
  verification 9.1%, no/incomplete verification 8.2%). Fit: multi-agent systems.
- **TRAIL's three-tier taxonomy** (Reasoning; System Execution; Planning/Coordination)
  — in its data, formatting + instruction non-compliance alone are ~42% of errors.
  Fit: single-agent tool-use traces.
- **The coding-agent misalignment taxonomy** (20,574 sessions): developer constraint
  violation 38.3%, misread intent 27.0%, false success claims 22.6%, faulty
  implementation 17.8%, wrong project diagnosis 11.6%, self-initiated overreach 10.2%.
  Fit: coding agents with humans in the loop.

The caveat, stated on MAST's own terms: MAST-Data comes mostly from benchmark tasks on
2024–25 frameworks, and the coding-agent study found a **very different distribution**
— failure distributions are domain-specific. So the fit criterion is: **import a
taxonomy as a first-pass labeling vocabulary if your domain matches its data; expect
your own clusters to diverge from it, and let them.** A taxonomy you copied but whose
frequencies you never measured on your own traces is prefab-metric theater.

### 5. Attribute each cluster: environment, harness/grader, or model

The single most valuable move in the whole cycle, because the cheap fixes hide here.
Three attributions, with evidence that each is common:

- **Environment/scaffold bugs.** Docent's headline finding: on InterCode CTF, GPT-4o's
  solve rate rose from 68.6% to 78% (+9.4pp) *purely from fixing scaffold and
  environment issues the trace analysis surfaced* — the measured scores were
  substantially confounded by environment bugs, not model ability.
- **Task/grader bugs.** Anthropic's diagnostics: a **0% pass rate across many trials
  (0% pass@100) most often signals a broken task, not an incapable agent**; and
  CORE-Bench initially scored Opus 4.5 at 42% due to rigid grading (penalizing `96.12`
  against expected `96.124991…`) — fixed graders and a less constrained scaffold took
  it to 95%.
- **System/organizational design.** MAST's central claim names its antagonist: most
  multi-agent failures arise from **organizational design and coordination, not model
  limits** — against the "wait for better models" position. Evidence: on identical
  models, ChatDev gained +9.4% task success from workflow adjustments and +15.6% from
  enhanced verification. (AgentTelemetry — AIware 2026, single-author, unreplicated —
  adds a frequency datum: on 112 SWE-bench Lite instances, reasoning loops accounted
  for 75% of agent failures, 95% CI [66%, 82%].)

Only what survives these three attributions is a genuine model-capability gap. If a
counterfactual check is feasible (Docent uses cached VM snapshots to re-run from the
failure point), use it to confirm the attribution before investing in a fix.

### 6. Prioritize fixes by frequency × impact

- **Frequency** is the cluster share you just measured — the reason mutually exclusive
  clusters matter. MAST's percentages are the model of the form: you should be able to
  say "step repetition is 15.7% of our failures."
- **Impact** is severity, and the coding-agent study supplies the operative split:
  **90.5% of misalignment episodes cost effort and trust rather than irreversible
  damage**. A rare cluster that destroys state or user trust outranks a frequent
  cluster that costs a retry. Rank clusters on both axes; fix top-right first.
- **Tiebreaker: attribution cost.** Environment and grader bugs (step 5) are typically
  the cheapest fixes with the largest measured swings (+9.4pp for scaffold fixes at
  Docent; 42%→95% for grader fixes at CORE-Bench) — take them before prompt surgery
  or model changes.

### 7. Close the loop: clusters become regression tests

The canonical coupling workflow (LangChain/Braintrust): bad behavior reported → find
the production trace → capture state at the failure point → convert to an offline test
case → fix and validate against it. Two rules from Braintrust's version:

- **Promote one representative case per failure-mode cluster, not every failure** —
  the explicit overfitting guard. Your regression suite should mirror your taxonomy,
  not your incident log.
- **The same scorer runs in CI (100% of regression cases) and online (sampled
  traffic)** — one artifact, two surfaces.

Cisco's laws for the same loop: "evals live in the repo, not dashboards," and **every
fix generates a new test**. Anthropic's sizing guidance agrees on the entry cost:
**20–50 simple tasks drawn from real failures is a great start** — their multi-agent
research team began with ~20 queries representing real usage, enough to detect a single
prompt tweak moving success from 30% to 80%. Early effect sizes are large; small
samples suffice. The ceiling on that: eval-set power math (anhaia's sizing analysis)
shows 100-example sets reliably detect only ~15-point swings, and ~6,300 examples per
arm are needed to resolve a 2-point delta — a 20–50-task suite stops detecting
regressions once effect sizes shrink.

### 8. Automate classification only after the taxonomy stabilizes

Once clusters are stable across cycles, an LLM judge can label *new* traces against
your *existing* taxonomy — a much easier job than open-ended triage (which step 0
ruled out). MAST's own annotation pipeline (o1 + few-shot examples) reaches 94%
accuracy (kappa 0.77 vs human experts) — that is what makes a taxonomy usable as an
automated trace classifier in a monitoring stack. Two disciplines from Hamel Husain
and Shreya Shankar: treat judges as **validated instruments** — measure TPR/TNR against
held-out human labels, and maintain them weekly.

For the runtime gate, use the design documented across every surveyed team running
LLM-judge online (Measuring Agents in Production): **judge scores above a confidence
threshold auto-accept; below-threshold routes to human experts; plus fixed-percentage
(~5%) human sampling even at high confidence.** 51.6% of deployed agents run
LLM-as-judge online, and every one pairs it with human verification. And mind the cost
line from Raindrop: running an LLM judge on every output "would basically double your
AI spend" — sample, or use trained binary classifiers for the high-volume signals.

The automation does not retire the human cycle. Steps 1–7 keep running — the judge
only handles traffic the taxonomy already explains; saturation on *new* categories is
still found by reading.

## Tradeoff axes: the four reading instruments

| Instrument | Cost | What it catches | Known limit |
|---|---|---|---|
| **Human trace reading** | Highest per trace; bounded by the ~20-trace saturation rule | New failure categories; attribution to scaffold/grader/model | Doesn't scale past "a few hundred events" (Raindrop's threshold) without help |
| **LLM whole-trace triage** | High | — | 18.3%/5% joint accuracy (TRAIL); context overflow on long traces; not viable today |
| **LLM judge on single outputs, vs your taxonomy** | $0.01–0.10 per assessment (Langfuse's figure); doubles spend at 100% coverage (Raindrop) | Known failure modes at scale (94% accuracy when calibrated, per MAST) | Only labels categories you already found; needs TPR/TNR validation and weekly maintenance |
| **Regex / trained binary classifiers** | Cheapest | Frustration, refusal, task-failure spikes — queue pointers | No attribution; Claude Code's leaked frustration regex ("WTF", "this sucks") is the existence proof, not a triage tool |

## Where credible sources genuinely disagree

Carry these into your process design rather than expecting a settled answer.

### Disagreement 1: Evaluate everything vs sample vs error-analysis-first

Three live positions on how much production traffic the quality loop should touch:

- **Evaluate everything** — Sierra runs LLM-judge Monitors over every production
  conversation (validated against hand-labeled examples, multi-model agreement,
  reasoning surfaced per flag); Decagon's Watchtower claims "every single conversation
  in real time" against traditional QA's 2–5% sampling — while publishing zero
  methodology, and its own engineering post validates judges on human-audited subsets.
- **Sample** — the platform default (Langfuse and LangSmith document 5–10% sampling
  examples), and the statistical position: an anchor-set e-process monitor detects
  regressions at ~0.64× the cost of judging every item ("Who Drifted?" paper).
- **Error analysis first** — Hamel Husain and Shreya Shankar: the 100+-trace human
  reading cycle with saturation stopping, judges only as validated instruments, and
  prefab full-coverage metrics dismissed as "an illusion of confidence."

No source reconciles the three. A workable reading of the cited evidence — not a claim
any of them publishes — is that full coverage serves per-conversation compliance
flagging, sampling serves aggregate regression detection, and error analysis serves
discovery; teams needing all three run all three. This skill owns the third regime.

### Disagreement 2: Formal cycles vs dogfooding — from inside the same company

- **Anthropic Engineering ("Demystifying evals for AI agents")**: teams get
  surprisingly far on manual testing, dogfooding, and intuition, but once an agent is
  in production and scaling, building without systematic evaluation breaks down — users
  report the agent "feels worse" and the team is flying blind.
- **Boris Cherny (creator of Claude Code)**: the team "tried really hard... to build
  product evals" and found it "just like so hard"; his evaluation of a new model or
  harness feature is "I just do my work that day," with real internal usage through a
  Slack feedback channel as by far the biggest signal — and anchoring on a fixed suite
  risks missing newer capabilities.

Same company, opposite prescriptions. The practical hedge: Cherny's position still
depends on a tight human feedback loop over real usage — which is this skill's step 1
queue by another name — so the dispute is over how much *formal* structure the reading
cycle needs, not whether humans read the failures.

### Disagreement 3: Are trace-derived golden datasets the point?

- **Raindrop's position**: golden-dataset evals "aren't enough" for agents — the input
  space is combinatorial (tools × memory × recursive sub-agents) — so production
  monitoring should run on cheap signals, with datasets a secondary artifact.
- **Lyft's position** (Interrupt 2026): offline eval is a quality gate exactly like
  classical ML — "you don't want to use your users as test data" — with the regression
  suite as the non-negotiable output of failure analysis.

Both come from production teams. If you ship to end users at scale, Lyft's gate
argument is hard to dodge; Raindrop's warning stands as a ceiling on how much coverage
you should *expect* from any suite your trace reading produces.

## Warning signs you are running the cycle wrong

- **You trust the transcript's success claim.** False success claims are 22.6% of
  coding-agent misalignment episodes; grade end state, not the agent's say-so.
- **You promoted every failing trace into the regression suite.** Braintrust's dedup
  rule exists because that overfits the suite to incidents; one representative per
  cluster.
- **Your categories came from a vendor dashboard, not your traces.** The prefab-metric
  "illusion of confidence" (Hamel Husain & Shreya Shankar).
- **You imported MAST/TRAIL percentages as your own.** Failure distributions are
  domain-specific — the coding-agent study's distribution looks nothing like MAST's.
- **You pointed an LLM at raw traces and believed its triage.** 18.3% joint accuracy
  at best (TRAIL); use LLMs to search and summarize, humans to conclude.
- **You blamed the model before checking the environment and grader.** The measured
  swings from scaffold fixes (+9.4pp), grader fixes (42%→95%), and workflow/
  verification changes (+9.4%/+15.6%) all came without touching the model. 0% pass@100
  means a broken task.
- **You have no stopping rule.** Either you read five traces and declared victory, or
  you read indefinitely without clustering. Saturation (~20 traces, no new category)
  is the exit condition; 100+ per cycle is the floor.
- **Fixes don't generate tests.** Cisco's law: every fix generates a new test —
  otherwise next quarter's cycle rediscovers this quarter's failures.

## Decision summary

1. Humans read; LLMs assist with search, summarization, and clustering — never
   whole-trace verdicts (TRAIL: 18.3%/5%). Production pipelines that let an agent
   cluster flagged signals (Cisco, LangSmith Engine) keep humans gating the writes.
2. Queue = flagged traces + cheap-signal hits + a random sample.
3. Read full traces, grade outcomes against end state.
4. Cadence: 100+ traces per cycle; stop at ~20 consecutive traces with no new failure
   category (Hamel Husain & Shreya Shankar).
5. Cluster notes into mutually exclusive failure modes — 3–10 real issues (Cisco), not
   a ticket per trace; use published taxonomies (MAST, TRAIL, the coding-agent
   taxonomy) as vocabulary only, expecting your distribution to differ.
6. Attribute every cluster — environment, grader/task, system design — before blaming
   the model; the cheap large-swing fixes live in the first three.
7. Prioritize by frequency × impact (90.5% of episodes are effort/trust-only — weight
   the irreversible ones accordingly), taking cheap attributions first.
8. Promote one representative per cluster into a regression test; 20–50 tasks from
   real failures is a real suite (Anthropic); every fix adds a test (Cisco).
9. Once the taxonomy is stable, automate labeling with a calibrated judge (94%
   accuracy is achievable per MAST) validated on TPR/TNR and maintained weekly — and
   keep the human cycle running for discovery.
10. Record which side of the coverage and dogfooding disputes your process bets on,
    and what evidence would flip you.

**Out of scope:** localizing a specific production regression to a stack layer after a
deploy, model swap, or scaffold update (see bisecting-production-degradation), and the
instrumentation that produces the traces in the first place — spans, semantic
conventions, capture policy (see instrumenting-agent-traces).
