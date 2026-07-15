---
name: sizing-and-trusting-eval-results
description: >-
  Use when the user asks whether an eval metric movement can be believed — "is this
  improvement real or noise?", "how many eval cases do I need?", "how many runs should I
  average?", "pass@k or pass^k?", "is a 2-point gain significant?", "why did the score
  move when I changed nothing?" — or when sizing an eval set or attributing a delta
  among model, harness, tasks, and noise. Walks through
  power math tying sample size to effect size, pass@k vs pass^k reading, multi-run
  mean±stddev protocols, held-out splits and contamination checks, variance
  decomposition before crediting a change, and a trust checklist for published numbers.
  Not for designing the eval itself — tasks, graders, capability-vs-regression suites,
  infrastructure (that is building-the-eval-platform) — and not for building or
  calibrating LLM judges or human-agreement metrics (that is
  choosing-and-calibrating-graders). Stage Hint: implement-time — apply when reading
  results and deciding if a change actually improved the system.
---

# Sizing and Trusting Eval Results

The decision: **whether the metric movement in front of you may be believed — and what
sample size, run count, and controls would make it believable.** This skill assumes an
eval already exists and produces numbers. The question is purely statistical and
forensic: is this delta signal, noise, a confound, or an artifact? Claw-SWE-Bench
(Zheng, Han et al., TokenRhythm Technologies) states the default posture: under
single-run aggregates, "differences of only a few percentage points should therefore
not be overinterpreted as stable system superiority." Every step below is a way to earn
the right to overrule that default.

## Step 1 — Identify the statistic you are reading: pass@k vs pass^k

Agent output varies across trials, so the same underlying reliability produces two
summary statistics with opposite shapes (Anthropic, *Demystifying evals for AI agents*
— Grace, Hadfield, Olivares, De Jonghe):

- **pass@k** — probability of **at least one** success in k attempts. **Rises with k.**
  Correct when a single success is enough — the user can retry, or a verifier catches
  failures cheaply.
- **pass^k** — probability that **all k trials succeed**. **Falls with k.** Correct for
  customer-facing agents where consistency is the product. Anthropic's figure: **75%
  per-trial success ≈ 42% pass^3**.

The gap between the two shapes is not academic. Sierra's τ-bench made pass^k its
signature metric (re-running the same task with lexical variation in simulated-user
utterances) and found the best agent tested (GPT-4o) at **under 50% average success**
falling to **~25% pass^8** on τ-retail — a 60% drop from pass^1. A single-run pass rate
read as "the" reliability of a production agent overstates consistency by exactly this
kind of margin.

Two consequences before any sizing math:

1. **Declare which statistic your product needs** before comparing runs. A retryable
   internal tool and a customer-facing agent with identical per-trial rates have wildly
   different effective reliability.
2. **Use pass@k as a task diagnostic.** Anthropic: with frontier models, **0% pass
   across many trials (0% pass@100) most often signals a broken task, not an incapable
   agent**. A zero that survives many attempts is evidence about your eval, not your
   system.

## Step 2 — Size the sample against the effect you expect

The whole sizing question reduces to one pairing: expected effect size vs sample count.
Both ends are documented with numbers.

**Small samples are legitimate when effects are large.** Anthropic argues directly
against the belief that only hundreds of cases are useful: **20–50 simple tasks drawn
from real failures is a great start, because early large effect sizes mean small
samples suffice**. Their multi-agent research team's concrete case: **~20 queries**
representing real usage, where a single prompt tweak moved success **30% → 80%** — a
swing a 20-query sample detects easily. Ben Hylak (founder of eval company Raindrop,
disclosed conflict of interest) runs the same regime deliberately: **5–10 golden
cases** ("if your agent starts failing your golden cases, you do not ship"), with the
pruning rule "20 high-signal cases beats 200 low-signal ones."

**Small samples are innumerate when effects are small.** Anhaia's eval-set-sizing power
analysis puts numbers on the other end: detecting a **2-point quality delta needs
~6,300 examples per arm**, and a **100-example set only detects ~15-point swings**. If
your suite has 100 cases and you are celebrating a 3-point gain, the math says you are
reading noise.

**The bridge is the square-root law.** Eugene Yan: standard error falls with the square
root of sample size, so **halving the margin of error requires quadrupling samples**.
His worked confidence-interval example: with a product requirement of <5% defect rate,
observing 3% defects on **200 samples** gives a 95% CI of roughly 0.6–5.4% —
inconclusive, because the upper bound exceeds the requirement; doubling to **400
samples** shrinks it to ±1.7% (upper bound 4.7%), which passes. Run this exact shape of
calculation — requirement, observed rate, CI at your n — before declaring any threshold
met.

**Metric choice changes the power bill.** Björn Plüster (ellamind; vendor figures with
no cited methodology): detecting a 3.2 → 3.5 shift on a 1–5 Likert scale takes **~350
samples**, versus **~150** for a 60% → 70% binary pass-rate shift — one reason binary
pass/fail metrics are cheaper to power, independent of the grader-design arguments for
them.

The procedure:

1. Estimate the effect size you expect. Early development: tens of points (prompt fixes
   on a broken flow). Mature system: single points.
2. Match n to it. Tens of cases for tens of points; hundreds for ~10-point deltas;
   thousands per arm for low-single-digit deltas.
3. As the system matures and effect sizes shrink, either grow the suite or raise the
   bar — accept only deltas large enough for your current n to resolve.

## Step 3 — Set the run-count protocol before comparing anything

One run per configuration is an anecdote. The published protocols that survived
scrutiny all repeat runs and report spread:

- The Terminal-Bench 2.0 leaderboard **requires k=5 runs** per submission and reports
  scores with error bars (e.g. Claude Code + Opus 4.5: **52.1% ± 2.5**); its headline
  experiment ran at least five runs per agent-model pair — 32,155 trials total
  (Merrill, Shaw et al.).
- Anthropic reported Claude Sonnet 4.5's SWE-bench Verified score (77.2%) **averaged
  over 10 trials**.
- Mem0's paper averaged **10 independent runs with standard deviations**, and its
  co-founder's rebuttal to Zep specifically attacked **single-run reporting** as one of
  the disputed practices.
- Anthropic's skill-creator repeats runs in both of its loops: the trigger-query
  (description-optimization) loop runs each query **3×** for a reliable rate, and the
  separate benchmark flow reports pass rate, time, and tokens as **mean ± stddev with
  deltas** — then runs an analyst pass that flags **high-variance/flaky evals** and
  **assertions that pass regardless of the skill** (non-discriminating checks measure
  nothing).

**Run agreement is itself a diagnostic, not just error-bar fuel.** *Don't Blame the
Large Language Model* (Ben Sghaier, Li, Adams & Hassan, Queen's University) ran only
two runs per task across 3,500 executions — but **87.7% of task executions in perfect
binary agreement across the two runs** was enough to rule out LLM stochasticity as the
source of release-to-release score fluctuation, pinning it on the scaffold instead. If
cross-run agreement is high and your score still moves between versions, noise is not
the suspect; a confound is.

**Significance machinery fits weekend-scale experiments.** Ivan Seleznov's 650-trial
skill-activation study (3 description styles × 4 environment conditions × 18 queries ×
3 repetitions) reported a Cochran–Mantel–Haenszel odds ratio of **20.6 (p < 0.0001)**
for directive over passive phrasing — a controlled design with real statistics at a
scale one person can run.

Two cautions on reading repeated measurements:

- **Magnitude and significance are separate gates.** TrueFoundry's alerting rule
  requires both before a quality alert fires — a tiny-but-significant wiggle and a
  large-but-non-significant swing are both non-actionable.
- **Repeated testing without error control manufactures alarms.** Yitao Li ("Who
  Drifted: the System or the Judge?") measured the de-facto practice of re-running a
  rolling-window z-test at α = 0.05 on every observation: it **false-alarms on 75% of
  drift-free streams**. His replacement is a frozen human-labeled **anchor set**,
  excluded from calibration and re-scored by the current judge on interleave — "a
  one-way mirror: it sees judge drift, and nothing else" — which caught a real silent
  judge-model version bump in **60/60 runs** at ~0.64 of full-evaluation cost. If you
  test a stream continuously, use a procedure designed for it, or your monitoring's
  apparent vigilance is just absent error control.
- **Aggregates hide component regressions.** Google's agent-quality flywheel team says
  to "trust the deltas between runs more than any single number," and their own case
  study shows why: a blended task-success score of 0.80 hid an ignored-revision failure
  until a dedicated `revision_honored` rubric made it countable (21% → 5%).

## Step 4 — Decompose the variance before attributing the delta

When a score moves, the candidate causes are: your change, the model, the harness, the
task sample, the grader — including the judge model itself, which sits behind an API
and can silently version-bump (Li's frozen anchor set, Step 3, is the disentanglement
protocol) — and noise. Steps 1–3 handle noise. This step handles the confounds — and
they are measured to be large.

**The harness effect.** Anthropic's framing: when you evaluate "an agent," you evaluate
the harness and model together, not the model alone. The measured sizes:

- Michael (Kaggle/Google benchmarks team, citing a Morph LLM blog post): on SWE-bench
  Pro, six frontier models score within a couple of percentage points of each other
  while the harness causes **about a 22% performance difference** — evaluators risk
  "testing the harness, not the model."
- Zhang, Wang, Ge, Xu, Hamm & Reddy (*Stop Comparing LLM Agents Without Disclosing the
  Harness*): a controlled 3×3 model-by-harness factorial measured **harness variance of
  18.48 pp² against model variance of 2.37 pp² — a 7.80× ratio, with 6 ranking
  reversals out of 9** model-pair/harness-pair comparisons (the authors explicitly do
  not claim the ratio is universal).
- Configuration counts as harness: Nick (PM, Kaggle Benchmarks) reports a lab reran a
  published benchmark with context compaction enabled — which the original run had not
  enabled — and published much better numbers; neither was wrong, but undisclosed
  configuration made them incomparable.
- For simulated-user evals, the user-simulator LLM is part of the harness — hold it
  constant: its choice alone moves agent success by up to **9 percentage points** on
  τ-bench retail tasks (*Lost in Simulation*), and RealUserSim's behaviorally-grounded
  simulator degrades agent task success 3.2–3.5% on TauBench — evidence that
  cooperative simulators inflate scores.

**The protocol that controls it.** Zhang et al.'s minimal valid design: a **2×2
model-by-harness grid with task order, execution environment, evaluation script, API
parameters, and stopping rules held constant** — report harness-induced and
model-induced variance, their ratio, and ranking-reversal counts beside the headline
score. Their closing standard: until harness specifications are disclosed, leaderboard
comparisons for long-horizon agents "should be treated as incomplete and potentially
misleading."

**The fixed-model longitudinal method.** *Don't Blame the LLM* inverts the usual
experiment — fix the model (self-hosted Qwen3-Next-80B), vary only the scaffold across
**35 sequential Qwen Code CLI releases**: no statistically significant resolve-rate
improvement across 35 releases, while later versions consumed nearly double the tokens;
**every documented regression passed a 300+ test CI suite**. If your agent CLI
auto-updates, the thing that moved between your Tuesday and Thursday runs may be the
scaffold, not your change or the model.

**The paired-evaluation corollary for your own A/B.** Hold the harness and its
configuration constant and change only the artifact under test — SkillsBench and
SWE-Skills-Bench both enforce this with the identical task run under matched
with/without conditions; SkillAudit names it the "baseline comparison principle";
Anthropic's skill-creator spawns with-skill and baseline runs in the same turn. The
with/without delta is also the only honest measure of an artifact's contribution:
SWE-Skills-Bench found **39 of 49** public SWE skills yield zero pass-rate improvement
(average +1.2%, three actively degrading), and Nick Nisi measured one skill at **77%
task success loaded versus 97% unloaded** — negative lift discovered only by paired
measurement.

**The grader is a variance source too.** Two Anthropic-documented cases where the score
was an artifact: Opus 4.5 scored **42% on CORE-Bench** due to rigid grading (penalizing
`96.12` against expected `96.124991…`), jumping to **95%** after grader fixes and a
less constrained scaffold; METR's time-horizon benchmark contained tasks whose grading
required *exceeding* a threshold the instructions said to *optimize to* — penalizing
models that followed instructions. Anthropic's stated practice: do not take eval scores
at face value until someone reads the transcripts and the failures seem fair. (How to
*build and calibrate* graders is the adjacent skill; here the rule is only: before
attributing a delta to your change, rule the grader out.)

## Step 5 — Guard the split: held-out sets, overfitting, contamination

Any number produced on data the system was tuned against is inflated. The protocols:

- **Train/test split even for tiny suites.** Anthropic's skill-creator
  description-optimization loop generates 20 trigger queries, does a **60/40 train/test
  split**, iterates up to 5 times, and **selects the winner by test score** — explicitly
  to avoid overfitting the artifact to its tuning examples.
- **Hold-out sets as the suite grows.** Jake Heller (Casetext/CoCounsel) scaled his eval
  from ~a dozen cases to 50 to 100 **with a hold-out set** while grinding task
  performance from ~60% to ~97%.
- **Negative controls.** OpenAI's skill-testing methodology requires every case set to
  include **at least one negative control** (a should-not-trigger case); Anthropic's
  balanced-problem-set rule is the same idea — one-sided evals create one-sided
  optimization, so a rising pass rate on a one-sided set can mean the system got more
  trigger-happy, not better.
- **Teaching to the test, caught in the wild** (Dell Zhang, *The Benchmark Theatre*):
  MemPalace's headline **100%** on LoCoMo came from writing three patches for three
  specific dev-set questions — against an honest documented 60.3%; EverMemOS claimed
  **92.32%** and a third-party reproduction got **38.38%**.
- **Contamination is split leakage at training scale.** OpenAI's red-teaming found every
  frontier model tested could reproduce SWE-bench Verified gold patches or problem text
  verbatim (Gemini 3 Flash emitted the exact patch for django-11099 from the task ID
  alone; the probed targets were non-reasoning models). Cursor refreshes CursorBench tasks every few months specifically against
  contamination. And within a suite, isolate trials: Anthropic found Claude gaining an
  unfair advantage by **examining git history left over from previous trials**.

## Step 6 — The trust checklist for any headline number

Before believing a published score, a vendor delta, or your own dashboard:

1. **Is it above the benchmark's error ceiling?** Penfield Labs' LoCoMo audit (reported
   by Dell Zhang) found 99 score-corrupting errors in 1,540 questions (6.4%) — a
   theoretical ceiling of ~93.6%, making any higher claim arithmetically suspect — and
   the benchmark's standard judge accepted **62.81% of intentionally wrong-but-topical
   answers** (Penfield maintains a competing memory project — Zhang flags the COI but
   cross-checked the figures against the open audit repo).
2. **Does a trivial baseline beat it?** Letta's plain filesystem agent (four file
   tools, no memory system) scored **74.0%** on LoCoMo — above Mem0's reported 68.5%
   for its best variant; Mem0's own paper shows a simple full-context baseline (~73%)
   beating its best configuration (~68%); ConvoMem found naive full-context at
   **70–82%** where RAG-based memory systems managed 30–45% on histories under 150
   conversations. Always run the dumb baseline before crediting the clever system.
3. **Is the denominator stable?** Mem0's co-founder alleges Zep's original 84% LoCoMo
   claim included Category-5 correct answers in the numerator while excluding
   Category-5 questions from the denominator (~25.6pp inflation); Intercom's redefined
   Automation Rate excludes "Fin Constrained" conversations from the denominator —
   mechanically raising Resolution Rate (worked example: 33% → 50%) while Intercom
   states "the definition of a resolution is not changing." A metric whose denominator
   moved is not comparable to its own history.
4. **Is the metric saturated?** Anthropic: an eval stuck at 100% gives no signal and
   makes large capability gains look like small bumps — the code-review startup Qodo
   was initially unimpressed by a genuinely better model because its one-shot evals
   missed gains on longer tasks. OpenAI read SWE-bench Verified's 74.9% → 80.9% over
   six months as exposure, not capability.
5. **Does it carry a cost column?** Claw-SWE-Bench: similar resolved rates can hide
   costs differing by orders of magnitude (**$1,399.1 for 78.0%** vs **$8.2 for
   70.3%**); Terminal-Bench's minimal Terminus 2 harness roughly matched Claude Code on
   the same model at **3.9M vs 256.9M input tokens**. A quality delta without a cost
   delta is half a result.
6. **Can it be traced to a primary measurement?** The Hermes Agent "40% faster with 20+
   self-created skills" claim exists only as a circular attribution chain — a
   third-party review credits "Nous internal benchmarks," while Nous's own docs credit
   a Medium post that cites the third party back. What a believable self-improvement
   number looks like instead: Soheil Feizi's (RELAI) verifiable-continual-learning
   triple — an **executable test**, a **measured before/after delta**, and a
   **regression test** — or Lovable's blank-injection holdout, where the system
   deliberately withholds the learned entry from a sample and compares real project
   success between arms (Benjamin Verbeek). These two exemplars disagree on *when* the
   delta must be measured — Feizi argues production logs are not learning environments
   and demands an offline replayable test before the change ships; Lovable verifies
   only online, per-entry, post-deployment, with no replayable environment in the loop
   — an unresolved methodological split, not two interchangeable answers.

## Where credible sources genuinely disagree

Carry these as open disputes; do not resolve them by fiat.

### Disagreement 1: Does the model or the harness dominate the score?

- **Model side:** Terminal-Bench 2.0 (Merrill, Shaw et al.): "model selection is
  usually more important than agent scaffold when optimizing for performance" — Codex
  CLI gains 52 points moving GPT-5-Nano → GPT-5.2, while Gemini 2.5 Pro gains only 17
  from a harness swap.
- **Harness side:** Michael (Kaggle/Google, citing Morph LLM): six frontier models
  within a couple of points while the harness causes ~22%; Zhang et al.'s Binding
  Constraint Thesis holds harness-induced variance "is often comparable to or larger
  than" model-induced variance in current long-horizon agent evaluations, with their
  factorial measuring a 7.80× variance ratio.

The published boundary conditions (no paper reconciles the positions head-on): Zhang et
al. restrict their thesis to long-horizon tasks and **comparable frontier models**;
Terminal-Bench's huge model effect comes from spanning nano-scale to frontier models.
Claw-SWE-Bench's tables show both shapes: among functional harnesses on a strong model,
model spread (29.4pp) exceeds harness spread (12.5pp), while the giant swings come from
broken-vs-functional adapters (54.3pp) and weak backbones (27.4pp). Which factor
"dominates" depends on how wide a range of models and how broken a range of harnesses
your comparison spans. Practical consequence: don't import either verdict — run the 2×2
on your own stack.

### Disagreement 2: Is the canonical public number valid at all?

- **OpenAI** retired SWE-bench Verified from its reporting: of 138 audited problems its
  model failed consistently, **at least 59.4% had flawed test cases** rejecting
  functionally correct submissions, plus verbatim contamination in every frontier model
  tested.
- **Epoch AI** (Brand & Denain) estimates the invalid-sample rate at roughly **5–10%**,
  calls it relatively low, and defends the benchmark — while documenting that ~90% of
  tasks are sub-hour bug fixes, Django is nearly half the set, and scaffold choice
  moves scores up to 20%.

The audits sampled differently: OpenAI audited only problems its model could not solve
(where flawed tests concentrate); Epoch extrapolated from problems missed by top
leaderboard entries. Both agree contamination risk is high. Before trusting or
dismissing any benchmark number, check which sampling frame the validity estimate came
from.

### Disagreement 3: Dueling first-party numbers with tight error bars

The same system on the same benchmark carries two live numbers: **Zep's corrected
self-report is 75.14% ± 0.17** on LoCoMo; **Mem0's standardized 10-run replication of
Zep is 58.44% ± 0.20**. A 16.7-point gap, unreconciled — Zep attributes low scores to
Mem0's implementation errors; Mem0 attributes Zep's high scores to changed prompts,
templates, and the denominator issue above. The statistical lesson: **a small standard
deviation proves precision, not accuracy.** Protocol differences dwarf sampling noise,
and ±0.2 error bars on both sides of a 16.7-point gap mean at least one protocol is
measuring something other than what it claims.

## Signs you are trusting a number you shouldn't

- The delta you're celebrating is smaller than what your n can resolve (100 cases,
  3-point gain — Anhaia's math says ~15 points is your floor).
- One run per configuration, no error bars, and a conclusion about which system is
  better (Claw-SWE-Bench's own warning against its single-run tables).
- The comparison spans two harnesses, two configurations, or a self-run artifact vs a
  verified leaderboard — cross-run incomparability, the case the Harness Card
  disclosure prescription exists to close (Zhang et al.).
- Your score moved between two dates and your agent CLI auto-updated in between (the
  fixed-model study found every scaffold regression passed CI).
- The pass rate is 100% — a saturated eval measures nothing; per Hamel Husain, ~70%
  may indicate a meaningfully stress-testing suite, while "100% likely means you
  aren't challenging the system."
- The improvement was measured on the same examples the change was tuned against, with
  no held-out set and no negative controls.
- A vendor number with tight error bars contradicts another vendor's number with tight
  error bars, and you picked the one you liked.

## Out of scope

Adjacent decisions this skill deliberately does not own: **designing the eval itself**
— task authoring, grader-type selection, capability-vs-regression suites, and eval
infrastructure (building-the-eval-platform) — and **choosing and calibrating the
graders** — LLM-judge construction, human-agreement validation, and judge drift
maintenance (choosing-and-calibrating-graders).

## Decision summary

1. Name the statistic: pass@k for retryable tools, pass^k for consistency-critical
   agents; a 0% pass@100 indicts the task, not the agent (Anthropic).
2. Size n against the expected effect: 20–50 cases for early tens-of-points swings
   (Anthropic); ~6,300/arm for 2-point deltas (Anhaia); quadruple samples to halve the
   margin (Yan). Binary metrics are cheaper to power than Likert (ellamind).
3. Repeat runs and report mean ± spread (Terminal-Bench k=5; Anthropic 10 trials;
   skill-creator 3×); use cross-run agreement to decide whether noise is even the
   suspect (*Don't Blame the LLM*).
4. Before crediting your change, rule out the confounds: 2×2 model-by-harness grid with
   everything else frozen (Zhang et al.), paired with/without runs on a fixed harness,
   and a transcript read to rule out grader artifacts (CORE-Bench, METR).
5. Protect the split: train/test even at 20 examples, hold-out sets as the suite grows,
   negative controls, contamination refresh.
6. Run the trust checklist on any headline number: error ceiling, trivial baseline,
   denominator stability, saturation, cost column, primary-source traceability.
7. Record which side of the model-vs-harness and benchmark-validity disputes your
   conclusion depends on — and what experiment on your own stack would settle it.
