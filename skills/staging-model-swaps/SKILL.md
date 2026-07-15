---
name: staging-model-swaps
description: >-
  Use when the user asks how to manage the model itself as a production dependency —
  "a new model just dropped, should we upgrade?", "how do we migrate off a deprecated
  model?", "should we pin the model version?", "our prompts broke on the new model",
  "how do we roll out a model swap safely?", or "how long before this model is
  retired?". Walks the pin-shadow-eval-staged-swap protocol: snapshot pinning behind an
  indirection layer under a risk-tiered upgrade policy, shadow-piping and running the
  full eval set within days of a release, re-baselining token/cost/effort numbers and
  the evals themselves, budgeting prompt migration, and the offline gate → canary/A-B →
  gradual rollout sequence with a rollback path. Not for
  gating prompt/tool/harness changes to an unchanged model (that is
  gating-agent-changes), and not for deciding which scaffolding a stronger model lets
  you delete (that is keeping-the-harness-minimal). Stage Hint: implement-time — apply
  when operating a shipped system against moving model versions.
---

# Staging Model Swaps

The decision: **how to run the model-dependency lifecycle — what to pin, when to evaluate a
new release, how much migration work to budget, and how to stage the swap.** Microsoft's
Foundry guidance frames the stakes: model upgrades should be handled "like any other
production dependency upgrade similar to a database engine, Kubernetes version, or security
library," because "deployments that remain pinned beyond a retirement date will stop
accepting requests." You do not get to opt out of this decision — the vendor's deprecation
clock makes it for you if you don't.

Why a standing protocol rather than an ad-hoc scramble per release:

- **The treadmill is accelerating.** Tripathi et al. (Tursio, arXiv 2507.05573) count major
  LLM releases growing from 2–3 in 2020 to 15–18 in 2024 — over 5x — with 10+ in H1 2025
  alone. Verint (Casey et al., arXiv 2604.27082) reports the deprecation-and-migration cycle
  "has been happening roughly every 12 months and impacts every product built on the
  deprecated model." Tursio watched its own migration window shrink from 12 months to 3
  between successive forced migrations.
- **The "same" model changes under you.** Chen, Zaharia & Zou measured GPT-4's March-vs-June
  2023 snapshots: prime/composite accuracy 84.0% → 51.1%, directly-executable code
  generations 52% → 10%, answer-extraction instructions followed on 99.5% of queries in
  March vs 0.5% in June. (Whether that is capability loss or behavior change is disputed —
  see Disagreement 1 — but both camps agree it breaks products.)
- **Even a pinned snapshot is not a fixed quantity.** Gao, Liang & Guestrin ("Model Equality
  Testing," ICLR 2025) audited Summer-2024 commercial APIs serving four Llama models and
  found **11 of 31 endpoints across nine providers serving distributions different from the
  reference weights** — each audit costing under $1 — with only two providers having
  disclosed distribution-altering optimizations. Notion's Sarah Sachs confirms from
  production: the "same model" through different vendors shows "different qualities
  sometimes, and that's not necessarily what's advertised." Anthropic's postmortem of three
  overlapping Aug–Sep 2025 infrastructure bugs shows the provider-side face: degradations
  from a context-routing misroute, a TPU misconfiguration, and a latent miscompilation
  slipped past spot checks and small canary groups.

The protocol has four parts, run in order below.

## Decision 1 — Pin and version: what to pin, behind what, under what policy

**Pin exact snapshots.** The applied-llms authors (Yan, Bischof, Husain, Liu, Shankar,
Singleton) state the base rule: version and pin your models (e.g. `gpt-4-turbo-1106`) so
weights stay unchanged and behavior surprises — their example: suddenly-verbose outputs
triggering customer complaints — are avoided. AWS Bedrock model IDs show pinning in the raw:
dated snapshots like `anthropic.claude-sonnet-4-5-20250929-v1:0`.

**Test 1: do you know your expiry semantics?** They differ per vendor and per platform, and
one model has different lifecycle states on different platforms:

- **Anthropic:** Active → Legacy → Deprecated → Retired; at least **60 days' notice** before
  retirement of publicly released models. Dates apply only to Anthropic-operated platforms —
  Bedrock and Google Cloud set their own retirement schedules.
- **OpenAI:** notice floors of **6 months for GA models, 3 months for specialized variants,
  as little as 2 weeks for preview models** ("We don't recommend using preview models for
  business-critical production workloads unless you can migrate on short notice"). Fine-tunes
  do not outlive their base model.
- **Azure/Microsoft Foundry (most mechanized):** GA retirement dates "set programmatically at
  launch to 18 months out," queryable via the Models API; retirement dates are **not
  extendable**; replacements are deliberately declared only 90–120 days before retirement.
  The pin knob has three positions and one is a time bomb: `versionUpgradeOption:
  NoAutoUpgrade` means the deployment **stops working at retirement** (Retired returns 410
  Gone). Standard deployments are force-upgraded at retirement — retiring gpt-4o deployments
  were force-upgraded to gpt-5.1 on 2026-03-31 — while provisioned deployments are not
  auto-upgraded and must be migrated manually.

**Test 2: is the pin policy matched to risk tier?** Dr. Ravi Nagvekar (Microsoft Foundry
blog) prescribes: Tier 1 (high-risk/regulated) — manual upgrades with explicit
certification; Tier 2 (important) — upgrade on expiry; Tier 3 (low-risk) — upgrade on new
default. His organizational floor: every production AI application has an explicit **model
owner**, a documented upgrade policy and **retirement tracker**, a **tested fallback
deployment**, and a defined rollout-and-rollback plan — with a centralized model inventory
as the precondition: "Without this inventory, controlled migration planning is not
possible." He also separates the two version axes — API version (application contract) vs
model version (runtime behavior) — with "both change together" the highest-risk migration.

**Test 3: is there an indirection layer between product code and model IDs?** Four
independent implementations of the same idea:

- GitHub Copilot: a proxy server — "We can easily change which API the proxy server calls…
  without any sort of change on the client side."
- Brex: an LLM gateway since January 2023 for deploying, versioning, and evaluating prompts
  with model routing, observability, and cost monitoring.
- LiteLLM (the mechanics made concrete): clients request a **model alias**; the router maps
  it to physical deployments; per-deployment `weight` implements percentage splits; "Traffic
  Mirroring" sends production traffic to a silent secondary model with no latency impact;
  cooldowns quarantine failing deployments; priority ordering plus typed fallbacks are the
  rollback path.
- Microsoft Foundry: "Introduce a model abstraction layer… Route requests through deployment
  aliases," enabling "traffic switching without code redeployment." AWS makes the same move
  via the Converse API's standardized request/response format.

**The tradeoff axis: pinning trades drift risk for staleness risk.** Galileo states it
directly: "Freezing evaluator versions is a partial mitigation, but it trades drift risk for
staleness risk." Narayanan & Kapoor add the time-box: OpenAI "provides snapshots, but only
maintains them for a few months and requires application developers to update regularly."
Staying pinned can be a deliberate economic decision — Sachs on pricing: "five four is 40%
more expensive than five two. So if they deprecated five two, you would hear from me about
that one." Notion also declines to fine-tune precisely to preserve swap freedom ("we'd have
to retrain it and cut a new model every time" — Sachs); Google's docs confirm the coupling
cost: tuned models cannot move between Gemini versions — a new tuning job is required, and
old hyperparameters shouldn't be reused.

**Audit that your pin is being honored.** Model Equality Testing makes this cheap: a
two-sample statistical test on outputs, most audits under $1, detecting outright model swaps
at ~100% power (except within the same model family) and even a single-epoch fine-tune at
>50% power. An audit of one endpoint does not clear a provider's other endpoints.

**And no one will tell you how long to stay pinned.** Pin-and-batch cadence economics are an
open gap: no first-party source publishes a policy for how long to stay deliberately pinned
versus upgrading release-by-release. The closest anchors are Sachs's pricing-driven pinning
(above) and Microsoft's "operate conservatively, and gate every upgrade with evaluation"
posture — you set your own cadence.

## Decision 2 — On every release: shadow-pipe and re-baseline within days

**Maintain a shadow pipeline.** applied-llms: "consider maintaining a shadow pipeline that
mirrors your production setup but uses the latest model versions" — experiment safely, then
update production with confidence. Google's migration doc names the same pattern ("shadow
mode" or "blue-green deployment"); LiteLLM's traffic mirroring is the gateway-level
implementation. (Attribution note: this shadow-pipe procedure is carried by applied-llms,
Google, AWS, and LiteLLM — not by Anthropic's migration guide, to which it is sometimes
misattributed.)

**Run the full eval set within days of a release.** Datadog (Bits AI SRE): "When Claude Opus
4.5 became available, we ran it against our full label set within days and identified which
investigation types improved, and more importantly, which ones regressed." Intercom put a
number on the loop: "When GPT-4.1 dropped, we had eval results within 48 hours and a rollout
plan right after" (Pedro Tabacof) — enabling a GPT-4 → 4.1 migration "in just days." At
Brex, release-triggered eval runs are an *ops* function, not engineering. Rogo re-runs Big
Finance Bench on a recurring cadence because "the optimal deployment strategy changes every
time a new model ships" — its winners are "the ones with the best routing systems." The
Arize Observe 2026 synthesis sets the infrastructure bar: "If swapping in a newly released
model is a backlog item rather than a 24-hour exercise, your eval infrastructure is too
brittle to keep up with the pace of model releases." One sizing caveat: a small eval set only
detects large swings — the offline power math runs ~6,300 examples per arm to detect a
2-point delta, while 100-example sets detect only ~15-point swings — so size the
release-triggered suite to the regression size you must catch.

**Run two kinds of evals — a new model can pass regression at 100% and still be
misunderstood.** Notion (via Braintrust) runs regression evals *and* "frontier" evals that
deliberately pass only ~30% of the time; a frontier model "might pass a regression eval at
100%, similar to the last model," while the frontier eval "can immediately identify what it
does differently." Anthropic's evals guide generalizes: capability evals with high pass
rates graduate to a regression suite; build evals for capabilities today's models can't
fulfill so that "when a new model drops, running the suite quickly reveals which bets paid
off."

**Re-baseline the evals themselves.** Three ways an eval suite mis-scores a new model:

- *Saturation:* Sachs: "we actually hit a point where our evals were saturated and we
  weren't able to really give insightful feedback other than it wasn't worse." Anthropic's
  guide records Qodo being "initially unimpressed by Opus 4.5" because one-shot coding evals
  missed gains on longer tasks.
- *Overfitting to the old model:* an AI Engineer World's Fair 2025 speaker: "we had
  overindexed on unit test evals when the new models were coming out that were objectively
  stronger models but they were still performing worse in our internal benchmarks."
- *Contamination:* OpenAI stopped reporting SWE-bench Verified because improvements
  "increasingly reflect how much the model was exposed to the benchmark at training time."
  Cursor's discipline for internal benches: scores "should be compared within the same eval
  version" — cross-version score comparisons are invalid by policy.

**Re-baseline every number budgeted in tokens, dollars, or effort — never reuse counts.**
Anthropic's migration guide is the densest source: one Claude version boundary produces
"approximately 30% more tokens" for the same input (another: 1x–1.35x), so "anything you
measure or budget in tokens shifts" — including max_tokens headroom and compaction triggers;
effort-level allocations are silently recalibrated between adjacent versions; full-resolution
images can cost up to ~3x more image tokens; the checklist mantra repeats per transition:
"Re-baseline cost and latency on your own workloads." Sachs adds the serving dimension:
"it's also not just tokens, it's the token model… The cash rate could be different."

**The judge is a model dependency too.** Future AGI: version the judge prompt like
production prompts; calibrate at launch, monthly, and after any rubric or judge-model
change — "judges drift in 60-90 days"; alert when Cohen's kappa drops below ~0.6. Galileo's
recalibrate-vs-rebuild tree: kappa < 0.60 with a stable rubric → recalibrate with fresh
anchors (days); changed task definition → rebuild the golden set (weeks). Hamel Husain &
Shreya Shankar counsel conservatism — only switch judge models for a specific alignment
issue — and prescribe re-running error analysis (100+ fresh traces) on every model switch.
Braintrust's traceability rule: traces must record prompt version *and* model version, or
you "cannot reliably determine whether the failure resulted from a prompt change, a model
swap, a retrieval update, or an agent workflow change." Morgan Stanley's daily regression
suite exists explicitly to guard against "the underlying models, documents, or usage
patterns" changing silently. Bloomberg researchers add the safety face: RAG can make models
*less* safe with the risk shift model-dependent, so safety evals must be re-run per model.

## Decision 3 — Budget prompt migration as real work

**It is more than an endpoint swap.** applied-llms: "if we have to migrate prompts across
models, expect it to take more time than simply swapping the API endpoint." Tursio's
measured budget: the first migration took "a couple of months end-to-end"; a structured
testbed framework reduced it to "a couple of weeks."

**The dominant migration axis is literalism: newer models infer less.** Four independent
statements: OpenAI's GPT-4.1 guide ("trained to follow instructions more closely and more
literally than its predecessors, which tended to more liberally infer intent… existing
prompts optimized for other models may not immediately work"); Anthropic's migration guide
on Opus 4.7 ("interprets prompts more literally… will not infer requests you didn't make");
AWS on Sonnet 4.5 ("might mean it is less verbose or elaborative… unless explicitly
prompted"); Tursio's diagnosis of its own failures — the implicit-inference behavior their
old prompts depended on was trained away ("LLMs are getting smarter in some ways, but dumber
in others"). Recovery is cheap per fix — OpenAI: "a single sentence firmly and unequivocally
clarifying your desired behavior is almost always sufficient" — but the loop is real, and
legacy prompt cruft (all-caps, bribes, tips) becomes actively harmful under literal readers.
Anthropic's migration guide also names per-swap behavior deltas to check: fewer subagents
and fewer tool calls — raise effort to restore tool usage rather than prompting around it.

**Worked case — Tursio: a pinned prompt plus a nominally stronger model broke CI.** With
prompts unchanged, Tursio's regression suite passed 100% on GPT-4-32k but 98% on GPT-4.1 and
97.3% on GPT-4.5-preview — "the tests started failing… breaking the CI/CD pipelines." After
rewriting prompts to the vendor guide's recommended structure, GPT-4.1 returned to 100%.
Their five-step framework: (1) run a **migration testbed** (separate from the regression
suite, biased toward previously-failed queries) on the new model; (2) update failing
prompts; (3) use the vendor prompting guide as the migration-pattern reference; (4) re-run
until the testbed passes; (5) run regression tests, extending the testbed on failure. The
design point: "Regression tests can only protect current workload but cannot guarantee the
application readiness for the newer model versions."

**Worked case — Voiceflow: the canonical ~10% regression.** Denys Linkov's first-party
account: forced off gpt-3.5-turbo-0301 near its end of life, Voiceflow upgraded a customer's
intent-classification model to gpt-3.5-turbo-1106 "and it dramatically decreased the
performance" — ~10%. Three prompt changes restored accuracy, with ablations swinging −10.66%
to +13.08% — and the fixes *decreased* accuracy on the older model versions while improving
newer ones: prompt migration is a per-model-version tradeoff, not a universal improvement.
(How this regression was caught is itself disputed — see Disagreement 2.)

**Mechanical aids exist.** Anthropic ships a migration automation in Claude Code that
applies model-ID swaps, breaking parameter changes, and effort calibration, then emits a
manual-verification checklist; its docs carry the cross-model replay rule — strip thinking
and redacted_thinking blocks from prior assistant turns, because thinking blocks are tied to
the model that produced them. PromptBridge (Wang et al., arXiv 2512.01420) automates
cross-model prompt transfer and quantifies direct-transfer damage: a GPT-4o-optimal prompt
moved to o3 yields 92.27% on HumanEval vs the achievable 98.37% — a 6.1pp shortfall *even
upgrading to a stronger model*. Google's protocol orders the work: fix breaking *code*
changes first, and "wait until you start your evaluation" before touching prompts.
Structural insulation shrinks the migration surface: BAML argues schema-first contracts let
apps adapt to new models without significant refactoring; Notion's move from few-shot
prompting to tool definitions turned one contested prompt string into distributed per-tool
ownership — "truly… the biggest lever on how we've scaled" (Sachs).

**Govern prompt changes per model, with eval gates.** Anthropic's Claude Code
quality-reports postmortem: a system-prompt change that survived weeks of internal testing
was later shown by per-line ablations to cost 3% on two model versions and was reverted; the
new controls are per-model evals for every system-prompt change and guidance that
model-specific changes be gated to the model they target. (Migration is also often
*deletion* — Boris Cherny: "with the 4.0 models, we deleted around half the system prompt
because we no longer needed it" — but deciding what scaffolding a new model obsoletes is the
adjacent skill keeping-the-harness-minimal, not this one.)

**Counterweight: the budget may go unspent.** See Disagreement 3 — Verint found its baseline
prompt "generalizes surprisingly well across models." Budget for migration; measure your own
transfer gap before spending the budget.

## Decision 4 — Swap in stages: offline gate → canary/A-B → gradual rollout

Treat the swap as a planned release motion. Microsoft's operational trigger: "Begin
evaluation and candidate testing as soon as a model enters Legacy or Deprecated status," and
its closing doctrine: "Architect for flexibility, operate conservatively, and gate every
upgrade with evaluation." Five first-party protocols converge on the same sequence:

- **GitHub Copilot:** 4,000+ offline tests (~100 containerized repos deliberately broken;
  the candidate must make failing CI pass) before any production change; then internal
  canary ("we switch a number of Hubbers to use a new model. We test all major changes… this
  way, not just potential new models"); then daily production re-baselining. Adoption is a
  judgment call across tension-laden metrics ("a substantial bump in acceptance rates, but
  also increases latency?"). The prior: "just because a model is newer doesn't mean it will
  perform better for your use case."
- **AWS Bedrock:** shadow testing on mirrored traffic → A/B on business KPIs → canary or
  blue/green with instant rollback. The eval gate is custom: "a curated set of prompts and
  expected outputs that are highly representative of your production traffic… far more
  valuable than reported benchmark scores." Safety must be regression-tested with the exact
  production guardrail config: "Never test the new model in isolation… A new model's
  conversational style might trigger existing guardrails in unexpected ways."
- **Microsoft Foundry:** offline certification before any traffic shift, plus controlled
  canary traffic, because "online validation captures production variance that test datasets
  cannot fully represent." The gate artifact: a versioned golden evaluation dataset per
  application with application-specific pass/fail criteria — "Evaluation is not intuition[,]
  it should determine upgrade readiness."
- **Google:** a seven-step order — eval inventory first (with per-component decomposition
  for RAG/tool-use/agentic apps); fix breaking code changes; offline evals; tune;
  **load-test before online evaluation**; online evals via existing A/B or canary machinery
  (watch thumbs-rates and how often users override outputs); deploy when the new model
  performs as well or better, with dual capacity to run two versions during incremental
  rollout. Plus the feedback loop: if online diverges from offline, your offline eval isn't
  capturing the live environment — build the missing offline eval and go back to step 3.
- **Intercom (Fin):** every new model goes through structured offline tests (benchmarks
  built from real support transcripts) and live A/B on resolution rates and CSAT before
  deployment. Evals also overturned an architecture assumption: the team planned a
  reasoning-model stack, but "their evaluations showed GPT-4.1 could handle the job on its
  own" — with a 20% cost reduction measured pass@5.

**In-flight sessions: agents are stateful and mid-task at swap time.** The only published
mechanism for this is Anthropic's rainbow deployments — gradually shifting traffic between
old and new versions while both run, precisely because agents are mid-task at deploy time.
No vendor has published session-pinning or checkpoint-compatibility mechanics — a flagged
gap; plan for it yourself.

**Production A/B is the last gate because evals miss business metrics.** Replit: "we A/B
most agent-affecting updates: prompts, tools, harness revisions, model swaps… We have seen
enough agent updates look good in controlled settings, only to regress real user behavior."
Statsig's Dogbot case: correctness and helpfulness evals all passed but the A/B caught
follow-up support inquiries trending wrong — "evals gate safety and correctness; experiments
select for optimal user behavior." Anthropic's own rule after the Claude Code incident: "For
any change that could trade off against intelligence, we'll add soak periods, a broader eval
suite, and gradual rollouts."

**The conservative endgame is a parallel variant, and sometimes a rebuild.** Cognition
shipped the Sonnet 4.5 Devin *beside* the old one ("For users who prefer the old Devin, that
remains available") — and rebuilt rather than swapped in place, because "this model works
differently — in ways that broke our assumptions about how agents should be architected."
The measured deltas (planning +18%, end-to-end evals +12%, 2x faster) came only after
reworking around new *behaviors*: "context anxiety" (shortcuts when the model believes it's
near its context window), mitigated by prompt reminders and capping a 1M-token window at
200k; parallel tool execution that burns context faster. Cognition's earlier o1 swap adds
the isolation method — evaluate with a simplified "Devin-Base" to "specifically measure how
changes in base models affect Devin's capabilities" — and a migration delta worth knowing:
"think out loud" prompting, standard on earlier generations, was counterproductive with o1.
The architecture-constant swap (repoint model → rerun evals → ship) is the aspiration
Anthropic's Managed Agents blog describes; Notion's four-to-five rebuilds and Cognition's
rebuild both say frontier products routinely exceed that envelope.

**Candidate selection under real constraints — Verint's six-step funnel** (QA system, 5.3M
chats/month, six regions): (1) internal vetting (bias, privacy, licensing, cost, regional
availability); (2) eliminate models that can't hold the output schema; (3) per test set,
measure IDK rate and correctness vs baseline; (4) eliminate on significant IDK/latency
increase or measurable correctness decrease (Nova Micro/Lite and Gemma 3 27B cut because
their 90% CIs for correctness change included negative values); (5) fix style violations via
prompt and re-evaluate; (6) choose a subset covering all region × modality combinations — "more than
one LLM may need to be supported." Selection is three-dimensional — correctness, refusal
behavior, stylistic adherence — with the refusal calculus stated: an IDK response beats a
confident wrong answer, but excessive IDK on answerable questions is also unacceptable.
Latency alone eliminated one frontier candidate (median 1.73s vs baseline 1.19s).

**The documented gap: nobody publishes numeric abort thresholds.** AWS names instant
rollback but no abort criteria; Microsoft prescribes pass/fail criteria without disclosing
any; GitHub discusses metric tension but publishes no thresholds. Across every first-party
staged-swap source, the protocol shape is public and the quantitative trigger is not — treat
any specific canary-abort number found in secondary sources as invented until a first-party
source publishes one.

## Where credible sources genuinely disagree

Carry these into your decision; do not smooth them.

**1. Is model drift capability loss or behavior change?** Chen, Zaharia & Zou's thesis from
the GPT-4 March→June measurements: "GPT-4's ability to follow user instructions has
decreased over time." Narayanan & Kapoor's rebuttal: "there is a big difference between
capability and behavior" — capabilities come from pre-training, which is never repeated;
behavior comes from cheap, frequent fine-tuning; the original primality eval was all-primes,
and on their added composite set, "all four models are equally awful." The peer-reviewed revision
absorbs the critique (balanced 500/500 dataset, guessing-bias confusion matrix, cleaned code
correctness actually *improved* 52%→70%) without conceding the instruction-following-decline
headline. Operationally the dispute is almost moot: Chen et al. recommend continuous
monitoring; Narayanan & Kapoor grant that "Code that is deployed to users might simply break
if the model underneath changes its behavior." Either reading mandates pinning plus
continuous evals.

**2. Was the Voiceflow ~10% regression caught by evals or by production?** Secondhand
carriers say eval-caught: applied-llms writes "(Thankfully, they had evals!)" and Eugene Yan
writes that Voiceflow's eval harness "helped them catch a 10% performance drop." The primary
source (Denys Linkov, Voiceflow) says the opposite ordering: the regression was noticed in
production, the change was reverted, and "we retroactively ran the benchmarks and saw the
severe degradation… of ~10%." The evals quantified and guided recovery; they did not catch
the regression pre-deploy. Cite this anchor accordingly.

**3. Is prompt migration "common and severe" or often unnecessary?** PromptBridge (Wang et
al.): "model drifting is both common and severe," with measured 6.1–10.77pp direct-transfer
gaps and 50–70% relative within-family losses. Verint — which cites PromptBridge directly —
found on its production RAG-QA system that three adaptation strategies (manual per-provider
guidance, Bedrock's prompt optimizer, DSPy MIPROv2) all "failed to produce prompts that are
clearly better than the original": "the baseline prompt generalizes surprisingly well across
models." Tursio sits between: per-test drift was small (100% → 98%/97.3%) yet unacceptable
for CI/CD, and structured rewriting fully recovered it. Practical synthesis: measure your
own transfer gap before spending the migration budget — both extremes are documented in
production.

**4. Do you need the fast-eval apparatus at all?** Anthropic's evals guide: teams without
evals "face weeks of testing while competitors with evals can quickly determine the model's
strengths, tune their prompts, and upgrade in days." But Boris Cherny (creator of Claude
Code, same company) evaluates a new model by dogfooding — "I just do my work that day" —
reporting the team "tried really hard… to build product evals" and found real internal usage
is by far the biggest signal. And the Arize Observe 2026 cross-team finding cuts against
upgrade urgency itself: "when an agent fails in production, a better model is almost never
what fixes it." Upgrade speed is a capability, not a substitute for failure analysis on the
current model.

**5. Vendor-published swap-speed claims deserve skepticism.** Braintrust's Notion customer
story carries "<24hrs — To deploy a new frontier model"; the first-party Latent Space
interview with Sachs does not corroborate a sub-24-hour figure anywhere — its closest
statements are CI/nightly eval cadence and a pre-release multi-snapshot partnership with
labs. Treat vendor case-study speed claims like benchmark marketing.

## Warning signs you're doing this wrong

- **A deployment pinned with no retirement tracker.** On Azure, `NoAutoUpgrade` plus a
  missed retirement date means 410 Gone in production (Microsoft's documented failure mode).
- **Swapping in a new release is a backlog item.** The Arize bar: if it isn't a ~24-hour
  exercise, the eval infrastructure — not the team — is the bottleneck.
- **Token, cost, or effort baselines reused across a model boundary.** One version boundary
  shifted token counts ~30% for identical content (Anthropic migration guide); budgets
  measured on the old model are fiction on the new one.
- **Regression suite passes 100% and you conclude the models are equivalent.** That is
  saturation (Notion hit it and built a new frontier suite); you have no signal, not parity.
- **Your evals score an objectively stronger model worse.** The overfitting failure mode
  named at AIEWF 2025 and by Qodo — re-baseline the evals before trusting the verdict.
- **Upgrading the model to fix a production failure.** Arize Observe 2026: a better model is
  almost never what fixes a failing agent — do failure analysis on the current model first.
- **Testing the new model without the production guardrail config.** AWS: a new model's
  style can trigger existing guardrails in unexpected ways; Bloomberg: safety risk shifts
  are model-dependent, so safety evals re-run per model.

## Decision summary

1. **Pin** an exact snapshot behind an alias/gateway indirection layer. Record vendor expiry
   semantics, assign a model owner, set the upgrade policy by risk tier (manual-certify /
   on-expiry / on-new-default), and keep a tested fallback deployment. Periodically audit
   that the pin is honored (Model Equality Testing: under $1 per audit).
2. **On every release**, mirror traffic to the candidate via a shadow pipeline and run the
   full eval set within days — regression evals (expect ~100%) *and* frontier evals (expect
   ~30%). Re-baseline token/cost/latency/effort numbers from scratch, recalibrate the judge
   (kappa < 0.6 → recalibrate), and re-run error analysis on 100+ fresh traces.
3. **Budget prompt migration** as engineering work (months first time, weeks with a testbed
   framework — Tursio), expecting the literalism shift; keep a migration testbed separate
   from the regression suite; gate every prompt change with per-model evals — but measure
   your own transfer gap first (Verint found near-zero migration needed).
4. **Swap in stages**: offline eval gate on a custom, production-representative benchmark →
   internal canary / live A/B on business metrics with the production guardrail config →
   gradual rollout with a tested rollback path (blue/green or dual capacity; for stateful
   agents mid-task, rainbow deployments — both versions running during the shift). Consider
   shipping the new-model variant beside the old one. Define your own numeric abort
   thresholds — no first-party source publishes theirs.
5. Record which side of the open disagreements you're betting on — especially migration
   severity (PromptBridge vs Verint) and eval apparatus vs dogfooding (Anthropic's guide vs
   Cherny) — and what evidence would flip you.

**Out of scope:** gating prompt/tool/harness/config changes to an *unchanged* model
(gating-agent-changes), and deciding which scaffolding a more capable model lets you absorb
or delete (keeping-the-harness-minimal).
