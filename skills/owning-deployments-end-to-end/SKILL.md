---
name: owning-deployments-end-to-end
description: >-
  Use when the user asks how to take an AI agent deployment from customer discovery to
  production adoption — "how do I scope this agent engagement?", "which customer workflow
  should we automate first?", "how do I break this workflow into agent steps?", "is this
  pilot worth doing?", "ship fast or polish first?", "how do we know the deployment
  worked?" — or when planning a forward-deployed engagement. Walks discovery by
  embedding, qualification gates (ACV thresholds, use-case tests, playground checks,
  pilot design), expert-outward workflow decomposition with the determinism dial,
  staged scope/speed/quality trade-offs, and success anchored in adoption and business
  outcomes, not launch. Not for rollout gating mechanics — canaries, eval gates, release
  safety (that is gating-agent-changes) — not for gray-area calls on whether an
  architecture will survive production (that is judging-production-survivability).
  Stage Hint: spec-time — apply while scoping the engagement, before building.
---
# Owning Deployments End-to-End

The decision: **which customer problem to deploy an agent against, whether the engagement is
worth committing to, how to decompose the customer's workflow into agent steps, how to trade
scope against speed against quality, and what counts as success.** The operating model is the
forward-deployed-engineer / agent-engineer arc: Palantir originated it; OpenAI, Anthropic,
Databricks, Ramp, Sierra, Decagon, LangChain, and ElevenLabs run versions of it (Leo Mehr, Ramp).
Colin Jarvis (Head of FDE, OpenAI) explains why: "the thing that was consistently successful was
just sort of embedding with them, understanding their domain really deeply, and sitting with the
users on the ground" — hands-off technical support "was just not reliable getting these folks to
production."

The arc runs discover → qualify → decompose → deliver → measure adoption; each stage is a set of
tests you execute before moving on.

## Step 1 — Discovery: find the problem worth deploying against

### Test 1a: Is money already being spent on this work?

Jake Heller (Casetext, $650M exit) gives the discovery rule: "we already know what people want
because they're paying people to do it." Pick a job category and assist it, replace it, or do the
previously-unthinkable. The TAM becomes the combined salaries paid for the job — roughly 1000x
software-seat pricing ($20/mo software vs $5–20K/mo professionals). His targeting heuristics:
prefer roles companies already outsource ("outsourceable = automatable"), avoid work that is
identity-core to the customer ("Pixar won't outsource storytelling"), and pick pain shared across
many companies with information access.

### Test 1b: Are the stakes genuinely high?

Jarvis states OpenAI's value floor: "we aim at problems that are fairly high value… saving
customers or generating customers to the tune of tens of millions, sometimes the low billions."
The placement rule: successful deployers "don't do an edge case over to the side of the company.
They pick something with genuinely high stakes" — Morgan Stanley picked wealth management.
Abridge sized the same way: clinicians spend 10–20 hours a week on documentation.

### Test 1c: Have you embedded, or just gathered requirements?

Nabeel Qureshi (8 years at Palantir) names the foundational insight — Tyler Cowen's "context is
that which is scarce": going onsite "means you capture the tacit knowledge of how they work, not
just the flattened 'list of requirements' model that enterprise software typically relies on."
His fluency test: "Your effectiveness directly correlates to how quickly you can learn to speak
the customer's language." Jarvis runs the identical procedure: for a semiconductor customer with
an open mandate, the team "embedded on site, spent a couple of weeks just understanding their
business in a lot of detail," then picked verification — where engineers spend 70–80% of their
time.

When you can't embed everywhere, OpenAI's use-case guide (evidence base: 300 implementations,
4,000+ adoption surveys, 2M+ business users) turns discovery into employee sourcing targeting
"repetitive low value tasks, skill bottlenecks, navigating ambiguity"; score use cases on an
Impact/Effort quadrant, re-scored quarterly. Filed's vertical-product filter: target repeatable
tasks users do that "take more than a couple of hours" — those become long-running background
agents.

### Test 1d: Do workers actually want this automated?

The Stanford WORKBank audit (1,500 domain workers, 52 AI experts, 844 tasks across 104
occupations) supplies base rates: 43.13% of tasks sit in an Automation "Green Light" Zone (high
worker desire + high expert capability), but 31.64% sit in a "Red Light" Zone — technically
automatable, workers don't want it, "deployment here warrants caution." Desire and capability are
nearly uncorrelated (Spearman ρ=0.17), 41.0% of Y Combinator company-task mappings land in the
Low Priority or Red Light zones, and in 45.2% of occupations the dominant desired mode is "equal
partnership" — the deployment target is often augmentation, not full automation.

## Step 2 — Qualify the engagement before committing

### Economic gate

Mark Scianna (ex-Palantir, Per Aspera, quoting ex-Palantir CFO Colin Anderson): companies
attempting the forward-deployed model on small contracts are "lighting equity on fire."
Thresholds: seven-figure ACV can support the model; $20,000–$100,000 contracts "don't pencil
unless explicitly viewed as R&D toward a bigger contract"; rule of thumb — do not forward deploy
for <$1M ACV. Plan a 1:1–1:2 ratio of forward to core engineers, and expect "most field-born
discoveries — 90%, perhaps — won't survive beyond first contact." Per Aspera's summary go-rule:
the model makes sense when three things hold — "you sell into markets that can bear very high
prices, you admit you don't fully know the product and will discover it bottoms-up with users,
and your platform is built for extensibility." The buyer side mirrors it: Builts.ai's 60-day
field test of Intercom Fin found it worth it above ~300 conversations/month; below that,
flat-rate alternatives win on total cost.

### Strategic gate: engagement ≠ services revenue

Jarvis: ask "are you going to be relying on the services revenue as a key revenue stream?" — the
consulting-firm failure mode is that "the short-term lure of services revenue just starts to drag
everyone in that direction." So "be prepared to say no… when somebody's going to offer you a lot
of money to do something that's not strategic."

### Technical gate

- **The three-criteria test** (OpenAI's practical guide): prioritize workflows that have resisted
  automation via (1) complex decision-making, (2) difficult-to-maintain rules, (3) heavy reliance
  on unstructured data. "Before committing to building an agent, validate that your use case can
  meet these criteria clearly. Otherwise, a deterministic solution may suffice."
- **The playground check** (Jarvis) — the cheapest validation instrument: screenshot the
  customer's webpage, put it in the playground, and hit it. "If it can, with an N of 10, make
  this work… seven or eight times, then maybe this is going to work in production."
- **The workflow audit** (Decagon): take on procedures that are high-volume and repetitive, have
  "clear rules with defined outcomes rather than situations requiring subjective judgment,"
  follow predictable multi-step sequences, and occur often enough to justify setup. "Skip
  procedures that rely heavily on emotional intelligence or require complex negotiation."
- **Narrow until it's engineering** (Bret Taylor, Sierra): "solving legal through AI, that's a
  science problem," but a CPG company with rigid supply-chain contract rules can fully automate
  that narrow domain — "even more narrowly, pick one domain of commercial contracting and solve
  that."

### Pilot design

Anthropic's enterprise guide: evaluate pilot candidates against clear ROI, and "prioritize
projects where failure creates minimal business disruption" — avoid customer-facing or
mission-critical processes for initial pilots regardless of potential value. Define four metric
dimensions before launch — adoption, efficiency, quality, satisfaction — and run 8–12 weeks with
a hard stop: "if you're not seeing results by week 12, you likely need to adjust your approach or
use case, not your timeline."

Sandy (Databricks) pushes specification even earlier: "Before touching any code, before
discussing any models… define success in numbers" — accuracy, tolerable false positives,
deflection — then build the golden dataset with domain experts. His three gaps from failed
engagements — observability, evaluation, governance — are what pilots die of after the demo is
signed off. Rasa adds that your team will likely be asked to mirror the contact center's existing
metrics — deflection, containment, automation rate, solution rate, CSAT — each of which misleads
alone.

### Pricing as scoping

Pricing is part of the engagement's shape, not an afterthought. Heller: sell the service, not
software (AI contract review at $500/contract vs the $1,000 human law-firm price), start from
value, but listen on payment shape — his customers preferred predictable $6,000/seat/year over
cheaper per-use. Intercom prices per outcome ($0.99 per resolution). Taylor argues outcome
pricing enforces deployment ownership — a long last mile of implementation "creates a strong
incentive for the software company to have skin in the game" — while conceding you "can always
fall back to usage-based."

## Step 3 — Run the engagement arc: embed → validate → deliver → hand off

Gergely Orosz (Pragmatic Engineer) documents OpenAI's three named phases:

1. **Early scoping** — a couple of days onsite: sit with users, map processes, identify the
   biggest value areas, prototype with synthetic data, prioritize.
2. **Validation** — answer "Is what we scoped out the most valuable thing we can do for the
   customer?"; build evals with user labeling, hill-climb features on evals. Jarvis's rationale
   for validation before delivery: "often what the customer describes in scoping doesn't match
   the data/system reality on the ground."
3. **Delivery** — onsite a few days per week, demo, and "focus on the 'smallest unit possible'
   that results in an end-to-end solution."

The method inside the arc is eval-driven: build "a set of five" labeled trajectories with the
customer's experts, and hold that "a bit of LLM written code is not done until you have a set of
evals that verify the efficacy" (Jarvis).

**Where the time actually goes:** Jarvis — "the majority of our time in FDE getting things to
production is creating the translation layer between the raw data and injecting the business
logic so the LLMs can make effective use of that data"; teams often just stick MCP connectors in,
but a light logic layer between the two is repeatedly needed. Qureshi says the same of Palantir a
decade earlier: data integration is the core work, and the real blocker is political — "we'd
spend all 8–12 weeks just getting data access, and the final week scrambling to have something to
demo." His mitigations: build security controls into the data layer (RBAC, row-level policies,
audit trails) and treat highest-level counterpart trust as a hard prerequisite. Trust mechanics
are part of scoping: Morgan Stanley's adoption unlock was OpenAI's zero-data-retention
arrangement.

**Autonomy is graded into trust:** Jarvis's semiconductor debug agent first only investigated and
wrote tickets; once "they trusted the results, we then started to actually have the model try and
fix it, and raise a PR."

**Choose your exit model deliberately.** OpenAI runs zero-to-one: "we find a hard problem, we
solve a hard problem, and then we extract the learnings and we move on" (Jarvis). Ramp runs the
alternative — no exit, owning the customer's entire lifecycle from prospect through long-tail
support (Mehr). Either way, "the main FDE mantra is 'always be scoping'" — a feature gap
estimated at ~3 engineer-days was resolved on one call with a workaround.

## Step 4 — Decompose the customer workflow into agent steps

### Work from the expert outward

Heller's procedure is the fullest: ask "what does a professional in this field actually do — be
super specific," then "how would the best person do this with unlimited time and a thousand
simultaneous AIs," and work backwards to explicit steps (his pre-GPT-4 legal research pipeline:
clarify request → research plan → dozens of searches → read every result → keep/kick relevance →
notes → essay → citation-accuracy check). Each written-down step becomes one prompt or plain code
— deterministic code preferred "because prompts are slow and expensive." Domain expertise is a
hard requirement: 30–40% of Casetext, including coders, were lawyers — "don't fly blind."

Harvey institutionalizes the same thing: lawyers "truly embedded" from use-case identification
through eval-rubric creation — lawyers provide initial context → collaborate on the algorithm and
eval dataset → engineers prototype → iterate "until it looks good to us as a team of experts."
The decomposition motive is evaluability: "breaking the problem down into components enables us
to evaluate each of these steps separately."

Christopher Lovejoy (Anterior) supplies the last-mile version: past ~95% accuracy the bottleneck
"isn't model reasoning power, but contextual understanding of industry workflows" — pure model
improvements saturated around 95% on medical-necessity review, and the climb from ~95% to ~99%
came from a domain-insight system, not better models. His mechanics: domain experts co-define
with the customer the 1–2 metrics that matter most (healthcare: false approvals; legal: missed
critical clauses; fraud: dollar loss), build a domain-expert-led failure-mode ontology — never
analyzing AI traces in isolation — and label production traces, yielding ready-made improvement
datasets more representative than synthetic; a domain-expert PM prioritizes failure modes and
decides go-live.

### SOPs are the raw material — but they don't transfer literally

James Reggio (Brex) reports the anchoring negative result: a purpose-built model to "decide like
a human underwriter" underperformed a simple web-research agent after significant investment; the
lesson — granularly broken-down SOPs that humans can repeatedly follow "translate just so cleanly
to LLMs." The hard part is "articulating and refining prompts to reflect… all the institutional
knowledge that isn't written down."

OpenAI's practical guide: "use existing operating procedures, support scripts, or policy
documents to create LLM-friendly routines," every step mapped to a specific action, edge cases as
conditional branches. Decagon decomposes each procedure into five elements — discrete steps with
triggers and actions; data required per stage; decision points; explicit success/escalation
definitions; validation on sensitive actions — and states why human SOPs can't be pasted in: a
human SOP "might say 'verify the customer's identity' without spelling out every possible way to
do that… AI doesn't work that way."

But there is a failure bound on literal transfer. Cal (Anthropic Applied AI, re:Invent) reports a
customer that dumped a 32-page SOP PDF into an agent prompt: "That didn't work very well… It
overwhelmed the model." His rule is a Goldilocks zone — "minimal yet sufficient instructions":
err vague first, add specifics as tests demand; the warning sign is prompts that "look a lot like
pseudo code." Harvey marks the ceiling of all SOP-mining: "the most important data doesn't exist
yet" — an M&A deal is hundreds of subtasks with no written playbook.

### The determinism dial

The most-converged decomposition rule, stated independently three times: Jarvis (OpenAI) —
"whenever you can use determinism, do it. And then use LLMs for this probabilistic approach where
there's some kind of nuance required"; Decagon — "The AI interprets messy, real-world customer
input. The code-based logic ensures that critical actions are executed correctly every time";
Heller — if the expert always follows the same 5–7 steps, make it "just Python code… no
LangChain"; only go agentic when the expert's approach depends on circumstances.

applied-llms.org hardens this into an anti-agent default: the likelihood an agent completes a
multi-step task "decreases exponentially as the number of steps increases," so have the agent
generate a deterministic plan (a DAG) executed reproducibly. Uber composes LLM agents with
deterministic sub-agents when reliable output is required. Deterministic guardrails also buy
trust — Jarvis's automotive deployment wrapped the LLM orchestrator in checks like "we always
need minimum two suppliers for tires": "things that you want done 100% of the time. You don't
want to trust the LLM to enforce those rules."

The AI Engineer talk "Factors of agent success within enterprises" gives the dial its decision
frame: enterprise agent success is a quantifiable goal built from **Value if Right, Probability
of Success, and Cost if Wrong**. Determinism raises Probability of Success; observability and
evals shrink the *perceived* error bars stakeholders price in; reversible actions and
human-in-the-loop shrink Cost if Wrong. The OpenAI Agent Cookbook names two triggers warranting
human intervention: exceeding failure thresholds, and high-risk actions.

### Structuring the LLM side

When steps do go to LLMs, OpenAI's guide sets topology defaults: maximize a single agent's
capability first — "often a single agent with tools is sufficient" — splitting only on complex
conditional logic or tool overload (some implementations manage 15+ distinct tools while others
struggle with fewer than 10 overlapping ones). Its scaling mechanism is "a single flexible base
prompt that accepts policy variables" — exactly what Jarvis used at Klarna: writing a prompt per
policy "is not a scalable method" at 400 policies, so they parameterized instructions and tools
and wrapped each intent with evals to scale from 20 policies to 400+. Sierra's vocabulary is
journeys composed from reusable skills — "lego bricks instead of pouring concrete" — configured
as "goals and guardrails, not the sequence of steps," with supervision multiplying quality: a
90%-right reasoning system chained with a 90%-right supervisor gives "99% effectiveness"
(Taylor).

## Step 5 — Trade scope, speed, and quality on a staged clock; anchor in adoption

### The staged clock — don't flatten it

The published timeline numbers describe *different stages*:

| Stage | Number | Source |
|---|---|---|
| Live demo on real data | ≤10 days ("demo as spec") | Per Aspera |
| Kickoff to production | 3–6 weeks | Decagon |
| Pilot showing results | 30–60 days; 8–12-week pilots | Anthropic enterprise guide |
| Technical problem solved | 6–8 weeks | Jarvis, Morgan Stanley engagement |
| Trusted adoption | +4 months of pilots and evals → 98% advisor-team usage | Jarvis; corroborated by ZenML case study |

### The speed/quality tension — a real disagreement, resolved by staging

- **Ship-fast camp:** Kiela (Contextual AI) — deploy when "barely functional," because "delayed
  perfection creates larger, harder-to-bridge gaps." Mehr (Ramp) — "Perfect is the enemy of
  good." Qureshi — Palantir shipped usable software "within a week or two," accepting technical
  debt.
- **Quality camp:** Heller, with numbers — demo-level products are 60–70% accurate, "enough to
  raise VC money and sign pilot customers, but it doesn't work in practice." His grind: 60% → one
  night of prompting → 61% → two weeks of prompt+eval iteration → ~97%, with a pre-beta bar of
  99/100 on per-prompt and whole-task test suites.

The positions reconcile by staging, and Heller himself shows how: ship to *beta* with
expectations explicitly set ("not yet perfect, that's why it's beta") and convert every customer
complaint into a new eval — "we've added much more eval from real things that happened to real
customers than the ones we came up with in the lab." Sierra's Agent Development Life Cycle frames
the continuity: "Every agent is a product" (Zach Reno), requiring continuous, systematic
improvement rather than one-time deployment, because "large language models are like building on
top of a foundation of jello." Robust agents need a systematic improvement process (not just
prompt tweaking), testing scaled from dozens to thousands of cases, and change management.

### Scope dials that trade against quality

- **Risk calibration by use case** (applied-llms.org): customer-facing medical/financial advice
  needs a very high bar; applying the same bar to internal classification "just slows progress" —
  companies move faster building internal apps first.
- **Aim high, but narrow** — two rules that sound opposed and aren't: Kiela — "projects fail by
  aiming too low, not too high — basic HR-FAQ automation is a gimmick that doesn't deliver ROI";
  applied-llms.org — "build trust by starting small," going deep not wide.
- **Model choice as a scoping lever** (Cal, Anthropic): drop in the newest best model, and scope
  cost at task level — a more expensive model at list price can solve problems at lower total
  aggregate cost. OpenAI's guide runs the reverse procedure: prototype with the most capable
  model to set the baseline, then swap in smaller models where results hold.
- **The improvement ladder before fine-tuning** (OpenAI fine-tuning team, via InfoQ): exhaust
  prompt optimization, task simplification/guardrails, and tool improvements first; Agent RFT is
  for the last squeeze on well-defined tasks (Cognition: 5-point gain from 100 examples;
  Ambience: +5 F1, −18% response time) — and "rewards can get hacked quite easily."
- **Build to throw away** (Taylor): "so much of what we write, we plan to throw out later" —
  teams that treat code obviated by a general-purpose model as precious "will fundamentally fall
  behind."

### Adoption is the anchor — launch is not success

Heller's warning: "a lot of those pilots are not converting to real revenue and there's going to
be a mass extinction event" — pilot recurring revenue is not ARR. Kiela names the matching
failure mode: "AI running in production but nobody using it" — so embed into tools people already
use and design for a "wow" moment. Positive anchors: Morgan Stanley's 98% advisor-team usage with
document access rising 20% → 80% (ZenML case study); Chime's SEC-filed 68% of member support
interactions automated while support costs per active member fell 60% and satisfaction doubled;
Sierra's $100M ARR in seven quarters. Metric hygiene: Rasa — deflection "cannot distinguish 'AI
solved the problem' from 'customer gave up'"; pair it with CSAT. For delegation products, Filed
flips the metric: "weekly active users go down while weekly active sessions go up."

## Where credible sources genuinely disagree

Carry these into your decision; do not smooth them.

### Disagreement 1: Scripted decomposition vs end-to-end training

The entire expert-outward doctrine of Step 4 has a named antagonist. Isa Fulford and Josh Tobin
(OpenAI Deep Research): rather than "constructing a graph of operations with language models at
specific nodes — the common approach to building agents — Deep Research is trained end-to-end,"
because the hand-built approach "falls down pretty quickly in the real world because it's very
hard to anticipate all the scenarios that the model might face." Tobin: "the number one lesson of
machine learning is you get what you optimize for." Heller sits fully on the scripted side.
Fulford supplies the reconciling rule — a scoping rule: "if you have a very specific workflow
that is quite predictable, it makes a lot of sense to [script it]. But if you have something that
has a lot of edge cases or needs to be quite flexible, then something similar to Deep Research is
probably a better approach." Jarvis predicts the migration path: "2026 is actually going to be
the year where we go back to fine-tuning models… for specifically this agentic use case."

### Disagreement 2: Workflow or agent for the same customer workflow

Cal (Anthropic Applied AI) argues from a real migration that chained-prompt workflows collapse
under edge cases: a customer support system of "50 different prompts chained together" was "very
hard to keep together," and workflows do poorly at error recovery — "if something goes wrong in
the middle… probably the workflow is going to finish running and your final output isn't going to
be very good," whereas an agent notices a weird tool result and adapts. Sierra configures support
agents as "goals and guardrails, not the sequence of steps." Against them: applied-llms.org's
stated default is "prioritize deterministic workflows for now," and Heller built a $650M-exit
product on pipelined workflows. The synthesis both camps would accept is predictability plus step
count — but the disagreement over customer support *specifically* is genuine and unresolved.
Estimate the policy-space complexity of the specific workflow before picking a side.

### Disagreement 3: Is full automation the success condition at all?

Taylor (Sierra) reports 70–90% automation as the norm for well-implemented deployments; Decagon
claims 70–80% deflection "while maintaining or improving customer satisfaction"; Chime's S-1
discloses 68%. Against automation-rate-as-success: Intercom redefined its own value metric
because "as Fin got more powerful, 'success' stopped being binary" — customers deliberately
configure the agent to gather context, act, and hand off to a human ("solving a customer problem
with full automation isn't always appropriate"). WORKBank shows 31.64% of tasks are technically
automatable but unwanted. And Taylor himself reframes the objective: "Most of our clients are
interested in the top-line metrics" — one retailer's conversation volume went up 2–3x, cost
didn't fall, "The CEO was incredibly happy about it." The dispute is not over the numbers but
over what the number is *for*: cost-out automation rate vs outcome quality.

The Klarna arc is the completed worked case of choosing wrong. Launch claims (Feb 2024): 2.3M
conversations in the first month, "the equivalent work of 700 full-time agents," CSAT on par with
humans. Orosz decoded the scope at the time: "the bot transfers anything more complex than adding
basic context to a human" — it eliminated L1 support, and "automating L1 support is not that
revolutionary." By May 2025, CEO Siemiatkowski reversed (via Bloomberg, relayed by Fortune and
CNBC): "As cost unfortunately seems to have been a too predominant evaluation factor when
organizing this, what you end up having is lower quality," and Klarna began recruiting human
agents back. The scoping (L1 deflection with human escalation kept open) held up; letting cost
dominate the quality dimension is what got reversed — the reason Anthropic's pilot framework
requires quality and satisfaction metrics beside efficiency.

### Disagreement 4: Overfit to one customer, or generalize as you go?

- **Overfit-first:** Qureshi (Palantir) — "it was an end-to-end solution to that specific
  problem, and to hell with generalizability." Jarvis agrees, naming the inverse as his team's
  biggest mistake: "generalizing too early… Whenever we've just gone super deep on the customer's
  problem… almost every time, there's been some kind of generalizable thing that popped out at
  the end" — with a measured ladder: first solve ~20% reusable, prove it 2–3 more times to ~50%,
  then push to the scaled business.
- **Generalize-as-you-go:** Mehr (Ramp) — "we prefer the general feature… ad-hoc customizations
  pollute the codebase, increase entropy, and decrease maintainability" — naming the conflict
  himself: "this principle is at odds with 'Always be Scoping'."

The structural difference explains the split: Palantir and OpenAI run two tiers (field overfits,
a separate product org generalizes, the field team exits), while Ramp's field engineers own the
customer long-term with no product tier to hand off to. Per Aspera's base rate favors
overfit-first: ~90% of field-born discoveries won't survive beyond first contact, so generalizing
before second contact is premature by arithmetic.

## Warning signs you're deploying wrong

- **Services-shop drift** (Per Aspera): "bespoke solutions are artisanally built and rebuilt at
  multiple sites… implementation backlog dwarfs platform backlog." Healthy signs:
  time-to-first-outcome falls by segment, field code lands in core, redeploys rely on
  configuration, not new code.
- **Demo-grade accuracy shipped as product** (Heller): 60–70% "doesn't work in practice."
- **Prompts that look like pseudo-code** (Cal): you pasted the SOP instead of decomposing the
  workflow.
- **A cost-only scoreboard** — the Klarna arc; Anthropic's four metric dimensions exist to
  prevent it.
- **Running-but-unused** (Kiela) — production status with no adoption; pilot recurring revenue
  mistaken for ARR (Heller).
- **Deploying into the Red Light zone** (WORKBank): automatable but unwanted by workers.
- **Trusting deflection/containment alone** (Rasa): can't distinguish solved from gave-up.
- **Generalizing before the second customer** (Jarvis, Per Aspera's 90% mortality) — or never
  generalizing at all (Mehr's entropy warning). Pick your tier model consciously.

## Decision summary

1. **Discover** where money is already being paid for the work (salary-TAM), stakes are genuinely
   high (tens of millions+), and workers want the help (WORKBank Green Light) — by embedding
   until you speak the customer's language, not by requirements-gathering.
2. **Qualify** against all four gates: economics (≥$1M ACV or explicit R&D framing; Per Aspera's
   three-condition go-rule), strategy (product bet, not services revenue), technical fit
   (OpenAI's three criteria + a 7–8-of-10 playground check), and pilot design (numeric success
   definition; four metric dimensions; a week-12 hard stop).
3. **Decompose** from the expert outward: one written-down expert step → one prompt or plain
   code, determinism wherever possible, LLMs only for judgment, evals wrapped around every step.
   Mine SOPs but never paste them.
4. **Trade on the staged clock**: demo in days, production in weeks, trusted adoption in months.
   Ship to beta early with expectations set; grind evals toward Heller's ~97–99%; convert every
   complaint into an eval.
5. **Anchor success in adoption and measured business outcomes** — never in launch. Record which
   side of the four open disagreements you're betting on, and what evidence would flip you.

**Out of scope:** rollout gating mechanics — canaries, eval gates, and whether a specific agent
change is safe to release (see gating-agent-changes) — and gray-area architectural judgment calls
about whether a design will survive production (see judging-production-survivability).
