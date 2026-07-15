---
name: defining-what-good-looks-like
description: >-
  Use when the user asks how to define quality or success for an AI product or agent —
  "what should our eval metrics be?", "how do we measure whether it's good?", "what does
  good look like for this feature?", "what's our ship/no-ship bar?", "do we even need
  evals?", "binary pass/fail or a 1–5 scale?", "what pass rate should block a release?",
  "which eval cases are worth keeping?" — or when translating a business outcome into
  concrete metrics, ship/no-ship gates, and a curated set of eval cases to climb. Walks
  a rigor test (dogfooding vs formal evals), naming the domain expert who owns "good",
  deriving metrics from observed failures instead of metric libraries, choosing each
  metric's form at spec time (deterministic vs binary vs rubric), setting blocking vs
  tracked gates with sample-size math, and pruning the eval hill as suites saturate,
  keeping the field's live disagreements intact. Stage Hint: spec-time — apply while
  specifying quality for a feature or agent, before any eval infrastructure is built.
---

# Defining What Good Looks Like

The decision: **turn an ambiguous quality question — "is this good enough to ship?" —
into named metrics, judgments a domain expert stands behind, and explicit ship/no-ship
rules.** Jake Heller (founder of Casetext/CoCounsel, acquired by Thomson Reuters for
$650M) states the method plainly: start from domain expertise by defining "what does good
look like" for the overall task and for each microtask — what the right answer must
include, which pages hold the information, which search queries are good vs bad — and
those definitions *become* the evals. His team's suite grew from about a dozen tests
matched to real customer inputs to 50, then 100 with a hold-out set, grinding quality
from ~60% to ~97% over "a solid two weeks."

This skill is the procedure for producing those definitions: five ordered steps, the
places where credible practitioners genuinely disagree, and the warning signs that the
definition of "good" itself is broken.

## Step 0 — Decide how much rigor this product actually needs

Before writing a single metric, run the rigor test. The field fought openly over whether
formal evals are worth building at all, and the fight has usable boundary conditions.

**The disagreement (carry both positions, do not resolve it):**

- **The dogfooding/anti-eval camp.** Boris Cherny, creator of Claude Code, evaluates a
  new model or harness feature by "I just do my work that day" — his team "tried really
  hard... to build product evals" and found "by far the biggest signal is just the
  vibes... does it feel smarter?", because users apply the agent to such a broad range of
  tasks that synthetic evals can't capture the complexity. Alex Reibman (founder of
  AgentOps, who discloses he "raised to sell evals") published "Evals are a scam": "Most
  AI products don't need evals... They need logging, QA, and taste."
- **The pro-eval camp.** Shreya Shankar's same-day rebuttal defines evals as "the
  systematic measurement of application quality" and argues teams claiming to skip them
  are "usually lying to themselves" — disciplined dogfooding *is* error analysis.
  Anthropic's own engineering guidance ("Demystifying evals for AI agents") lands on the
  same side against its own employee's practice: teams get surprisingly far on manual
  testing, dogfooding, and intuition, but once an agent is in production and scaling, the
  team is left *flying blind* — and teams with evals adopt a newly released model in
  days, where teams without face weeks of testing.

**The boundary conditions that decide your case** (Shankar): light-rigor evaluation is
affordable in exactly two situations — (1) the task is heavily represented in model
posttraining (her example: coding — "someone else has already done a large part of the
evals for you"), and (2) the team has enough domain expertise to steer by "religious,
continuous dogfooding." Claude Code meets both; most teams meet neither, and for them
anti-eval sentiment "removes the very tools that would help them."

Two supplementary tests calibrate the rigor level:

- **Dui Toledo's three-question gate:** is the problem well-defined? does performance on
  the eval extrapolate to the real task? do you have an oracle for correctness? (Toledo
  also attacks score precision itself — "88.23%? 23.38%? How do we decide?" — while
  granting that "comparative evaluation is often okay": humans can't score absolutely but
  can reliably say which of two outputs is better.)
- **Ben Hylak's litmus** (founder of eval company Raindrop, disclosed COI): "If you
  could ship with a 90% pass rate or a 99% pass rate, which would you choose?" Answering
  "99%, obviously" marks you as still thinking like a benchmarker; asking "which 1%
  fails?" marks you as a floor-raiser. The floor-raiser's toolkit is small and targeted —
  5–10 golden cases plus his pruning rule "20 high-signal cases beats 200 low-signal
  ones" — with a budget anchor of 10–20% of agent-development time on evaluation.

If the rigor test says "formal evals," continue. If it says "dogfooding suffices,"
still do Step 1 and keep 5–10 golden cases (Step 4) — that is the floor even Hylak's
middle path keeps.

## Step 1 — Name the one person whose judgment defines "good"

Hamel Husain's Critique Shadowing method makes this Step 1 for a reason: find the single
**Principal Domain Expert** whose judgment defines success — a psychologist for a
mental-health AI, a lawyer for legal-document analysis. The Husain/Shankar AI Evals FAQ
names this the **"benevolent dictator"** and adds a scoping diagnostic: if you need five
subject-matter experts to judge one interaction, the product scope is too broad.

Three anti-patterns, all attributed:

- **Developers as proxy experts** is "a recipe for disaster" (Husain). Engineers should
  build the labeling workflow but not decide what good looks like (Arize's rendering of
  Husain's talk); "Claude can't read your mind. Claude doesn't know what good and bad is."
- **Outsourcing annotation** is "usually a big mistake" (Husain/Shankar FAQ).
- **Skipping the expert because the outputs look equally correct.** Harvey's Ben Lee
  Wilds describes two answers to the same contract question, both factually correct with
  zero hallucinations — in-house lawyers strongly preferred one for nuance in
  definitions. No generic grader captures that distinction, which is why expert
  preference judgments remain Harvey's "highest quality signal" and every rubric in its
  BigLaw Bench is crafted by in-house lawyers, distinct per QA pair.

Heller's organizational version: 30–40% of Casetext, "even the coders," were lawyers.
His warning — "don't fly blind": live the domain, go undercover in it, or take a
domain-expert co-founder.

## Step 2 — Derive metrics from observed failures, not a metric library

Husain names the #1 mistake in the field: skipping error analysis in favor of "an
off-the-shelf metric that a vendor gives you." Generic metrics (hallucination, toxicity,
helpfulness) "waste time and create false confidence" (Husain and TA Eleanor Berger).
The metric set must come out of your own failure data:

1. **Minimum viable version:** 30 minutes manually reviewing 20–50 outputs on significant
   changes — no platform required; "you can log to a CSV file" (Husain).
2. **Full version:** open coding (scan each trace ~30 seconds, note the *first* failure
   observed, no root-causing), then axial coding (cluster notes into a failure taxonomy;
   an LLM can propose 5–6 candidate categories but they come out too vague and must be
   human-refined, per Shankar). Review ~100 traces; stop at saturation — when ~20 fresh
   traces yield no new category. Husain and Shankar report spending **60–80% of eval
   development time** on this activity. Counting failures per category (a pivot table
   suffices) turns metric prioritization into data.
3. **Cover both directions.** Anthropic: build balanced problem sets testing where a
   behavior should *and shouldn't* occur — "one-sided evals create one-sided
   optimization" (their example: web-search evals covering queries that should trigger
   search and queries that shouldn't).

**Why this can't be done once:** Shankar et al.'s "Who Validates the Validators?"
identifies **criteria drift** — you need criteria to grade, but grading is what defines
the criteria, so "it is impossible to completely determine evaluation criteria prior to
human judging of LLM outputs." The FAQ's consequence: re-run error analysis every 2–4
weeks with 100+ fresh traces. Your metric list is a living artifact, not a spec you
finish.

## Step 3 — Choose each metric's form

Work down this preference order; stop at the first form the domain permits.

### 3a. Deterministic checks, wherever the domain allows them

- Sierra's τ-bench grades **statefully**: post-task database state compared against a
  goal state — "alleviating the need for any human or LLM-based evaluation." The general
  principle (Anthropic): grade the **outcome**, not the transcript — a flight-booking
  agent may *say* "your flight has been booked"; what matters is whether the reservation
  exists in the database at the end of the trial.
- Ido Pesok (Vercel v0): deterministic pass/fail by executing the generated code.
- Milsom's wealth-management benchmark specifies "strict-but-tolerant" numeric
  tolerances — max 10^-6 absolute or 1% relative, CSVs never compared byte-for-byte —
  with an LLM judge confined to a single communication checkpoint.
- Anthropic's caution for path checks: requiring a specific tool-call sequence is too
  rigid and produces brittle tests — grade what the agent produced, award partial credit
  on multi-component tasks.
- **A deterministic grader is itself a hypothesis to validate — it can penalize good
  performance.** CORE-Bench initially scored Opus 4.5 at **42%** partly because rigid
  numeric grading penalized `96.12` when the expected answer was `96.124991…`; after
  grader fixes and a less-constrained scaffold the score jumped to **95%** — "the score
  can be an artifact of the harness." METR's time-horizon benchmark contained
  misconfigured tasks that asked agents to optimize *to* a stated threshold while
  grading required *exceeding* it — penalizing models for following the stated
  instructions. Anthropic's remedy: you won't know if your graders work unless you read
  many transcripts and grades; failures should *seem fair*, and never take eval scores
  at face value until someone digs into the details.

### 3b. Binary pass/fail judgments, not Likert scales

The converged position across Husain, Shankar, Eugene Yan, and Björn Plüster (ellamind,
vendor): binary pass/fail plus a written critique, never 1–5 scales.

- "What makes something a 3 versus a 4? Nobody knows" (Husain); annotators regress to
  the middle (Plüster's "mushy middle"); "LLMs are not very good at those types of
  numbered scales."
- Yan: stakeholders who request granular scores to tune thresholds later — "exactly zero
  of them actually do this."
- The sample-size argument (Plüster, vendor figures, no cited methodology): detecting a
  3.2→3.5 Likert shift takes ~350 samples vs ~150 for a 60%→70% binary pass-rate shift.
- Gradual improvement is tracked as **decomposed binary sub-checks**, not a scale —
  extended to agents as binary checkpoints: task completed? correct tools? unnecessary
  steps avoided? (Plüster).
- The critique attached to each judgment must be "detailed enough that a new employee
  could understand it" (Husain) — critiques are the payload that later calibrates any
  automated grader.

**But decomposition itself is disputed — inside the same company.** Anthropic's
*Demystifying evals* recommends **isolated LLM judges per dimension** rather than a
single judge for all dimensions, plus an "Unknown" escape hatch to prevent hallucinated
verdicts. Anthropic's own multi-agent research team reports the opposite finding in
practice: a **single holistic judge call** — one prompt scoring 0.0–1.0 plus pass/fail
against a rubric — was "more consistent and better aligned with human judgment than
using multiple judges for each component." Treat judge/metric structure as a design
choice to validate empirically per metric, not a settled rule that decomposition wins.

### 3c. Rubrics — as stacks of binary criteria, and the granularity dispute

For multi-step expert work, single pass/fail collapses too much. Hebbia's rubric design
principles keep rubrics binary at the criterion level: **One Criterion, One Failure
Mode**; **Pass/Fail Only** — when you need more resolution, *add criteria, not score
levels*; ground criteria in specifics ("LINE for continuous trends, BAR for discrete
comparisons," not "good title"); split SLA-level "required" criteria from "additional"
capabilities.

**The dispute to carry:** Rogo's Big Finance Bench (vendor-published) argues binary
final-answer grading is a lossy proxy — its practitioner-written rubrics (averaging 17
weighted line items per question) score roughly **16 percentage points above
final-answer accuracy across all ten systems evaluated**, because binary grading
collapses near-successes (correct filings, correct accounting treatment, arithmetic slip
at the last step) into the same bucket as unsupported guesses — and the distinction
changes system rankings. The binary camp (Husain, Yan) holds the line for judge and
annotator reliability. These positions optimize different things — annotator consistency
vs credit assignment — and both are held by teams shipping; decide per metric which cost
you can afford.

### 3d. Whatever grades it must be validated like a classifier

A metric is only a metric if its grader is trustworthy. The spec-time requirements:
raw agreement is "the trap metric" — on imbalanced data a judge hardcoded to always-pass
looks 90–99% accurate while catching zero failures (Husain/Shankar). Specify **TPR and
TNR separately** against a held-out human-labeled set, and set the acceptable trade by
domain: for medical advice a false negative costs more than a false positive. Yan's
agreement bands: Cohen's Kappa 0.4–0.6 substantial, >0.7 excellent — against a human
inter-rater baseline often as low as 0.2–0.3, with fatigued annotators missing up to 50%
of defects. (Building and operating the judge is the sibling skill's territory; the
ship/no-ship spec here just states the floors it must meet.)

## Step 4 — Translate metrics into gates

### Blocking vs tracked: the two-tier gate

James Reggio (CTO, Brex) splits evals into exactly two classes: evals that are
**blocking** because failure "would indicate an unacceptable regression" — these tend to
be accuracy-related — versus **subjective evals** (tone, coherency) that never block and
are tracked as a metric over time. Adopt the split explicitly: for every metric from
Step 2, write down which tier it is in.

One comparability caveat before any gate is trusted: a gate compares like with like only
if the **harness and its configuration are held constant across runs** — Kaggle's
benchmarks team reports frontier models landing within a couple of points of each other
on SWE-bench Pro while the harness they run inside causes about a 22% performance
difference, so a silent harness or config change can produce (or mask) the very delta
the gate is judging.

### The gate primitives

- **Golden cases (Hylak):** 5–10 cases with the rule "if your agent starts failing your
  golden cases, you do not ship." This is the smallest viable gate and survives even the
  dogfooding regime from Step 0.
- **Capability vs regression evals (Anthropic):** capability evals answer "what can this
  agent do well?" and should **start at a low pass rate** — a hill to climb; regression
  evals answer "does it still handle what it used to?" and sit at **nearly 100%**. After
  launch, a high-passing capability eval **graduates into the continuously-run
  regression suite**.
- **Consistency metrics for customer-facing agents (Anthropic):** distinguish pass@k (at
  least one success in k tries — rises with k; fine for retryable tools) from **pass^k**
  (all k trials succeed — falls with k). A 75% per-trial success rate is only ~42%
  pass^3. Sierra's τ-bench showed the gap at benchmark scale: best agent below 50%
  average success fell to ~25% pass^8 on τ-retail. If the business outcome is "customers
  reliably get the right answer," gate on pass^k, not the flattering pass@1.
- **Regulated-domain patterns:** Morgan Stanley (per ZenML's rendering of an
  OpenAI-published case study) runs a **daily regression suite** serving quality
  maintenance and regulatory-compliance assurance simultaneously, with human experts —
  financial advisors plus prompt engineers — as summarization graders. BlackRock's
  Aladdin Copilot (Pedro Vicente-Valdez) tests **every intended behavior in every system
  prompt** — "never provide investment advice" forces defining investment advice,
  generating SME data, and building the eval — with the report run every day and on
  every PR.

### An honest caveat about numeric thresholds

No credible first-party account publishes a numeric eval pass threshold that
auto-blocks CI — a verified absence across the production literature. GitHub Copilot,
with 4,000+ offline tests in CI, treats degradation as a trigger for *auditing*, not
auto-blocking. Set your blocking tier as named cases and floors you enforce by policy,
and expect to own the judgment call rather than outsource it to a magic number.

### Sizing the gate statistically

Eugene Yan's confidence-interval math sets the sample sizes your gate needs: with a
product requirement of **<5% defect rate**, observing 3% defects on 200 samples yields a
95% CI of roughly 0.6–5.4% — inconclusive, the upper bound exceeds the requirement;
doubling to **400 samples** shrinks it to an upper bound of 4.7%, which passes. Standard
error falls with the square root of sample size — halving the margin of error costs 4×
the samples. His labeled sets are failure-balanced: 50–100 fail cases out of 200+,
because hundreds of labels containing five failures cannot align a grader.

Do not let that math delay the start: Anthropic argues 20–50 tasks drawn from real
failures is a great start, because early effect sizes are large — its multi-agent
research team's first ~20 queries detected a prompt tweak that moved success from 30%
to 80%. Small gates catch big regressions; large gates certify small margins.

### Who is allowed to grade the gate

- **The maker≠checker position:** Google's agent-quality flywheel states the governance
  rule as "the optimizer never grades its own work" — a self-grading optimizer "learns to
  game the metric instead of improving the agent." Anthropic's corroborating finding:
  asked to evaluate work they produced, agents "confidently praise the work even when the
  quality is obviously mediocre" (also observed independently by Prithvi Rajasekaran,
  Anthropic Labs, whose remedy was a separate skeptical evaluator agent).
- **The counter-observation:** Microsoft's 17-developer field study of human oversight
  of agentic systems documents — and endorses — the opposite practice: developers treat
  passing tests as correctness guarantees, "not lazy shortcuts but necessary adaptations"
  of bounded rationality.

These do not reconcile cleanly: the field study describes what capacity-constrained
humans do; the flywheel rule prescribes what an automated gate must never do. If your
gate is automated, take Google's side and specify independent grading.

## Step 5 — Curate the hill

The eval suite is the hill your team climbs. Curation rules, all sourced:

- **A capability suite that scores too high is broken.** Hebbia: a 60% rubric score does
  not mean the agent is broken — rubrics are deliberately "aspirational and
  hill-climbable"; a 95%-scoring rubric has no optimization signal. Anthropic: an eval
  stuck at 100% gives no signal and makes real capability gains look like small bumps
  (code-review startup Qodo was initially unimpressed by a stronger model because its
  saturated one-shot evals missed gains on longer tasks).
- **Aspirational failing evals.** Reggio (Brex) embraces tests for currently-unsupported
  user asks that fail for weeks or months until the assistant grows into them. Anthropic
  recommends the same as eval-driven development: build evals for planned capabilities
  *before* the agent can fulfill them, making bets on future model capability visible
  the moment a new model drops. (See the disagreement below — this recommendation is
  contested.)
- **Prune ruthlessly.** Hylak: "20 high-signal cases beats 200 low-signal ones."
- **Feed the hill from production.** Heller: every customer complaint becomes a new
  eval, until real failures outnumber lab-invented ones.
- **Beware step-level assertions.** Zapier's team reports their unit-level evals
  overfit — stronger models scored *worse* because step assertions hardcoded one valid
  path — pushing them to per-row natural-language rubrics and a split
  regression/aspirational dataset.
- **Plan for the suite's death.** Ding (former Kimi PM): a good benchmark has (1)
  difficulty and discrimination, (2) realism to actual user needs, (3) evolution with
  the model lifecycle, (4) correlation with business success metrics — and when a suite
  is solved, its lifecycle *ends*. The canonical case: OpenAI retired SWE-bench Verified
  from its reporting in February 2026, finding at least 59.4% of audited problems had
  flawed test cases and verbatim contamination in every frontier model tested (with the
  caveat that the probed targets were non-reasoning models), recommending privately
  authored, expert-graded benchmarks instead — while Epoch AI's
  independent audit estimated only a 5–10% invalid-sample rate and defended the
  benchmark, noting instead that ~90% of its tasks are under-an-hour fixes and scaffold
  choice moves scores by up to 20%. The two audits sampled differently and the
  dead-or-alive question is genuinely unresolved; the shared lesson for your own suite is
  Ding's criterion (3): refresh against contamination and drift, as Cursor does by
  rebuilding its internal benchmark from real usage every few months.

## Where credible sources genuinely disagree

Beyond the disputes already inlined (rigor level, score granularity, who grades the
gate, SWE-bench's death), carry these into your spec:

1. **Define gates ahead of capability vs only for discovered errors.** Anthropic
   recommends eval-driven development — evals for planned capabilities before they
   exist. Husain answers "generally no": LLMs have "infinite surface area for potential
   failures," so write evaluators for errors *discovered*, not imagined (his exception:
   exact known constraints like "never mention competitors"). Both positions are
   practitioner-held; a workable spec states which metrics are discovered-failure-driven
   and which are deliberate capability bets.
2. **How to score refusals.** FinanceBench (Patronus AI et al.) counts refusals together
   with wrong answers — GPT-4-Turbo with retrieval "incorrectly answered or refused" 81%
   of questions. FailSafeQA (Writer researchers; COI — Writer's own model is the paper's
   winner) inverts this, scoring *Compliance* — refraining from hallucinating — as a
   first-class metric: the most robust model fabricated information in 41% of cases. One
   gate punishes refusal; the other rewards it as dependability. In a high-stakes domain
   you must decide, per metric, which failure is worse — and write it down.
3. **The fleet-level ship metric for coding agents.** Cognition headlines PR merge rate
   (67% of Devin PRs merged, vs 34% a year earlier). DoorDash rejects acceptance/merge
   telemetry as ground truth — it "only ever populates two of the four cells" of the
   confusion matrix, blind to missed bugs — and built a 105-case adjudicated benchmark
   scoring severity-weighted recall (53.6% vs a 30.7% baseline) instead. Both are
   first-party production positions.
4. **Do benchmark scores overstate real capability?** Ding: models score at PhD level on
   benchmarks and undergraduate level in real applications, and there is no universal
   "good" — style and tone have no answer key, and standards aren't portable across
   scenarios (deep search vs emotional companion). Anthropic presents rising scores on
   realistic-task benchmarks (OSWorld 42.2% → 61.4% in four months) as genuine capability
   gain. The tension turns on Ding's own criteria (3) and (4): whether *your* metric is
   realistic enough to correlate with the business outcome. Manus's resolution for
   itself: academic benchmarks like GAIA stay in the stack at low weight; user 1–5 star
   ratings are the gold-standard metric.

## Signs your definition of "good" is broken

- **The metric definition is doing the work.** Intercom counts an "assumed resolution"
  when a customer exits without asking more; competitor-claimed figures (45–53%,
  unsourced) and Builts AI's 60-day, 500-ticket field test (38% average resolution) sit
  far below the marketed 76%; and Intercom's own metric update
  excluded "Fin Constrained" conversations from the denominator — mechanically raising
  resolution rate (worked example 33% → 50%) while stating "the definition of a
  resolution is not changing." If your number can improve without the product improving,
  the metric is misdefined.
- **Deflection masquerading as success.** Rasa: deflection (didn't hand off) and
  containment (didn't need help again within 24–48h) are distinct — "an agent can
  deflect while failing the user"; high deflection plus low CSAT means you're blocking
  access to help. Lyft deliberately gates on strict end-to-end resolution (35%, up from
  10%) defined as *solving* the issue, not blocking the user from support.
- **Perceived quality diverging from measured quality.** In the UCLA randomized scribe
  trial, physician burnout improved in *both* vendor arms while EHR telemetry showed no
  significant efficiency effect for one of them; a simulation study across 5 scribe
  platforms measured a mean 26.3% of key clinical elements omitted or erroneous, with
  clinician proofreading "inconsistent and imperfect" as the backstop. Satisfied users
  are not a quality metric on their own.
- **A blended score hiding a failure mode.** Google's AutoRaters case: a blended
  task-success score of 0.80 concealed an ignored-revision failure until a dedicated
  `revision_honored` rubric made it countable (21% → 5%) — and "trust the deltas between
  runs more than any single number."
- **A grader validated on raw agreement** — the always-pass judge that looks 90–99%
  accurate (Step 3d).
- **The grader penalizes good performance.** CORE-Bench's 42%→95% swing and METR's
  inverted-threshold tasks (Step 3a): before believing a low score, read the transcripts
  and confirm the failures seem fair.
- **Ambiguous tasks.** Anthropic's bar: a good task is one where two domain experts
  independently reach the same pass/fail verdict; and 0% pass@100 usually means the task
  is broken, not the agent.
- **"Tests pass" standing in for "good."** The self-grading leniency evidence in Step 4
  applies: a green suite the maker graded is a claim, not a verification.

## Decision summary

1. Run the rigor test (Step 0): Shankar's two boundary conditions, Toledo's three
   questions, Hylak's litmus. Decide dogfooding-plus-golden-cases vs full machinery, and
   record which side of the evals-at-all dispute you're betting on.
2. Name the benevolent dictator — one domain expert, not engineers, not a committee, not
   an outsourced panel (Step 1).
3. Spend the error-analysis budget (60–80% of eval effort): open/axial code ~100 real
   traces to saturation; metrics come from your failure taxonomy, never a vendor's
   library. Re-derive every 2–4 weeks — criteria drift guarantees the list moves (Step 2).
4. Per metric, pick the strongest form the domain permits: deterministic outcome check →
   binary pass/fail with critiques → rubric of binary criteria; decide binary-vs-weighted
   knowing Rogo's 16-point near-success argument; require TPR/TNR floors for any
   automated grader (Step 3).
5. Sort every metric into Brex's two tiers — blocking (accuracy-shaped, "unacceptable
   regression") vs tracked (subjective, trended). Set golden cases with a do-not-ship
   rule, gate customer-facing consistency on pass^k, and size samples with Yan's CI math
   — 20–50 cases early, ~400 to certify a <5% defect bar (Step 4).
6. Curate the hill: capability evals start low, regression evals stay ~100%, prune to
   high-signal cases, feed from production complaints, and retire what saturates
   (Step 5).
7. Write down your position on the four open disputes — eval-driven development, refusal
   scoring, merge-rate vs missed-bugs, benchmark-vs-utility — and what evidence would
   flip each.

**Out of scope:** building and operating the eval infrastructure itself — judges in
production, trace pipelines, platforms, online monitoring — belongs to the
building-the-eval-platform skill; reporting quality metrics to business stakeholders is
a separate, later skill.
