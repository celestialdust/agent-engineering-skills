---
name: closing-the-improvement-loop
description: >-
  Use when the user asks how to close the loop between evals, production data, and
  shipping — "how do offline and online evals fit together?", "should this eval block
  the deploy?", "when do we A/B test instead of eval?", "how do production failures
  become regression tests?", "what's our eval cadence?" — or when specifying the
  end-to-end quality system for an LLM/agent product. Walks the three-layer closed
  loop as one system — offline evals gate releases, online evals read production,
  A/B/n experiments decide on business outcomes — with each layer's blind spots named
  and a fixed shipping cadence. Not for monitoring mechanics — tracing, alerting,
  dashboards, SLOs (that is monitoring-production-agents); not for designing
  user-feedback or annotation signals (that is designing-label-capture); not for
  agents running the loop autonomously — self-updating memory, skills, prompts (that
  is gating-self-improvement-loops). Stage Hint: spec-time — apply while specifying
  the quality system, before building any single eval.
---

# Closing the Improvement Loop

The decision: **how to wire three evaluation layers — offline evals, online evals, and
A/B/n experiments — into one closed system with a fixed cadence, so that quality
regressions are caught before users see them and improvements are proven on business
outcomes.** Anthropic's "Demystifying evals for AI agents" states the governing thesis as
the Swiss Cheese Model: no single evaluation layer catches every issue, so the most
effective teams combine automated evals for fast iteration, production monitoring for
ground truth, and periodic human review for calibration — an explicit argument against
relying on any single evaluation method. This skill is the procedure for assigning each
layer its one job, naming what it cannot see, and fixing the schedule on which the whole
loop turns.

The division of labor, stated once and used throughout:

- **Offline evals GATE.** They run before a change ships, on curated tasks, and they are
  the only layer allowed to block a release.
- **Online evals READ.** They score sampled production traffic asynchronously. They
  observe; they never block. Braintrust's continuous-evaluation guidance makes this a hard
  design rule: an online scorer cannot fail a deploy — production failures become gates
  only by promotion into pre-deploy/CI datasets.
- **A/B/n experiments DECIDE.** For changes whose value only shows up in user behavior,
  the experiment on a business outcome — resolution rate, activation rate, deployment
  rate — is the deciding instrument. Ben Hylak's agent-evals guide is blunt: production
  A/B tests are the only validation available for many changes that offline suites cannot
  validate.

## Step 0 — Decide how much loop you need at all

Before speccing three layers, run the boundary test, because credible practitioners
disagree about whether structured evals are worth building.

**The dogfooding position.** Boris Cherny (creator of Claude Code), asked how he evaluates
a new model or harness feature: "I just do my work that day" — no fixed suite. His team
"tried really hard... to build product evals" and found the biggest signal is intense
internal dogfooding through a single fire-hose Slack feedback channel; a hardcoded suite
would also miss newer capabilities the product grows into. Alex Reibman (AgentOps founder,
disclosed conflict — "raised to sell evals") published the polemical version the same day
Shreya Shankar published its rebuttal (September 5, 2025): "Most AI products don't need
evals... They need logging, QA, and taste," and eval vendors sell "expertise on your own
product," which they can never deliver.

**The evals position — from inside the same company as Cherny.** Anthropic Engineering's
"Demystifying evals" holds that teams get surprisingly far on manual testing, dogfooding,
and intuition, but once an agent is in production and scaling this breaks down: users
report the agent "feels worse" and the team is flying blind with no way to verify except
guess-and-check. Shankar's rebuttal ("In Defense of AI Evals, for Everyone") argues teams
claiming to skip evals are "usually lying to themselves" — noticing what feels off IS
error analysis — and states the boundary conditions under which light-rigor is affordable:
(1) the task is heavily represented in model posttraining (coding is her example), and
(2) the team steers by "religious, continuous dogfooding" with real domain expertise.
Claude Code satisfies both conditions; most newcomers fall into neither category
(Shankar).

**Test:** if your domain is posttraining-saturated AND your whole team uses the product
daily with a closed feedback loop, you may defer the machinery below and revisit at scale.
Otherwise build the loop. Then place yourself on the rigor spectrum with Toledo's
three-question gate — is the problem well-defined, does it extrapolate, do you have an
oracle? — and Hylak's litmus (asking "which 1% fails?" versus "99%, obviously"). Hylak's middle path sizes the commitment: 5–10 golden cases
("if your agent starts failing your golden cases, you do not ship"), a volume-tiered
production ladder, and 10–20% of agent-development time budgeted for evaluation —
"20 high-signal cases beats 200 low-signal ones."

## Layer 1 — The offline gate

### Build two suites with opposite target pass rates

Anthropic distinguishes two eval lifecycles:

- **Capability evals** answer "what can this agent do well?" and should **start at a low
  pass rate** — a hill to climb, targeting where the agent currently struggles.
- **Regression evals** answer "does it still handle what it used to?" and should sit at
  **nearly 100%**, flagging backsliding.

The joint between them is the **graduation rule**: after launch, a high-passing capability
eval graduates into the continuously-run regression suite — converting "can we do this at
all?" into "can we still do this reliably?" Cursor's CursorBench post confirms the split
first-party from production: offline suites measure capability; online evals catch
regressions the offline suites miss.

Start small: Anthropic argues 20–50 simple tasks drawn from real failures is a great
start — early effect sizes are large (their multi-agent research team's ~20-query starter
set detected a prompt tweak that moved success 30%→80%), and evals get harder to build the
longer you wait. Lyft states the reason the gate exists at all: offline eval is a quality
gate exactly like classical ML — "you don't want to use your users as test data."

### Decide what blocks and what merely trends

James Reggio (CTO, Brex) splits the gate into exactly two classes: evals that are
**blocking** because failure "would indicate an unacceptable regression" — these tend to
be accuracy-related — versus subjective evals (tone, coherency) that never block and are
tracked as a metric over time. Add a third class Reggio endorses (an interviewer-suggested
idea): **aspirational failing evals** — tests for capabilities you don't have yet, failing
for weeks or months until the product grows into them (the offline mirror of Anthropic's low-pass-rate capability suite).

Calibrate expectations about how hard the gate can be: GitHub Copilot runs 4,000+ offline
tests in CI plus an internal employee canary — yet degradation triggers *auditing*, not
auto-blocking, and no credible first-party account anywhere publishes a numeric eval pass
threshold that blocks CI (a verified absence across the production literature). BlackRock's
Aladdin Copilot runs its eval report every day and on every PR with nightly end-to-end
tests feeding per-team scorecards; Morgan Stanley runs a daily regression suite doing
double duty as quality maintenance and regulatory-compliance assurance. The gate is
discipline plus human judgment on the report, not a magic number.

### Layer 1 blind spots (name these in your spec)

1. **It only covers failures you already know about.** Braintrust: golden datasets only
   cover failure modes teams already knew about. Raindrop's sharper version: golden-dataset
   evals "aren't enough" for agents because the input space is combinatorial (tools ×
   memory × recursive sub-agents).
2. **The simulated user is an unvalidated instrument.** Lyft's too-polite LLM user
   simulator produced a 90% offline pass rate and a "rude awakening" in production — now
   being fixed by fine-tuning the simulator on real user verbatims. The "Lost in
   Simulation" study (Seshadri et al.) found agent success rates swing up to 9 percentage
   points depending solely on which LLM plays the user.
3. **Small suites can't see small regressions.** Statistical-power analysis (Anhaia's
   eval-set sizing work) puts detecting a 2-point delta at roughly 6,300 examples per arm;
   100-example sets detect only ~15-point swings. Your 30-case golden set gates against
   catastrophes, not drift.
4. **Suites saturate and contaminate.** Anthropic: an eval stuck at 100% gives no signal
   (Qodo was initially unimpressed by a stronger model because its one-shot evals missed
   gains on longer tasks). OpenAI retired SWE-bench Verified in February 2026 — progress
   had slowed to 74.9%→80.9% over six months, an audit of a 27.6% subset found at least
   59.4% had flawed test cases, and frontier models could reproduce gold patches from
   memory. Epoch AI disputes the magnitude (estimating 5–10% invalid samples) — but both
   sides agree contamination risk is high, which is why suites need a refresh cadence
   (below).

## Layer 2 — The online read

### The converged mechanics

Every major platform ships the same pattern: filter production traces at ingest, sample,
judge asynchronously, attach scores to traces, alert on score aggregates. Representative
published parameters: Langfuse documents a 5% sampling example at $0.01–0.10 per judge
assessment; LangSmith documents a 10% sampling-rate example with weekly spend caps that
auto-pause evaluators. Running a judge on every output "would basically double your AI
spend" (Raindrop).

How judge scores are consumed is human-gated in practice: "Measuring Agents in
Production" (ICML 2026) finds 51.6% of deployed agents use LLM-as-judge online, and every
one pairs it with human verification — judge scores above a confidence threshold
auto-accept, below-threshold outputs route to human experts, plus fixed-percentage (~5%)
human sampling even at high confidence.

The architectural convention that makes this layer feed the gate: **one scorer, two
surfaces.** Braintrust's prescription is that the *same* scorer runs in CI (on 100% of
regression cases) and online (on sampled traffic) — so an online score and an offline gate
result are commensurable.

Know the adoption reality when speccing: LangChain's n=1,340 survey found 89% of
organizations have some observability but only 52.4% run offline evals and 37.3% run
online evals. Collecting traces without evaluating them is the industry's default failure
mode; this layer is the one most teams skip.

### The coverage fight — three live positions, none reconciled

- **Evaluate everything.** Sierra runs LLM-judge Monitors over every production
  conversation, validated against hand-labeled examples with multi-model agreement.
  Decagon's Watchtower claims "every single conversation in real time" against traditional
  QA's 2–5% sampling — while publishing zero methodology.
- **Sample.** The platform default (5–10%), plus the statistical position: an anchor-set
  e-process monitor detects regressions at ~0.64× the cost of judging every item ("Who
  Drifted?", Li).
- **Error analysis first.** Hamel Husain and Shreya Shankar's evals FAQ prescribes
  reviewing 100+ traces per cycle manually (stop at saturation — ~20 fresh traces yielding
  no new failure category), with judges as validated instruments, and calls generic prefab
  metrics "an illusion of confidence."

A workable reading of the three (a synthesis of the cited positions, not something any of
them publishes): full coverage serves per-conversation compliance flagging; sampling
serves aggregate regression detection; error analysis serves discovery of failure modes
you don't have scorers for yet. Teams needing all three run all three.

### Layer 2 blind spots

1. **The judge is a model behind an API, and it drifts.** Yitao Li ("Who Drifted: the
   System or the Judge?") shows a silent judge-version bump makes every drift alarm
   ambiguous between a worse product and a changed judge — and the de-facto industry fix,
   a rolling-window z-test, false-alarms on 75% of drift-free streams. His remedy: a
   frozen human-labeled anchor set re-scored by the current judge on a steady interleave.
2. **Nobody has published the power math.** No vendor or paper maps online sampling rate
   to minimum detectable regression (verified absence across the platform docs); quoted
   rates (5%, 10%) are folklore. Treat your sampling rate as a cost decision, not a
   sensitivity guarantee.
3. **Whole-trajectory judging does not work yet.** TRAIL: the best model scored 18.3%
   joint accuracy localizing errors in agent traces on GAIA and 5% on SWE-Bench traces.
   Vendors square this with judge-in-prod adoption by judging single outputs, not whole
   trajectories.
4. **Raw judge agreement is the trap metric.** Husain/Shankar: on imbalanced data a judge
   hardcoded to always-pass looks 90–99% accurate while catching zero failures — measure
   TPR and TNR separately against held-out human labels.

## Layer 3 — A/B/n experiments on business outcomes

### When this layer decides

Offline scores and online judge scores are proxies. The experiment is the layer that
measures the thing the business actually buys: Decagon runs gated online A/B ramp-ups
tracking CSAT and resolution rate after its offline judge phase; Shopify Flow calibrated
its LLM judge on hundreds of human annotations *and* validated it against production
**activation rate**, then used the loop to close a 35% activation-rate gap in two weeks (final system: 68% cheaper,
2.2× faster than the frontier baseline); Lovable verifies each learned knowledge entry
with a blank-injection holdout — sometimes deliberately injecting *nothing* for a small
sample and comparing project success between groups. Intercom's Fin pairs a
customer-centric signal (time to first token in the messenger) with a business-centric one
(cost per interaction, correlated with cost per resolution) on every trace — engineer
Kesha Mykhailov's stated design principle.

Spec the experiment layer as the **decider**: a change that passes the offline gate and
looks fine to the online read still ships behind a ramp whose success criterion is the
business metric, when the change's value claim is behavioral (better retention, higher
resolution, more deploys) rather than correctness-shaped.

### Layer 3 blind spots

1. **The business metric's definition is itself contestable terrain.** Intercom counts an
   "assumed resolution" when a customer exits without asking more; competitor CloneDesk
   claims Fin achieves 45–53% in production versus the 76% marketed, arguing the
   didn't-escalate definition overstates success by ~25–35 points; a 500-ticket
   third-party field test measured 38% (both critics sell competing products — but the
   definitional point stands). Intercom later redefined Automation Rate = Involvement ×
   Resolution while excluding "Fin Constrained" conversations from the denominator — a
   worked example in its own docs shows the shrink lifting Resolution Rate 33%→50% with
   no behavior change. Write the metric definition into the spec before the first
   experiment, or the metric will be renegotiated after.
2. **Outcome metrics fill only part of the confusion matrix.** This is a live first-party
   fight over the coding-agent fleet metric: Cognition headlines PR merge rate (67% of
   Devin PRs merged, vs 34% a year earlier) as the quality metric, while DoorDash rejects
   acceptance/merge telemetry as ground truth because it "only ever populates two of the
   four cells" of the confusion matrix — it cannot see missed bugs — and built an
   adjudicated benchmark (DashBench: 105 cases, severity-weighted recall 53.6% vs 30.7%
   baseline) with disagreement audits instead. Neither side has conceded. Carry both: use
   the outcome metric to decide ships, and an adjudicated set to audit what the outcome
   metric cannot see.
3. **Outcome metrics can be gamed by the agent's design.** Rasa's containment analysis:
   deflection (didn't hand off) and containment (didn't need help again within 24–48h)
   are distinct; high deflection with low CSAT means you are blocking access to help, not
   resolving issues. Pair every experiment's primary outcome with a guard metric that
   catches the gamed version.

## The joints — how the layers feed each other

The loop closes through three standing pipelines; spec each one explicitly.

1. **Production failure → offline regression case.** The canonical workflow (LangChain):
   user reports bad behavior → find the trace → capture state at the failure point →
   convert to an offline test case → fix and validate against it. Braintrust adds the
   overfitting guard: promote **one representative case per failure-mode cluster**, not
   every failure. Jake Heller (Casetext, $650M exit) ran the manual version: every
   customer complaint becomes a new eval, so real failures eventually outnumber
   lab-invented ones. Cisco's operating law: every fix generates a new test, and "evals
   live in the repo, not dashboards."
2. **Capability eval → regression suite** on graduation (Anthropic, above).
3. **Online read → offline gate, never directly to blocking.** Braintrust's rule again:
   the online scorer observes; promotion into the CI dataset is the only path by which a
   production signal gains blocking power.

One genuine disagreement lives at the joints — **where verification of an improvement
should happen**:

- **Offline-replay position (Soheil Feizi, RELAI):** production logs are not learning
  environments; a fix counts as verified only via an executable test (the failure becomes
  a replayable task), a measured delta before shipping, and a regression test. Fixes
  verified only by looking at the triggering trace are "vibe-based."
- **Online-holdout position (Benjamin Verbeek, Lovable):** verify in production, against
  real user outcomes, with deliberate blank injections as controls — no replay environment
  in the loop at all.

Both correct the same failure (unmeasured changes); they disagree on whether the delta
must be measured before or after the change ships — a live methodological disagreement,
not a resolved one. A tiebreaker this skill adds (neither source publishes it): if your
blast radius is high, Feizi's ordering; if your traffic is huge and the change is
reversible per-entry, Lovable's.

A second disagreement, about the center of gravity between Layer 1 and Layer 2:
**Raindrop** argues golden-dataset evals "aren't enough" and production signals should
carry the monitoring weight; **Lyft and Databricks** treat the offline gate as
non-negotiable (Databricks' incident playbook runs an eval subset in CI on prompt changes
and the full suite on merge). Both come from production teams; neither position has won.

## The cadence — fix it in the spec

The published cadences, composited into one schedule (each row carries its source):

| Cadence | What runs | Source |
|---|---|---|
| Every PR / prompt change | Blocking offline subset | BlackRock (per-PR eval report); Databricks (CI eval subset on prompt changes) |
| Every merge | Full offline suite | Databricks incident playbook |
| Daily | Regression suite; review of low-scoring outputs | Morgan Stanley daily regression suite; BlackRock nightly end-to-end; Shreya Shankar's daily/weekly low-scorer review |
| Continuous | Online sampled judging with score alerts | Platform default (Langfuse/LangSmith) |
| Weekly | Judge canary on fixed ground truth; team data immersion; flywheel routing | Galileo (weekly canary evals); Bryan Bischof's weekly "evals party" at Hex; Shopify Flow's weekly retrain-pool routing |
| Every 2–4 weeks | Fresh error analysis on 100+ traces (criteria drift makes the judge never "done") | Husain/Shankar evals FAQ |
| Monthly | Human spot-checks on stratified production samples | Galileo |
| Quarterly, or on red flag | Full SME re-annotation + kappa cycle; rebuild rubric if expert disagreement >15% | Galileo (red flags: kappa down 3+ cycles, mean score shift >0.5, judge confidence collapsing into the 40–60% band) |
| Every few months / per model release | Refresh the offline benchmark against contamination; re-run vertical benchmarks | Cursor (CursorBench refreshed every few months); Rogo (re-runs its finance benchmark each model release) |

Two shipping-mechanics notes that ride the cadence: Anthropic's rainbow deployments —
gradually shifting traffic between old and new versions while both run, because agents are
stateful and mid-task at deploy time — remain the only published stateful-agent deployment
mechanism; and model-upgrade regressions are a recurring scheduled tax (Anthropic gives
≥60 days deprecation notice; OpenAI ≥6 months GA), so the "per model release" row is not
optional.

## Signs the loop is broken

- **Every documented regression passed CI.** The fixed-model longitudinal study of Qwen
  Code ("Don't Blame the Large Language Model," Ben Sghaier et al., Queen's University)
  held the model constant across 35 scaffold releases: no statistically significant
  resolve-rate improvement, near-double token consumption, and 300+ unit/integration/e2e
  tests of which none evaluate the agent on representative benchmarks — so every
  regression shipped green. If your CI has no agent-level eval, this is your CI.
- **Users say "feels worse" and you cannot verify.** Anthropic's named breaking point for
  the no-evals path — the team is flying blind, reduced to guess-and-check.
- **A suite pinned at 100%.** Saturation gives no signal and hides real capability
  deltas (Anthropic; the Qodo case).
- **Online judge scores green while the business metric is flat.** Either the judge
  drifted (Li), or the judge measures a proxy the experiment layer would have rejected —
  route the change through Layer 3.
- **High offline pass, immediate production failures.** Simulator-fidelity gap; Lyft's
  90%-offline "rude awakening."
- **Model upgrades take weeks of manual testing.** Anthropic's marker of a missing
  offline layer: teams with evals upgrade in days, teams without in weeks.
- **The business metric was redefined after the experiment.** The Intercom pattern;
  definitions belong in the spec, dated, before data arrives.

## Decision summary

1. Run the Step-0 boundary test (Shankar's two conditions). Both hold → defer machinery,
   dogfood with a closed feedback channel, revisit at scale. Otherwise continue.
2. Spec Layer 1: 20–50 real-failure tasks split into capability (low pass) and regression
   (~100%) suites; classify every eval blocking vs tracked (Brex); state the graduation
   rule; schedule contamination refresh.
3. Spec Layer 2: sampled async judging with the same scorer as CI; a
   confidence-threshold gate on judge scores with expert routing and fixed-percentage
   human sampling; a frozen anchor set for judge-drift detection; error analysis every
   2–4 weeks for discovery. Write down that this layer never blocks.
4. Spec Layer 3: define the business metric and its guard metric in writing (including
   what counts as a "resolution"); ramp changes whose value claim is behavioral; keep an
   adjudicated audit set for what the outcome metric cannot see (DoorDash's argument).
5. Wire the joints: failure→regression-case pipeline with one-representative-per-cluster
   dedup; online→offline promotion as the only path to blocking power.
6. Fix the cadence table into the spec — per-PR, daily, continuous, weekly, 2–4-weekly,
   monthly, quarterly, per-model-release — with a named individual per row.
7. Record which side you take on the open fights (dogfooding boundary, coverage regime,
   merge-rate vs missed-bugs, offline-replay vs online-holdout verification, signals vs
   offline gates) and what evidence would flip you.

## Out of scope

The monitoring mechanics that feed this loop — tracing, alerting, dashboards, cost/latency
SLOs — belong to **monitoring-production-agents**; designing the user-feedback and
annotation signals the loop consumes belongs to **designing-label-capture**; and letting
agents run this loop autonomously (self-updating memory, skills, prompts) belongs to
**gating-self-improvement-loops**.
