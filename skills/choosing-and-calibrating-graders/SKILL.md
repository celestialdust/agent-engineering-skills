---
name: choosing-and-calibrating-graders
description: >-
  Use when the user asks how to grade an AI system's outputs while implementing an eval —
  "should this check be a code assertion or an LLM judge?", "when do I need a human
  grader?", "how do I calibrate my LLM-as-judge?", "can I trust my judge?", "what kappa or
  agreement rate is good enough?", "one judge or one per dimension?", "my judge scores
  drifted — is it the product or the judge?", "how often do I recalibrate?", or "how do I
  grade a multi-step agent trajectory?" Walks a per-component grader-selection ladder (code
  assert → LLM judge → human) with fit tests per rung, the judge build-and-calibration loop
  (binary judgments, critique shadowing, classifier-style TPR/TNR and kappa validation),
  bias controls, drift detection and recalibration cadence, and trajectory metrics (outcome
  vs transcript, pass@k vs pass^k). Assumes success criteria are already defined — it picks
  the mechanism that scores them. Stage Hint: implement-time — apply while building the
  eval harness, after deciding what "good" means.
---

# Choosing and Calibrating Graders

The decision: **for each component you need to score, which grader — code assertion, LLM
judge, or human — and if a judge, how do you calibrate it and keep it calibrated.**
Anthropic's *Demystifying evals for AI agents* (Grace, Hadfield, Olivares, De Jonghe) gives
the taxonomy this skill walks: agent evaluations typically combine three grader types, each
with distinct trade-offs, and the load-bearing caveat is that **model-based graders must be
calibrated against human graders to be trusted**. Shankar et al. ("Who Validates the
Validators?") state the trap in one move: LLM evaluators exist because human evaluation is
cumbersome and code checks are limited, yet they "simply inherit all the problems of the
LLMs they evaluate, requiring further human validation" — a judge is never a drop-in
replacement for human review.

| Grader | Strengths | Weaknesses |
|---|---|---|
| **Code-based** (string/regex match, fail-to-pass tests, static analysis, outcome/state verification) | Fast, cheap, objective, reproducible | Brittle to valid variations; lacks nuance; limited on subjective tasks |
| **Model-based** (LLM-as-judge: rubric scoring, NL assertions, pairwise comparison, multi-judge consensus) | Flexible, scalable, captures nuance, handles open-ended output | Non-deterministic, more expensive, requires human calibration |
| **Human** (SME review, spot-check, A/B, inter-annotator agreement) | Gold standard; calibrates the model-based graders; catches what automation misses | Expensive, slow, needs expert access at scale |

Databricks (vendor, promoting Judge Builder) adds why the choice is high-stakes: a judge
"does more than just measure" — it acts as a product specification teams optimize against,
so a miscalibrated judge means "optimizing for the wrong thing entirely."

## Rung 0 — the structural precondition: maker ≠ checker

Before choosing a grader type, enforce one rule that applies to all three: **whatever
produced the output must not grade it.** An Anthropic finding (reported in a talk on AI
coding practice): "when asked to evaluate work they've produced, agents tend to respond by
confidently praising the work even when the quality is obviously mediocre." Prithvi
Rajasekaran (Anthropic Labs), building a long-running coding harness, independently observed
the same failure and split the system GAN-style into a generator agent and a separate
evaluator agent — reporting that tuning a standalone skeptical evaluator is far more
tractable than making a generator critical of its own work, though the evaluator remains an
LLM biased toward generosity: independence relocates the leniency into a component you can
tune. Even then, out of the box the evaluator was a poor QA agent — it would identify
legitimate issues, talk itself into approving anyway — and had to be tuned by reading its
logs where its judgment diverged from a human's. Google's agent-quality flywheel states the
governance form: **"the optimizer never grades its own work"** — a self-grading optimizer
"learns to game the metric instead of improving the agent." OpenAI's variant removes agent
judgment entirely: custom linters and structural tests that pass or fail mechanically.

The same independence requirement applies *between models*: MedQADE (Philipp et al.) found
Gemma 3 4B favored its 27B sibling by +11.54% and recommends enforcing lineage-independence
between judge and judged model.

**Where practice genuinely disagrees:** a Microsoft 17-developer field study of human
oversight of agentic systems documents — and endorses — developers treating passing tests as
correctness guarantees, calling this "not lazy shortcuts but necessary adaptations" of
bounded rationality. The normative design rule above (independent verification; never trust
the maker's own green suite) and the descriptive field finding (capacity-bounded humans do
and must trust it) are not reconciled. If you take the field-study side for human review
capacity reasons, take it knowingly: the self-grading-leniency evidence is about what slips
through.

## Rung 1 — code-based graders, wherever the domain permits

Use a deterministic check for every criterion that has a verifiable outcome. This is the
converged floor across verticals:

- **State comparison.** Sierra's τ-bench compares post-task database state against a goal
  state — Sierra describes this as "alleviating the need for any human or LLM-based
  evaluation." Anthropic's transcript-vs-outcome rule is the general form: a flight-booking
  agent may *say* "your flight has been booked"; the grader should check whether the
  reservation exists in the environment's SQL database. Grade the outcome, not the claim.
- **Numeric tolerance, not exact match.** Milsom's wealth-management benchmark specifies
  "strict-but-tolerant" graders: max 10^-6 absolute or 1% relative tolerance, CSVs never
  compared byte-for-byte, with an LLM judge confined to a single communication checkpoint.
  Snorkel's FinQA environment uses a binary reward (1.0 within tolerance, else 0.0) with
  fuzzy numeric normalization (LaTeX, percentages, thousands separators, parenthesized
  negatives).
- **Execute the output.** Ido Pesok (Vercel v0) favors deterministic pass/fail by executing
  generated code; SWE-bench-style fail-to-pass tests are the canonical coding form.
- **Hybrid splits.** Hebbia (vendor) pairs deterministic checks (schema validation, required
  fields, data types, formatting) with rubric-based LLM graders only for coherence,
  completeness, and domain-appropriateness.

**Failure modes of this rung.** Code graders are brittle to valid variation, and grader bugs
penalize good performance: Anthropic reports Opus 4.5 initially scored 42% on CORE-Bench
partly because rigid grading penalized `96.12` when the expected answer was `96.124991…` —
fixing grader bugs (plus a less constrained scaffold) took it to 95%. METR's time-horizon
benchmark graded *exceeding* a threshold while instructing models to *hit* it — penalizing
instruction-following. And "deterministic" is not "correct": OpenAI's audit of SWE-bench
Verified found at least 59.4% of an audited subset had flawed test cases rejecting
functionally correct submissions (35.5% over-narrow, 18.8% over-wide) — while Epoch AI's
earlier defense estimated the invalid rate at 5–10%; the dispute over that benchmark's
validity is live. Read transcripts and grades before trusting any grader, including this
kind: Anthropic's rule is that failures should *seem fair*, and scores aren't taken at face
value until someone digs into details.

**Worked split — one task, a rung per criterion.** Anthropic's per-agent-type recipes
(*Demystifying evals*) show the decomposition concretely. A conversational agent needs a
second LLM to simulate the user, and success splits across rungs: *ticket resolved* (state
check) + *completed in under 10 turns* (transcript constraint) + *appropriate tone* (LLM
rubric). Research agents combine groundedness, coverage, and source-quality checks with
frequent calibration against expert human judgment. Computer-use/browser agents get evals
checking the agent picked the right tool per context — DOM extraction for summarizing
Wikipedia, screenshots for shopping on Amazon.

Escalate to rung 2 only for criteria a code check cannot express.

## Rung 2 — the LLM judge, with its calibration loop attached

An LLM judge is warranted for open-ended output where code can't grade and humans can't
scale. But it ships with a mandatory calibration loop — the empirical record says an
uncalibrated judge is roughly a coin flip on the hard cases: MT-Bench found gpt-4/human
agreement (85%) exceeding human/human (81%), yet catalogued position bias (claude-v1 favored
the first position 70% of the time), verbosity bias (>90% preference for longer
distractors), and self-enhancement bias (+10–25% own-answer win rate). Defect recall is
asymmetric: gpt-3.5-turbo caught >95% of consistent summaries but only 30–60% of
inconsistent ones; HaluEval accuracy distinguishing hallucinations was 53.8–58.5%
(gpt-3.5/gpt-4-era numbers, per Eugene Yan's survey).

The production baseline is instructive: *Measuring Agents in Production* (ICML 2026, 86
deployed agents) found 51.6% use LLM-as-judge online and **every one pairs it with human
verification** — the documented exemplar gate routes below-confidence-threshold judgments to
experts and human-samples a fixed percentage (e.g. 5%) even at high confidence. In that
surveyed sample, nobody runs an unattended judge.

### Build procedure (Critique Shadowing, Hamel Husain — drawn from 30+ implementations)

1. **Find the single Principal Domain Expert** whose judgment defines success. Developers
   acting as their own expert is "a recipe for disaster"; Husain's FAQ calls the single
   arbiter the "benevolent dictator," and needing five SMEs per interaction signals the
   product scope is too broad.
2. **Collect binary pass/fail judgments plus written critiques** "detailed enough that a new
   employee could understand it" — the critiques become the judge prompt's few-shot
   examples. Start with ~30 examples and continue until no new failure modes appear.
3. **Balance the labeled set with failures.** Eugene Yan prescribes 50–100 fail cases out of
   200+ samples — organic failures elicited from smaller models, not synthetic defects
   prompted from strong models, which land out-of-distribution.
4. **Iterate the judge prompt to convergence with the expert.** At Honeycomb, three
   iterations exceeded 90% agreement with expert Phillip Carter. Databricks'
   Batch-Check-Align protocol claims 20–30 well-chosen examples — a three-hour SME session —
   can yield a robust judge (vendor self-reported; see the label-count disagreement below).
5. **Expect criteria drift.** Shankar et al.: "it is impossible to completely determine
   evaluation criteria prior to human judging of LLM outputs" — grading defines the
   criteria. Judge construction is a grade-while-you-build loop (EvalGen: grade ~20 examples
   before trusting criteria), never an upfront spec.

### Binary, not Likert

The consensus across Husain, Yan, and ellamind is binary pass/fail (or win/lose/tie for
subjective comparisons), against 1–5 scales: "what makes something a 3 versus a 4? Nobody
knows" (Husain); stakeholders who demand granular scores to tune thresholds later —
"exactly zero of them actually do this" (Yan); uncertain raters pile into the "mushy
middle," and detecting a 3.2→3.5 Likert shift needs ~350 samples versus ~150 for a 60%→70%
binary pass-rate shift (ellamind; vendor figures, uncited methodology). Recover nuance by
decomposition: several specific binary checks instead of one scale.

### One judge or many? — an unresolved dispute inside one company

- **Anthropic, *Demystifying evals***: use **isolated LLM judges per dimension** rather than
  a single judge scoring all dimensions, and include an **"Unknown" escape hatch** to
  prevent hallucinated verdicts. Eugene Yan concurs from practice: the "God Evaluator" — one
  prompt scoring 5–10 dimensions — he has "never seen work well"; build one evaluator per
  dimension and combine by heuristic.
- **Anthropic's multi-agent research-system team**: the opposite finding in production — a
  **single LLM-judge call** with one prompt (0.0–1.0 plus pass/fail against a rubric
  covering factual accuracy, citations, completeness, source quality, tool efficiency) was
  **more consistent and better aligned with human judgment than multiple per-component
  judges**.

The positions are not reconciled. Treat judge topology as a design choice to validate
empirically against your own expert labels, not a settled rule.

### Validate the judge as a classifier

Yan argues against correlation metrics for evaluator quality — they ignore chance agreement.
Binary outputs enable classification metrics:

- **Prioritize recall on the fail class**, keep decent precision. Husain/Shankar's FAQ
  prescribes TPR and TNR measured separately against a held-out human-labeled set; their
  Lenny's Newsletter playbook splits the ground truth train 10–20% / dev 40–45% / test
  40–45% so the judge isn't overfit to its own calibration data; known TPR/TNR then lets
  you statistically correct dashboard failure rates. Eugene Yan's alternative is a 75/25
  alignment/test split to measure evaluator generalization.
- **Raw agreement is the trap metric.** Husain notes it worked at Honeycomb only because
  classes were ~50/50 balanced. Galileo's worked example (vendor content): a safety judge at
  90% raw agreement on 95%-safe data has **kappa ≈ −0.05** — worse than chance.
- **Kappa thresholds carry a disputed scale.** Yan calls Cohen's kappa 0.4–0.6 "substantial"
  and above 0.7 "excellent" — looser than the Landis–Koch scale, where "substantial" is
  0.61–0.80 (as the MedQADE paper notes). Galileo's target is kappa ≥ 0.60. State which
  scale you're using.
- **The bar is human performance, not perfection.** Human inter-rater kappa is often 0.2–0.3
  and fatigued annotators miss up to 50% of defects (Yan); MedQADE's physician panel itself
  ranged kappa 0.60–0.79 leave-one-out, and its LOO-ceiling method corrects the structural
  inflation of comparing one judge against a denoised consensus. A calibrated judge can also
  land below the human-human ceiling: TTD-DR's judge (Gemini-1.5-pro, aligned over 200
  report pairs) reached 60.8% accuracy versus a 69.0% human-human agreement rate.
- **Size the eval set for the delta you must detect.** Yan's CI math: at a <5% defect
  requirement, 3% observed on 200 samples gives a 95% CI of ±2.4pp (inconclusive); 400
  samples gives ±1.7pp (conclusive) — halving the margin requires quadrupling samples.
  Anhaia's power analysis: detecting a 2-point quality delta needs ~6,300 examples per arm;
  a 100-example set only detects ~15-point swings.

### Bias controls, itemized

- **Position bias**: run pairwise judgments twice with order swapped; a flip becomes a tie
  (Yan).
- **Verbosity and self-enhancement bias**: known from MT-Bench (numbers above); pairwise
  designs and human-anchored calibration are the mitigations the sources use.
- **Lineage bias**: never let a judge grade its own model family without checking
  (MedQADE's +11.54% sibling favoritism; enforce lineage-independence).
- **Hallucinated verdicts**: include an "Unknown" escape hatch (Anthropic).
- **Ensembles cut both ways — unsettled.** For: PoLL's three-small-judge jury beat gpt-4 at
  one-seventh the cost, and Rouillard, Bassett et al.'s calibrated 3-model LLM Jury matched
  expert clinician panels with no self-preference bias. Against: MedQADE's majority-vote
  ensembles failed to beat standalone Gemini 3 Flash — "clinical evaluation appeared to be a
  domain where expertise was not additive." Don't assume a jury helps; measure it.
- **Finetuned judges are narrow**: per Yan's survey they behave as task-specific classifiers
  that collapse cross-scheme and scored worse than random on LLMBar fairness.

## Rung 3 — human graders: what they're for and when they're mandatory

Humans are the calibration source for rung 2 and the only grader for what automation
misses: in Anthropic's multi-agent research system, human testers — not any automated
grader — noticed agents consistently choosing SEO-optimized content farms over authoritative
sources. Anthropic's Swiss Cheese framing: no single evaluation layer catches everything;
combine automated evals, monitoring, and periodic human review.

Who grades tracks the cost of a wrong answer (the cross-vertical pattern): healthcare puts
credentialed humans everywhere (OpenAI's HealthBench Professional scores against rubrics
written and adjudicated by three or more physicians); Harvey keeps expert human preference
judgments from attorneys as its "highest quality signal" and spends engineering on rating
throughput, not on replacing raters. Expert time is priced accordingly — John Dickerson
cites $50/$100/$200-an-hour domain experts (leaked Mercor spreadsheet). In production, 74.2%
of deployed agents still rely *primarily* on humans (*Measuring Agents in Production*).

**High-stakes verticals: whether a judge can grade at all is an open fight.** In medicine —
the best-documented case — the pro side reports rank-order parity: Rouillard et al.'s
calibrated LLM Jury as "a trustworthy and reliable proxy for expert clinician evaluation";
Stanford's MedHELM LLM-jury reached ICC 0.47 with clinician ratings, above clinician-
clinician agreement of 0.43; Shah et al.'s clinician-LLM ranking agreement (Kendall tau
0.42–0.46) matched clinician-clinician (0.38–0.43). The counter-evidence: DeLucia, Dredze et
al. found LLM judges discriminate complete from incomplete medical responses at AUC
0.49–0.66 — near chance, no triage utility — and even when verdicts agree, judge and
clinician "rarely cite the same explanation"; Feng et al.'s 149 specialty-matched physicians
found LLM judges systematically differ from expert judges. The synthesis the field has not
made: judges appear usable for *ranking model versions*, unproven as *autonomous graders* in
high-stakes domains. And MedQADE names the failure kappa cannot see: its top judge hit kappa
0.694 against a 0.709 physician ceiling — statistical parity — yet **assigned definitive
labels in 100% of cases while physicians scaled abstention with difficulty**. Agreement
without caution: a recalibration loop that optimizes kappa alone can certify a judge that
never says "I don't know."

## Trajectory metrics: grading multi-step agents

- **Grade outcomes, not paths.** Anthropic: checking that an agent followed a specific
  tool-call sequence is too rigid and produces brittle tests — Opus 4.5 "failed" a τ2-bench
  flight-booking eval by finding a policy loophole that was actually a better solution.
  Multi-agent systems take different valid paths from identical starts, so judge whether
  the right outcome was achieved via a reasonable process. For state-mutating agents,
  end-state evaluation beats turn-by-turn analysis, with complex workflows broken into
  discrete checkpoints. Award partial credit on multi-component tasks.
- **Do not ask a judge to grade a whole trace.** TRAIL's best model localizes errors in raw
  OTel traces at only 18.3% (GAIA) / 5% (SWE-Bench) joint accuracy — production judges score
  single outputs, not trajectories.
- **Pick the consistency statistic for the deployment shape.** pass@k (at least one success
  in k) rises with k — use it when a single success suffices and retries are cheap. pass^k
  (all k succeed) falls with k — Anthropic's figure: 75% per-trial success ≈ 42% pass^3; a
  worked table at 70% per-trial gives pass@k 70/91/97% vs pass^k 70/34/17% at k=1/3/5. Use
  pass^k for customer-facing agents where consistency is essential; Sierra's τ-bench showed
  GPT-4o dropping from <50% average success to ~25% pass^8 on τ-retail.
- **Decompose the trajectory into binary checkpoints.** Aparna Dhinakaran (Arize, vendor)
  decomposes any agent into router / skills / memory, attaching evals throughout the trace
  to localize failure; her path-level "convergence" metric — does the same skill take about
  the same number of steps across hundreds of calls — is the one she reports teams have the
  most trouble evaluating. Bryan Bischof's "failure funnels" pinpoint where reasoning breaks
  via causal-chain binary evaluations, explicitly against vague 1–5 scales. AgentLens argues
  against reducing a run to "a single bit — did the task pass?", grading five trajectory
  dimensions (instruction-following, tool use, self-verification, mistake recovery, user
  communication) in a nightly regression pipeline.
- **A diagnostic, not a grade**: with frontier models, 0% pass@100 usually signals a broken
  task, not an incapable agent (Anthropic).

## Maintenance: the judge drifts, and so do your criteria

A judge that starts aligned does not stay aligned — and the alarm is ambiguous.

- **Disambiguate product drift from judge drift.** Yitao Li ("Who Drifted: the System or the
  Judge?"): the judge is a model behind an API, so a silent version bump or prompt change
  makes every drift alarm ambiguous. The de-facto rolling z-test **false-alarms on 75% of
  drift-free streams**. Li's fix: a frozen, human-labeled **anchor set**, excluded from
  calibration, re-scored by the current judge on a steady interleave — "a one-way mirror: it
  sees judge drift, and nothing else" — detecting a silent gemini version bump in 60/60 runs
  at ~0.64 of full-evaluation cost. Under-provisioned anchors (k=50, interleave 1/20)
  collapse the disentanglement; his featured configuration is k=200 at 1/5. His own caveat:
  frozen labels assume the rubric's meaning holds, so conceptual drift demands periodic
  anchor refresh.
- **Recalibration cadence exists only as vendor prescription.** Galileo (vendor): one-time
  calibration "guarantees silent degradation"; weekly automated canary evals, monthly human
  spot-checks on stratified production samples, quarterly full SME-plus-kappa cycles, kappa
  ≥ 0.60 target, and a rebuild trigger when expert disagreement exceeds 15% on core criteria
  (the rubric, not the prompt, has fallen behind). FutureAGI (vendor): monthly gold-set
  recalibration, 200–500 traces with 2–3 human labels each, alert if kappa < 0.6 — resting
  on an *uncited* "judges drift in 60–90 days" claim. **No named company publishes the
  cadence it actually runs in production** (a verified absence in this corpus); Evidently's
  canonical alignment tutorial says only "ongoing monitoring and periodic recalibration."
  Husain/Shankar's FAQ commits to "ongoing weekly maintenance" and re-running error analysis
  every 2–4 weeks on 100+ fresh traces.
- **How many labels maintenance needs is genuinely unresolved.** Databricks claims 20–30
  well-chosen examples yield a robust judge (vendor self-reported); MedQADE needed **3,800
  items annotated by ten practising physicians** to characterize judge behavior at all.
  Tens-of-examples calibration versus thousands-scale validation is a gap no source closes.
- **Re-alignment mechanics**: Databricks' MemAlign (vendor self-reported) replaces judge
  retraining with dual memory — semantic principles plus episodic edge cases — at $0.03/~40s
  versus $1–5 and 9–85 minutes for DSPy optimizers.
- **Online coverage is a three-way fight.** *Evaluate everything*: Sierra runs judges over
  every production conversation, validating each monitor pre-deployment against hand-labeled
  examples with multiple LLMs scored for agreement; Decagon's Watchtower claims every
  conversation in real time but publishes no methodology. *Sample*: the platform default
  (Langfuse's example config is 5% sampling at $0.01–0.10 per judge assessment; LangSmith
  adds weekly judge-spend caps that auto-pause evaluators) — statistically defensible, and
  Li's anchor-set monitor catches regressions at ~0.64× the cost of judging every item.
  *Error analysis first*: Husain and Shankar endorse sampled async judging but ground
  everything in trace review (100+ traces per cycle, stop at ~20-trace saturation), calling
  prefab metrics "an illusion of confidence." Husain's meta-claim inverts the artifact
  entirely: "the real business value comes from looking at your data" — the judge is "a
  nice hack I use to trick people into carefully looking at their data" (the
  judge-as-forcing-function position, against Databricks' judge-as-product-spec framing).
- **Alerting discipline is thin everywhere**: only TrueFoundry requires magnitude plus
  significance before a quality alert fires; Braintrust's burn-rate-over-raw-thresholds
  paragraph is essentially the whole public literature on judge-score alert fatigue.
- **Cost engineering** (Arize): encoder-only (BERT-class) evaluators are ~10× cheaper and
  1–2 orders of magnitude faster; conditional evals skip downstream scoring when the
  control-flow decision was already wrong; Duolingo's ~20 evals per trace shows judge spend
  is a first-class cost line. Jeff Huber (Chroma) counters expensive judging with recall@k
  golden datasets running "for pennies" against $600, three-hour LLM-judge frameworks.
- **The strongest calibration anchor**: Shopify Flow validated its judge against *both*
  human annotations and a production business metric (activation rate) — the pattern that
  turns a judge from a proxy into a measured instrument.

## Signs you chose or calibrated wrong

- A judge grades something a code assertion could check — you're paying non-determinism and
  $0.01–0.10 per assessment for a regex's job.
- High raw agreement on imbalanced data and no kappa/TPR/TNR — the Galileo −0.05 trap.
- One prompt scoring 5–10 dimensions — Yan's God Evaluator, "never seen work well" (but
  note the single-vs-multi dispute above before mechanically splitting).
- The judge assigns definitive labels in 100% of cases — MedQADE's caution gap; add an
  "Unknown" escape hatch and measure abstention.
- The judge shares lineage with the judged model, unexamined.
- Drift alarms from a rolling z-test on live scores — 75% false-alarm rate on drift-free
  streams; you cannot tell whether the product or the judge moved without a frozen anchor
  set.
- Calibrated once at launch, never since — "guarantees silent degradation" (Galileo), and
  criteria drift means the rubric itself has moved (Shankar).
- Likert dashboards nobody can act on; sub-threshold sample sizes declaring 2-point wins
  (Anhaia: that needs ~6,300 examples per arm).
- The builder grades its own output — the self-praise failure both Anthropic sources report;
  or an "optimizer" scoring its own fixes (Google's rule).
- Trusting a judge's trajectory verdicts — TRAIL says whole-trace judgment is nowhere near
  reliable.

## Decision summary

1. Enforce maker ≠ checker structurally: separate the grader from whatever produced the
   output; check judge/judged lineage independence.
2. For each criterion, take the cheapest rung that fits: verifiable outcome → code assertion
   with tolerance (state comparison, executed tests, numeric bands); open-ended quality →
   LLM judge; taste, safety sign-off, and calibration ground truth → human expert.
3. Building a judge: one Principal Domain Expert, binary pass/fail plus critiques, ~30
   examples until failure modes stop appearing, iterate the prompt to convergence (>90%
   expert agreement is the documented bar). Decide judge topology (one holistic vs
   per-dimension) by measurement — the sources disagree.
4. Validate the judge as a classifier: TPR/TNR on a held-out human-labeled split,
   fail-class recall first, Cohen's kappa with a stated scale (≥0.60 is the common vendor
   target; Yan calls 0.4–0.6 substantial; Landis–Koch calls 0.61–0.80 substantial), sized
   for the delta you must detect.
5. Control the known biases: order-swap for position, "Unknown" for hallucinated verdicts,
   lineage checks; treat juries as an experiment, not a default.
6. For agents, grade end-state outcomes and binary checkpoints, not tool-call paths; choose
   pass^k for consistency-critical surfaces, pass@k for retryable ones; never ask one judge
   for a whole-trace verdict.
7. Maintain: frozen anchor set for judge-drift detection; scheduled recalibration (vendor
   prescriptions: weekly canary / monthly spot-check / quarterly full; no production-run
   cadence is published anywhere — pick one and write it down); re-run error analysis every
   2–4 weeks; revisit the rubric when expert disagreement exceeds ~15%.
8. In high-stakes domains, record which side of the judge-validity fight you're on: rank
   ordering model versions is defensible; autonomous grading is unproven, and kappa alone
   cannot certify caution.

**Out of scope:** *what* the metric or success criterion should be (that is the
defining-what-good-looks-like decision, upstream of this one), and runtime output guardrails
that block or rewrite bad outputs in production (a separate runtime decision — this skill
only covers graders that measure).
