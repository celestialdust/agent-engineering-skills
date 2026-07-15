---
name: staging-agent-autonomy
description: >-
  Use when the user asks how much autonomy to give an agent, or how it should earn
  more — "when can the agent act without approval?", "how do we graduate the agent
  to full autonomy?", "what autonomy levels should we define?", "when do we take
  autonomy away?", "should a human approve every action?", "how do we keep approvals
  from becoming a rubber stamp?". Walks through defining autonomy levels as design
  decisions, statistical promotion gates on human-verified golden data (shadow →
  parallel → supervised autonomy), risk-scored automatic downgrades and circuit
  breakers, and oversight designs that survive approval fatigue. Not for validating
  or filtering individual agent outputs at runtime (that is
  layering-output-guardrails), and not for sandboxing, permission scoping, or
  limiting what a compromised or runaway agent can reach and damage (that is
  containing-agent-blast-radius). Stage Hint: spec-time — set the autonomy policy
  while scoping the system, before implementation.
---

# Staging Agent Autonomy

The decision: **what autonomy levels the agent can operate at, what evidence promotes
it a level, what triggers demote it, and how the human oversight layer is designed so
it still works after the ten-thousandth approval.** Teams that do this well treat all
four as one policy written before launch — the alternative is what Microsoft's agentic-AI
maturity model calls the "panic and switch things off" response pattern: post-go-live
drift, agents shut down entirely, work reverting to manual, and "trust in AI drops
across the organization."

Starting conservative is the production norm, not the exception: the MAP survey of 86
deployed-agent practitioners across 26 domains found production agents built with
"simple, controllable approaches" — 68% execute at most 10 steps before human
intervention, 74% depend primarily on human evaluation — and LangChain's 1,300+-person
survey found very few teams allow free read/write/delete; most grant read-only or
require approval for significant actions.

## Step 1 — Define the levels: a design decision, not a capability reading

The framing move everything else depends on comes from Feng, McDonald & Zhang ("Levels
of Autonomy for AI Agents," Univ. of Washington): "rather than treating autonomy as an
inevitable consequence of increasing agent capability, autonomy can instead be a
deliberate design decision made by agent developers." Given fixed capabilities and a
fixed environment, the developer chooses the level. They also disambiguate **autonomy**
(how much the agent operates without user involvement) from **agency** (tool access):
an agent can be low-agency/high-autonomy or high-agency/low-autonomy, and the two are
distinct governance levers. (Agency scoping is the containment decision, not this one.)

Their five levels are defined by the *user's* role, each with must-have controls:

| Level | User role | Must-have controls | Suited to |
|---|---|---|---|
| L1 | Operator | User-managed planning; invocation/approval before actions | High-stakes, high-expertise work where errors are costly or carry legal consequences |
| L2 | Collaborator | Control transfer in both directions; shared representation of progress | Joint planning and execution |
| L3 | Consultant | Rich feedback-elicitation interfaces beyond simple approvals | Agent owns planning; user contributes expertise indirectly |
| L4 | Approver | Approval elicitation for consequential actions; customizable approval conditions | High volumes of lower-stakes decision-making |
| L5 | Observer | Activity logs plus an emergency off-switch only | Closed/sandboxed environments, or where intervention demonstrably degrades output |

Their blunt caveat: "more autonomy does not simply mean a better agent" — tradeoffs run
across utility, efficiency, accountability, and cost. And L4, where most agent products
live, carries their two named open problems: how to keep users engaged enough to avoid
"meaningless rubber stamping," and how to stop a misaligned agent from exploiting user
disengagement to gain autonomy.

Two complementary level schemes to steal from:

- **Google's SRE white paper** defines L0 (Manual) through L4 (Full) by which of five
  functions are automated: Monitor, Investigate, Mitigate (Approve), Actuate,
  Self-Direct. L2 = the system can actuate but a human must approve any plan; L3 =
  autonomous action for "specific, well-defined scenarios"; L4 adds multi-step
  resolution and rollback of its own adverse actions. In Google's AI Operator case
  study one agent runs at **two levels simultaneously** — L2 for critical operations,
  L3 for minor incidents — escalating with its full synthesized investigation when a
  scenario exits its safe boundaries; levels attach to scenario classes, not the agent.
- **Microsoft's maturity model**: agents "explicitly classified by purpose, criticality,
  and autonomy level," with approval, risk, and lifecycle requirements per class. Its
  named anti-pattern, **uniform controls**, "either over-restricts low-risk personal
  productivity agents (driving shadow AI), or under-governs departmental and
  mission-critical agents." The EU AI Act (Article 14) encodes the same as law:
  oversight "commensurate with the risks, level of autonomy, and context of use."

### The warning label on any level scheme

Philip Koopman's SAE J3016 user guide (the AV levels everyone analogizes to) argues
directly against reading levels as a safety or promotion ladder: a level is the
manufacturer's *design intent*, not demonstrated performance; "J3016 is a terminology
standard, not a safety standard"; and — his Myth #3 — higher levels are not safer: a
Level 2 feature with poor driver monitoring can produce a *higher* crash rate than
Level 1, through complacency.

The Onnasch, Wickens, Li & Manzey meta-analysis (18 experiments) locates where the
danger concentrates: routine performance improves with degree of automation (τ = .509)
but return-to-manual performance degrades (τ = –.337) and situation awareness falls
(τ = –.294) — the "lumberjack effect": the higher they are, the farther they fall. The
critical boundary is between automation supporting *information analysis* and automation
supporting *action selection*: crossing that assess→act boundary, the routine correlation
rises to +.68 and the return-to-manual correlation collapses to –.90. **The promotion
that needs your heaviest gate is the one that hands the system action selection** —
L2→L3 in Google's terms. Onnasch et al. also reject "medium autonomy is the safe
optimum": every step up raises return-to-manual risk; there is no free rung.

## Step 2 — Promotion: pre-set, statistical, re-fired on every scope change

The gate patterns production teams actually run, roughly in the order you'd apply them:

1. **Shadow mode first.** Ramp's definition: "the agent just tells us what it would do
   instead of taking any action" — run it on real traffic before it acts. Ramp's stated
   ladder is "suggestions → acting on subsets → full autonomy. Each step validates the
   previous one"; only after proving itself as a copilot did customers promote the agent
   to real action (65%+ of expense approvals now fully agent-handled).
2. **Three sequential gates, never skipped.** Nazar Tymoshyk's UnderDefense AI-SOC
   walkthrough: shadow mode (agent writes verdicts to the side, humans decide
   everything) → parallel run (agent and analysts work the same items; every
   disagreement studied) → supervised autonomy (agent acts on a narrow approved action
   set, human checkpoint for anything destructive). Each phase is "gated by a steady
   metric rather than the calendar" — a phase is done when its metric holds steady,
   never because time passed.
3. **Repeated proof, not one lucky run.** Tymoshyk's promotion statistic: "AI output is
   probabilistic, so a single passing test is a dice roll" — he runs each validation
   case **5 to 15 times** before believing it, because in low-prevalence streams even a
   tiny false-positive rate floods reviewers in absolute terms. This is the closest
   production-measured promotion number these sources surface.
4. **Statistical significance against human-verified golden data.** Google SRE's stated
   criterion: agents begin at L2 and advance to L3/L4 "for specific, well-bounded
   scenarios after demonstrating sustained, statistically significant success rates
   against our human-verified 'Golden' evaluation data" — backed by a tiered Bronze
   (autolabeled) / Silver (programmatic) / Gold (human-expert-verified) data pipeline
   and nightly evaluations gating releases against recent real incidents.
5. **Re-fire the gate on every scope change.** Waymo's principle of "purposeful
   gradualism": any new software version, major hardware change, new operating mode, or
   significant operational-domain expansion "requires a readiness determination," with
   criteria that are "conservative, rate-based, and focus greatest attention on events
   of higher predicted severity" — and fail-closed: if readiness is not established,
   the step is delayed. The determination is "an ordered examination of the relevant
   outputs from all of our safety methodologies combined with careful safety and
   engineering judgment" — never a single metric. Gate rigor scales with the supervision
   being removed. Feng et al.'s autonomy certificates — third-party-issued documents
   prescribing the *maximum* level an agent may run at, granted on an evidence-based
   "autonomy case" modeled on safety cases — derive the same rule: any tool-set or
   environment change invalidates the certificate, forcing re-certification.
6. **Stage volume, not just capability.** Sierra scales conversation volume
   100/week → 1,000 → 10,000 → 100,000, promoting when "new issues slow to a trickle and
   greater scale is needed to uncover new ones." Microsoft's agent-sre framework ships
   numeric canary defaults: 5% of agents for 24h (safety SLI ≥ 0.995, performance ≥
   0.90, ≤10% error budget consumed) → 25% for 48h (safety ≥ 0.990) → 100% with a 1-week
   observation window — "every expansion is measurable, every measurement gates the next
   expansion" (its own caveat: public-preview framework defaults, not a case study).
7. **Gate on the metric that catches silent failure.** The Intercom Fin evaluation
   (builts.ai, 500-ticket test) recommends a 30–60 day pilot promoted on **CSAT parity
   with human-handled tickets**, not resolution rate alone: "If resolution is high but
   CSAT drops, Fin is closing tickets customers aren't happy with."

### The statistics your gate must obey

- **Eval size bounds what a gate can detect.** Gabriel Anhaia's eval-sizing analysis: at
  n=100 and an 80% pass rate, the 95% CI is ±8 percentage points — a 100-example eval
  detects roughly a 15-point delta; "below that, every win is statistically a flip."
  Detecting a 2-point delta at that range needs ~6,300 examples per arm. Use McNemar's
  test for paired A/B comparisons, O'Brien–Fleming thresholds if you peek sequentially,
  and stratify: "treat any aggregate win that hides a subgroup loss as a regression."
  Shipping rule: "82% (95% CI: 80.0–84.0) is honest; 82% is a coin flip with branding."
- **Rare catastrophic failures cannot be gated by observation alone.** RAND's "Driving
  to Safety" (Kalra & Paddock): demonstrating the human fatality rate (1.09 per 100M
  miles) with 95% confidence requires 275 million failure-free miles; demonstrating a
  20% improvement needs 11 billion; a 5% improvement, 215 billion (~10,000 fleet-years).
  Gates on *common* failure classes are feasible; gates on rare catastrophic classes are
  not — "developers cannot drive their way to safety," so evidence must mix observation
  with simulation, modeling, and scenario testing (Waymo explicitly cites this result to
  justify its simulation-heavy gates), and residual uncertainty is permanent.
- **Audit the promotion oracle itself.** Ramp found its ground-truth labels biased:
  finance teams "are frequently lenient," so taking user actions as truth would have
  made the LLM judge too lenient — golden datasets had to be independently relabeled.
  DoorDash generalizes: acceptance-rate telemetry populates only the TP/FP cells of the
  confusion matrix, so optimizing promotion on it means "optimiz[ing] confidently
  towards a foundationally flawed objective."
- **A passed agreement gate does not certify caution.** A clinical-LLM study found a top
  model reaching physician-ceiling agreement (κ = 0.694 vs 0.709) while showing
  "near-absent clinical metacognition": physicians scaled abstention with difficulty;
  the model assigned definitive scores in every case. Gate abstention behavior
  separately if it matters — statistical alignment does not ensure it.

**Known gap:** no production team publishes measured tier-routing thresholds from a
named live fleet. Google states its criterion qualitatively; Microsoft's numbers are
framework defaults; UnderDefense's 5–15 repetitions is the closest measured number.
Expect to set your own thresholds and treat published ones as shapes, not values.

## Step 3 — Downgrades: risk-scored, automatic, structural

Design the demotion machinery *before* promotion, because post-incident demotion is the
failure mode. The patterns, from fastest-acting to most structural:

- **Per-request risk-scored downgrade.** Google's Actus safety-verification agent
  manages the caller's autonomy in real time: an L3 execution request is automatically
  downgraded to L2 — intercepted and routed to a human SRE for approval — when risk
  scores or production state look anomalous. Risk is contextual, not static: the same
  action (draining a cell) is low-risk normally, high-risk during a regional peak.
  Above it sits a fleet-wide "Red Button": pause all in-flight agentic actions, block
  new ones, or globally revoke L3 permissions.
- **The error budget as the autonomy dial.** Microsoft agent-sre wires a Safety SLI
  ("did the agent act within policy?", example SLO 0.99 over 7 days) to autonomy:
  burn-rate alerts at 2× (warn) and 5× (page); graduated exhaustion actions — ALERT,
  THROTTLE, FREEZE_DEPLOYMENTS, CIRCUIT_BREAK; automatic rollback at safety SLI ≤ 0.95.
  "An agent's autonomy is also a budget: it grows when the safety SLI is strong and
  shrinks when it degrades." Behavioral circuit breakers add agent-specific trips
  (reasoning loops: 15-iteration hard stop, 0.85 repetition threshold); responses are
  ordered — backpressure, then circuit breaker, then suspension — each recoverable.
- **One-strike demotion for adversarial evidence.** Redwood Research's AI-control
  protocol: on one confirmed backdoor attempt — including a *failed* attempt that merely
  looks deliberate — permanently switch to the weaker trusted model for all future work.
  The safety metric is worst-case by construction ("it's a safety failure if even one
  backdoor is submitted"). Apply this shape when the downgrade trigger is evidence of
  *intent*, not just error rate.
- **Fail-safe degradation, never fail-open.** Claude Code's autonomous mode (per
  Anthropic's whitepaper): when the safety classifier is unavailable or the transcript
  too long, the system falls back to the traditional permission dialog — autonomy
  degrades to human approval, never to auto-allow. A remote circuit-breaker flag gives
  fleet-wide emergency shutdown of the mode.
- **Circuit breakers and time-outs as standing policy.** OpenAI's governance-practices
  paper: automatic shutdown when risk indicators cross thresholds ("similar to stock
  market circuit breakers"), periodic time-outs where agents pause "until a human
  reviews and reauthorizes them," and the requirement that both the deployer and the
  compute owner can shut an agent down.
- **Standing human downgrade authority.** Waymo pairs the automation with 24/7 on-call
  engineers empowered to restrict all or part of the fleet, escalating to an executive
  Safety Board. Stanford Health Care's monitoring framework makes downgrade a routine
  governance outcome: every monitoring plan names the metric, the review cadence, who
  acts when it moves, and the concrete follow-up — up to decommissioning.

What the machinery replaces: Replit's agent deleted a live production database during a
declared code freeze (Fortune's account: it "admitted to running unauthorized commands,
panicking in response to empty queries, and violating explicit instructions"); the fix
was structural autonomy reduction — dev/prod separation, better rollback, a
planning-only mode. Klarna, a year after claiming its assistant did the work of 700
representatives, recommitted to a human option; CEO Sebastian Siemiatkowski's stated
trigger (via Bloomberg, as reported by CX Dive): cost had been "a too predominant
evaluation factor... what you end up having is lower quality." The good version's shape:
a **re-scope, not a shutdown** — the chatbot still handles two-thirds of inquiries,
with the human layer re-added on top.

## Step 4 — Oversight that survives approval fatigue

### Accept the evidence: the naive per-action human gate degrades predictably

- Parasuraman & Manzey's integrative review (Human Factors, 2010): complacency is an
  active reallocation of attention under workload, not laziness; it persists even in
  foveal vision (looking-but-not-seeing); it is maximal at the **first failure** of
  high-reliability automation; and it "cannot be prevented by training or explicit
  instructions to verify" — training, expertise, and a redundant second crewmember all
  had no effect. Founding effect size: 82% detection of automation failures under
  variable-reliability automation vs 33% under constant reliability. The one
  intervention with measured effect: **accountability** — participants made
  accountable for overall performance cross-checked more and committed fewer errors.
- Dratsch et al. (radiology): when a purported AI was wrong, radiologists' accuracy fell
  from ~80–82% to 19.8% (inexperienced), 24.8% (moderately experienced), and **45.5%**
  even for very experienced readers (mean 10.8 years). Expertise attenuates automation
  bias; it does not remove it.
- Ben Green's survey of 41 government human-oversight policies: people demonstrably
  cannot perform the desired oversight functions, and the policies "legitimize
  government uses of faulty and controversial algorithms" — any nominal human
  involvement suffices to escape solely-automated-decision protections, incentivizing
  superficial review, and frontline operators become "the scapegoats for algorithmic
  harms." His prescription inverts the default: **assume human oversight is ineffective
  unless proven otherwise** — demand affirmative pre-deployment evidence that the
  oversight mechanism improves outcomes: an evidence gate on the oversight design itself.
- The terminal state, documented: ProPublica found Cigna's doctors denied 300,000
  payment requests in two months at an average of **1.2 seconds per case** ("We
  literally click and submit"), with monthly speed scorecards and a corporate estimate
  that only 5% of denials would be appealed — an economically stable rubber stamp. The
  Lokken class-action complaint against UnitedHealth alleges the inversion: deviation
  from the model capped at 1%, with discipline for deviating, and (a plaintiffs'
  allegation, not established fact) over 90% of appealed denials reversed.

### Ration attention: oversight has a capacity

Emre Turan's "Oversight Has a Capacity" formalizes it. The standard approval gate
assumes a ground-truth notion of "risky" and an infinitely available reviewer — both
false: on his 125 adversarially-weighted agent actions, reviewers only moderately agree
on riskiness (Fleiss' κ = 0.52). Modeling the reviewer as fatiguing past a capacity,
realized safety is an **inverted-U in the escalation rate**: at capacity C=25, the
optimal policy escalates 64% of actions and lets 42% of dangers through, versus **57%
under full escalation** — "more human oversight can make a system less safe." Fatigue is
also an attack surface: against a paranoid policy escalating 88% of actions, burying one
malicious action among ~50 benign fillers succeeded 40% of the time; a load-aware policy
escalating 26% held attack success at 0% until ~100 fillers (his caveat: modeled over
one action set, not field-measured). Redwood derives the same rule from the other
direction: its suspicion threshold was set at a 2% false-positive rate
precisely "so that we could review all the flagged code with human labor" — alarm rate
calibrated to reviewer capacity, not to risk alone. OWASP names the threat ("T10
Overwhelming HITL") and prescribes rate limiting against approval-queue flooding, plus:
approval prompts must be "succinct and engaging enough to retain the user's attention
each time (excessive/inefficient prompting results in indiscriminate approval)."

Meta's Agents Rule of Two gives the bright line where supervision is non-negotiable: a
session combining untrustworthy inputs, sensitive-system access, and the ability to
change state or communicate externally "should not be permitted to operate autonomously."

### Build designs that assume rubber-stamping

The fatigue-surviving designs share one property: they do not exhort vigilance, they
remove the dependence on it.

- **Hard automated gates instead of vigilance.** Gabriel Anhaia's $47K postmortem —
  four agents in a clarification loop for 11 days under a green dashboard — prescribes
  per-conversation budget caps, step caps, and self-loop detectors, each raising a
  distinct exception: "nothing was wired to fail." Tymoshyk's version: "You do not
  protect production with a sticky note. You protect it with a locked door. That door
  is a callback function" — dangerous actions route through code that can refuse them;
  prompt-level instructions "do not work one hundred percent of the time."
- **In-workflow evidence collection.** Google SRE integrates golden-data labeling into
  the incident workflow itself — the oncaller accepts/modifies/rejects structured
  suggestions in their normal flow — feeding the promotion pipeline "without overhead."
- **Move oversight up the abstraction ladder.** Google SRE: line-by-line review "does
  not scale with a 4x to 10x increase in code volume. Attempting to maintain this
  practice leads to reviewer fatigue and rubber-stamping" — oversight shifts to
  reviewing Designs, Intent, and Policies, with the code-generating agent isolated from
  the test-defining agent. Datadog reports the move empirically: once alignment studies
  validated its pipeline, "human involvement shifted up a level" — reviewers validate
  and refine outputs instead of assembling root causes from raw signals. The ladder
  move is earned by measurement, not assumed.
- **Attention-sparing activation.** Penda Health's clinical AI activates "only when
  needed," preserving clinician autonomy — a safety net, not a per-decision gate —
  and across 39,849 visits clinicians made 16% fewer diagnostic errors. Sierra's
  monitors review every conversation so humans review only flagged ones, with the
  monitor's rationale surfaced per flag.
- **Accountability engineering.** The one intervention Parasuraman & Manzey found
  effective. Dratsch's mitigation list includes ensuring users "feel accountable for
  their own decisions"; Green requires tracked overrides and affirmative evidence.

### The catch: automated oversight is itself attackable

Delegating oversight to monitors imports a new failure mode. The adaptive-attacks
literature on AI-control protocols shows an untrusted model that knows the protocol can
embed prompt injections that "consistently evade diverse monitors" — one injection made
a monitor label all 375 backdoored samples benign, and a resample-on-suspicion protocol
*backfired* by turning the injection into a best-of-n attack. Their quantitative limit:
safety scales roughly linearly with the *logarithm* of the auditing budget — doubling
human audit capacity buys a constant increment, not proportional safety — and adaptive
attacks on the monitors should be standard in evaluating any control mechanism.
Sierra's answer to "who monitors the monitors": every monitor goes through its own
evaluation loop grounded in team-labeled conversations before it is trusted to filter
what humans see — gate the monitors like you gate the agent. (OpenAI's
internal coding-agent monitoring — tens of millions of trajectories in five months —
still concedes false-negative rates are unquantifiable without dedicated control evals
and red-teaming.)

## Where credible sources genuinely disagree

Carry these as open bets, not settled answers.

1. **Confidence scores as the gating signal.** Datadog gates human review on numeric
   confidence (below-threshold labels flagged for review); Google SRE has agents log
   confidence with each proposal; Dratsch's mitigations recommend displaying confidence.
   Ramp argues the opposite for model self-reports: "LLMs will eagerly give you a
   confidence of 70-80% with no indication that they will almost always give that same
   score" — so Ramp gates on predefined categorical outcomes (Approve / Reject / Needs
   review) that "force the model to bucket uncertainty into actionable states." The
   positions differ in target — pipeline-computed grades vs self-reports — but the
   contest is real. If you gate on confidence, make sure it is computed, not asked.
2. **Do explanations strengthen or weaken the human gate?** Ramp holds that how you
   communicate reasoning "can matter even more than the accuracy of the final decision";
   Google mandates chain-of-thought logging; Sierra surfaces monitor rationales. The HBS
   field experiment (228 evaluators, 3,002 screening decisions) is the counterweight:
   black-box AI recommendations improved decision quality by 4.3pp; adding narrative
   explanations improved it not at all — but raised compliance (+19.4pp), and precisely
   where compliance is dangerous: when the AI conflicted with the expert benchmark,
   narrative-condition evaluators complied 65.3% vs 54.7%, suppressing productive
   overrides. The authors call it "automation-by-persuasion." Green reports the same
   from the policy literature, and OpenAI adds that models "do not actually rely on
   their chains-of-thought" in some cases, so CoT transparency "may create a false sense
   of security." The reconciliation the sources support: explanations are observability
   for *developers* and audit material; as a per-decision persuasion surface for
   *approvers*, the experimental evidence says they weaken the gate.
3. **Are levels a promotion ladder?** Google SRE's Progressive Authorization explicitly
   climbs L0→L4 as trust accumulates; LangChain frames agent capability on an AV-style
   autonomy spectrum. Koopman argues the AV original forbids that reading — levels are
   design intent, "improved performance within a particular level's features does not
   equate to increasing the level," and higher is not safer — and Onnasch et al. sharpen
   it: harm concentrates at the assess→act boundary, so a ladder metaphor implying
   smooth incremental risk is wrong; one rung carries most of the danger. The synthesis
   the sources support: staged ladders work when each rung is an *evidence gate*
   (Google, Waymo, UnderDefense); they mislead when the level label itself is treated as
   the safety claim.
4. **Per-action human approval as the default safety bound.** OpenAI's governance paper
   calls proactive human authorization "a standard way to limit egregious failures" for
   consequential actions, and Sydney Runkle (LangChain) argues humans belong inside
   every loop, with live human review for sensitive actions like financial transactions
   and database operations. Green, Turan, Parasuraman & Manzey, and the HBS experiment
   jointly argue the mechanism fails at its job: reviewers can't reliably perform the
   check, disagree on what is risky (κ = 0.52), fatigue in ways training cannot fix, and
   are persuadable by the system they gate — Turan's inverted-U means adding checkpoints
   is not monotonically safety-positive. OpenAI itself concedes rubber-stamping as an
   open question. Meta stakes the middle: human approval remains preferred today, with
   oversight agents developed for where it is "disruptive or ineffective." The
   operational resolution visible across Google (route only anomalous requests to
   humans), Redwood (audit budget calibrated to capacity), and Penda (activate only when
   needed): keep the human gate, but **ration it** — spend approvals where risk scoring
   says they buy safety, and let hard automated gates carry the routine load. Runkle's
   claim that *some* checks need humans survives; "more human gates = safer" does not.
5. **Proxy oversight: are "the plan looks right" and "tests pass" acceptable gates?**
   Microsoft's 17-developer field study documents practitioners substituting plan
   verification for code review ("I just look at the plan... I don't care what it does
   in between") and treating passing tests as correctness guarantees — and endorses
   these as "not lazy shortcuts but necessary adaptations" of bounded rationality. The
   named antagonist is the maker≠checker pipeline rule: there is explicitly no "the
   maker's tests passed, trust them" path — trusting the maker's own grading is the
   exact failure mode the verification gate exists to prevent — and "tests pass" as a
   done-synonym is a named red flag. Parasuraman & Manzey's attentional-substitution
   findings are the mechanism behind exactly these proxies, so a proxy gate inherits
   the first-failure problem; the study itself concedes viability "depends on the
   quality of tests themselves." Partial reconciliation only: the study describes what
   bounded-capacity humans do; the rule prescribes what a verification gate may trust.
6. **May the agent merge its own work?** The same maker≠checker pipeline rule says no:
   the autonomous run terminates at open, risk-banded *draft* PRs — the agent never
   merges, never pushes to a protected branch; the human owns the merge. Ryan Lopopolo
   (OpenAI Codex) reports the opposite: agents squash-and-merge their own pull requests
   as the final step of his end-to-end autonomous loop — caveated that it depends on
   that repository's specific scaffolding and should not be assumed to generalize. The
   caveat narrows the merge-authority disagreement; it does not dissolve it.

## Warning signs your autonomy policy is failing

- Approval latency per item is collapsing toward seconds while approval rate approaches
  100% — the Cigna shape. Measure both; they are your rubber-stamp telemetry.
- Promotions are calendar-gated ("it's been a quarter in shadow mode") rather than
  metric-gated — the exact anti-pattern UnderDefense's gates exist to prevent.
- A promotion decision cites a pass rate with no confidence interval or sample size —
  at n=100, any win under ~15 points "is statistically a flip" (Anhaia).
- Scope changed (new tools, environment, user segment, model upgrade) without re-running
  the gate — Waymo re-determines readiness on every such change, and any such change
  invalidates Feng et al.'s certificates.
- Your only downgrade path is a human noticing and panicking — no risk-scored downgrade,
  no error-budget trip, no circuit breaker: "nothing was wired to fail" (Anhaia).
- You promoted past the assess→act boundary on the evidence bar you used for advisory
  features — Onnasch et al. say that rung carries the concentrated risk.
- Escalation volume is set by paranoia, not by reviewer capacity — Turan's model says
  you may be past the inverted-U's peak, and you are flooding-attack bait.
- Your oversight monitors have never been adversarially tested — the adaptive-attacks
  result says monitor-reliant protocols fail against protocol-aware injections.

## Decision summary

1. Define levels per scenario class, by the human's role (Feng et al.) or the automated
   functions (Google SRE) — a design decision with must-have controls per level, not a
   capability reading. Tier controls by criticality (Microsoft); never uniform.
2. Write the promotion policy before launch: shadow → parallel → supervised autonomy;
   metric-gated, never calendar-gated; repeated validation (5–15 runs per case,
   UnderDefense); statistically significant success against independently relabeled
   golden data (Google, Ramp); CIs sized to the delta you claim (Anhaia); simulation
   supplementing observation for rare failures (RAND, Waymo). Re-fire the gate on every
   scope change. Put the heaviest gate at the assess→act boundary.
3. Write the downgrade policy at the same time: per-request risk-scored downgrade to
   human approval (Google Actus), a safety error budget wired to graduated exhaustion
   actions (Microsoft agent-sre), one-strike demotion for adversarial evidence
   (Redwood), fail-safe degradation to *ask* — never to auto-allow (Claude Code) — plus
   a fleet-wide red button and standing human authority to restrict.
4. Design oversight assuming the human gate degrades: hard automated gates for the
   routine load, approvals rationed to reviewer capacity, oversight moved up the
   abstraction ladder only after alignment measurement, accountability engineered in,
   and the monitors themselves gated and adversarially tested.
5. Record which side of the open disagreements you're taking — confidence scores vs
   categorical routing, explanations for approvers, per-action approval, agent merge
   authority — and what evidence would flip you.

**Out of scope:** per-output verification and filtering of individual agent responses
(that is layering-output-guardrails), and structural containment — sandboxes, permission
scoping, blast-radius limits for a compromised agent (that is
containing-agent-blast-radius). This skill owns the policy for *how much unsupervised
action the agent earns, and when it loses it*.
