---
name: building-the-eval-platform
description: >-
  Use when the user asks how to stand up eval infrastructure for an AI agent or LLM
  product — "how do we build an eval pipeline?", "turn our production traces/failures
  into a test set", "wire evals into CI", "set up regression alerts on quality",
  "what should our eval dashboard show?", "who should own evals?", or "should we buy
  an eval platform or build one?" Walks the five-part build in order: curating
  datasets from production usage, offline replay suites gating releases, wiring one
  scorer artifact across CI and sampled online traffic, alert design, and dashboards
  — plus team ownership and build-vs-buy, with sampling rates, costs, and cadences
  from shipped systems. Plumbing, not judging: not for picking or calibrating a
  grader (code assert vs LLM judge — see choosing-and-calibrating-graders) and not
  for making an eval sandbox faithful to production. Stage Hint: implement-time —
  apply when the agent
  already exists and you are building the measurement infrastructure around it.
---

# Building the Eval Platform

The decision: **what eval infrastructure to build, in what order, and who owns each
piece.** The shape of the target is converged across vendors and practitioners.
Braintrust names three pillars — trace everything, measure quality with evals, catch
issues early — with a stated workflow of surfacing patterns in production, turning
them into evals, and improving with every release. Langfuse calls the same thing "the
full LLM engineering loop": observability, prompts, evals, experiments, and human
annotation in one connected workflow. Harrison Chase (LangChain) states the unifying
premise: "the traces you generate for AI observability are the same traces that power
your evaluations, forming a unified foundation." The rationale for building multiple
layers at all is Anthropic's **Swiss Cheese Model**: no single evaluation layer
catches every issue, so the most effective teams combine automated evals for fast
iteration, production monitoring for ground truth, and periodic human review for
calibration. This skill is the build procedure for that loop, part by part.

The adoption data says most teams stall between collecting and acting: LangChain's
State of Agent Engineering survey (1,340 respondents, late 2025; vendor-authored)
found **89% of organizations have some observability and 62% detailed tracing, but
only 52.4% run offline evals and 37.3% run online evals**. The gap this skill closes
is that middle: traces exist; the machinery that turns them into decisions doesn't.

## Step 0 — Size the build before starting it

Do not default to the full platform. The field genuinely disagrees about how much
eval infrastructure a team needs, and the disagreement has usable boundary
conditions.

- **The anti-build position, from strong sources.** Boris Cherny (creator of Claude
  Code) answers "how do you evaluate a new model or harness feature?" with **"I just
  do my work that day"** — his team "tried really hard... to build product evals" and
  found "it's just like so hard to build evals"; by far the biggest signal is real
  internal usage fed through a single Slack feedback channel. Alex Reibman (founder
  of AgentOps, disclosed conflict — he "raised to sell evals") published "Evals are a
  scam" (September 5, 2025): "Most AI products don't need evals... They need logging,
  QA, and taste," and eval vendors "are trying to sell you something they will never
  be able to deliver: expertise on your own product."
- **The build position.** Anthropic's *Demystifying evals for AI agents* concedes
  teams get surprisingly far on manual testing, dogfooding, and intuition — and then
  breaks the concession: once the agent is in production and scaling, users report it
  "feels worse" and the team is *flying blind* with no way to verify except
  guess-and-check. The payoff Anthropic quantifies: teams without evals face **weeks**
  of testing when a more powerful model ships; teams with evals upgrade in **days**.
  Shreya Shankar's same-day rebuttal to Reibman argues teams claiming to skip evals
  are "usually lying to themselves" — dogfooding and noticing what feels off *is*
  error analysis.
- **The boundary conditions (Shankar).** Lighter eval processes are affordable in
  exactly two situations: (1) the task is heavily represented in model posttraining
  (her example: coding — "someone else has already done a large part of the evals for
  you"), and (2) the team has enough domain expertise to steer by "religious,
  continuous dogfooding." Cherny's practice satisfies both; most teams satisfy
  neither.
- **The middle path (Ben Hylak, founder of eval company Raindrop, disclosed
  conflict).** Start with **5–10 golden cases** ("if your agent starts failing your
  golden cases, you do not ship"), climb a volume-tiered ladder as traffic grows, and
  budget **10–20% of agent-development time** for evaluation. His pruning rule: "20
  high-signal cases beats 200 low-signal ones."

The sizing test: if you are pre-production, in a posttraining-saturated domain, with
deep domain expertise on the team — dogfooding plus a feedback channel may genuinely
be your eval platform for now, and Anthropic's own history supports staging it
(Claude Code started with fast iteration on user feedback, then added evals — first
for narrow areas like concision and file edits, later for complex behaviors like
over-engineering). Everyone else: build, in the order below, because Anthropic warns
**evals get harder to build the longer you wait** — you end up reverse-engineering
success criteria from a live system.

## Part 1 — The dataset layer: curate from production, not from imagination

The datasets are the platform's foundation and the part most teams get wrong by
making it synthetic.

**Source tasks from real failures.** Anthropic's roadmap argues directly against the
belief that you need hundreds of tasks: **20–50 simple tasks drawn from real failures
is a great start**, because early effect sizes are large enough for small samples to
detect. Their multi-agent research team's concrete number: they began with **~20
queries representing real usage**, where a single prompt tweak boosted success from
30% to 80% — a swing a 20-query sample detects easily. Jake Heller (Casetext/
CoCounsel, acquired for $650M) scaled the same way: ~a dozen tests matched to real
customer inputs, then 50, then 100 with a hold-out set — and **every customer
complaint becomes a new eval**, so real failures eventually outnumber lab-invented
ones.

**Wire the trace-to-dataset path.** The canonical workflow (LangChain): user reports
bad behavior → find the production trace → capture state at the failure point →
convert to an offline test case → fix and validate against it. Braintrust productizes
this as *trace-to-dataset* — regression tests built from real failures and edge cases
*rather than synthetic examples* — and adds the load-bearing dedup rule: promote
**one representative case per failure-mode cluster**, not every failure, as an
overfitting guard. Cursor's CursorBench shows the mature version: "Cursor Blame"
traces committed code back to the agent request that produced it, tasks are refreshed
**every few months** against contamination, and task descriptions are deliberately
short and underspecified to match real usage.

**Apply Anthropic's task-quality tests as intake criteria:**

- *Unambiguous:* two domain experts would independently reach the same pass/fail
  verdict.
- *Solvable:* a reference solution exists; **0% pass rate across many trials usually
  means the task is broken, not the agent**.
- *Balanced:* test both where a behavior should and shouldn't occur — **one-sided
  evals create one-sided optimization** (Anthropic's web-search evals cover queries
  that should trigger search and queries that shouldn't).

**Know the layer's limit.** Braintrust's own caveat: golden datasets only cover
failure modes teams already knew about. The dataset layer detects regressions on
known failures; discovery of new failure modes comes from reading production traces
(Part 6's error-analysis cadence — 100+ fresh traces every 2–4 weeks), not from the
dataset.

## Part 2 — Offline replay: two suites with opposite target pass rates

Anthropic's central structural distinction gives the replay layer its shape:

- **Capability evals** answer "what can this agent do well?" and should **start at a
  low pass rate** — a hill to climb, targeting where the agent currently struggles.
- **Regression evals** answer "does the agent still handle tasks it previously
  succeeded on?" and should sit at a **nearly 100% pass rate**, flagging backsliding.

The key mechanism is **graduation**: after launch, a high-passing capability eval
converts into a continuously-run regression suite — "can we do this at all?" becomes
"can we still do this reliably?" Cursor confirms the split first-party: offline
CursorBench measures capability, while online evals catch regressions the offline
suite misses. Watch for saturation on the capability side: an eval stuck at 100%
gives no signal (Anthropic), and the code-review startup Qodo was initially
unimpressed by a stronger model precisely because its one-shot evals missed gains on
longer, complex tasks — a 100% pass rate is a cue to add harder tests.

**Run each trial in a clean, isolated environment.** Shared state causes correlated
failures or inflates performance — in some Anthropic internal evals, Claude gained an
unfair advantage by examining git history left over from previous trials.

**Gate releases with the regression suite — but know that nobody publishes a
blocking threshold.** Lyft frames offline eval as a quality gate exactly like
classical ML: "you don't want to use your users as test data." Databricks' playbook
runs an eval subset on prompt changes and the full suite on merge. GitHub Copilot
runs **4,000+ offline tests in CI** plus an internal employee canary — yet
degradation triggers *auditing*, not auto-blocking, and no credible first-party
account anywhere publishes a numeric eval pass threshold that blocks CI. Treat the
gate as a discipline you define locally, not a number you can copy.

**Wall-clock and cost are budget lines, not afterthoughts.** The *Don't Blame the
Large Language Model* study (Ben Sghaier, Li, Adams & Hassan, Queen's University) is
the cautionary tale for skipping replay on your own scaffold: across 35 sequential
releases of a coding CLI with the model held fixed, resolve rate showed no
significant improvement while later versions consumed nearly double the tokens and
tool calls — the harness carried 300+ unit/integration/e2e tests, none of which
evaluated the agent on representative benchmarks or enforced token budgets, so
**every documented regression passed CI**. If your product includes scaffolding, the
replay suite must run the agent end-to-end and track token/tool-call budgets, or CI
green means nothing.

## Part 3 — Scorer wiring: one artifact, two surfaces

This part is plumbing, not scorer *design* (that is a sibling skill). The wiring
decisions:

**One scorer, two surfaces.** Braintrust's architectural convention: the *same*
scorer runs in CI (against 100% of regression cases) and online (against sampled
production traffic) — one artifact, two surfaces. Divergent scorers in CI and
production make every offline-online disagreement unattributable.

**Online scoring mechanics are converged across platforms**: filter production
traces at ingest, sample, judge asynchronously, attach scores as trace metadata,
alert on the aggregate. The shipped parameters worth copying:

- **Langfuse**: evaluators target individual observations (LLM calls, retrievals,
  tool executions) rather than whole traces — "complete in seconds, not minutes" —
  with sampling percentage as first-class config (docs example: 5%) and judge cost
  quoted at **$0.01–0.10 per assessment**. The observation-level scope has an
  empirical basis: trajectory-level online judging is out of reach today (TRAIL:
  the best model scores 18.3% joint accuracy localizing errors on GAIA traces, 5%
  on SWE-Bench), so scope online scorers to single outputs/observations.
- **LangSmith**: evaluators run as automation rules with a sampling rate (docs
  example: 0.1 = 10%), **org-level weekly spend caps that auto-pause evaluators**,
  and a pricing side effect to budget for — online-evaluated traces auto-upgrade to
  extended retention.
- **W&B Weave**: batches active signals into single judge calls to cut cost.
- **Braintrust**: 1–10% sampling at high volume vs **100% on critical flows**; and
  classification-driven scoring — classifiers label traces first, one scorer covers a
  whole category via a predicate, written only after at least 100 facet summaries.

**Online judge scores need a human-verification tier.** Per *Measuring Agents in
Production* (ICML 2026), **51.6% of deployed agents use LLM-as-judge online, and
every one pairs it with human verification** — the documented gate: judge scores
above a confidence threshold auto-accept, below-threshold routes to experts, plus
fixed-percentage (e.g. 5%) human sampling even at high confidence. The same survey
finds **74.2% of deployed agents rely primarily on human-in-the-loop evaluation** —
wire the platform to augment that layer, not replace it.

**Cheap signals before expensive judges.** Raindrop's production argument: running an
LLM judge on every output "would basically double your AI spend." Their alternative
layer is *signals* — explicit ones (tool error rate, latency, user regenerations,
cost — alert on spikes) and implicit ones detected by regex and trained binary
classifiers (refusal, task failure, user frustration). Their evidence cheap works:
Claude Code's source contained a keyword regex ("WTF", "this sucks") flipping an
`isNegative` boolean — a per-release frustration-rate metric from a regex. Signals
become useful "as soon as you have a few hundred events and can no longer read all of
them."

**Online scorers observe; they do not gate.** Braintrust's rule: an online scorer
cannot block a deploy. Production failures become gates only by promotion into the
pre-deploy/CI datasets (Part 1's flywheel). Keep the two roles architecturally
separate.

## Part 4 — Regression alerts: thresholds over windows, and their known failure

What ships today, across every platform, is **static thresholds over 5–30-minute
aggregation windows** on a near-identical metric set: errors, latency, cost, tokens,
and eval/feedback scores. The archetype is LangSmith alerts: five metric types (run
count, cost, errors, feedback score per key, latency), 5/15-minute windows,
historical threshold preview, compound filters, and PagerDuty/webhook routing.
**Feedback-score-per-key is the wiring move**: it is how the online eval scores from
Part 3 become an alertable time series. Arize AX adds automatic baselines from
historical data with tunable sensitivity; Helicone ships a min-requests floor as an
explicit anti-flapping control.

Two hard-won cautions:

- **Raw thresholds false-alarm.** Braintrust warns raw thresholds "create frequent
  false alarms from short-lived spikes" and prescribes SLO burn rates instead;
  TrueFoundry is the only vendor source requiring both magnitude *and* statistical
  significance before firing. No platform publishes the power math mapping a sampling
  rate to a minimum detectable regression — the quoted rates (5%, 10%) are folklore.
  (Interpreting scores statistically is a sibling skill; the wiring lesson here is
  just: do not page humans on raw threshold crossings of a sampled, noisy metric.)
- **"The agent is looping" alerts do not exist.** Verified absence across every
  platform surveyed: no platform ships first-class behavioral
  loop/step-count-anomaly alerting — AgentOps, the platform most associated with the
  pitch, still lists it as unshipped roadmap, and no equivalent was found at Galileo,
  Maxim, Braintrust, or Datadog. Hard-failure containment is
  approximated from duration/token/cost thresholds and belongs in framework loop
  bounds and gateway budget circuit-breakers, not in your alert rules. Do not promise
  stakeholders an alert class nobody has built.

## Part 5 — Dashboards: pair a customer signal with a business signal

The best-documented production dashboard design is Intercom's Fin (via the Honeycomb
case study). The root span of every trace is a *customer-centric* signal — time from
user message to first token rendered — with **cost per interaction attached to every
trace in real time**, correlated with cost per resolution (their billing model).
Engineer Kesha Mykhailov's principle: "combine a customer-centric signal with a
business-centric one... updated real-time and connected to highly-detailed, low-level
tracing telemetry." The cautionary detail: Intercom's *finance team* spotted LLM
waste in quarterly review before engineering had any visibility — if cost is not on
the dashboard, someone else's dashboard finds it first.

Product-level outcome metrics belong on the dashboard too, and their definitions are
contested — pick one deliberately (see the disagreements below for the merge-rate
fight). For support agents, Rasa's warning: deflection (didn't hand off) is not
containment — "an agent can deflect while failing the user," and high deflection
plus low CSAT means you are blocking access to help. Lyft tracks a deliberately
strict **resolution rate** (solved the issue, not merely blocked the user from
support — 35%, up from 10%). Uber watches **average
turns per session** as an online failure signal — it jumped from ~4 to 15–20 when
their agent broke.

Two anti-patterns from first-party sources:

- **Blended scores hide regressions.** Google's agent-quality flywheel reports a
  blended task-success score of 0.80 that hid an ignored-revision failure until a
  dedicated `revision_honored` rubric made it countable (21% → 5% after the fix) —
  with the caveat to "trust the deltas between runs more than any single number."
  Dashboards need per-dimension metrics, not one health score.
- **Dashboards are not where evals live.** Cisco's production laws from running CX
  agents at 16M interactions/year: "evals live in the repo, not dashboards," every
  fix generates a new test, and "observability is your new bottleneck." Their
  observe-the-observer practice: the eval/observability platform itself (LangSmith)
  is monitored as tier-1 infrastructure via Splunk. The dashboard is a read surface;
  the durable artifacts are versioned datasets and scorers.

## Part 6 — Ownership: infrastructure team + contributing domain experts

Anthropic's reported most-effective maintenance model: **a dedicated evals team owns
the core infrastructure while domain experts and product teams contribute most of
the tasks** and run evaluations themselves — a product manager, CSM, or salesperson
can contribute an eval task as a PR via Claude Code. Sierra's Zach Reno adds the
scale expectation: comprehensive agent testing grows from **dozens to thousands** of
tests and becomes more valuable at scale. Hamel Husain and Shreya Shankar's playbook
supplies the operating cadence and the labor split: error analysis is "the most
important activity in evals," consuming **60–80% of development time**, re-run
**every 2–4 weeks with 100+ fresh traces**; the person defining what "good" looks
like must be a domain expert, not the developers ("a recipe for disaster") and not an
outsourced annotation vendor ("usually a big mistake"). Engineers build the labeling
workflow; experts fill it.

**Build vs buy:** the platform layer is commoditizing — Langfuse is fully open
source (MIT), promptfoo runs evals 100% locally via CLI with CI/CD integration, and
Braintrust/LangSmith sell the hosted loop. Reibman's merchants-of-complexity warning
is the correct filter for the buy decision: vendors can sell you logging, storage,
and scoring plumbing; they cannot sell you "expertise on your own product." Buy
plumbing; never outsource task authorship or failure taxonomy.

The productized loop-closers — LangSmith Engine (clusters production failures into
issues, drafts fixes plus a scoped online evaluator plus dataset examples,
human-gated at every merge) and Braintrust Loop (confirmation-before-action copilot
over datasets and scorers) — are real but young: no independent, non-vendor-published
attestation of a closed auto-improvement loop in production exists yet. Adopt them as
drafting assistants with human gates, not as the platform.

## Where credible sources genuinely disagree

Carry these into your design; do not average them.

### 1. Dogfooding vs building evals — same company, opposite prescriptions

Boris Cherny (Anthropic, Claude Code): product evals proved so hard to build ("it's
just like so hard to build evals") that dogfooding is the primary evaluation — "I
just do my work that day" — prompting his interviewer's unchallenged summary that
"the best eval in some sense is the one that most looks like real life" (auto-caption
transcript, speaker turns inferred). Anthropic Engineering (*Demystifying evals*): without
evals, a scaling team is flying blind, and model upgrades take weeks instead of days.
Shankar's boundary conditions (posttraining-saturated domain + expert dogfooding)
are the usable reconciliation, but the positions themselves are unreconciled at the
source. Decide which regime you are in and write it down.

### 2. Coverage: evaluate everything vs sample vs error-analysis-first

Three live positions, none reconciled by their holders. (a) *Evaluate everything*:
Sierra runs LLM-judge Monitors over every production conversation; Decagon's
Watchtower claims "every single conversation in real time" against traditional QA's
2–5% sampling — while publishing zero methodology. (b) *Sample*: the platform
default (Langfuse/LangSmith docs examples, 5–10%). (c) *Error analysis first*:
Husain and Shankar prescribe reviewing 100+ traces per cycle by hand and call
generic prefab metrics "an illusion of confidence." A working reconciliation no
source has written: full coverage serves per-conversation compliance flagging,
sampling serves aggregate regression detection, error analysis serves discovery —
teams needing all three run all three.

### 3. Eval-driven development vs write-evals-for-discovered-errors

Anthropic recommends **eval-driven development**: build evals defining *planned*
capabilities before the agent can fulfill them, so capability evals starting at a
low pass rate make "bets on what models can do in a few months" visible the moment a
new model drops. (James Reggio at Brex embraces the same idea — an interviewer-suggested
framing — as **aspirational failing evals**: tests for unsupported asks that fail
for weeks or months until the assistant grows into them.) Hamel Husain answers "generally no": LLMs have "infinite surface area
for potential failures," so write evaluators for errors *discovered*, not imagined —
his exception being exact known constraints ("never mention competitors"). The
practical split: pre-write evals for declared product commitments and model bets;
let everything else come from error analysis.

### 4. The fleet outcome metric: merge/acceptance rate vs adjudicated benchmarks

Cognition headlines **PR merge rate** (67% of Devin PRs merged, vs 34% a year
earlier) as the fleet quality metric. DoorDash rejects acceptance/merge telemetry as
ground truth — it "only ever populates two of the four cells" of the confusion
matrix, blind to missed bugs — and built DashBench instead (105 adjudicated cases,
severity-weighted recall 53.6% vs a 30.7% baseline, at $3.91/PR), validating trust
via disagreement audits. Both are first-party production positions. If your dashboard
headline is an acceptance-style metric, DoorDash's critique says you cannot see false
negatives; budget for a small adjudicated set as the check.

### 5. Signals vs offline gates as the center of gravity

Raindrop argues golden-dataset evals "aren't enough" for agents (combinatorial input
space) and production signals should carry the monitoring load; Lyft and Databricks
treat the offline gate as non-negotiable ("you don't want to use your users as test
data"). Both camps run production systems. The safe read: signals are the cheap
always-on layer, offline replay is the release gate — a platform missing either is
half-built.

## Signs you built it wrong

- **Traces without evals.** You are in the survey's majority (89% observability,
  37.3% online evals): collecting everything, acting on nothing. The trace-to-dataset
  path (Part 1) is the missing wire.
- **Synthetic datasets.** Your eval tasks were authored in a workshop, not curated
  from production failures — Braintrust's named antagonist, and the reason your suite
  passes while users complain.
- **Every failure became a test case.** You skipped the one-representative-per-
  cluster dedup rule and overfit the suite to incident noise.
- **A regression suite below ~100% that nobody treats as an incident**, or a
  capability suite at 100% that nobody has hardened — both suites exist but the
  graduation mechanism (Part 2) doesn't.
- **CI is green while quality drops.** Your tests exercise components, not the agent
  end-to-end with token/tool-call budgets — the *Don't Blame the LLM* failure, where
  every documented regression passed 300+ tests.
- **Judge spend surprises.** You wired an LLM judge on unsampled traffic (Raindrop:
  doubles AI spend) or missed LangSmith-style retention/spend-cap side effects.
- **One blended health score on the dashboard** — the Google 0.80-hides-the-failure
  pattern.
- **Engineers are writing the tasks and defining "good."** Husain: a recipe for
  disaster; the ownership model (Part 6) puts domain experts in that seat.
- **You promised loop-detection alerts.** Nothing ships that; containment lives in
  loop bounds and budget circuit-breakers.

## Decision summary

1. Size the build (Step 0): posttraining-saturated domain + expert dogfooding →
   golden cases and a feedback channel may suffice for now; otherwise build, early —
   it only gets harder.
2. Datasets first: 20–50 tasks from real production failures, trace-to-dataset wired,
   one representative per failure cluster, balanced and unambiguous tasks.
3. Two offline suites: capability (starts low, hill to climb) and regression
   (~100%, gates releases); graduate the former into the latter; isolate trials;
   include end-to-end runs with token budgets if you own scaffolding.
4. One scorer artifact on two surfaces: 100% of CI regression cases, sampled online
   traffic (1–10% default, 100% on critical flows); cheap signals before judges;
   online scorers never block deploys.
5. Alerts on eval-score time series with windows and anti-flapping controls; don't
   page on raw thresholds; don't promise loop detection.
6. Dashboards pair a customer-centric signal with a business-centric one, cost
   included, per-dimension not blended — while the durable evals live in the repo.
7. Ownership: a small infra team owns the platform; domain experts author tasks and
   definitions of good; error analysis every 2–4 weeks; buy plumbing, never
   outsource taxonomy.
8. Record your position on the five open disagreements — especially which coverage
   regime(s) and which fleet metric you are betting on — and what evidence would
   flip you.

**Out of scope (sibling skills):** choosing and calibrating the graders themselves
(code/model/human grader selection, LLM-judge design and calibration), eval
environment fidelity (sandboxes, simulated users, replay realism), and the
statistical reading of results (pass@k vs pass^k, sample sizes, significance).
