---
name: bisecting-production-degradation
description: >-
  Use when the user asks how to debug a diffuse production quality drop — "the model got
  worse," "our agent got dumber after a deploy," "quality dropped but dashboards are
  green," "did the provider silently change the model?," "is it our prompt, our cache, or
  the model?" — separating model-serving, caching, data/retrieval, harness/prompt, and
  infrastructure causes. Walks the stack-layer bisection order (prove the drop is real →
  serving → cache-hit path → data → harness ablation → infra/hardware), standing
  change-detectors, one-layer-at-a-time ablation matrices, repeated re-runs to measure
  flake rate, and minimized reproducers anchored to an independent oracle. Not for
  clustering routine agent failures from traces (that is running-trace-error-analysis),
  not for setting up alerting, dashboards, or online monitors (that is
  monitoring-production-agents) — this skill starts after a degradation report exists.
  Stage Hint: implement-time — apply while debugging a live system, not while designing
  its monitoring.
---

# Bisecting Production Degradation

The decision: **which layer of the stack caused a diffuse "the model got worse" report —
and in what order to interrogate the layers so the search terminates.** The anchor
evidence for why order matters comes from Anthropic's two public postmortems (the Aug–Sep
2025 three-bug cascade and the April 2026 Claude Code quality postmortem): in both, the
cause was *several overlapping small changes on different traffic slices on different
schedules*, which aggregate metrics render as "broad, inconsistent degradation." Diffuse
degradation is usually plural; only slice-level attribution and one-layer-at-a-time
controls make the localization terminate. The fixed order, distilled from the postmortem
record: **(0) prove the drop is real, (1) rule the serving layer in or out, (2) treat
the cache-hit path as its own code path, (3) check data/retrieval, (4) ablate the
harness line by line, (5) only then descend to infrastructure and hardware.**

## Step 0 — Prove the drop is real before bisecting anything

Five distinct measurement failures masquerade as production degradation; rule out each
before blaming any layer.

**Test 0a: Is the eval powered to see the delta?** Gabriel Anhaia's power math: at n=100
and a true pass rate of 0.80, the 95% CI is roughly ±8 points — a 4-example flip is
"well inside the noise floor," and "the same prompt re-run on the same model on a
different day moves by more than that." Detecting a 2-point delta near 80% needs ~6,300
examples per arm (α=0.05, power 0.80); a 100-example eval can only detect ~15-point
deltas. Also stratify: fixed per-stratum sample counts, per-stratum deltas; an aggregate
win hiding a subgroup loss is a regression (his Simpson's-paradox guard). Red Hat/Neural
Magic's half-million-evaluation study found the same failure generating phantom
quantization degradation: on benchmarks where scores approach the random-guessing floor
even for the full-precision baseline (GPQA, MuSR), variance alone reads as loss — their
discipline is CI-overlap comparison, never point-score deltas. The aider benchmark posts
"expect normal variance of +/- 1-2%" on its own single-run tables.

**Test 0b: Did the judge drift, not the system?** The "Who Drifted: the System or the
Judge?" paper (arXiv 2606.15474) argues every drift alarm from an LLM-judge monitor "is
ambiguous between a worse product and a changed judge" — the judge is itself a model
behind an API subject to silent version bumps. Resolution: re-score a frozen
human-labeled anchor set with the current judge; the anchors are fixed, so only a judge
change can move the gap to human labels. The de-facto alternative — a rolling z-test at
α=0.05 re-run per observation — false-alarms on 75% of drift-free streams. Anhaia's
operational floor from his ~100-postmortem review: a ~200 human-labeled meta-evaluation
set, weekly agreement ≥0.7 Cohen's kappa, and a judge from a *different provider family*
than the system under test (he found a same-family judge "had learned to rate its own
voice high").

**Test 0c: Did behavior change, or capability?** Narayanan and Kapoor's dissection of
the "GPT-4 is getting worse" paper (Chen/Zaharia/Zou) is the canonical misattribution:
the paper's primality eval used 500 numbers that were *all prime*, and the March/June
GPT-4 snapshots simply had opposite guess-calibrations — "In reality, all four models are
equally awful." Their counter-experiment (500 composite numbers) showed much of the
claimed degradation came down to the evaluation data. Their triage frame: capabilities
come from pre-training and rarely regress; behavior "is heavily affected by fine
tuning... and is done regularly." Behavior drift still breaks deployed workflows, but it
points at a different fix than a capability regression. The dispute was adjudicable only
because the original experiments were easy to reproduce; keep yours reproducible too.

**Test 0d: Is the dashboard reading the envelope, not the payload?** Anhaia's synthesis
of ~100 public AI-incident postmortems: during the Anthropic 2025 cascade, "Zero of these
fired a 5xx alert. Every response came back HTTP 200... The APM stack is blind by
design." LLMs fail in ways that look like success at every layer except the output
itself — Intercom's Fin (via the Honeycomb case study) had a malfunctioning optimization
detected by Finance in a quarterly gross-margin review, not by any latency metric. User
reports against green dashboards are *expected*; bisect rather than dismiss.

**Test 0e: Is the grader penalizing valid behavior?** A rigid or buggy grader
manufactures a phantom delta on the verification re-run — distinct from judge drift (0b)
and eval-data artifacts (0c). CORE-Bench scored Opus 4.5 at 42% due to rigid grading
(penalizing `96.12` against an expected `96.124991…`), ambiguous specs, and
non-reproducible stochastic tasks; grader fixes plus a less-constrained scaffold took it
to 95%. METR's time-horizon benchmark had misconfigured tasks whose grading required
*exceeding* a threshold agents were told to *optimize to* — penalizing models for
following the stated instructions. Anthropic's remedy: grade what was produced, not the
path taken; never take a score at face value until someone reads the transcripts.

## Step 1 — Rule the serving layer in or out first

Both Anthropic postmortems open here. The April 2026 Claude Code postmortem's first
diagnostic sentence: "we were able to immediately confirm that our API and inference
layer were unaffected" — only then did the hunt move client-side. ServiceNow's vLLM
V0→V1 migration formalizes the ordering as a three-layer cause taxonomy — **semantic
mismatch** (the backend's numbers mean something different than the consumer expects),
**inference-path mismatch** (different runtime defaults route the same prompts down a
different execution path), and **objective mismatch** — and reports "We initially
suspected the third category too early. The useful diagnosis came from treating the
first two as backend behavior problems and ruling them out first." Their principle: fix
backend correctness first, then add corrections for the mismatch that remains —
otherwise an objective-side correction silently compensates for broken backend behavior.

**What works: standing change-detectors, not benchmark re-runs.** The base rate
justifies a standing detector: Chauvin et al. (logprob tracking, ICLR 2026) monitored
189 real endpoints across 10 providers hourly for 4+ months and flagged 37 suspected
changes — 0.86 changes per endpoint-year — 34 of 37 on open-weight models, where users
might expect the most stability. Their method is deliberately cheap: one prompt, one
output token, a permutation test on per-token average logprobs — $0.14 per endpoint-year
of hourly sampling (vs $146 for model-equality testing, $332 for MMLU-based), detecting
weight pruning down to a 2^-10 fraction at AUC ≥ 0.9 where model-equality testing needs
2^-1. Flagging rule for high-variance endpoints: flag only when the statistic exceeds
the running mean by ≥12 standard deviations *and* is above 1.0. Two design points: it is
*reference-free* (the API is compared against its own history), and it is explicitly a
triage front-end — it does not distinguish infrastructure changes from model updates; it
exists to trigger deeper, targeted investigation. The shift's shape still carries
localization information: one detected change showed decoded tokens changing while
probabilities stayed fixed — "probably reflecting a superficial change in the tokenizer."

**What does not work: black-box benchmark probes.** Cai et al.'s model-substitution
audit supplies the negative results. Under production nondeterminism: trained text
classifiers score ~50% (chance) distinguishing quantized from full-precision variants;
MMD-based model-equality testing's power collapses to α at substitution rates p ≤ 0.2;
benchmark deltas from quantization are typically within one standard deviation across
repeated runs and confounded by hidden temperature settings and provider-side caching of
benchmark queries; greedy decoding does not restore reproducibility (cross-provider
agreement for Gemma-2-9B below 5%). Only hardware attestation decides the substitution
question — TEEs give a guarantee that "is cryptographic, not statistical," at
9.23–16.18% first-token latency overhead. The triage reading: **a benchmark re-run that
"looks the same" does not clear the serving layer, and one that looks different does not
convict it.**

**Oracle-referenced conformance for open-weight serving.** Moonshot's
K2-Vendor-Verifier is the worked example: 4,000 tool-call requests, each provider's
responses compared against the official Moonshot API, with acceptance thresholds derived
from the *oracle's own* run-to-run fluctuation (oracle tool_call_f1 averaged 76% →
≥73% acceptable). The spread across servings of the same weights is the finding: schema
accuracy from 100% (DeepInfra, Fireworks) down to 76.00% (vLLM) and 71.96% (Together);
and metrics dissociate — Groq formed perfect JSON (100% schema accuracy) while
triggering tools unlike the official model (69.52% trigger similarity). The aider
benchmark shows the same on one agent workload: identical
Qwen2.5-Coder-32B weights score 72.2% (Fireworks/Deepinfra BF16) down to 61.7% (Ollama
q2_K) and 51.9% (fp16 under Ollama's default 2k context window, which "silently discards
data that exceeds it... without throwing obvious hard errors"); one provider scored 0.5%
with a highly capable model — broken endpoint, not weak model. OpenRouter (billions of
requests/month): provider variance is real but time-varying — "by a month in, the spread
has tightened considerably."

**What serving-layer incidents actually looked like.** OpenAI's February 2024 gibberish
incident root-caused to "inference kernels produced incorrect results when used in
certain GPU configurations"; Anthropic's cascade stacked a context-window routing error
(0.8% of Sonnet 4 requests, amplified to 16% at the worst hour by a routine
load-balancer change, with sticky routing pinning misrouted users), a TPU
misconfiguration, and a latent XLA:TPU compiler bug; OpenAI's sycophancy rollback
localized to the post-training layer (a new thumbs-up/thumbs-down reward signal
"weakened the influence of our primary reward signal"; expert testers felt the model was
off while quantitative signals looked good — launching on them "was the wrong call");
xAI's Grok incident localized to an unauthorized served system-prompt modification.
Interrogate serving as several layers — kernel, router, reward signal, served prompt.

## Step 2 — Treat the cache-hit path as its own code path

Caching is three distinct degradation surfaces; each needs its own control.

**Inference-engine prefix caching is not numerically neutral.** Thinking Machines'
nondeterminism analysis gives the mechanism: attention kernels must be invariant to how
requests are batched and sliced — reducing over cached KV separately from current tokens
(as in vLLM's Triton attention kernel) breaks exactly the invariance a prefix-cache hit
vs miss exercises. vLLM issue #33123 is the field observation: on AMD MI355X,
temperature-0 requests return different outputs on cache miss vs hit, with the divergent
token sitting on an exact logprob tie; the reporter's precision bisection localized it
to the bf16 data flow (passes in fp16) — the last stored finding; the issue was closed
NOT_PLANNED with no confirmed final root cause. ServiceNow treats prefix caching as a
variable to *remove* during bisection — `enable-prefix-caching: false` went into their
committed parity config, because a cache hit can reuse state computed before a weight
update.

> **Disagreement to carry:** Manus (context-engineering post) holds that "the KV-cache
> hit rate is the single most important metric for a production-stage AI agent" — a pure
> cost/latency win to maximize. Thinking Machines, the vLLM #33123 evidence, and
> ServiceNow show the hit path is also a *correctness* surface that can flip tokens and
> must sometimes be disabled during bisection. Both positions stand: maximize hit rate
> for economics; treat the hit path as a distinct code path when localizing degradation.

**Harness-side caching bugs mimic model degradation.** Anthropic's prompt-caching
optimization (a `clear_thinking` header meant for sessions idle over an hour) had a bug
that cleared thinking on *every* turn: "Claude would continue executing, but
increasingly without memory of why it had chosen to do what it was doing" — and the
continuous cache misses separately drained usage limits. The bug passed reviews, unit
tests, e2e tests, and dogfooding, and took over a week to root-cause — partly because
two unrelated concurrent experiments suppressed it in most internal sessions. The
hermes-agent Honcho issue is the community-scale version with a crisper invariant: a
memory provider rebuilt the cached system prompt mid-session, producing a 100%
cache-miss rate and ~5-minute per-turn latency; the invariant to enforce is "the cached
system prompt is byte-stable for the session."

**Infrastructure caches corrupt silently.** OpenAI's March 2023 outage was a redis-py
connection-recycling race where in some cases the corrupted data "happens to match the
data type the requester was expecting, and so what gets returned from the cache appears
valid, even if it belongs to another user" — activated by an unrelated server change that spiked
cancellations. Durable mitigation: an application-level invariant check (returned cache
data must match the requesting user). And incident.io flags the cache as a *repro*
confounder: re-running a failed request to estimate its flake rate only works "provided
you avoid receiving a cached result."

## Step 3 — Check the data and retrieval layer

Sculley et al.'s hidden-technical-debt paper supplies the mechanics that predate agents
and still govern them: CACE ("Changing Anything Changes Everything"), and unstable data
dependencies — a silent upstream fix to a mis-calibrated signal "will have sudden
ramifications for the model" (mitigation: versioned copies of input signals). Their
localization primitives: slice prediction bias by dimension, make config diffs between
two models visually easy, and put SLOs on upstream producers.

For agents the retrieval layer is the dominant data dependency. Sourcegraph's premise:
LLMs "are only as good as the context they're given" — for a fixed model, answer quality
is determined upstream. Braintrust supplies the attribution requirement: "retrieval
misses often look like hallucinations in the final answer, so the trace needs to show
the retrieved chunks and their order." And Arize names the cross-layer coupling that
makes this a bisection problem: "when a model changes, retrieval quality might drop" — a
model swap is itself a retrieval-layer degradation cause.

## Step 4 — Ablate the harness: prompts, tool instructions, flags

The April 2026 Claude Code postmortem is the anchor: all three causes were client-side
product changes users experienced as model degradation — a default reasoning-effort drop
(high→medium, to cut tail latency), the caching bug above, and a single system-prompt
line ("Length limits: keep text between tool calls to ≤25 words...") that produced an
outsized intelligence drop, found by "removing lines from the system prompt to
understand the impact of each line" — a **3% eval drop from one line**, on two different
models. Their go-forward playbook:
dogfood the exact public build, per-model eval suites for every system-prompt change,
continuing line-level ablations, and soak periods plus gradual rollouts for any change
that could trade off against intelligence.

**Suspect the instructions before the tools.** GitHub's Copilot code-review regression:
after migrating to shared Unix-style tools (grep/glob/view), cost rose and catch rate
fell — "But the tools weren't the problem. The instructions were." Traces showed the
agent "behaved as if it was browsing a repository instead of investigating a pull
request"; instructions tuned for the CLI implied the wrong workflow. Rewriting them for
a reviewer's rhythm flipped the regression into ~20% lower average review cost at equal
quality. Two durable claims: benchmarks must expose the path behind a score; and a small
wording change can move cost, quality, and investigation shape by changing how the agent
spends its attention. Their
counterexample is the guardrail: the same focused instructions did *not* win in Copilot
CLI — shared tools scale when instructions and benchmarks match the job.

**Bisect the harness/model handshake by peeling the abstraction.** The vLLM Kimi K2
tool-calling investigation: out-of-the-box vLLM parsed fewer than 20% of potential tool
calls. The isolation move: bypass `/v1/chat/completions`, apply the chat template
externally, send the string to `/v1/completions` — which resolved the majority of
failures, proving the issue was in how vLLM used the chat template. Their takeaways are
procedures: "peel back the abstraction layer" and "token IDs are the ultimate ground
truth."

**Attribution metadata turns a bisect into a filter.** Anhaia's crispest requirement:
without a `gen_ai.prompt.version` span attribute "you cannot diff the traces that
regressed against the traces that did not... Without the attribute, the rollback is a
bisect"; with it, the quality scatter resolves into two populations and rollback is a
flag flip. Runtime flags are both a degradation source and the instrument:
the Claude Code decompilation analysis documents an `ABLATION_BASELINE` flag that
disables thinking, compaction, and auto-memory to measure bare-API baseline — a built-in
harness-vs-model isolation switch — plus a hazard: client-side flag caches refreshed
every 6h mean a bad flag persists hours after a server-side revert (Sculley et al.'s
Knight Capital citation: $465M in 45 minutes from obsolete experimental codepaths, the
standing warning about flag debt). Replit A/Bs "most agent-affecting updates:
prompts, tools, harness revisions, model swaps" with attribution kept clear across
concurrent experiments — the discipline whose absence masked Anthropic's caching bug
from internal repro. Cursor runs controlled online experiments for attribution and
compares scores only within the same eval version.

**The harness deserves its own regression suite.** *Don't Blame the Large Language
Model* (Ben Sghaier, Li, Adams & Hassan, Queen's University) fixed the model
(self-hosted Qwen3-Next-80B) and varied only the scaffold across 35 sequential Qwen Code
CLI releases — 3,500 executions: no statistically significant resolve-rate improvement,
later versions consuming nearly double the tokens and tool calls, and — the punchline —
**every documented regression passed CI**, because the scaffold's 300+ tests never
evaluate the agent on representative tasks or enforce token/tool-call budgets.
Run-to-run consistency (87.7% perfect binary agreement) ruled out LLM stochasticity: the
scaffold did it. Practitioners "regularly report quality regressions after scaffolding
updates, yet consistently attribute them to the underlying model." And the harness can
change with zero deploy on your side: "most coding agent CLIs are configured to
auto-update or heavily prompt users to upgrade, silently pulling developers onto these
new releases unless they explicitly opt out." Zhang et al. (*Stop
Comparing LLM Agents Without Disclosing the Harness*) quantify the prior: in their 3×3
model-by-harness factorial, harness variance was 18.48 pp² against model variance of
2.37 pp² — 7.80× — with 6 ranking reversals of 9 (not claimed universal). Transluce's
Docent adds the eval-environment version: fixing scaffold/environment issues it surfaced
raised GPT-4o's InterCode CTF solve rate 68.6%→78% with no model change. Prior
probability favors the harness; interrogate it before re-litigating the model.

**When degradation hides under healthy aggregates**, population-level analysis beats
single-trace inspection: Replit's Telescope density-clusters failure trajectories (a
growing cluster revealed environment setup "silently degrading across a long tail of
cold-start scenarios"); Bischof's "failure funnels" use stage-wise *binary* evaluations
along the causal chain. Do not expect an LLM to do the localization for you: TRAIL puts
the best long-context model at 11% on trace-level issue localization.

## Step 5 — Infrastructure and the hardware floor

When the layers above are ruled out, believe the impossible. Google's HotOS "Cores that
don't count" paper opens with the canonical vignette: a pipeline starts giving wrong
answers; the fingered cause is an innocuous, *correct* low-level library change that
shifted instruction mix onto a handful of "mercurial" cores that silently miscompute
("This happened to us at Google"). Rates: a few mercurial cores per several thousand
machines, industry-wide, often worsening with age. CEEs are harder to root-cause than
software bugs because cross-machine reproduction fails *by construction*; Google's
localization method is therefore **concentration statistics, not repro**: applications
report suspect cores to an RPC service — evenly spread reports are probably not
hardware; reports from multiple applications concentrated on a few cores justify
quarantine. Roughly half of human-flagged suspects are confirmed on deeper testing — and
they concede the minimization problem is open.

Anthropic's XLA:TPU compiler bug is the same phenomenology one level up: an approximate
top-k operation "sometimes returned completely wrong results, but only for certain batch
sizes and model configurations," with behavior changing based on what ran before or
after and whether debugging tools were enabled. Root cause: mixed-precision arithmetic
made ops disagree about the highest-probability token. The permanent fix traded
efficiency for invariance — exact top-k and standardized fp32 ("Model quality is
non-negotiable, so we accepted the minor efficiency impact").

Above the silicon, latency between fault and symptom is the localization killer:
Firetiger's ingest outage chained a CI race, an artifact-attribution bug, and a partial
Terraform apply into a latent failure that materialized ~25 hours later when tasks
restarted — while a separately-edited notification policy hid the alerts for 8 hours. At
fleet scale the machinery is parallel hypothesis testing: PagerDuty's SRE agent spawns a
sub-agent per candidate root cause after single-agent designs hit context rot and
10+ minute sequential investigations.

## Building the minimized reproducer

Five moves, from the incident record:

1. **Capture reproducer-grade traces before you need them.** Braintrust's threshold: a
   trace supports attribution only if it carries the original input, response, every
   tool call with args/results, retrieved chunks, and runtime metadata — prompt/model
   version, system prompt, feature flags — else you cannot tell a prompt change from a
   model swap from a retrieval update. Arize: a production agent bug "is distributed
   across three systems" (agent trace, APM, infra logs), and some causes (OOMKills,
   container restarts) never appear in a span — "build observability before you need it."
2. **Re-run to measure the flake rate.** incident.io: re-running a suspect request a few
   times tells you "whether the failure rate is more like 1%, 10% or 100% (provided you
   avoid receiving a cached result)" — and re-running against different models bisects
   model choice. This number decides everything downstream: a 100% repro supports
   classical bisection; a 1% repro pushes you toward concentration statistics (Google
   HotOS) or population-level trace clustering (Replit Telescope).
3. **Vary exactly one layer, against a control.** The strongest repros are bisection
   matrices, not scripts. vLLM #33123's matrix (prefix caching on/off × first/subsequent
   request, plus a HuggingFace reference with and without KV cache) pinned the
   divergence to the cache-hit path, then widened deliberately: same symptom on a second
   GPU generation → platform-wide; absent on CUDA; passes in fp16 → bf16 data flow. The
   hermes issue ran the control the other way: the same backend and model under a client
   that does not mutate the prompt mid-session hit the cache every turn — the backend is
   not at fault. The flashinfer quality regression (Triton vs FlashInfer attention: 92%
   vs ~88% on AIME, everything else fixed) carries the cautionary arc: the reporter
   announced a single patch "resolves the issue," then retracted — single-patch
   attribution on numeric bugs fails often enough to demand a re-verify step.
4. **Anchor to an independent oracle.** Hold a reference fixed that cannot share the
   bug: Anthropic's top-k reproducer "returns correct results when run on CPUs" — the
   CPU as oracle for a TPU compiler bug; K2-Vendor-Verifier uses the model author's own
   API with thresholds from re-running the oracle; #33123 uses HuggingFace Transformers;
   Narayanan & Kapoor's composite-numbers set is a minimized *counter*-eval falsifying
   the degradation claim itself. Falsification prunes hypotheses cheaply: a
   first-request-only symptom is incompatible with any cause that would affect every
   request.
5. **Promote the reproducer into a permanent gate — or roll back without one.**
   Braintrust's pipeline: capture → diagnose → promote the trace into a versioned
   regression dataset → write a scorer for the pattern → gate releases on it in CI and
   run the same scorer on live traffic (pitfalls: cluster by failure mode, pin judge
   versions, shadow-run new scorers first). When no reproducer can be built, Anthropic's
   policy is the last word: they could not reproduce the XLA bug on Sonnet 4 but rolled
   back the related sampling change anyway "out of an abundance of caution." Both
   postmortems credit users who posted specific, reproducible examples as what allowed
   identification. Expect repro blockers: concurrent experiments masked the caching bug
   internally; privacy controls blocked engineers from the problematic interactions;
   #33123's hardware was not publicly rentable.

## Where credible sources genuinely disagree

Carry these into your decision; do not smooth them.

1. **Can logprobs monitor a production API?** Cai et al.: "methods using log
   probabilities are defeated by inherent inference nondeterminism in production
   environments" — they "collapse without access to the reference model." Chauvin et
   al. concede the nondeterminism but change the design — reference-free, the API
   compared against its own history — and demonstrate it deployed on 189 endpoints for
   4+ months. The tasks differ (Cai: "which model is being served?" — only TEE
   attestation decides it; Chauvin: "did something change?"), but Cai's blanket
   collapse claim is contradicted by Chauvin's working reference-free deployment.
2. **Does batch invariance fix training/inference mismatch?** Thinking Machines
   positions batch-invariant kernels as the route to bitwise-identical sampling and
   training. ServiceNow's ablation reports the opposite outcome for their migration:
   "the mismatch remained in a separate test" — their fix required logprob semantics,
   runtime defaults, the weight-update path, and an fp32 lm_head, none of which batch
   invariance addresses. Not a direct refutation (different failure, different stack),
   but do not treat batch invariance as a cure-all.
3. **Does quantization degrade quality, or does bad measurement?** Red Hat/Neural
   Magic (half a million evaluations): tuned quantizations show no discernible average
   difference, ≥96% recovery — community degradation reports trace to oversensitive
   evals and untuned quantization. The aider benchmark, measuring *served endpoints*
   rather than tuned lab artifacts: stronger quantizations have real impact (q2_K
   61.7% vs 72.2%), and the worst degradation came from serving configuration (2k
   context: 51.9%). OpenRouter splits it temporally: spread is large early, tightens
   after burn-in. Read together: quantization per se degrades less than reported, but
   the *serving of* quantized models degrades plenty.
4. **Was the Anthropic cascade detectable on day one?** Anhaia claims any team alerting
   on a `detect_language` span attribute saw it on day one (uncited in his post).
   Anthropic's postmortem describes the opposite from the inside: evals didn't capture
   it partly because "Claude often recovers well from isolated mistakes," each bug
   produced different symptoms on different platforms, and the credited detection input
   was user bug reports. Compatible only if downstream consumers had instruments the
   provider lacked; weight Anhaia's incident specifics as the author's claims.
5. **Is rollback the safe default?** Anthropic enacts rollback-of-the-unreproducible as
   policy; OpenAI's sycophancy remediation was a two-stage rollback. Google SRE argues
   the default breaks at AI-speed change rates: binary rollback to last-known-good
   "becomes highly risky when dozens of changes have been submitted in rapid
   succession" (the intervening-pull-request problem), motivating AI-assisted
   fix-forward. The disagreement is about change velocity, not principle.
6. **Harness or model — which dominates the score?** Terminal-Bench 2.0 (Merrill, Shaw
   et al.): "model selection is usually more important than agent scaffold when
   optimizing for performance." Kaggle's benchmarks team (citing a Morph LLM post): on
   SWE-bench Pro six frontier models sit within a couple of points while the harness
   causes ~22% difference; Zhang et al. measured 7.80× harness-over-model variance among
   comparable frontier models. A reading of the cited numbers — not a claim any of these
   papers publishes: which factor dominates depends on the sampling frame — how wide a
   range of models, and how broken a range of harnesses, you span. Degradation triage
   (fixed product, comparable model versions) plausibly sits in the harness-dominant
   regime — why most client-side hunts end at Step 4.
7. **KV-cache hit rate: metric to maximize or correctness surface?** Carried inline in
   Step 2 (Manus vs Thinking Machines/ServiceNow/vLLM); both positions stand.

## Warning signs you are bisecting wrong

- Re-running a benchmark to "check if the model changed" — Cai et al.: neither a match
  nor a difference is evidence under production nondeterminism.
- Blaming the model after a scaffold update without a fixed-model control — the
  community-default attribution error *Don't Blame the LLM* documents.
- Repro re-runs hitting a cache (incident.io's caveat) — the flake-rate estimate is garbage.
- Accepting a single-patch "fix" for a numeric bug without re-verifying — the flashinfer arc.
- Reproducing a hardware fault on another machine — fails by construction for mercurial cores.
- An eval delta smaller than the sample size can detect (±8 points at n=100) — noise.
- A prompt-side "correction" that recovered the metric with no layer ruled out —
  ServiceNow: corrections can compensate for broken backend behavior.

## Decision summary

1. Verify power (n vs detectable delta; CI overlap, not point deltas), the judge
   (frozen anchor set; different provider family), the grader (penalizing valid
   behavior?), capability-vs-behavior, payloads not envelopes. No verified drop → stop.
2. Rule serving in or out — standing reference-free change-detector, or conformance
   against the model author's API with thresholds from the oracle's own fluctuation.
   Do not trust benchmark re-runs either way.
3. Control the caches — A/B prefix caching off, verify the cached prompt is byte-stable
   per session, check infra caches with application-level invariants.
4. Check data/retrieval — versioned input signals, retrieved chunks in the trace; a
   model swap can present as retrieval degradation.
5. Ablate the harness — line-level prompt ablations, tool-instruction review, prompt-
   version flag diffs, fixed-model scaffold runs. Most client-side hunts terminate here.
6. Only then infrastructure/hardware — concentration statistics over repro; expect
   fault-to-symptom latency measured in days.
7. Throughout: build the reproducer as a one-layer-at-a-time matrix anchored to an
   independent oracle; measure its flake rate; promote it into a CI gate — and if no
   reproducer can be built, roll back anyway.

**Out of scope:** clustering and categorizing routine agent failures from traces (running-trace-error-analysis), and designing the alerting/monitoring layer that detects degradation (monitoring-production-agents). This skill begins where a degradation report exists and ends when the causal layer is identified.
