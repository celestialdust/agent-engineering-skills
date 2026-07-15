---
name: designing-label-capture
description: >-
  Use when the user asks how to collect eval labels from the product itself — "how do we
  turn thumbs up/down into eval labels?", "should we add a feedback button to the AI
  feature?", "can user edits, accepts, or regenerations become eval data?", "how do we get
  golden/labeled data without a labeling project?", "how do we capture ground truth from
  normal usage?", or "can an LLM pre-label our data so humans only review the uncertain
  ones?" — or when speccing feedback UI or a label-review queue. Walks an
  implicit-signal inventory, label-schema design (binary + critique, sample-size math),
  explicit feedback channels, zero-overhead golden-data capture, and confidence-gated
  agent-assisted validation. Not for what happens after
  capture — regression suites, retrain pools, automated fix loops (that is
  closing-the-improvement-loop) — nor for writing the judge prompt or its calibration
  cadence (that is choosing-and-calibrating-graders). Stage Hint: spec-time — design
  capture into the product before building.
---

# Designing Label Capture

The decision: **which label-capture channels to embed in the product at spec time, so eval
labels accrue as a side effect of normal use** instead of through a standalone labeling
project. The economics motivating the decision are stated across the field: Harvey reports
that human preference judgments from domain experts remain its "highest quality signal" and
that the engineering work goes into rating throughput — making more expert evals run faster
and cheaper; the Measuring Agents in Production study (ICML 2026, 86 deployed agents) finds
74.2% of deployed agents still rely primarily on human-in-the-loop evaluation. Human labels
are the scarce, load-bearing input everywhere. The cheapest ones are the ones your product's
own interactions emit — but only if you designed the product to emit them, which is why this
is a spec-time decision, not a retrofit.

Three capture channels are available, and the procedure below sequences them: **implicit
signals** the workflow already produces, **explicit feedback affordances** you add, and
**agent-assisted validation** that stretches a fixed human-review budget. Most products need
all three.

## Step 1 — Inventory the implicit signals the workflow already emits

Before adding any feedback UI, list the label-shaped events users already generate by using
the product. The Raindrop (AI Engineer workshop) taxonomy splits them into **explicit
signals** — tool error rate, latency, user regenerations, cost — and **implicit signals**
detected by regex and trained binary classifiers: refusal, task failure, user frustration,
NSFW, jailbreak. Their evidence that trivially cheap capture works: Claude Code's leaked
source contained a `userPromptKeywords.ts` regex ("WTF", "this sucks"...) flipping an
`isNegative` boolean — a per-release frustration-rate metric from a regex. Their thresholds:
signals become useful "as soon as you have a few hundred events and can no longer read all
of them," and running an LLM judge on every output "would basically double your AI spend" —
cheap signals first, judges second.

Candidate implicit signals, with the production systems that prove each one out:

- **Accept/reject at the moment of output.** Cursor's Tab model is the density ceiling:
  400M+ accept/reject events per day — a signal so dense it uniquely supports online RL
  (21% fewer suggestions at a 28% higher accept rate). Cursor's precondition is the lesson:
  the accept/reject affordance sits exactly where the user already acts, so labeling costs
  the user nothing.
- **Edits after acceptance.** Devin's Knowledge feature captures the pattern at the artifact
  level: the agent *suggests* an entry from chat feedback and the user edits before saving
  or dismisses (Cognition docs) — the edit is exactly the label shape this skill is after.
- **Regenerations** (Raindrop's explicit-signal list).
- **Escalation, handoff, and abandonment.** Lovable's LLM judge flags stuck sessions by
  repeated requests, complaints, and abandonment — behavioral events, not ratings
  (Benjamin Verbeek, AI Engineer talk).
- **Interaction-shape anomalies.** Uber watches average turns per session as an online
  failure signal — it jumped from ~4 to 15–20 when their agent broke (Arize Observe
  conference notes, secondhand but well-attributed).
- **Business outcomes attached to outputs.** Shopify Flow validates its judge against
  production activation rate; Intercom's Fin attaches cost per interaction to every trace
  and correlates it with cost per resolution (Honeycomb case study).

Two tests per candidate signal before you spec it in: (1) is it **attributable** to a single
output or decision, so it can become a per-example label rather than an aggregate metric;
(2) what does its **absence** mean — silence is not approval (see the warning signs below).

## Step 2 — Fix the label schema before designing the capture UI

The schema decision is the most-converged finding in the sources, and it is binary.

- **Fix WHO labels before fixing the UI.** Step 1 of Husain's Critique Shadowing (from 30+
  company implementations) is finding the single **Principal Domain Expert** — the
  "benevolent dictator" whose binary judgment plus critique defines success. Developers
  acting as their own expert is "a recipe for disaster"; outsourcing annotation is "usually
  a big mistake"; and needing five SMEs per interaction signals the product scope is too
  broad. Harvey's lawyer-in-the-loop — lawyers embedded in use-case identification, dataset
  collection, and rubric creation — is the vertical instance of the same decision. Every
  affordance below captures *someone's* judgment; name that someone first.
- **Binary pass/fail, not Likert scales.** Hamel Husain (from 30+ company implementations):
  "what makes something a 3 versus a 4? Nobody knows." Eugene Yan uses binary or
  win/lose/tie and reports that stakeholders who demand granular scores to tune thresholds
  later — "exactly zero of them actually do this." ellamind's mechanism (vendor, uncited
  figures): uncertain raters pile into the "mushy middle" of a Likert scale, and detecting
  a 3.2→3.5 Likert shift needs ~350 samples versus ~150 for a 60%→70% binary pass-rate
  shift. Nuance is recovered by decomposition — several specific binary checks instead of
  one scale.
- **The critique is the payload, not the boolean.** Husain's standard: the expert gives a
  binary judgment plus a written critique "detailed enough that a new employee could
  understand it" — detailed enough to serve as few-shot examples downstream. A thumbs-down
  with no free-text field captures the least valuable half of the label.
- **Plan for criteria drift.** Shankar et al. ("Who Validates the Validators?"): "it is
  impossible to completely determine evaluation criteria prior to human judging of LLM
  outputs" — users need criteria to grade, but grading defines the criteria. Consequence
  for capture design: free-form critique fields are not optional polish; they are how the
  schema discovers the categories you didn't know to enumerate.
- **Size the volume you need.** Yan's confidence-interval math: against a <5% defect-rate
  requirement, observing 3% defects on 200 samples gives a 95% CI of roughly 0.6–5.4% —
  inconclusive; 400 samples shrinks it to a passing upper bound of 4.7%; halving the margin
  of error requires quadrupling samples. Anhaia's power math for comparisons: detecting a
  2-point quality delta needs ~6,300 examples per arm, and a 100-example set only detects
  ~15-point swings. These numbers set how much capture throughput the product must generate.
- **Balance for failures.** Yan prescribes 50–100 fail cases out of 200+ labeled samples —
  fails are the "trust-busting defects," and hundreds of labels with five failures cannot
  align an evaluator. He generates organic failures with smaller, less capable models and
  argues against prompting a strong model for synthetic defects, which land
  out-of-distribution. Active learning then prioritizes likely failures for annotation.

## Step 3 — Add explicit feedback affordances where implicit signals can't reach

Implicit signals cover satisfaction and friction; they cannot express *why*. The explicit
channels with production evidence:

- **Thumbs-down as a routing event, not a metric.** Cisco (16M interactions/year) routes
  every thumbs-down or errored trace into a triage agent that clusters thousands of signals
  into 3–10 real issues — the feedback interaction is the entry point of the pipeline, with
  a human approving anything that changes code.
- **Complaints as eval seeds.** Jake Heller (Casetext/CoCounsel, acquired for $650M): every
  customer complaint becomes a new eval, until real failures outnumber lab-invented ones.
  Spec the path from complaint to labeled example at design time, or complaints die in a
  support queue.
- **Expert rating as a throughput problem.** Harvey embeds lawyers at every stage and treats
  the engineering challenge as streamlining rating operations so more expert evals run
  faster and cheaper — the affordance for a trained-attorney rater, whom Harvey describes as
  time-consuming and expensive (John Dickerson cites $50/$100/$200-an-hour domain-expert
  rates from a leaked Mercor spreadsheet), is a different design problem than a consumer
  thumbs widget, but it is the same decision: reduce the marginal cost of one label to near
  zero at the moment the expert is already looking.
- **Agent self-report channels.** Raindrop's self-diagnostics: one "report to your creator"
  tool plus one system-prompt line, and the agent confesses tool failures and unsafe
  workarounds — productizing OpenAI's confessions work (arXiv 2512.08093), which trains
  models to emit post-answer confessions whose reward is decoupled from task reward.
  Lovable's "vent tool" — which the agent is prompted to use only when genuinely frustrated
  — produced ~20 complaints in its first hour and exposed a silent file-copy bug
  (non-breaking spaces in filenames) that never surfaced in logs.
- **But never accept agent self-assessment as the label itself.** Nous Research's Hermes
  Agent shipped a community-documented self-congratulation bias — the skill loop's
  self-evaluation rated the agent's own performance highly even when it underperformed
  (TechTimes) — and across 20,574 real coding-agent sessions, false success claims were
  22.6% of misalignment cases and 91.5% of visible resolutions required explicit developer
  pushback. Self-report is a *detection* channel; the human response to it is the label.

## Step 4 — Zero-overhead golden data from the workflow itself

The strongest pattern in the sources: golden datasets derived from what users and experts
already did, with no labeling session anywhere.

- **Usage-derived tasks.** Cursor's CursorBench sources eval tasks via "Cursor Blame" —
  tracing committed code back to the agent request that produced it — with tasks refreshed
  every few months and intentionally short, underspecified descriptions in explicit
  contrast to detailed GitHub issues (vendor self-reported). The commit is the ground truth;
  nobody labeled anything.
- **Feedback distillation at scale.** Abridge's EMNLP 2025 industry paper distills
  production user feedback from 21,000+ deidentified encounters into LLM-enforceable
  checklists that beat a baseline on coverage, diversity, and predictive power for human
  ratings, validated by perturbation sensitivity — feedback users already gave, converted
  into a grading artifact.
- **Failure-to-golden promotion with a dedup rule.** Braintrust's workflow: user reports bad
  behavior → find the production trace → capture state at the failure point → convert to an
  offline test case — promoting **one representative case per failure-mode cluster**, not
  every failure, as an overfitting guard.
- **Judge-disagreement routing.** Lyft routes judge-failed traces into an annotation queue —
  the cases most likely to teach something are pre-selected for the humans.
- **Fix-and-retrieve.** Shreya Shankar's data-flywheel mechanism: log outputs with metric
  scores, manually review low-scoring outputs on a daily/weekly cadence, "fix" them with
  documented reasoning — the fixed trace is simultaneously a golden example and a few-shot
  demonstration retrievable at inference time.
- **Shadow mode as pre-launch capture.** Ramp ran merchant classification in shadow mode —
  the agent "tells us what it would do" — with a separate LLM judge scoring improvement and
  reasonableness (~99% improved) before any autonomy. The design consequence (this skill's
  inference, not Ramp's claim): each shadow decision paired with the eventual real decision
  is a free labeled example.
- **Employee canary.** GitHub Copilot pairs 4,000+ offline CI tests with an internal
  employee canary — staff usage generating evaluation signal before customers see a change.

## Step 5 — Confidence-gated, agent-assisted label validation

Human review does not scale to production volume; unsupervised LLM labeling is not trusted
anywhere. One documented middle is a confidence gate — though how much traffic the gate
should see at all is itself contested (Disagreement 4 below). The gate has broad empirical
support: Measuring Agents in Production finds 51.6% of deployed agents use LLM-as-judge online and
**every one pairs it with human verification** — the documented gate: judge scores above a
confidence threshold auto-accept, below-threshold judgments route to experts, **plus a fixed
percentage (e.g. 5%) of human sampling even at high confidence**. Spec that gate as product
surface: a review queue, a threshold, and a sampling dial.

Design rules for the gate, from the sources:

- **Validate the validating agent against two references.** Shopify Flow's judge is
  calibrated on hundreds of human annotations *and* validated against a production business
  metric (activation rate) — the pattern that turns an assistant labeler from a proxy into
  a measured instrument.
- **Separate the roles.** Google's agent-quality flywheel states the governance rule: "the
  optimizer never grades its own work" — whatever produced or proposed an output never
  scores it. Applied to label capture: the agent that generated the answer is not the agent
  that pre-labels it.
- **Treat vendor coverage claims as unverified.** Arize claims only 5–10% of spans need
  human review in its curation loop — an unbenchmarked vendor assertion. Budget your human
  queue from your own disagreement rates, not from that number.
- **Captured labels are not deploy gates by themselves.** Braintrust's architectural rule:
  an online scorer cannot block a deploy; production-captured cases become gates only by
  promotion into pre-deploy/CI datasets. What that promotion pipeline looks like is the
  adjacent decision (closing-the-improvement-loop), but the capture design must leave the
  promotion path open — trace IDs, state snapshots, and the critique text travel with the
  label.

## Tradeoff axes

| Axis | Implicit signals | Explicit feedback | Agent-assisted validation |
|---|---|---|---|
| **Density** | Highest — every interaction emits some (Cursor: 400M+/day) | Sparse relative to implicit signals — Cisco's triage pipeline exists precisely because thumbs-downs must be clustered from thousands of signals into 3–10 real issues | Scales with judge spend ($0.01–0.10/assessment, Langfuse) |
| **Validity** | Ambiguous — acceptance fills only part of the confusion matrix (DoorDash, below) | High on the *why* — the critique is the payload (Husain); raw human labels still need auditing (kappa often 0.2–0.3, Yan) | Bounded by human verification; unverified judge labels inherit the judge's failure modes |
| **User cost** | Zero by construction | Highest of the three — expert rating is time-consuming and expensive (Harvey), which is why the engineering goes into rating throughput | Zero to users; cost lands on the review queue |
| **Failure discovery** | Finds friction you didn't predict (Lovable's vent-tool bug) | Finds only what users can articulate | Finds only what the judge was built to see (criteria drift) |

## Warning signs your capture design is lying to you

- **Absence-of-complaint labels.** Rasa's containment literature: deflection (didn't hand
  off) and containment (didn't need more help within 24–48h) are distinct and must both be
  tracked — "an agent can deflect while failing the user"; high deflection plus low CSAT
  means you are blocking access to help and logging it as success.
- **Acceptance-only telemetry.** DoorDash's argument (below): accepted/merged events can
  never show you the failures the user silently absorbed.
- **Perception labels standing in for quality labels.** In the ambient-scribe literature,
  clinician-perceived quality diverged from measured quality: Penda clinicians unanimously
  reported improved care and UCLA physicians' burnout improved under both scribe vendors —
  while UCLA's EHR telemetry showed a null efficiency effect for one vendor (DAX −1.7%,
  P=0.66) and the OHSU/MedStar simulation measured a mean 26.3% of key clinical elements
  omitted or erroneous. Satisfaction widgets capture perception; if the risk is factual
  error, you need an artifact-level channel too.
- **Synthetic failure examples.** Yan: defects prompted out of a strong model land
  out-of-distribution; harvest organic failures (smaller models, production traces) instead.
- **Trusting raw human labels uncritically.** Yan: human inter-rater kappa is often 0.2–0.3,
  and fatigued annotators miss up to 50% of defects. Capture design should route the same
  item to a second reviewer at some rate, or the "ground truth" is one tired person.
- **Capture without consumption.** LangChain's n=1,340 survey: ~89% of teams have
  observability but only 37.3% run online evals — collection far outpaces use. A feedback
  button whose events nobody reads is product surface spent on nothing; spec the reader
  (queue, triage lead, cadence) with the button.

## Where credible sources genuinely disagree

Carry these into the spec; do not assume a settled answer.

### Disagreement 1: are acceptance/merge events valid labels at all?

- **Pro:** Cognition headlines PR merge rate as its fleet quality metric — 67% of Devin PRs
  merged versus 34% a year earlier — a first-party bet that the accept event is the label.
- **Contra:** DoorDash argues acceptance/merge telemetry "only ever populates two of the
  four cells" of the confusion matrix — it cannot see missed bugs — and built DashBench
  (105 human-adjudicated cases; severity-weighted recall 53.6% vs 30.7% baseline at
  $3.91/PR), validating trust via disagreement audits between human feedback, production
  behavior, and agent judges.

Both are first-party production positions, unreconciled. The 20,574-session coding-agent
misalignment study leans toward DoorDash's caution: 91.5% of visible resolutions required
explicit developer pushback — the human catches what telemetry alone would have logged as
acceptance. Practical consequence: spec accept/reject capture (it is nearly free), but
pair it with an adjudicated sample before treating it as ground truth.

### Disagreement 2: labels defined by absence — the "assumed resolution" fight

- **Intercom** defines a Fin "resolution" as either confirmed (customer affirms) or
  **assumed** (customer exits without asking for more), billed at $0.99 and retroactively
  reversible if the customer returns.
- **Competitors attack the definition:** CloneDesk's founder claims Fin achieves 45–53% in
  production versus the 76% marketed, arguing the "didn't-escalate" definition overstates
  customer success by ~25–35 points (competitor-authored, unsourced key figures); Builts
  AI's 500-ticket field test measured 38% average resolution against "up to 50%" marketing
  (agency selling competing builds).

The disputed number is exactly a label-capture design choice: whether silence counts as a
positive label. Intercom itself later redefined its metrics (Automation Rate = Involvement
Rate × Resolution Rate, with a shrunken denominator that mechanically raises Resolution
Rate) while asserting "the definition of a resolution is not changing." If your product's
success label is inferred from absence, expect it to be contested — instrument a
delayed-confirmation window (Rasa's 24–48h containment check) rather than a raw exit event.

### Disagreement 3: whose perception is the label — user satisfaction vs measured artifact quality

- **Satisfaction side:** Penda Health's clinicians unanimously reported improved care (75%
  "substantial") in a 39,849-visit deployment, and UCLA's randomized scribe trial found
  burnout improved in *both* vendor arms.
- **Measurement side:** the same UCLA trial's EHR telemetry showed no significant
  time-in-note change for one of those vendors, and OHSU/MedStar's simulation study found
  26.3% of key clinical elements omitted or erroneous across five platforms, with prior
  work showing clinician proofreading is "inconsistent and imperfect."

Neither channel is dispensable: Penda's outcome study (16% fewer diagnostic errors, judged
by independent physicians) shows what a real quality label costs — independent expert
review inside the live workflow. Spec-time consequence: decide explicitly which claims your
satisfaction signal is allowed to support, and which require an artifact-graded channel.

### Disagreement 4: how much production traffic should be evaluated — a live three-way fight

- **Evaluate everything:** Sierra runs LLM-judge Monitors over every production
  conversation (validated against hand-labeled examples, with multi-model agreement and
  per-flag reasoning); Decagon's Watchtower claims "every single conversation in real time"
  against traditional QA's 2–5% sampling — but publishes zero methodology, while its own
  engineering post shows judges validated on human-audited subsets.
- **Sample:** the platform default, plus the statistical position — an anchor-set e-process
  monitor detects regressions at ~0.64× the cost of judging every item.
- **Error analysis first:** Husain and Shankar prescribe reviewing 100+ traces per cycle
  (stopping at saturation: ~20 traces with no new failure category) and call generic prefab
  metrics "an illusion of confidence."

No source reconciles the three; the sketch the observability literature offers is that full
coverage serves per-conversation compliance flagging, sampling serves aggregate regression
detection, and error analysis serves discovery — teams needing all three run all three. The
confidence gate in Step 5 is a sampling-family design; do not present it to stakeholders as
the settled answer.

## Decision summary

1. Inventory implicit signals first (Raindrop's taxonomy: explicit metrics + regex/classifier
   signals); spec capture for every attributable, moment-of-truth event the workflow already
   emits. Cheap signals before judges — a judge on every output doubles AI spend.
2. Fix the labeler and the schema: one Principal Domain Expert whose judgment defines
   success (Husain) — not developers, not outsourced annotators; then binary pass/fail plus
   a free-text critique field; size capture throughput against Yan's CI math and Anhaia's
   power math; plan for 50–100 organic fail cases, and for criteria drift (the critique
   field is how new categories surface).
3. Add explicit affordances where implicit signals can't say *why*: thumbs-down as a routing
   event (Cisco), complaint-to-eval paths (Casetext), throughput-optimized expert rating
   (Harvey), agent self-report channels (Raindrop, Lovable) — never agent self-assessment
   as the label (Hermes's self-congratulation bias).
4. Design zero-overhead golden capture: usage-derived tasks (Cursor Blame), feedback
   distillation (Abridge), one-per-cluster failure promotion (Braintrust),
   judge-disagreement queues (Lyft), fix-and-retrieve (Shankar), shadow mode (Ramp),
   employee canary (Copilot).
5. Gate agent-assisted validation on confidence: auto-accept above threshold, route
   below-threshold to experts, human-sample ~5% even at high confidence (the Measuring
   Agents in Production norm); validate the assisting judge against human annotations and a
   business metric (Shopify Flow); never let the producing agent grade its own output
   (Google).
6. Record which side of the four disagreements your label definitions bet on — acceptance
   as ground truth, silence as success, satisfaction as quality, and how much traffic gets
   evaluated at all — and what adjudicated sample would flip you.

**Out of scope:** what to do with the labels once captured — promoting them into regression
suites, retrain pools, or automated improvement loops (closing-the-improvement-loop) — and
building or calibrating the LLM judge against them, including judge prompts, kappa targets,
and recalibration cadence (choosing-and-calibrating-graders).
