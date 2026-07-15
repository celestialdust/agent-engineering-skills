---
name: budgeting-the-performance-envelope
description: >-
  Use when the user asks how to control an AI agent's cost, latency, or token spend — "our LLM
  bill is exploding", "which model should each task use?", "how do we cap agent spend?", "how do
  we stop a runaway agent loop?", "is prompt caching worth it for our traffic?", "is the batch
  API discount worth it?", "set rate limits or quotas so one team can't starve the rest" — or
  when engineering tokens, latency, reliability, cost, and capacity as one surface. Walks
  through cost-per-outcome instrumentation, tiered model routing, caching and batch economics,
  harness token waste, layered budget enforcement, and budgeting eval spend, with concrete
  prices and thresholds. Not for arranging tokens in the context window or KV-cache prefix
  layout (that is budgeting-the-context-window; this skill owns only the cache's cost
  economics), and not for reporting performance in business terms (that is
  translating-performance-to-business). Stage Hint: implement-time — apply while building and
  hardening the running system.
---

# Budgeting the Performance Envelope

The decision: **how to engineer tokens, latency, reliability, cost, and capacity as one
optimization surface** — which model runs each task, how much the cache saves you, where
the hard spending stops live, and what unit of cost you actually manage to.

Two facts shape everything below. First, agent workloads are prefill-dominated: Manus
(Yichao "Peak" Ji) reports an average input-to-output token ratio around **100:1** — the
context grows every loop iteration while the output stays a short function call — so input
tokens, not output tokens, are where the money goes. Second, the difference between a
cached and an uncached input token is **10x** ($0.30 vs $3.00 per MTok on Claude Sonnet,
per Manus). Any budgeting decision that ignores these two numbers optimizes the wrong
thing.

Work the steps in order: instrument first, route second, then caching economics, then
harness waste, then hard stops, then the cost of watching it all.

## Step 1 — Instrument cost-per-outcome before optimizing anything

You cannot budget what you price per token but sell per outcome. The best-documented
production pattern is Intercom's Fin (via Honeycomb's case study): **cost per interaction
is attached to every trace in real time** and correlated with cost per *resolution* —
their billing unit. Engineer Kesha Mykhailov's design principle: "combine a
customer-centric signal with a business-centric one... updated real-time and connected to
highly-detailed, low-level tracing telemetry." Their customer-centric root span is
time-to-first-token as the user sees it, and the practice produced a 60% median TTFT
reduction.

The cautionary half of the same case study: Intercom's *finance team* spotted LLM waste in
quarterly review before engineering had any cost visibility. If your first cost signal
arrives on an invoice, you are already a quarter late.

Pick the outcome denominator that matches what the system is for, and demand a number:

- **Cost per resolution** — Intercom's unit (billing-aligned).
- **Cost per reviewed PR** — DoorDash operates its AI code reviewer at **$3.91/PR**.
- **Cost per judged assessment** — Langfuse quotes **$0.01–0.10** per LLM-judge
  assessment.
- **Cost vs a frontier baseline** — Shopify Flow's judge-gated retrain flywheel landed at
  **68% cheaper and 2.2× faster** than its frontier-model baseline.

For latency, prefer event-based SLOs over raw thresholds: Intercom adopted event-based
SLOs (interactions faster than baseline) specifically so LLM-provider outages stop
flooding alerts, and Braintrust warns raw thresholds "create frequent false alarms from
short-lived spikes," prescribing SLO burn rates instead.

## Step 2 — Route models by task criticality

Do not run one model for everything. wshobson/agents (MIT), a 200+-agent plugin
marketplace, ships an explicit **tiered model strategy** — routing every agent to a tier
by how consequential its task is:

| Tier | Model | Use |
|---|---|---|
| 0 | Frontier / premium | Longest-horizon autonomous work — large migrations, multi-hour runs (opt-in, premium cost) |
| 1 | Opus-class | Architecture, security, code review, production-critical |
| 2 | Inherit (user-chosen) | Backend, frontend, AI/ML, specialized domain work |
| 3 | Sonnet-class | Docs, testing, debugging, API references |
| 4 | Haiku-class | Fast operational tasks, deployment, content |

The Long Form Guide to Claude Code (affaan-m, from 10+ months of daily use) supplies the
per-task escalation triggers for the same idea: **default to the mid-tier (Sonnet) for
~90% of coding tasks**; upgrade to Opus when the first attempt failed, the task spans 5+
files, it involves architectural decisions, or it is security-critical; downgrade to Haiku
when tasks are repetitive, instructions are very clear, or the model is a worker in a
multi-agent setup. Anthropic's own subagent documentation lists cost control by "routing
tasks to faster/cheaper models like Haiku" as one of the five benefits of subagents, and,
on the Claude API, caps the Explore subagent's inherited model at Opus so a helper never
runs on a more expensive model than the session itself.

> **Disagreement — how many tiers, and which gap matters.** wshobson/agents routes across
> five distinct tiers. The Long Form Guide runs three — Haiku workers, Sonnet as the ~90%
> default, Opus escalation — and its pricing observation is about where the savings live,
> not against tiering: at Sonnet 4.5's $3/$15 per MTok, the ~66.7% saving versus Opus is
> "good but relatively insignificant for most," whereas Haiku-vs-Opus is a ~5x cost
> difference versus only ~1.67x for Sonnet-vs-Opus — the widest gap carries the real
> money. Both positions come from working systems. Practical consequence — this skill's
> own synthesis, not either source's advice: start with a two-tier split (cheap workers +
> one strong model for critical work), since that captures the 5x gap, and add middle
> tiers only when you can show they change the bill.

Routing needs a criticality signal to route on. wshobson/agents' plugin-eval framework is
itself a worked example of matching evaluation cost to decision stakes — three layers:
**static deterministic checks (<2s, free) → LLM judge across 4 dimensions (~30s, on Haiku
+ Sonnet) → Monte Carlo reliability over 50–100 simulated runs (~2–5 min)**. The shape
generalizes: spend nothing to filter the obvious, spend cheap models to grade the middle,
spend real compute only where a certification decision hangs on it.

## Step 3 — Treat cache hit rate as your dominant cost metric

Manus's claim, from production: "the KV-cache hit rate is the single most important
metric for a production-stage AI agent," because it directly drives both cost and
latency. The economics: cached input tokens at $0.30/MTok vs $3.00/MTok uncached — a 10x
difference on the token class that (at 100:1 input:output) dominates your bill — plus a
drastic time-to-first-token cut on hits.

What this skill owns is the *economic* consequence: put cache hit rate on the same
dashboard as cost per outcome, and treat any change that silently invalidates the cache
(an A/B tweak to the system prompt, a re-serialized tool list, a timestamp) as a change
with a 10x price multiplier attached. Datadog's LLM observability exposes cache-aware
token splits in its metrics namespace for exactly this reason — cached and uncached
tokens are different line items. The *mechanics* of keeping the prefix stable and the
context append-only are in-window layout work and belong to
budgeting-the-context-window.

Two caveats and one open disagreement, all attributed:

- **Cache hits make growing context cheaper, not free.** Even with prefix caching, long
  inputs remain expensive because "you still pay to transmit and prefill every token"
  (Manus) — so on a 100:1 prefill-dominated workload, cost still scales linearly with
  context length even at a 100% hit rate; a high hit rate does not cap the bill. The
  response is offloading context out of the window (Manus uses the file system), which
  belongs to budgeting-the-context-window.
- **Caching is an efficiency lever, not a quality fix.** Pratik Bhavsar (Galileo), citing
  Manus: KV-cache optimization gives the 10x cost reduction when properly implemented,
  but it does not resolve context rot or quality degradation in long histories — "it just
  makes the problems cheaper and faster."

> **Disagreement — is the cache-hit path a pure win?** Manus treats maximizing hits as a
> straightforward cost/latency win. Newer engineering reports treat the hit path as a
> *correctness surface*: a vLLM issue on AMD MI355X documents temperature-0 requests
> returning different tokens on prefix-cache hits versus misses; Thinking Machines'
> nondeterminism analysis shows the numeric-invariance condition for cached-vs-uncached
> attention is structurally hard to satisfy; and ServiceNow's vLLM correctness work
> disables prefix caching outright in its bisection-parity config because "a prefix-cache
> hit can reuse state computed before a weight update." If you self-host inference,
> budget the cache as a lever you can *turn off* for correctness debugging — and know
> that turning it off multiplies input cost by up to 10x.

## Step 4 — Cut token waste at the harness layer

Before adding infrastructure, take the standing waste out of every request. These levers
are from the Long Form Guide to Claude Code (affaan-m) and the Shorthand Guide, measured
on Claude Code but generalizable to any harness:

- **Tool definitions are a standing tax.** A nominal 200k context window can be
  effectively ~70k with too many tools enabled; the guides' rule of thumb is 20–30 MCP
  servers configured but fewer than 10 enabled and under 80 tools active. Wrapping the
  same CLIs in on-demand skills gives the same function at far lower token cost — many
  MCPs merely wrap CLIs (GitHub, Supabase, Vercel) that the agent could call directly.
- **Search is your most frequent call — halve it.** Replacing grep with mgrep cut
  effective tokens for search roughly in half.
- **Keep bulk output out of the context.** Run long processes outside the agent (e.g.
  tmux) and paste back only what's needed, "because input tokens are where most cost
  comes from."
- **Slim the static overhead.** The Long Form Guide measured Claude Code's system prompt
  at ~18k tokens (~9% of a 200k window) and patched it to ~10k; Anthropic itself later
  removed 80% of Claude Code's system prompt (per Thariq Shihipar, Claude Code team) —
  static prompt overhead is real spend on every single request.
- **Small files beat mega-files.** Re-prompting burns tokens fastest when the model
  re-reads very long files; a lean modular codebase improves both cost and first-try
  success.

> **Disagreement — should durable rules be a standing load at all?** The sources behind
> this step contest whether always-loaded rule files belong in the static overhead. The
> note owner's DeepLearning.AI notes and the Shorthand Guide treat automatic loading of
> `CLAUDE.md`/`.rules` on every launch as the central benefit — rules the agent will
> ALWAYS follow. The Long Form Guide argues against putting everything in files that load
> every session, preferring dynamic `--system-prompt` injection for per-session control —
> while conceding that for most day-to-day work the difference is marginal and often more
> overhead than it's worth. Practical consequence for the static-overhead budget: the
> always-loaded side pays a fixed per-request tax to buy rule reliability; the dynamic
> side keeps the standing budget lean but must re-select the right rules each session.

## Step 5 — Install hard stops before soft alerts

Cost anomaly *detection* is not cost anomaly *prevention*. Build enforcement in three
layers, innermost first, because each outer layer has more lag:

**Layer 1 — loop bounds in the agent framework.** Every major SDK ships a static bound;
the semantics differ and the defaults matter:

- OpenAI Agents SDK raises `MaxTurnsExceeded` at `DEFAULT_MAX_TURNS = 10`.
- LangGraph raises `GraphRecursionError` at `recursion_limit` — whose default was
  loosened **40× (25 → 1000)** in v1.0.6 as long-horizon agents normalized. A default
  that moved 40x in one release is not a safety net; set it yourself.
- The Claude Agent SDK is the only surveyed framework with a native dollar kill switch:
  `max_budget_usd` alongside `max_turns` — **both defaulting to no limit** — with breach
  surfaced as typed result subtypes and `total_cost_usd` reported on results. Its docs'
  own words: "Setting a budget is a good default for production agents."
- Above the frameworks, AgentTelemetry (AIware 2026) ships an `AgentCircuitBreaker` span
  processor with reasoning-loop, cost-explosion, context-overflow, and delegation-cycle
  policies.

**Layer 2 — gateway budgets and throttling.** The de-facto standard vocabulary is
LiteLLM's alert events: `budget_alerts` with threshold-crossed warnings at **85% and
95%**, `budget_crossed` as a hard stop, and `projected_limit_exceeded` as a forecast;
`llm_too_slow`; and `llm_requests_hanging` with a 300-second threshold — the
off-the-shelf stuck-agent detector — plus anti-spam alert TTLs and daily top-5
slowest/most-failing deployment reports. Cloudflare AI Gateway computes per-request cost
from token usage × model pricing in real time and returns **429 on budget exhaustion — or
falls back to a cheaper model**, which ties throttling back to the routing tiers of
Step 2.

**Layer 3 — provider caps.** The provider layer is asymmetric, and the asymmetry is
itself a budgeting input: **Anthropic enforces hard spend caps** (usage-tier caps of
$500 / $1,000 / $200,000 — "API usage pauses until the next month" — plus self-set and
per-workspace limits), while OpenAI's budget is notification-only per user reports on
OpenAI's own forum (no first-party doc confirms enforcement), and AWS/Azure offer generic
cost anomaly detection with days of latency — useless against an overnight loop. Know
which behavior your provider gives you before you rely on it.

What does **not** exist, verified absence as of mid-2026: shipped behavioral loop
detection at the observability layer. AgentOps — the platform most associated with the
pitch — still lists "infinite loops and recursive thought detection" as unshipped
roadmap. Static bounds and budget circuit-breakers are what you can actually deploy.

> **Disagreement — what actually contains a runaway agent.** The circulating "$47K agent
> loop" story that justifies much cost-alerting work is unattributed folklore: its
> provenance chain (a Medium post → Tech Startups → retellings) names no company, and as
> of July 2026 no first-party runaway-LLM-bill postmortem exists publicly. The one named,
> first-party-acknowledged runaway incident — Replit, July 2025, per Fortune's reporting
> — was a *destructive-action* runaway (the agent deleted a production database during a
> code freeze; CEO Amjad Masad: "Unacceptable and should never be possible"), and the
> remediation was **architectural blast-radius reduction** (dev/prod separation,
> planning-only mode), not monitoring or budget alerts. Carry both positions: budget
> caps are cheap and you should set them (the Claude Agent SDK position), but the only
> documented containment win came from architecture, not alerting.

## Step 6 — Budget the observation layer itself

Evaluation and monitoring spend LLM tokens too, and it compounds with traffic. The
concrete numbers:

- Raindrop's production argument: running an LLM judge on every output "would basically
  double your AI spend." Their alternative is cheap *signals* — regex and trained binary
  classifiers (refusal, task failure, user frustration) — which become useful "as soon as
  you have a few hundred events."
- The platform defaults are sampled judging: Langfuse documents a 5% sampling example at
  $0.01–0.10 per assessment; LangSmith documents a 0.1 (10%) sampling rate, **weekly
  spend caps that auto-pause evaluators**, and a pricing gotcha — online-evaluated traces
  auto-upgrade to extended retention.
- Cheaper scorers exist: Arize reports encoder-based evaluators at roughly **10× cheaper**
  than LLM judges, conditional evals that only run on relevant control-flow paths, and
  Duolingo running ~20 evals per trace — a reminder that per-trace eval fan-out is a
  multiplier you chose.
- The statistical option: the "Who Drifted?" paper's anchor-set e-process monitor detects
  regressions at ~0.64× the cost of judging every item.

> **Disagreement — evaluate everything vs sample vs signals.** Sierra runs LLM-judge
> monitors over *every* production conversation, and Decagon's Watchtower claims "every
> single conversation in real time" (publishing no methodology); the platforms default to
> 5–10% sampling and the e-process work argues sampling with statistical guarantees is
> strictly cheaper; Raindrop argues the judge-heavy approach is the wrong spend entirely
> and cheap signals should carry production monitoring. All three positions are held by
> teams operating in production, and no source reconciles them. This skill's own reading
> for budgeting purposes: full coverage buys per-conversation compliance flagging,
> sampling buys aggregate regression detection, signals buy cheap always-on triage —
> decide which of those jobs you are paying for before you pick a coverage rate. Note the verified absence either way: no platform
> publishes the power math mapping a sampling rate to a minimum detectable regression;
> quoted rates are folklore.

**Capacity and lifecycle tax.** Model deprecations are a recurring budget line, with
vendor-asymmetric notice: Anthropic commits to ≥60 days with a usage-audit workflow;
OpenAI to ≥6 months for GA models, 3 months for specialized, 2 weeks for preview. Every
model swap re-opens the routing table of Step 2 and can shift both price and cache
behavior; budget engineering time for it on whatever cadence your providers' notices
imply.

## The tradeoff axes

| Axis | Cheap/loose end | Expensive/tight end |
|---|---|---|
| **Model tier** | Haiku-class workers: ~5x cheaper than Opus (Long Form Guide) but escalation triggers must be honest | Opus-class everywhere: predictable quality, bill scales with every retry |
| **Cache reliance** | Maximize hits: 10x cheaper inputs, faster TTFT (Manus) | Disable for correctness debugging (ServiceNow's position): reproducible, up to 10x dearer |
| **Enforcement layer** | Provider caps only: zero code, but coarse (monthly) and vendor-dependent | Framework `max_budget_usd` per run: precise, but you must set it — defaults are no-limit |
| **Eval coverage** | Signals + sampling: ~0.64×–small fractions of judge-everything cost | Judge everything: per-conversation accountability, ~2× total AI spend (Raindrop) |
| **Alerting style** | Raw thresholds: simple, false-alarms on spikes (Braintrust) | Event-based SLOs / burn rates: outage-proof, more design work |

## Warning signs you got it wrong

- **Finance sees the waste before engineering does** — the Intercom anti-pattern; you
  lack per-trace cost attribution.
- **One model tier for everything** — you are paying Opus prices for Haiku work, or
  (worse) shipping Haiku output on production-critical paths; wshobson/agents and the
  Long Form Guide both route deliberately.
- **Your cache hit rate is unmonitored** — a prompt tweak just multiplied input cost 10x
  and nothing alerted, because cached/uncached tokens aren't separate line items.
- **All limits are defaults** — Claude Agent SDK budgets default to *no limit*;
  LangGraph's recursion default moved 25 → 1000; a default is not a decision.
- **Your monitoring bill tracks your traffic bill 1:1** — you are judge-on-everything
  without having chosen the compliance job that justifies it.
- **You are budgeting alert thresholds for a runaway-agent scenario your architecture
  permits** — the Replit lesson: blast-radius reduction beat monitoring.
- **A model deprecation notice triggers a fire drill** — lifecycle tax wasn't in the
  budget.

## Decision summary

1. Attach cost to every trace and pick an outcome denominator (per resolution, per PR,
   per assessment). Pair a customer-centric latency signal with a business-centric cost
   signal (Intercom/Mykhailov).
2. Route models by task criticality: start two-tier (cheap workers + strong model for
   architecture/security/production-critical) — this skill's own synthesis of the Long
   Form Guide's observation that the ~5x Haiku-Opus gap is where the savings live; grow
   toward the guide's three tiers or wshobson/agents' five only when the bill proves the
   middle tiers out.
3. Put cache hit rate on the cost dashboard; treat prefix-invalidating changes as 10x
   price events. Hand the layout mechanics to budgeting-the-context-window. Keep the
   correctness caveat in reach if you self-host.
4. Strip harness waste: tool-definition overhead, search tokens, bulk output, static
   prompt weight.
5. Enforce budgets in three layers — framework loop/dollar bounds (set them; defaults
   are absent or wrong), gateway thresholds at 85%/95% with a hard stop and a
   cheaper-model fallback, provider caps you have verified actually enforce.
6. Choose an eval coverage regime by job (compliance → everything; regression → sampled;
   triage → signals) and cap its spend with auto-pausing budgets.
7. Record which side of the contested calls you took — tier granularity, cache-on vs
   correctness, coverage regime — and what number would flip you.

## Out of scope

In-window token layout and KV-cache prefix mechanics (stable prefixes, append-only
context, breakpoints) belong to **budgeting-the-context-window** — this skill owns only
the cache's cost economics. Translating these numbers into business-value reporting for
stakeholders belongs to **translating-performance-to-business**.
