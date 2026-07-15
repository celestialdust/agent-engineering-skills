---
name: layering-output-guardrails
description: >-
  Use when the user asks how to gate or verify an agent's outputs — "what guardrails do I
  need on outputs?", "should another model check the model?", "do I need a
  supervisor/verifier LLM?", "how do I catch hallucinations in production?", "when should I
  hard-code the response instead of letting the LLM write it?" — or when speccing the
  verification stack above the model floor. Walks a cheapest-first layer ladder (fix the
  system upstream → deterministic/hard-coded checks → small trained classifiers →
  supervisor-LLM semantic verification → paired human verification) with per-layer fit
  criteria, latency/cost/false-positive numbers, and failure modes. Not for building or
  calibrating the grader/judge itself — rubrics, kappa, TPR/TNR, drift recalibration (that
  is choosing-and-calibrating-graders) — and not for deciding how much autonomy to grant or
  staging shadow-mode rollouts (that is staging-agent-autonomy). Stage Hint: spec-time —
  decide the guardrail stack while scoping the agent, before implementation.
---

# Layering Output Guardrails

The decision: **which verification layers sit between your agent's raw output and the user
or downstream system — deterministic code, small trained classifiers, supervisor LLMs,
humans — and what each layer is responsible for catching.**

Two facts frame the whole decision. First, the model floor is real and does not fix itself:
in Snorkel's CPCU-curated insurance-underwriting benchmark (vendor-authored; Snorkel sells
expert-curated environments), top-performing OpenAI models hallucinated products absent from
the underwriting guidelines **15–45%** of the time. Second, the naive fix — "have an LLM
check the LLM for hallucinations" — starts near coin-flip: in Eugene Yan's survey of
LLM-evaluator research, the best model on HaluEval reached only **58.5%** accuracy
distinguishing factual from hallucinated summaries (53.8–58.5% across models), and Luo et al.
found the same model caught >95% of *consistent* summaries but only **30–60%** of
*inconsistent* ones — a recall asymmetry that undercuts generic LLM checks as factuality
guardrails (gpt-3.5/gpt-4-era numbers; may understate current frontier judges). So the
layering decision is not "guardrail: yes/no" — it is which check goes in which layer, and
what each layer is structurally able to catch. Arize's framing sets the boundary:
**guardrails are unit tests for known-knowns; observability and evals cover the unknown
distribution.**

## Step 0 — try to delete the failure upstream before gating it downstream

Arize names the common mistake directly: teams tune guardrails when the root cause is the
prompt or orchestration. Two production datapoints say the upstream fix is often both
cheaper and larger:

- Tortus AI's CREOLA study (npj Digital Medicine; vendor self-evaluation): a single prompt
  change — SOAP template plus outputting 'unknown' for missing information — cut major
  hallucinations **75%** (4→1). Meanwhile an *added* chain-of-thought 'atomisation' checking
  step made everything worse (major hallucinations 4→25) and was blocked from
  clinical-safety evaluation. Their discipline is reusable: alter one parameter from
  baseline at a time so each layer's marginal effect is attributable.
- James Reggio (CTO, Brex) reports surprisingly few runtime guardrails even in a finance
  use case: Brex's LLM-gateway regex "circuit breakers" exist but "I don't believe that
  we're using them for anything," and a hallucinated-collaborator failure mode ("I'll reach
  out to the finance team") was beaten with a system prompt, not a filter.

A guardrail added to contain behavior a better prompt would remove pays latency and
false-positive cost forever for a bug you could have deleted.

## The layer ladder

Order the stack cheapest and most deterministic first. Each higher layer exists only to
catch what the layer below structurally cannot express. Escalate a check up a layer only
when you can name the failure class the lower layer cannot encode.

Two structural rules bind every layer, drawn from maker≠checker gate discipline in agent
review pipelines.
First, **the gate must be frozen relative to the maker**: "fix the code, never the oracle" —
"a frozen failing test is information; a relaxed test is a silent false-green" — with a
reward-hack tripwire (a failure signature that moved only because the check was edited, while
the implementation is materially unchanged, is a HALT, not a pass). Any check the checked
agent can edit is not a guardrail. Second, **layer verdicts combine as conjunctions with
circuit breakers, never averages**: in a review fan-out, a CRITICAL security
finding yields STOP with "no net pass" — circuit breakers override any averaging.

### Layer 1 — deterministic code: hard-code the check, or bypass the LLM entirely

**Fit:** the property is mechanically checkable — schemas, numbers, state, enumerable
action rules. Wherever the domain permits a deterministic check, the sources use one:

- **Hebbia** (finance) runs deterministic checks — schema validation, required fields, data
  types, formatting — combined with rubric-based LLM grading, arguing pure end-to-end
  evaluation "doesn't tell you why an agent failed or where to fix it."
- **Milsom's wealth-management benchmark** (single-author dissertation, not peer-reviewed)
  specifies deterministic graders with
  strict-but-tolerant numeric tolerances — max **10^-6 absolute or 1% relative**, CSVs
  never compared byte-for-byte — and confines the LLM judge to a single communication
  checkpoint.
- **Sierra's τ-bench** grades statefully: the post-task database state is compared against
  a goal state, which Sierra argues gives "faithful objective evaluation" that removes the
  need for human or LLM judges. If your agent's job ends in system state, verify the state,
  not the prose.
- **AgentSpec** (ICSE 2026) interposes a lightweight DSL of trigger/predicate/enforcement
  rules on agent execution: it prevents **>90% of unsafe code executions at milliseconds
  per check** — cheap enough for always-on enforcement, which the authors argue LLM judge
  calls are not. LLM-generated rules reach 95.56% precision / 70.96% recall for embodied
  agents, but human rule review remains necessary.

**Trade:** near-zero runtime cost and latency; covers only failures you have already named.
This is the layer where regulated or high-stakes language should not be generated at all —
if only one exact output is acceptable, emit it from code and take the LLM out of the path.

### Layer 2 — small trained classifiers

**Fit:** the failure class is stable and high-volume enough to justify a specialized model.

- **Meta's LlamaFirewall**: PromptGuard 2 (jailbreak classifier) runs at **19–92ms**;
  combined with chain-of-thought AlignmentCheck it cuts AgentDojo attack success from
  **17.63% to 1.75%** (>90% reduction) at ~5 points of utility cost; CodeShield's two-tier
  static analysis resolves ~90% of inputs in ~60ms.
- **Arize's cost toolbox**: encoder-only (BERT-class) evaluators are **~10× cheaper and
  1–2 orders of magnitude faster** than LLM judges; conditional evals skip downstream
  scoring when the control-flow decision was already wrong; Duolingo's ~20 evals per trace
  shows verification spend is a first-class cost line you must budget at spec time.
- **Abridge** (clinical scribes) is the strongest factual-inconsistency datapoint: a
  task-specific detection model trained on **50,000+ examples**, plus an automated
  corrector (fix, delete, or false-alarm), catches **97% of confabulations vs 82% for
  GPT-4o** on Abridge's internal 10,000-encounter perturbation benchmark (vendor-internal;
  GPT-4o setup undisclosed) — a trained narrow model beating a frontier generalist at its
  own check. Abridge also rejects binary "hallucination" labels as "misleading and
  uninformative," grading instead on **Support** (5-category ordinal, judged against the
  transcript — a note claiming diabetes is unsupported "even if the patient does in fact
  have diabetes") × **Severity** (Major/Moderate/Minimal). Spec your inconsistency check
  against the *source context*, not world truth, and make it graded, not binary.

### Layer 3 — supervisor-LLM verification

**Fit:** semantic checks the layers below cannot express — does this claim follow from that
source, does this analysis meet the firm's review standard. Given the 53.8–58.5% baseline
above, a supervisor model earns its seat only with specific engineering:

- **Verify claims against full sources, not snippets.** The FACT citation-verification
  system (Factual Accuracy Citation Testing) is built explicitly against heuristic
  snippet/keyword checkers, which cannot catch attribution, intrinsic, or logical
  hallucinations — three of the six failure modes its authors catalog (citation
  hallucination, attribution, intrinsic, extrinsic, logical, unverifiable additions). A
  citation being *present* is not evidence it *supports* the claim. FACT ingests the entire
  cited source with no token truncation, makes the judge reason before its verdict ("Think
  Tool" pattern), returns a three-valued verdict — SUPPORTED / NOT_SUPPORTED /
  INSUFFICIENT_INFO — rather than binary pass/fail, and reports graded metrics: Citation
  Accuracy (target **>90%**), Groundness Score (0.0–1.0, target **>0.8**), Effective
  Citations (supported AND groundness ≥ **0.7**). It runs up to 40 claims in parallel.
- **Score single outputs, not whole trajectories.** TRAIL's best model localizes errors in
  raw execution traces at only **18.3% (GAIA) / 5% (SWE-Bench)** joint accuracy —
  whole-trace supervision fails empirically. Langfuse's production docs point the same way:
  observation-level evaluators (trace-level marked legacy), completing "in seconds, not
  minutes," at **$0.01–0.10 per assessment**.
- **Keep the verifier independent of the maker.** Google's agent-quality flywheel states
  the governance rule: **"the optimizer never grades its own work"** — a self-grading
  system learns to game the metric. MedQADE quantifies the lineage version: Gemma 3 4B
  favored its 27B sibling by **+11.54%**, so the supervisor should be lineage-independent
  of the model it checks.
- **Validate the monitor before it gates anything.** Sierra's "who monitors the monitors"
  practice: every monitor is validated pre-deployment against hand-labeled examples, with
  multiple LLMs scored for agreement and reasoning surfaced per flag. (The mechanics of
  building and calibrating that judge are the sibling skill,
  choosing-and-calibrating-graders — this skill only decides that a validated supervisor
  belongs at this layer.)
- **What regulated teams point supervisors at.** Anthropic's finance-agent templates ship
  checker subagents for methodology checks, a "Valuation reviewer" grading against the
  firm's own review standards, full tool-call audit logs, and human approval before
  anything is filed or acted on. BlackRock's Aladdin Copilot (Pedro Vicente-Valdez) chose a
  supervisor architecture *against* agent-to-agent autonomous designs precisely because it
  is "very easy to build... very easy to test," and tests **every intended behavior in
  every system prompt** (e.g. "never provide investment advice") with LLM-as-judge reports
  run every day and on every PR. JPMorganChase's Fence framework builds guardrails "at the
  individual use case level" via synthetic data generation, against one-size-fits-all
  (thin public detail; no benchmarks disclosed). Bloomberg researchers add two spec-time
  cautions: general-purpose safety taxonomies fail on finance-specific risks, and RAG can
  make models *less* safe with the risk shift model-dependent — so safety checks must be
  re-run per model.

This engineering lifts the judge off its baseline; whether it lifts it enough for a
supervisor LLM to gate a high-stakes vertical *at all* is genuinely contested — see
disagreement 6 below.

### Layer 4 — the paired human channel

The empirical norm, not an option: in "Measuring Agents in Production" (ICML 2026, 86
deployed agents), **51.6%** run LLM-as-judge online and **every single one pairs it with
human verification** — the documented gate routes below-confidence-threshold judgments to
experts and human-samples a fixed percentage (e.g. **5%**) even at high confidence;
**74.2%** of deployed agents still rely *primarily* on humans. Abridge keeps clinician
review of every note mandatory despite its 97% detection model. LangChain's State of AI
Agents survey shows the permission-side counterpart: most teams grant read-only tool
permissions or require human approval for significant actions, with large enterprises
(2000+ employees) leaning most on read-only.

Confidence-threshold routing has a documented failure mode: MedQADE found frontier judges
assigned definitive labels in **100% of cases** while physicians scaled abstention with
difficulty — a judge that reports certainty on every case routes nothing below threshold, so
the fixed human sample, not the confidence gate, is what still puts outputs in front of
experts.

Spec *which outputs a human must see*, *what shape of control the human exercises* — the
four HITL decision patterns from the LangChain/Deep Agents material: **approval** (approve
an email before it is sent), **edit** (edit a tweet before it is published), **reject**
(reject a financial transaction), **respond** (the agent interrupts to ask a question) —
and *how cases route*: below-confidence judgments, plus 12-factor's (HumanLayer)
consecutive-error threshold as an escalation trigger. How the human gates loosen over
time — shadow mode, approval tiers, autonomy graduation — is the sibling decision
(staging-agent-autonomy), not this one.

## Tradeoff axes

| Layer | Latency | Cost | Catches | Structurally misses |
|---|---|---|---|---|
| Deterministic code | milliseconds (AgentSpec) | ~zero marginal | enumerable rules, schemas, numbers, state | anything unnamed — known-knowns only (Arize) |
| Trained classifier | 19–92ms (PromptGuard 2) | ~10× cheaper than judges (Arize) | one stable, trained failure class | novel/out-of-distribution failures |
| Supervisor LLM | seconds per observation (Langfuse) | $0.01–0.10/assessment | semantic, claim-level checks | its own baseline — 53.8–58.5% on hallucination detection unless task-engineered; whole trajectories (TRAIL) |
| Human | slowest, scarcest | highest | judgment, taste, novel harm | volume — fatigued annotators miss up to 50% of defects (Yan) |

False positives are the hidden axis: Unit 42's comparison of three major platforms'
guardrails at strictest settings found benign-block rates of **0.1% / 0.6% / 13.1%** — the
last a false-positive storm at production scale — and no public first-party runbook exists
anywhere for operating trip-rate metrics (a verified absence). Spec the telemetry with the
layer: NeMo Guardrails emits OTel `guardrails.*` metric families (blocked/error/latency
plus token spend) so trip rates ride ordinary SLO dashboards.

## Where credible sources genuinely disagree

Carry these into the spec as recorded bets, not settled answers.

### 1. Hard-coded rules vs LLM supervision as the runtime gate

- **Rules camp:** AgentSpec argues explicitly against relying on model-level safety
  training or LLM judges for runtime safety — its millisecond DSL checks are cheap enough
  for always-on enforcement, "unlike judge calls."
- **Judge camp:** Sierra runs LLM judges over *every* production conversation; Decagon's
  Watchtower claims "every single conversation in real time" against traditional
  contact-center QA's 2–5% sampling — though Decagon publishes zero methodology, and its
  own engineering post validates judges on human-audited subsets.

Arize's framing is the usable middle — rules cover known-knowns, judges and evals cover the
unknown distribution — but which mechanism is the *always-on gate* is genuinely contested.

### 2. Coverage: everything vs sampled vs error-analysis-first

A live three-way fight in the production-judge literature: **evaluate everything** (Sierra,
Decagon, as above); **sample** — the platform default, with sampling percentage as
first-class config (Langfuse's 5% example) and LangSmith's weekly judge-spend caps that
auto-pause evaluators; **error-analysis-first** — Husain and Shankar's FAQ endorses sampled
async judging but grounds everything in trace review (100+ traces per cycle) and calls
prefab metrics "an illusion of confidence." Pick per failure-cost: the choice is a budget
line, and Shopify Flow shows the strongest anchor either way — a judge validated against
*both* human annotations *and* a production business metric (activation rate).

### 3. Can a passing check be trusted as correctness?

- **Independence camp:** Google's flywheel rule — the optimizer never grades its own work,
  because a self-grading optimizer "learns to game the metric instead of improving the
  agent."
- **Bounded-rationality camp:** Microsoft's 17-developer field study of human oversight of
  agentic systems documents and *endorses* developers treating passing tests as
  correctness guarantees — "not lazy shortcuts but necessary adaptations" of bounded
  rationality.

One prescribes structural maker≠checker separation; the other describes what
capacity-bounded humans actually do. Spec-time consequence: if your stack's safety story
assumes humans re-verify what the checks passed, the Microsoft finding says they won't —
make the independent check mechanical, not aspirational.

### 4. Should the guardrail prefer refusal or an answer?

Two finance benchmarks grade the same behavior oppositely. **FinanceBench** (Patronus AI et
al.) counts refusals together with wrong answers — GPT-4-Turbo with retrieval "incorrectly
answered or refused" **81%** of questions. **FailSafeQA** (Writer researchers; COI — the
paper praises Writer's own Palmyra model) scores **Compliance** — the ability to refrain
from hallucinating — as a first-class metric: the most robust model, o3-mini, **fabricated
information in 41% of cases**, while the most compliant failed robustness in only 17%. Your
stack's behavior on uncertainty (block, refuse, or answer) is a spec decision, and these
two would rank the same system in opposite orders.

### 5. Are more human checkpoints monotonically safer?

- **Pro:** Sydney Runkle (LangChain) argues sensitive actions — financial transactions,
  database operations — require *live* human review, with a human checkpoint at every loop
  level as a first-class primitive.
- **Contra:** Turan's oversight-capacity model shows realized safety *falls* past the
  escalation optimum — "more human oversight can make a system less safe" — and Ben Green's
  survey of 41 human-oversight policies concludes people demonstrably cannot perform the
  desired per-decision oversight, so such policies mainly legitimize the systems they gate.

The positions reconcile only on *which* checkpoints and *how many*: budget scarce human
attention for what layers 1–3 cannot catch, rather than blanketing every output.

### 6. Can a supervisor LLM gate a high-stakes vertical at all?

- **Pro:** Rouillard et al.'s calibrated three-frontier-model LLM Jury (3,334 diagnoses,
  300 real-world hospital cases) concludes a calibrated jury is "a trustworthy and reliable
  proxy for expert clinician evaluation"; Shah et al.'s clinician-authored rubrics put
  clinician–LLM ranking agreement (Kendall tau 0.42–0.46) at or above clinician–clinician
  agreement (0.38–0.43); MedHELM's LLM-jury agreement with clinician ratings (**ICC 0.47**)
  exceeded clinician-clinician agreement (**0.43**).
- **Contra:** DeLucia et al. find LLM judges discriminate complete from incomplete medical
  responses at **AUC 0.49–0.66** — near chance, "no triage utility" — with judges and
  clinicians applying "fundamentally different completeness standards" even when verdicts
  agree; Feng et al.'s 149 specialty-matched physicians found LLM judges systematically
  differ from expert judges; and MedQADE's caution gap (100% definitive labels vs
  physicians scaling abstention, Layer 4 above) shows statistical parity without clinical
  caution.

The synthesis the field has not yet made: rank-order agreement coexists with reasoning- and
caution-level divergence — LLM judges appear usable for ranking model versions, and unproven
as autonomous clinical evaluators. Layer 3's engineering is necessary; whether it is
sufficient to make the supervisor the gate in a high-stakes vertical is a recorded bet.

## Warning signs you layered wrong

- **Benign-block storm** — a strictest-setting guardrail blocking legitimate traffic at
  Unit 42's 13.1%-platform level. Calibrate trip rates before scale, and instrument them
  (NeMo's OTel metrics) so you can see the storm.
- **The added check made outputs worse** — Tortus's chain-of-thought atomisation step
  raised major hallucinations 4→25. Measure each layer's marginal effect, one change at a
  time.
- **Citation-presence theater** — a checker that confirms "a citation exists" passes
  reports failing four of the six FACT hallucination modes (attribution, intrinsic,
  extrinsic, logical — a citation attached yet failing to back the claim). If you verify
  groundedness, verify it semantically against the full source.
- **Whole-trace supervision** — expecting a judge to localize errors across a trajectory
  when the measured ceiling is 18.3%/5% (TRAIL). Score observations.
- **A supervisor sharing lineage with its maker** — MedQADE's +11.54% sibling favoritism.
- **Guardrail-tuning as procrastination** — trip-rate tuning while the root cause sits in
  the prompt or orchestration (Arize; Brex's unused circuit breakers).
- **No paired human channel** — running an online judge with no confidence-threshold
  routing or human sample puts you outside every deployment observed in the ICML 2026
  production study.

## Decision summary

1. Reproduce the failure and try to delete it upstream first — a prompt or orchestration
   fix (Tortus: −75% major hallucinations from one prompt change) beats a permanent gate.
2. Hard-code everything deterministic code can express: schema and field checks (Hebbia),
   numeric tolerances (10^-6 abs / 1% rel — Milsom), state-vs-goal verification (τ-bench),
   always-on action rules at milliseconds (AgentSpec). Where only one exact output is
   acceptable, emit it from code — no LLM in the path.
3. For stable, high-volume failure classes, spec a small trained classifier; expect a
   narrow trained model to beat a frontier generalist on its own check (Abridge 97% vs
   82%; PromptGuard at 19–92ms; encoder evaluators ~10× cheaper).
4. Reserve the supervisor LLM for semantic checks nothing below can express — and only
   with the engineering that lifts it off the 53.8–58.5% baseline: full-source claim
   verification with graded three-valued verdicts (FACT), single outputs not trajectories
   (TRAIL), lineage-independent from the maker (MedQADE), and validated against
   hand-labeled examples before it gates anything (Sierra).
5. Pair the stack with a human channel: confidence-threshold routing to experts plus a
   fixed human sample even at high confidence (the ICML 2026 production norm) — the sample
   is what survives a judge that is never uncertain (MedQADE) — and name which outputs must
   never ship unseen and which of the four HITL decision patterns each output class gets.
6. Freeze every gate relative to the maker — a check the checked agent can edit is not a
   guardrail ("fix the code, never the oracle") — and combine layer verdicts as
   circuit-breakers/conjunctions, never averages (a CRITICAL security finding is STOP,
   "no net pass").
7. Record your bets on the six open disagreements — runtime gate mechanism, coverage,
   trust-in-passing-checks, refusal policy, human-checkpoint count, supervisor-gating in
   high-stakes verticals — plus the trip-rate telemetry and evidence that would flip each.

Out of scope: building and calibrating the grader itself — rubric design, binary vs Likert,
kappa/TPR/TNR validation, drift recalibration (see choosing-and-calibrating-graders) — and
the autonomy-level policy — shadow mode, approval tiers, when human gates come off (see
staging-agent-autonomy).
