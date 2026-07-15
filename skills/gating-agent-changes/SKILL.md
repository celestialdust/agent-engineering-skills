---
name: gating-agent-changes
description: >-
  Use when the user asks how to safely ship an intelligence-affecting change to a
  production agent — a prompt, tool, harness/scaffold, retrieval, or config
  change — e.g. "how do we stop shipping agent regressions?", "should our evals block
  CI?", "how do I roll this agent change out gradually?", "do we need an A/B test or a
  canary?", "how do we know the change caused the improvement?", or "is dogfooding
  enough?". Walks the gate ladder — regression evals in CI (blocking vs auditing),
  clean-attribution A/B design, shadow mode and canaries, feature flags and
  gradual/rainbow rollouts, online evals after full traffic — with per-gate fit
  criteria, thresholds, and failure modes like regressions that pass CI. Not for
  authoring or ablating prompt text itself (that is gating-prompt-changes), and not
  for migrating to a new model version (that is staging-model-swaps). Stage Hint:
  implement-time — apply when a change to a shipped agent is ready to leave the
  developer's machine.
---

# Gating Agent Changes

The decision: **which gates a change to a production agent's intelligence — a tool, a
harness update, a retrieval change, any behavior-affecting diff — must pass before it
reaches full traffic, and what happens at each gate.**

The premise is that conventional software CI does not catch agent regressions. The
strongest evidence is *Don't Blame the Large Language Model* (Ben Sghaier, Li, Adams &
Hassan, Queen's University): holding a self-hosted model constant across **35 sequential
Qwen Code CLI releases** (3,500 executions against 50 stratified SWE-bench Verified
tasks), they found **no statistically significant improvement in resolve rate** across
continuous development, while later versions consumed **nearly double the tokens and
tool calls** — and Qwen Code carries 300+ unit/integration/e2e tests, yet "none evaluate
the agent on representative coding benchmarks or enforce budgets on token consumption
and tool usage," so **every documented regression passed CI**. One one-day release pair
(v0.1.4→v0.1.5) shipped a search-tool rewrite driving a 52% token surge at an identical
26.0% resolve rate. Run-to-run consistency (87.7% binary agreement across paired runs)
ruled out model stochasticity: the scaffold did it.

Two practitioner framings set the goal. Zach Reno (Sierra) defines the Agent Development
Life Cycle's inherited core principle as *iteratively improve without getting worse*,
with comprehensive testing scaling from dozens to thousands of tests. And James Reggio
(CTO, Brex) reports that the largest change moving from "lab or incubator" mode
to shipped agents was "avoiding regressions and having more and more increasingly robust
evals." The gates below are the procedure for that.

## Gate 0 — Decide how much gating this system deserves

Do not default to maximum rigor; the field genuinely disagrees about the floor.

**The dogfooding position.** Boris Cherny (creator of Claude Code), asked how he
evaluates a new model or harness feature: **"I just do my work that day"** — no fixed
suite. His team "tried really hard... to build product evals" and found "it's just like
so hard to build evals"; by far the biggest signal is real internal usage through a
single Slack fire-hose channel with a closed fix loop. Alex Reibman (AgentOps founder,
disclosed conflict — "raised to sell evals") published the polemic version the same day
as its rebuttal (September 5, 2025): "Most AI products don't need evals... They need
logging, QA, and taste."

**The eval-suite position — from inside the same company.** Anthropic Engineering's
*Demystifying evals for AI agents* concedes teams get surprisingly far on manual
testing, dogfooding, and intuition — but once an agent is in production and scaling,
building without evals breaks down: users report the agent "feels worse" and the team is
*flying blind*, with no way to verify except guess-and-check. Shreya Shankar's same-day
rebuttal to Reibman argues teams claiming to skip evals are "usually lying to
themselves" — noticing what feels off IS error analysis.

**The usable reconciliation is Shankar's boundary conditions.** Lighter gating is
affordable in exactly two situations: (1) the task domain is heavily represented in
model posttraining (coding is her explicit example — "someone else has already done a
large part of the evals for you"), and (2) the team steers by religious, continuous
dogfooding with real domain expertise. Claude Code satisfies both; most newcomers, per
Shankar, fall into neither category. Ben Hylak (Raindrop founder, disclosed conflict)
supplies the middle path:
**5–10 golden cases** with a hard rule — "if your agent starts failing your golden
cases, you do not ship" — plus production A/B tests for changes offline suites cannot
validate, budgeting **10–20% of agent-development time** for evaluation.

Test (a derived heuristic — this skill's operationalization, not any source's stated
criterion): if your users are external, your domain is not posttraining-saturated, or a
bad change costs money or trust before you'd notice it in your own usage — proceed to
Gate 1.

## Gate 1 — Eval suite in CI

**Split the suite by lifecycle (Anthropic, *Demystifying evals*).** *Capability evals*
answer "what can this agent do well?" and should start at a low pass rate — a hill to
climb. *Regression evals* answer "does the agent still handle what it previously
succeeded on?" and should sit near 100%. The graduation rule: after launch, a
high-passing capability eval converts into a continuously-run regression suite. Cursor's
CursorBench post confirms the split first-party: offline suites measure capability;
online evals catch the regressions offline misses.

**Seed and grow from real failures.** Anthropic argues 20–50 simple tasks drawn from
real failures is a great start — early effect sizes are large (their multi-agent
research team's ~20-query set detected a prompt tweak that moved success 30%→80%) — and
evals get harder to build the longer you wait. Then grow by incident: Databricks'
playbook makes every incident add a test case; Jake Heller (Casetext) turned every
customer complaint into a new eval until real failures outnumbered lab-invented ones;
Cisco's laws are "evals live in the repo, not dashboards" and every fix generates a new
test. Braintrust's dedup rule guards against bloat: promote **one representative case
per failure-mode cluster**, not every failure — an overfitting guard.

**What runs when — the published schedules:**

- **Databricks:** CI runs an eval *subset* on prompt changes, the *full suite*
  on merge (an explicit eval-cost control).
- **BlackRock (Aladdin Copilot, per Pedro Vicente-Valdez):** the eval report runs
  **every day and on every PR**, with nightly end-to-end tests feeding per-team
  scorecards across ~50–60 plugin-owning teams.
- **GitHub Copilot:** **4,000+ offline tests in CI** across ~100 containerized repos,
  plus an internal employee canary.
- **Morgan Stanley (via ZenML's account of an OpenAI case study):** a **daily regression
  suite** serving double duty as quality maintenance and regulatory-compliance
  assurance.

**Score consistency, not just success.** For customer-facing agents Anthropic
prescribes **pass^k** (all k trials succeed) over pass@k: 75% per-trial success across 3
trials ≈ **42% pass^3**. Mean pass rate can stay flat while per-task run-to-run
consistency collapses — on τ-bench, the best agent (GPT-4o) averaged under 50% success
yet fell to **~25% pass^8** on τ-retail, a 60% drop from pass^1 — so track pass^k
wherever consistency matters; the mean alone cannot see it.

**Gate the harness itself.** The *Don't Blame the LLM* remedy is "non-functional agentic
regression testing": run the fixed-model benchmark suite *and enforce budgets on token
consumption and tool calls* on every harness release — the two things the 300+
conventional tests never checked. The stakes are default-on: most coding-agent CLIs
auto-update, silently pulling users onto regressed releases.

**Keep the grader independent.** Google's agent-quality flywheel states the governance
rule: **"the optimizer never grades its own work"** — whatever proposes a fix never
scores it, because a self-grading optimizer learns to game the metric. Google's
companion caveat: "trust the deltas between runs more than any single number" (their own
blended 0.80 task-success score hid an ignored-revision bug until a dedicated
`revision_honored` rubric made it countable, 21%→5%).

**A live objection to the gate itself.** Raindrop argues golden-dataset offline evals
"aren't enough" for agents — the input space is combinatorial (tools × memory ×
recursive sub-agents) — and production monitoring should run on cheap signals instead;
Lyft and Databricks treat the offline gate as non-negotiable. Carry it as scope, not
license: Gate 1 passing never licenses skipping Gates 3–5.

### What your gate can actually detect

Size the suite to the effect you need to catch. A 20–50-case seed suite detects only
large effects — which is exactly why Anthropic's ~20-query set sufficed for a 30%→80%
swing. The published offline power math: detecting a **2-point** regression takes
roughly **6,300 examples per arm**, and 100-example sets resolve only **~15-point**
swings. Eugene Yan's confidence-interval version of the same law: against a <5%
defect-rate requirement, 3% observed defects on **200 samples** gives a 95% CI of
±2.4% (inconclusive — the upper bound exceeds 5%); **400 samples** shrinks it to ±1.7%
(conclusive); standard error falls with the square root of sample size, so halving the
margin means quadrupling samples. Size Gate 2 experiments with the same arithmetic. And
it is a verified absence that nobody publishes power math mapping an *online sampling
rate* to a minimum detectable regression — quoted rates (5%, 10%, 2% baseline + 20% on
risky routes) are folklore, so treat whatever Gate 5 sampling rate you pick as folklore
too.

### Disagreement: should a failing eval block the deploy?

- **Block:** Hylak's golden-case rule is absolute ("you do not ship"). Reggio (Brex)
  splits evals into **blocking** ones — accuracy-related, where failure "would indicate
  an unacceptable regression" — and subjective ones (tone, coherency) that never block
  and are tracked as metrics over time. Arize's flywheel ships CI/CD gates with
  `fail_on_regression=True`.
- **Audit:** GitHub Copilot — the largest published CI suite in this corpus — treats
  degradation as a trigger for *auditing*, not auto-blocking. And it is a verified
  absence across the production-observability literature that **no credible first-party
  account publishes a numeric eval pass threshold that blocks CI, anywhere** — quoted
  blocking gates are aspiration, not documented practice.

Carry both: the workable synthesis the sources themselves suggest is Brex's split — a
small, hard-blocking accuracy/golden tier plus a larger observational tier (tone,
coherency) that never blocks and is tracked as a metric over time.

## Gate 2 — A/B comparison with clean attribution

An A/B result is only as good as what you held constant, and for agents the scaffold is
the dominant confounder.

- Michael (Kaggle/Google benchmarks team, citing a Morph LLM post): on SWE-bench Pro the
  six frontier models score within a couple of percentage points of each other while the
  harness they run inside causes about a **22% performance difference** — evaluators
  risk "testing the harness, not the model." His colleague Nick's configuration cousin:
  a competing lab reran a Kaggle benchmark with compaction enabled — which Kaggle had
  not enabled — and published much better numbers; neither result was wrong, but
  undisclosed configuration made them incomparable.
- Zhang, Wang, Ge, Xu, Hamm & Reddy (*Stop Comparing LLM Agents Without Disclosing the
  Harness*) measured, in a controlled 3×3 factorial, harness variance of **18.48 pp²
  against model variance of 2.37 pp² — a 7.80× ratio, with 6 ranking reversals out of
  9** comparisons (they explicitly do not claim the ratio is universal). Their minimal
  valid design: **a 2×2 model-by-harness grid with task order, execution environment,
  evaluation script, API parameters, and stopping rules held constant.**

Note the sources genuinely disagree on which knob dominates in general: Terminal-Bench
2.0 (Merrill, Shaw et al.) concludes "model selection is usually more important than
agent scaffold," while the Kaggle account and Zhang et al. put the harness effect at or
above the model effect for comparable frontier models. The boundary condition the
numbers support: model choice dominates across widely different model tiers; harness
choice dominates among comparable frontier models. Either way the A/B rule is the same —
**change one intelligence-affecting variable per experiment, disclose the rest, and read
deltas rather than absolute scores.**

For live A/B: Hylak positions production A/B tests as the *only* validation for changes
offline suites cannot capture; Decagon runs gated online A/B ramp-ups tracking CSAT and
resolution rate after offline judging passes (vendor self-reported, no thresholds
published).

## Gate 3 — Shadow mode, internal canaries, and simulated soak

Between CI and real traffic, run the change where failure is free.

- **Shadow mode (Ramp, merchant classification):** the new system runs on live inputs
  but "tells us what it would do" without acting; a separate LLM judge scored
  improvement/reasonableness of each would-be decision (~99% improved), and rollout
  proceeded on a qualitative gate — "once we were confident." Fits changes to decisions
  that already have a production baseline to diff against.
- **Employee canary (GitHub Copilot):** internal usage as a soak population before
  external exposure — dogfooding repositioned as a gate stage rather than a substitute
  for the pipeline.
- **Simulated soak (DoorDash):** an LLM plays the customer against the production
  chatbot with mocked backend APIs, running hundreds of simulated conversations in
  minutes; context-engineering fixes validated this way reportedly cut hallucination
  rates **~90% before deployment** (per InfoQ's summary), with the full simulation suite
  gating launches.
- **Why bother when CI passed (Lyft):** offline eval is a quality gate exactly like
  classical ML — "you don't want to use your users as test data."

The warning attached to the simulated version comes from Lyft itself: their too-polite
LLM-simulated user produced a **90% offline pass rate and a "rude awakening" in
production**, now being fixed by fine-tuning the simulator on real user verbatims. A
soak gate built on an unvalidated simulator measures the simulator.

## Gate 4 — Feature flags and gradual rollout

**The reference flag architecture** is Claude Code's, per the CCB whitepaper — a
third-party analysis of a reconstructed source tree, not an official Anthropic statement
— which reports three mutually independent gating layers: **88+ build-time feature
flags** (compile-time macro; code physically deleted when off), **500+ runtime A/B-test
flags** (GrowthBook SDK, `tengu_*` prefix, evaluated at startup plus periodic refresh,
targeted per user/device/organization), and an identity gate (internal vs external
builds). One feature can sit behind several gates at once. The whitepaper's framing is
the useful part: the gates are **"not a security mechanism but a product-release
strategy"** — their purpose is progressive testing and rollout across user segments.
Runtime-targeted flags are what make the rest of this gate cheap: the experiment
population, the ramp, and the off-switch are all configuration.

**Ramping mechanics:**

- **Rainbow deployments (Anthropic, multi-agent research system):** gradually shift
  traffic between old and new versions *while both run*, because agents are stateful and
  mid-task at deploy time — you cannot cut over a fleet of in-flight sessions. This
  remains the only published stateful-agent deployment mechanism.
- **Progressive trust (Abridge, healthcare scribes):** progressive rollout feeding
  ~80–100M medical conversations back into eval sets, with the maxims "80/20 doesn't
  work here" and "trust is earned in drops."
- **Human-gated autonomy ramp (Hippocratic AI, vendor self-reported):** large-scale
  clinician evaluation positioned as the gate to running >95% of calls on "auto-pilot" —
  the rollout variable being autonomy share, not traffic share.
- **Rollout-tuning metrics (OpenAI, Running Codex Safely):** sandbox-block rate tracked
  explicitly as a rollout-tuning metric — pick one number that tells you whether to
  advance the ramp.

**Containment while ramped:** Databricks' incident playbook contains via
versioned-prompt rollback, human deflection, and circuit breakers — then fixes, with
every incident adding a test case (the fix lands through the same Gate-1 pipeline, and
the flag holds the blast radius while it does). For regulated deployments, the EU AI Act
compliance-architecture paper (Nannini et al.) sets the minimum posture: **versioned
snapshots of the agent's operational state** — tool catalogue, memory state, policy
bindings — at defined intervals, plus continuous behavioral monitoring against those
baselines.

## Gate 5 — Online evals after full traffic

Full rollout is where a different instrument takes over. Cursor's split again: offline
suites measure capability; **online evals catch regressions offline suites miss**.

- **Online scores watch; CI blocks.** Braintrust's architectural rule: an online scorer
  cannot block a deploy; production failures become gates only by promotion into
  pre-deploy/CI datasets. Its companion convention: the *same* scorer runs in CI (100%
  of regression cases) and online (sampled traffic) — one artifact, two surfaces.
- **Cheap behavioral signals beat elaborate scores for detection.** Uber (via Arize
  Observe conference notes, secondhand) watches average turns per session — it jumped
  from ~4 to 15–20 when their agent broke.
- **No single layer suffices.** Anthropic's Swiss Cheese Model: combine automated evals,
  production monitoring, A/B testing, user feedback, transcript review, and human
  studies, so a failure that slips one layer is caught by another. Their human testers
  caught what every automated layer missed — early agents consistently preferring
  SEO-optimized content farms over authoritative sources.

**When the online score alarms, verify the alarm itself.** The de-facto rolling z-test
false-alarms on **75% of drift-free streams**; raw thresholds "create frequent false
alarms from short-lived spikes," so Braintrust prescribes SLO burn rates instead. The
only published statistical fix is the anytime-valid **anchor-set e-process monitor**
(the *Who Drifted? System or Judge?* paper, ~0.64× the cost of judging every item) —
"who drifted?" because a quality-score alarm cannot by itself distinguish a regressed
system from a drifted judge, which the anchor set exists to disentangle. No platform
has adopted it yet.

### Disagreement: how much traffic gets judged?

Three unreconciled first-party positions on coverage — do not treat sampling as settled:

- **Evaluate everything:** Sierra runs LLM-judge Monitors over every production
  conversation (validated against hand-labeled examples, multi-model agreement,
  reasoning surfaced per flag); Decagon's Watchtower claims "every single conversation
  in real time" against traditional QA's 2–5% sampling — but publishes zero methodology.
- **Sample:** the platform default (Langfuse and LangSmith document 5–10% example
  rates), plus the statistical position — the anchor-set e-process monitor detects
  regressions at ~0.64× the cost of judging every item.
- **Error analysis first:** Hamel Husain & Shreya Shankar prescribe reviewing **100+
  traces per cycle** (stopping at saturation, ~20 traces with no new failure category),
  judges as validated instruments (TPR/TNR on held-out labels, weekly maintenance), and
  call generic prefab metrics "an illusion of confidence."

The reconciliation sketch (unwritten by any source): full coverage serves
per-conversation compliance flagging; sampling serves aggregate regression detection;
error analysis serves discovery. Teams needing all three run all three.

### Disagreement: which fleet metric certifies the rollout?

- **Cognition** headlines **PR merge rate** (67% of Devin PRs merged vs 34% a year
  earlier) as the fleet quality metric.
- **DoorDash** rejects acceptance/merge telemetry as ground truth — it "only ever
  populates two of the four cells" of the confusion matrix, blind to missed bugs — and
  built DashBench (105 adjudicated cases; severity-weighted recall 53.6% vs 30.7%
  baseline) with disagreement audits between human feedback, production behavior, and
  agent judges.

Both are first-party production positions. If your rollout metric is an
acceptance-shaped number, DoorDash's objection applies to it: it cannot see the failures
users silently absorbed.

## Tradeoff axes

| Gate | Signal latency | Cost per change | Attribution | What it cannot see |
|---|---|---|---|---|
| CI eval suite | Minutes | Eval-suite compute (Databricks runs subsets to control it) | Clean if one variable changed | Failure modes not yet in the suite; simulator gaps |
| A/B in production | Days | Real user exposure on one arm | Clean only with the 2×2 discipline (Zhang et al.) | Rare/slow failures below the experiment's power |
| Shadow / canary / simulated soak | Hours–days | Duplicate inference; judge cost | Diff against live baseline | Action-dependent effects (shadow never acts); simulator bias (Lyft) |
| Flagged gradual rollout | Days–weeks | Two versions running (rainbow) | Confounded by ramp population | Whatever your rollout metric doesn't encode (DoorDash's objection) |
| Online evals | Continuous | Sampled or full judging (contested — see Gate 5) | Weakest — everything changes at once | Regressions below sampling power (which no one has published math for); and they must not block (Braintrust) |
| Dogfooding | Immediate | Near zero | None | Everything outside employees' usage distribution (Cherny's own caveat: fixed usage misses new capabilities) |

## Signs your gating is broken

- **Your regressions pass CI.** The *Don't Blame the LLM* signature: hundreds of green
  conventional tests, no benchmark-based eval, no token/tool-call budget — and a 52%
  token surge ships in a one-day release. Add agentic regression tests and budget
  assertions.
- **Offline says 90%, production disagrees.** Lyft's rude awakening — your gate's
  simulated user is too cooperative. Validate the simulator against real verbatims
  before trusting the gate.
- **You attributed a scaffold's delta to your change.** Any comparison where harness,
  configuration (compaction, timeouts), and model moved together is incomparable —
  Kaggle's anecdote and Zhang et al.'s 7.80× ratio both.
- **The proposer grades its own change.** Google's rule violated — expect gamed metrics,
  not improvement.
- **Your online judge blocks deploys.** Braintrust's rule inverted; promotion into CI is
  the sanctioned path from production failure to gate.
- **A permanent 100% pass rate.** Anthropic: a saturated eval gives no signal and makes
  real capability changes look like noise — graduate it and add harder capability tests.
- **Users are on versions you never gated.** Auto-update defaults silently pull the
  fleet onto new releases (*Don't Blame the LLM*) — pin or gate the update channel.

## Decision summary

1. Run Gate 0: if Shankar's two conditions (posttraining-saturated domain + religious
   expert dogfooding) both hold, Hylak's floor still applies — 5–10 golden cases and
   the do-not-ship rule. Otherwise build the full ladder.
2. Gate 1: split regression (near-100%, blocking per Brex's accuracy tier) from
   capability (low pass rate, non-blocking); seed 20–50 cases from real failures —
   knowing a suite that size catches only large effects; grow one representative case
   per incident cluster; add harness-level budget and benchmark tests; use pass^k where
   consistency matters.
3. Gate 2: one variable per experiment; hold harness and configuration constant or run
   the 2×2 grid; read deltas.
4. Gate 3: shadow or simulate before exposing users — and validate the simulator itself.
5. Gate 4: put the change behind a runtime-targeted flag; ramp gradually (rainbow if
   sessions are stateful); pick one rollout-tuning metric; keep versioned rollback and
   operational-state snapshots ready.
6. Gate 5: same scorers online, watching not blocking; pick a coverage regime
   deliberately (judge everything for compliance flagging, sample for aggregate
   regression detection, error-analyze for discovery — all three if you need all
   three); rule out judge drift and false alarms before believing a score alarm; cheap
   behavioral signals for fast detection; promote every production failure back into
   Gate 1.
7. Record which side of the open disagreements you took — dogfooding floor, block vs
   audit, offline-suite sufficiency (Raindrop vs Lyft/Databricks), coverage regime,
   merge-rate vs missed-bugs — and what evidence would flip you.

## Out of scope

Authoring, ablating, and version-controlling the prompt text itself (see
**gating-prompt-changes**), and the protocol for swapping the underlying model version —
notice windows, side-by-side re-evaluation, migration mechanics (see
**staging-model-swaps**).
