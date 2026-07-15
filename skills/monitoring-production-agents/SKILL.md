---
name: monitoring-production-agents
description: >-
  Use when the user asks how to watch an AI agent that is already live on real
  traffic — "what should we monitor day to day?", "how do I run evals on live
  traffic?", "what online-eval sampling rate?", "how do I turn user feedback into a
  quality signal?", "how do I alert on quality regressions or drift?", or "users
  say the agent feels worse — how would we even know?" Walks the continuous
  monitoring loop: the metric spine, customer+business root signals, cheap signals
  vs LLM-judge scoring, online-eval coverage (everything vs sampled vs
  error-analysis-first), same graders offline and online, and drift/deviation alert
  design — with shipped sampling rates, judge costs, and threshold mechanics.
  Monitoring only: not for offline eval gates, CI suites, or experiment/A-B layers
  (that is closing-the-improvement-loop), and not for diagnosing which change
  caused a regression once an alert fires (that is
  bisecting-production-degradation). Stage Hint: implement-time — apply once an
  agent is serving real traffic.
---

# Monitoring Production Agents

The decision: **what runs continuously against live traffic — which signals, at what
coverage, with what alert mechanics** — so a quality regression, cost blowout, or drifting
behavior surfaces before users do it for you.

Why this is not optional plumbing: LangChain's explainer states the premise — with normal
software the code is the source of truth; with agents **the traces are the source of
truth**, because "you don't know what your agent will do until your users use it."
Anthropic's multi-agent research-system post adds the production reality: agents are
non-deterministic between runs even on identical prompts, so tracing is the only way to
diagnose why an agent failed. And the adoption data shows where teams actually stall:
LangChain's State of Agent Engineering survey (n=1,340) found **89% of organizations have
some observability but only 37.3% run online evaluations** — collecting traces far outruns
acting on them. Meanwhile *Measuring Agents in Production* (ICML 2026, 86 deployed agents)
found **74.2% of deployed agents rely primarily on human-in-the-loop evaluation** — the
human is still the primary monitor. This skill is the procedure for building the automated
loop most teams haven't.

Anthropic's Swiss Cheese Model frames where this sits: no single evaluation layer catches
every issue, so the effective teams combine automated evals for fast iteration,
**production monitoring for ground truth**, and periodic human review for calibration.
This skill owns the middle layer.

## Step 1 — Lay the metric spine: one customer signal, one business signal, per trace

The platforms have converged on a near-identical base metric set — **errors, latency,
cost, tokens, and eval/feedback scores** — aggregated over 5–30-minute windows and routed
to Slack/PagerDuty/webhooks. Start there; it is table stakes, not the decision.

The decision is what sits at the **root span**. The best-documented production practice is
Intercom's Fin (via the Honeycomb case study): the root span of every trace is a
*customer-centric* signal — time from user message to first token rendered in the
messenger — with **cost per interaction attached to every trace in real time** and
correlated with cost per resolution (their billing model). Engineer Kesha Mykhailov's
design principle: "combine a customer-centric signal with a business-centric one...
updated real-time and connected to highly-detailed, low-level tracing telemetry."
Results: a 60% median time-to-first-token reduction, and event-based SLOs (interactions
faster than baseline) adopted specifically to stop LLM-provider outages from flooding
alerts. The cautionary detail: Intercom's *finance team* spotted LLM waste in quarterly
review before engineering had any visibility — if cost isn't on the trace, someone else
finds it first.

Test for your system: can you name (a) the one metric a user would recognize as "the agent
was good/fast," and (b) the one metric your P&L recognizes? If either is missing from the
root span, fix that before adding any judge.

## Step 2 — Make user feedback a first-class signal, not a support-ticket afterthought

Three kinds of user-derived signal, cheapest first:

1. **Implicit behavioral signals.** Raindrop's AI Engineer workshop taxonomy: explicit
   signals (tool error rate, latency, user regenerations, cost — alert on spikes) and
   implicit ones detected by regex and small trained binary classifiers (refusal, task
   failure, user frustration, NSFW, jailbreak). Their evidence that cheap works: Claude
   Code's leaked source contained a `userPromptKeywords.ts` regex ("WTF", "this sucks"…)
   flipping an `isNegative` boolean — a per-release frustration-rate metric from a regex.
   Their threshold for when signals become necessary: "as soon as you have a few hundred
   events and can no longer read all of them."
2. **Conversation-shape metrics.** Uber (per Arize Observe conference notes — secondhand
   but well-attributed) watches **average turns per session** as an online failure signal:
   it jumped from ~4 to 15–20 when their agent broke. For customer-facing agents, Rasa's
   contact-center formulas distinguish **deflection** (didn't hand off) from
   **containment** (customer didn't need more help within 24–48h) — "an agent can deflect
   while failing the user"; **high deflection + low CSAT means you're blocking access to
   help**, not helping. Benchmark bands per Rasa: 70–80% deflection, CSAT 65–85% for AI
   agents. Lyft deliberately monitors a *strict* end-to-end resolution rate — solving the
   issue, not blocking the user from support — at 35%, up from 10% since 2024, alongside
   65% deflection.
3. **An explicit feedback channel with a closed loop.** Boris Cherny (creator of Claude
   Code) reports the team's biggest quality signal is real internal usage fed through a
   single Slack feedback channel whose loop is closed with dedicated bug-fixing blocks.
   (Note: Cherny holds this dogfood channel as the team's *primary* evaluation — a flagged
   contradiction with Anthropic's own eval guidance, which says teams without evals end up
   flying blind; that fight is about offline eval-building and belongs to
   closing-the-improvement-loop.)
   Cisco's production version: every thumbs-down or errored trace enters a triage queue —
   their stated law being "observability is your new bottleneck."

Warning sign: if your only user-feedback instrument is a thumbs-up/down button nobody
clicks, you have signal #3 without #1 and #2 — and the Rasa anti-gaming check (deflection
vs CSAT) is unavailable to you.

## Step 3 — Decide what the online monitor runs on: cheap signals vs LLM judges

This is a genuine, unresolved disagreement between production teams. Carry both positions:

- **Signals camp (Raindrop):** golden-dataset evals "aren't enough" for agents — the input
  space is combinatorial (tools × memory × recursive sub-agents) — a contested position
  (Lyft and Databricks, both production teams, treat the offline gate as non-negotiable;
  that fight belongs to closing-the-improvement-loop) — and production
  monitoring should run on cheap explicit/implicit signals, not LLM-judge 1–10 scoring.
  Their cost argument: running an LLM judge on every output "would basically double your
  AI spend." Their extension: a self-diagnostics tool — one "report to your creator" tool
  plus one system-prompt line — gets the agent to confess tool failures and unsafe
  workarounds, productizing OpenAI's confessions research (Dec 2025), which trains models
  to emit post-answer confessions whose reward is decoupled from task reward.
- **Judge camp (Sierra, Decagon):** Sierra runs LLM-judge Monitors over **every**
  production conversation — and answers the "who monitors the monitors" problem by
  validating each monitor before deployment against hand-labeled examples, with multiple
  models scored for agreement and reasoning surfaced per flag. Decagon's Watchtower claims
  "every single conversation in real time" versus traditional contact-center QA's 2–5%
  sampling — but publishes zero methodology, while Decagon's own engineering post shows
  judges validated on human-audited *subsets*.

Before picking the signals side purely on cost, note that the sources document ways to run
judge-style monitoring well below LLM-judge prices (Arize's eval-economics material):
**encoder-only (BERT-class) evaluators are ~10× cheaper and 1–2 orders of magnitude
faster** than LLM judges, and **conditional evals** skip downstream scoring entirely when
the control-flow decision was already wrong. Duolingo's ~20 evals per trace is the
existence proof that judge spend is managed as a first-class cost line, not avoided.

One hard empirical limit constrains the judge camp regardless: **whole-trajectory judging
does not work yet**. The TRAIL benchmark found the best model (Gemini-2.5-Pro) localizes
errors in raw OpenTelemetry traces at only 18.3% joint accuracy on GAIA and 5% on
SWE-bench traces, with trace length the binding constraint. Production judges score
*single outputs/observations*, not trajectories — design your monitor accordingly.

## Step 4 — Pick a coverage regime

Three live positions, none reconciled in any published source:

1. **Evaluate everything** — Sierra and Decagon, above. Fit: per-conversation compliance
   or safety flagging where a missed conversation is itself a liability.
2. **Sample** — the platform default. Langfuse ships sampling percentage as first-class
   config (docs example: 5%) with judge cost at **$0.01–0.10 per assessment**; LangSmith
   runs online evaluators as automation rules with a sampling rate (docs example: 0.1 =
   10%) plus **weekly spend caps that auto-pause evaluators** — and a pricing gotcha:
   online-evaluated traces auto-upgrade to extended retention. The statistical case for
   sampling: the "Who Drifted?" paper's anchor-set monitor detects regressions at ~0.64×
   the cost of judging every item. TrueFoundry's published split: 2% baseline sampling
   plus ~20% on risky routes.
3. **Error analysis first** — Hamel Husain and Shreya Shankar's evals FAQ endorses sampled
   async online judging but grounds everything in manual trace review: 100+ traces per
   review cycle, stopping at saturation (~20 traces with no new failure category), judges
   treated as validated instruments with ongoing weekly maintenance — and calls generic
   prefab metrics "an illusion of confidence."

A working reconciliation (a reading of the positions, not something any of these sources
publishes): full coverage serves per-conversation *flagging*, sampling serves aggregate
*regression detection*, error analysis serves *discovery* of failure modes you haven't
named yet. A team needing all three runs all three; most teams need at least the last two.

Honesty note on sampling rates: the quoted numbers (5%, 10%, 2%+20%) are platform docs
examples and vendor convention — **no platform publishes the power math mapping an online
sampling rate to a minimum detectable regression**. Don't treat 10% as derived; treat it
as a starting point you revisit against your traffic volume.

**The human gate is not optional at current reliability.** *Measuring Agents in
Production* found 51.6% of deployed agents use LLM-as-judge online, and **every one pairs
it with human verification** — the documented gate: judge scores above a confidence
threshold auto-accept; below-threshold routes to experts; plus a fixed percentage (e.g.
5%) human sampling even at high confidence.

## Step 5 — One grader, two surfaces

The architectural convention that keeps offline and online views comparable comes from
Braintrust's failure-to-regression-test writeup: the **same scorer artifact runs in CI
(on 100% of curated regression cases) and online (on sampled live traffic)** — one
artifact, two surfaces. The consequence (this skill's inference, not stated by the
source): if the offline suite and the production monitor use different graders, a
divergence between them is uninterpretable — you can't tell whether the product regressed
or the graders disagree.

Cursor's CursorBench post states the division of labor this enables: offline suites
measure *capability*; online evals catch *regressions offline suites can't predict*. The
implication (again a derivation, not stated by either source): the online monitor is not a
second eval suite — it is the regression-detection surface of the same instrument.

Two consequences for the monitor design:

- **Ship the judge's validation with it.** Shopify Flow's judge is the strongest published
  calibration anchor: validated against *both* human annotations *and* a production
  business metric (activation rate) — the pattern that turns a judge from a proxy into a
  measured instrument. A judge that has never been checked against a business outcome is
  scoring something, but you don't know what.
- **Monitor the judge itself.** The "Who Drifted?" paper names the structural problem:
  your judge is a model behind an API, so **every drift alarm is ambiguous between the
  product drifting and the judge drifting**. Its fix: a frozen, human-labeled anchor set
  re-scored on interleave — "a one-way mirror: it sees judge drift, and nothing else" —
  which detected a silent Gemini version bump in 60/60 runs. If your online scores move
  and you have no anchor set, you cannot attribute the move. (How to build and calibrate
  the judge in the first place is a separate decision — see
  choosing-and-calibrating-graders.)

## Step 6 — Alert design: what ships, and where it is statistically weak

**What ships (mid-2026):** static thresholds over short windows. The archetype is
LangSmith alerts: five metric types (run count, cost, errors, **feedback score per key** —
this is how online-eval scores become alertable, latency), 5- or 15-minute aggregation
windows, threshold preview against history, routing to Slack/PagerDuty/webhooks. Arize AX
adds automatic baselines from historical data with tunable sensitivity and typed webhook
lifecycle events (`monitor.triggered/cleared/no_data`). Helicone ships a min-requests
floor as an explicit anti-flapping control. Wire eval scores and feedback scores in as
alertable time series — quality becomes just another metric with a threshold.

**Where it is weak — a live tension between shipped practice and published statistics.**
Three sources say raw thresholds are statistically unsound, and no platform has responded:

- Braintrust's own monitoring guide warns raw thresholds "create frequent false alarms
  from short-lived spikes" and prescribes SLO burn rates instead.
- TrueFoundry is the only vendor source requiring both magnitude *and* statistical
  significance before a quality alert fires, with uncertainty bands for low-volume slices.
- The "Who Drifted?" paper shows the de-facto rolling z-test **false-alarms on 75% of
  drift-free streams** and replaces it with anytime-valid e-process monitoring — which
  exists in one paper and, as of the sources here, has been adopted by no platform.

Practical consequence: if you take platform threshold alerts at defaults, budget for false
alarms; burn-rate framing and minimum-volume floors are the two shipped mitigations.

**Hard-failure alerting is not anomaly detection.** No observability platform ships
behavioral loop detection — AgentOps, the platform most associated with the pitch, still
lists "infinite loops and recursive thought detection" as unshipped roadmap. What exists
instead: framework loop bounds (OpenAI Agents SDK raises `MaxTurnsExceeded` at a default
of 10 turns; LangGraph's `recursion_limit` default was loosened 25 → 1000 in v1.0.6 as
long-horizon agents normalized; the Claude Agent SDK ships `max_budget_usd` alongside
`max_turns`, both defaulting to *no limit* — its docs call setting a budget "a good
default for production agents") and gateway budget alerts (LiteLLM: threshold events at
85%/95%, hard stop on breach, and `llm_requests_hanging` at 300s — the off-the-shelf
stuck-agent detector). Your "agent is looping" alert today is a duration/token/cost
threshold, not a behavior detector — set those thresholds deliberately. And know which
layer actually hard-stops spend, because the split is stark: Anthropic enforces hard tier
spend caps ($500 / $1,000 / $200,000 — API usage pauses until the next month), OpenAI's
budget is notification-only (per user reports on OpenAI's forum — no first-party doc), and
Cloudflare AI Gateway returns 429 or falls back to a cheaper model on budget exhaustion.
The hard stop may not live in your monitoring layer at all. (Choosing the bounds
themselves is blast-radius design, a different decision.)

**Safety and security incidents are the fourth alert dimension — the thinnest, but not
optional.** Alongside quality/drift, cost/latency SLOs, and hard failures, the sources
treat safety alerting as part of the same day-to-day monitor. What ships: Datadog flags
prompt-injection attempts in traces (attack signatures as saved log queries plus a checker
LLM matching semantic similarity to known jailbreaks, alerts attached to both — the most
operational recipe found), and NeMo Guardrails emits OTel metric families (`guardrails.*`
blocked/error/latency) so **guardrail trip rates ride ordinary SLO dashboards** as
alertable series. OWASP's Securing Agentic Applications Guide §3.3 is the closest thing to
a standard: log all tool calls/parameters/results, flag unusual frequency and suspicious
parameter values, memory anomaly detection, SIEM integration. The calibration warning
before you alert on any of it: Unit 42 measured **benign-block rates of 0.1% / 0.6% /
13.1%** across three major platforms at strictest settings — a false-positive storm at
scale — and concludes calibration plus continuous monitoring are required, without
providing the playbook (no first-party runbook for guardrail-metric operations exists).
Wire the trip rates in here; the guardrails themselves, and defending against injection,
are agent-security territory, not this skill's.

## Monitoring fleets nobody watches live

For background/autonomous agents, the published reference is OpenAI's internal
coding-agent monitor: a GPT-5.4-Thinking monitor at max reasoning effort reviews **every**
internal coding-agent trajectory within 30 minutes of completion (tens of millions over
five months), escalated ~1,000 moderate-severity alerts to human review, and "consistently
outperformed employee escalations." The acknowledged limit is Sierra's "who monitors the
monitors" problem in the large: OpenAI concedes it cannot quantify the monitor's
false-negative rate on open-ended traffic.

The base rates argue for keeping humans in the loop meanwhile: across 20,574 real
coding-agent sessions (arXiv misalignment study), **91.5% of visible issue resolutions
required explicit developer pushback** — the human is the de facto anomaly detector — with
constraint violations (38.3%) and false success claims (22.6%) the dominant failure modes.

## The fleet-metric disagreement: merge rate vs missed bugs

If your production agents are coding agents, the top-line monitor metric is contested
first-party on both sides:

- **Cognition** headlines **PR merge rate** as the fleet quality metric: 67% of Devin PRs
  merged, versus 34% a year earlier.
- **DoorDash** argues acceptance/merge telemetry "only ever populates two of the four
  cells" of the confusion matrix — it cannot see missed bugs — and built DashBench (105
  adjudicated cases; severity-weighted recall 53.6% vs a 30.7% baseline, at $3.91/PR),
  validating trust via disagreement audits between human feedback, production behavior,
  and agent judges.

Do not smooth this: merge rate is cheap and trend-legible but structurally blind to false
negatives; adjudicated-case recall sees them but costs per-PR judging and a labeled set.
If you monitor only merge/acceptance rate, write down that you are blind to missed bugs
and decide that on purpose.

## Failure modes and warning signs

- **Traces without action.** You're in the 89%-observability / 37%-online-evals gap
  (LangChain survey): dashboards exist, but no score is alertable and no human reviews
  traces on a cadence. The monitor exists; the loop doesn't.
- **High deflection celebrated while CSAT sinks** — Rasa's anti-gaming case: the agent is
  blocking access to help, and your headline metric rewards it.
- **Judge-on-everything sticker shock** — spend doubling (Raindrop's number) because
  judges run on 100% of traffic for a job that sampling plus an anchor set covers at a
  fraction of cost.
- **Uninterpretable drift alarms** — scores moved, but with no frozen anchor set you
  can't say whether the product or the judge drifted ("Who Drifted?").
- **Alert fatigue by design** — raw thresholds on spiky low-volume metrics; Braintrust's
  false-alarm warning realized. Mitigate with burn rates and min-volume floors.
- **Prefab-metric comfort** — a generic "helpfulness: 4.2/5" dashboard nobody validated;
  Husain and Shankar's "illusion of confidence."
- **"Feels worse" with no instrument** — Anthropic's flying-blind breaking point: users
  report degradation and the team can only guess-and-check, because nothing in production
  measures quality continuously.

## Decision summary

1. Put one customer-centric signal and one business-centric signal on the root span of
   every trace, with real-time cost attached (Intercom Fin pattern). Base metrics —
   errors, latency, cost, tokens, scores — ride the standard 5–30-minute windows.
2. Instrument user feedback three ways: implicit signals (regex/classifiers on
   frustration, regeneration, refusal), conversation-shape metrics (turns per session;
   deflection *and* containment *and* CSAT), and one explicit feedback channel with a
   closed loop.
3. Choose the monitor substrate deliberately: cheap signals (Raindrop position) vs LLM
   judges on single outputs (Sierra/Decagon position) — record which side you took and
   why. Judges cannot score whole trajectories today (TRAIL).
4. Pick coverage per job: full coverage for compliance flagging, sampling (start ~5–10%,
   knowing it's convention not power math) for regression detection, periodic 100+-trace
   error analysis for discovery. Gate judge verdicts with human verification
   (confidence-threshold routing + fixed-percentage human sampling).
5. Run the same grader offline and online — one artifact, two surfaces — validate it
   against a business metric where possible, and freeze an anchor set so judge drift is
   distinguishable from product drift.
6. Make quality scores alertable time series; prefer burn rates and min-volume floors
   over raw thresholds; accept that "looping agent" alerts are cost/duration thresholds,
   not behavior detection — nothing better has shipped. Wire guardrail trip rates in as a
   fourth alert dimension, calibrated against the Unit 42 false-positive-storm warning.
7. Record your side of the open disagreements: signals vs judges, coverage regime, and
   (for coding fleets) merge rate vs adjudicated recall.

## Out of scope

Adjacent decisions this skill deliberately does not own: the offline eval gate, CI
suites, and experiment/A-B layers that act on what monitoring finds
(closing-the-improvement-loop); and root-causing which change produced a degradation once
an alert has fired (bisecting-production-degradation). Grader selection and calibration
mechanics are also their own decision (choosing-and-calibrating-graders).
