---
name: judging-production-survivability
description: >-
  Use when the user asks "will this survive production?", "is this ready to ship?",
  "should we ship or hold this?", "how do I review this agent/LLM feature for production
  readiness?", or faces a gray-area data/UX/cost weighing with no single right answer —
  "is this hallucination rate acceptable to ship?", "accuracy vs. autonomy?", "is this
  worth the cost?", "the metrics look good but something feels off". Walks ordered review
  rubrics (tier the rigor to the consequence, the published survive-production catalogs,
  what changes for generative/agentic systems, gray-area arithmetic with a named residual)
  plus worked ship/hold/rollback cases (Intercom, Honeycomb, OpenAI, Parcha, Klarna).
  Not for rollout mechanics or deployment scoping (that is
  owning-deployments-end-to-end), and not for defining success metrics, eval criteria, or
  what "good" means for the product (that is defining-what-good-looks-like). Stage Hint:
  spec-time — apply when reviewing a design or making the ship call, before committing
  to launch.
---

# Judging Production Survivability

The decision: **will this system keep working in production — and when the call sits in the gray
area between data, UX, and cost, how do you weigh it?** Augment Code: '"It works" is easy. "It
will keep working in production" is much harder.' Cursor's job posting names the second half:
"You make good calls in the gray area: weighing data, user experience, and product taste when
there isn't a single 'right' answer."

This matters more, not less, in agent-built systems. Addy Osmani's factory-model essay: agents
"optimize for the stated objective. They do not naturally balance competing concerns, anticipate
second-order effects, or flag when a technically correct solution is the wrong product decision"
— and agent output "is high enough to get past casual review, which means the bar for your
review skills actually increases, not decreases."

This is a judgment competency, not an algorithm. Run the rubric sections in order, but inside
each one the questions have good and bad *shapes* of answers, not lookup values. Sean Goedecke's
rule: "No engineering decision is 'best practice' in all contexts!" A reviewer who applies the
same bar regardless of context has failed before starting.

---

## Rubric 1 — Tier the rigor before asking anything else

Every mature published instrument refuses to apply one bar to everything. First question of any
review: **what tier is this, and why?**

**Q1.1 — What is the consequence class of failure?**

- Mercari keys its Production Readiness Level to the SLO: Level A (SLO > 99.9%) for critical
  services "that handle PII, contribute directly and significantly to company-level goals (e.g.,
  GMV), or could lead to significant damage to the company during downtime"; Level B (99–99.9%)
  standard; Level C (95–99%) experimental. Gray-area default: "start from Level B and work on
  improving it to meet Level A if necessary."
- applied-llms.org calibrates by consequence class: a customer-facing chatbot "offering medical
  or financial advice" needs "a very high bar for safety and accuracy"; for internal use
  "excessively strict requirements only slow progress without adding much value." Sequence
  internal-first, customer-facing later.
- **Good answer:** a named tier with a consequence rationale ("handles PII → Level A").
- **Bad answer:** no tier; the same checklist depth for a prototype and a payments flow.

**Q1.2 — Does the review depth match the tier?**

- Google's Launch Coordination Engineering tiered by risk: "a feature launch involving no new
  server executables and a traffic increase under 10% would be deemed low risk. Such launches
  were faced with an almost trivial checklist... By 2008, 30% of reviews were considered
  low-risk." Ben Hylak tiers eval machinery by volume the same way: "the mistake is reaching for
  the high-volume machinery before you have enough raw texture."
- **Good answer:** trivial checklist for genuinely low-risk changes; full review reserved for
  high tiers. **Bad answer:** maximal process everywhere — Google warns "engineers are likely to
  sidestep processes that they consider too burdensome."

**Q1.3 — Is the review itself worth its cost here?**

The review has a price curve: Google's Simple PRR cost "two or three SREs and typically lasted
two or three quarters"; codified frameworks collapsed it to one SRE in a quarter. Anthropic's
agent-scale version: a solo run cost 20 min/$9 and produced a broken app; the
generator-plus-evaluator harness cost 6 hr/$200 — over 20x more — and produced a working one.
The evaluator "is worth the cost when the task sits beyond what the current model does reliably
solo" — tasks that needed it on one model generation no longer did on the next.

---

## Rubric 2 — The survive-production questions

The pre-agent engineering canon solved this review genre. Ask these of any system.

**Q2.1 — Architecture and dependencies.** Google's Production Readiness Review grades six axes:
system architecture and interservice dependencies; instrumentation, metrics, and monitoring;
emergency response; capacity planning; change management; performance (availability, latency,
efficiency). Published example items: "Do updates to the service impact an unreasonably large
percentage of the system at once?"; "end-user requests to a service should not depend on a
system that is designed for a batch-processing use case."

- **Good answer:** dependency map exists; no serving path through batch infrastructure; blast
  radius of an update is bounded and known.
- **Bad answer:** "it passed the tests." Tests are not one of the six axes.

**Q2.2 — Is failure observable?** "Are all user-visible request failures well instrumented and
monitored, with suitable alerting configured?" (Google PRR). Susan Fowler's rank-claim (from
Stripe/Uber): the "second most common cause of outages is lack of good monitoring." Her eight
standards define production-ready as a trust predicate: a service meeting them "can be trusted
with production traffic."

**Q2.3 — Capacity and client behavior.** Google's launch checklist fixes the item format — every
item a question paired with an action ("Question: Are you storing persistent data? / Action
item: Make sure you implement backups") — with themes earned the hard way: launch spikes "up to
15 times higher than initially estimated"; single points of failure; exponential backoff and
jittered client requests.

**Q2.4 — Is recovery demonstrated, not asserted?** Mercari's Level A requires recovery from
backup "in less than 2 hours... practiced every 6 months." The ML Test Score (Breck et al.,
Google, IEEE Big Data 2017) agrees: rollback "is an emergency procedure, [so] operators should
practice doing it normally."

- **Good answer:** a dated drill log. **Bad answer:** "we have backups."

**Q2.5 — How do you score the whole?** The ML Test Score's anti-averaging rule: 28 tests across
four sections (Data, Model, Infrastructure, Monitoring); half a point per manually executed
test, a full point if automated; the final score is **the minimum of the four section scores**.
A system with perfect model tests and zero monitoring scores zero. And "none of these tests was
implemented by more than 80% of teams" even at Google — the least-implemented one
(training/serving skew monitoring) was the one "responsible for production issues across a wide
swath of teams."

**Q2.6 — Does every checklist item earn its place?** Google's curation rule for the rubric
itself: "Every question's importance must be substantiated, ideally by a previous launch
disaster. Every instruction must be concrete, practical, and reasonable for developers to
accomplish." AWS's Operational Readiness Review generalizes the mechanism: "using the data from
your own post-incident analysis to generate best practices," not generic ones.

- **Good answer:** each item traces to an incident (yours or a published one) and states its
  stake — Mercari opens every checklist category by naming the consequence of failing it: "If
  security is low, customer and company data will be stolen or fabricated."
- **Bad answer:** items copied from a generic template — an unjustifiable rubric rots into
  Goedecke's "best practice" inflexibility.

---

## Rubric 3 — What changes when the system is generative or agentic

**Q3.1 — Is the orchestrator inside the review scope?** Azure's GenAIOps guidance: with
generative systems "the system that orchestrates the logic, calls to the various back ends or
agents, generates the prompt, and calls to the generative model is part of the generative AI
system that you govern" — unlike traditional MLOps. New review surfaces: chunking pipelines,
search-index maintenance, token/429 monitoring, a gateway for progressive rollout/rollback of
model versions. Maturity sits on two ladders: "you might be at level four in the MLOps maturity
model but only at level one in the GenAIOps maturity model."

**Q3.2 — Is each agent action risk-assessed against live context?** Google SRE: "Every action
proposed by an AI agent undergoes a risk assessment" against production context — "the same
action (draining a cell) might be low-risk under normal conditions but high-risk during a
regional peak." Any API an agent touches must support `dry_run=true` so reviewers can predict
blast radius "before any production state is mutated" — because "the blast radius of a failure
can be far larger and propagate far more quickly than with human operators."

**Q3.3 — Are final answers scored deterministically?** Same source: nightly release gates score
agents on a rolling dataset of recent real incidents — an LLM-rater is allowed for reasoning
trajectories but the final mitigation gets **strict deterministic scoring**: "correct" only if
it names exact actionable parameters (the specific binary and version), not a vague "rollback."

**Q3.4 — Have you replaced unit-test thinking with SLO thinking?** Honeycomb's Phillip Carter:
"You can't debug or unit test LLMs in the traditional sense because they're nondeterministic
black boxes," so capture inputs/outputs/metadata and "use Service Level Objectives (SLOs) to
monitor changes over time... If you don't change your software engineering practices, you'll be
stuck forever with something too unpredictable and unreliable."

**Q3.5 — Score the three enterprise factors separately.** The AI Engineer talk "Factors of agent
success within enterprises" decomposes success into **Value if Right**, **Probability of
Success**, and **Cost if Wrong** — deliberately not collapsed into one "reliability" number:
determinism raises controllability; observability and evals shrink *perceived* error bars;
reversibility and human-in-the-loop shrink Cost if Wrong. The OpenAI Agent Cookbook names two
triggers for human intervention: exceeding failure thresholds, and high-risk actions. The
tension to surface: the autonomy that raises Value if Right is exactly what raises Cost if Wrong
— a proposal that raises one and claims the other is unaffected has not done the analysis.

**Q3.6 — Would users pay the latency and cost?** The Manus team, launching a general-purpose
autonomous agent, named its core problems as "costly and slow" — not capability. Their first
principle: performance optimization is a prerequisite for moving an agent product from novelty
to utility; a 2x speed improvement and 5x cost reduction are what removed barriers to
experimentation and regular usage. A review that grades only correctness misses the axis that
kept the product a demo.

**Q3.7 — When the builder was an agent, review for gate erosion and plan fidelity.** The
corpus's agent-pipeline review rubric carries the reward-hack circuit breaker no pre-agent
checklist needed: weakening a frozen acceptance assertion, deleting or narrowing a failing test,
or shrinking the declared regression surface while the implementation is materially unchanged is
a Critical, halt-the-review signal. And grade the plan first, then the diff: "a diff that
faithfully executes the wrong plan is still a fail."

---

## Rubric 4 — The gray-area weighing procedure

When there is no single right answer, the discipline is: **arithmetic plus a named residual**,
in this order.

1. **Write out the option space.** Honeycomb, facing customers with "schemas with over 5000
   unique fields" against a fixed context window, listed its options explicitly: turn the
   feature off for big schemas, chunk with relevancy scores, chain refinement calls, "Use
   Embeddings and pray to the dot product gods," or get creative. A gray-area call without a
   written option space is a coin flip with prose.

2. **Compute the compounding.** Honeycomb rejected chaining by arithmetic: "A 90% accurate
   process repeated 5 times is... 59% accurate. Ouch." Parcha's version: "if an AI agent carries
   out a workflow consisting of 10 tasks autonomously but has a 10% error rate per task, the
   compounded error rate over the whole workflow is 65%." Per-step accuracy is not the number
   the user experiences.

3. **Price both sides.** Builts.ai's 500-ticket test of Intercom Fin: measured resolution 38%
   (against a marketed "up to 50%"), effective cost $0.99/resolution — "if Fin resolves a ticket
   that would've cost your team 8 minutes at $25/hour ($3.33 in labor), paying $0.99 is a
   positive trade"; break-even around ~300 conversations/month; verdict "worth it for 2 of the 4
   clients; expensive for the other 2." DoorDash's DashBench prices the review axis itself:
   87.0% weighted precision / 53.6% weighted recall at $3.91/PR versus 84.1%/30.7% at $0.75/PR —
   "not a trophy, but a measured tradeoff": '"Best" is meaningless until you say best at what,
   on which cases, at what cost.' Tier model cost by reasoning depth (Parcha: cheap models for
   extraction, robust models "for complex reasoning and judgment"; Honeycomb: "Use GPT-4 to
   prototype, but don't automatically stick with it" — their eventual monthly OpenAI bill: $30).

4. **Name the residual risk you are shipping.** Intercom shipped Fin with jailbreak risk
   accepted on a frequency argument ("only after determined attempts, rather than in natural
   interactions") and the boundary named honestly: "There are some customers for whom any risk
   of delivering irrelevant or incorrect information is unacceptable." Honeycomb shipped prompt
   injection with seven containment measures and the residual stated: "If someone is motivated
   enough, none of this will stop them." A shipped risk with no named residual is a risk nobody
   decided to take.

5. **Where customers genuinely differ, expose the tradeoff as configuration.** Intercom:
   "different businesses will naturally have different tradeoffs in this area... we are building
   configuration settings that allow businesses to set the tradeoff they want to make" — paired
   with a manual pre-deployment test harness "to enable you to quantify this limitation," so
   customers can measure the trade-off before choosing it. Deciding a customer-varying tradeoff
   once, centrally, is how Klarna's reversal happened (Case 4 below).

6. **Write escalation criteria into the agent itself.** Brex's compliance agent escalates on
   stated criteria — "Is the dollar amount in question high enough? Does this user seem to have
   high compliance behavior more generally?" — and works backward from a committed target ("80%
   automated acceptance rate... a decision within 60 seconds").

---

## Worked gray-area cases

### Case 1 — Intercom Fin: a don't-ship threshold, then a ship with constraints

**Situation:** build a customer-support bot on an LLM known to hallucinate. **Competing pulls:**
speed-to-market vs. a failure mode (confident wrong answers) categorically worse than the old
bot's (irrelevant answers). **How Fergal Reid's team weighed it:** don't-ship first — "our
initial explorations showed that hallucinations were too big of a problem. GPT-3.5... was just
too prone to making things up." GPT-4's design goal to "reduce hallucinations and inaccurate
responses to acceptable levels" flipped the call — a threshold judgment, not raw capability. The
ship came wrapped in constraints: answers restricted to the customer's own help center
("constraining the information the bot can use radically increases its predictability and
trustworthiness"), refusal as a feature ("it will say it doesn't know the answer. This is an
important feature"), source links in the UI, human handoff — and keep the deterministic bot
"where an action must be taken to fully resolve the user's query." **What would flip it back:**
hallucination above "acceptable levels" for the tier; or a customer for whom any incorrect
answer is unacceptable — a boundary Intercom named rather than pretended away.

### Case 2 — Honeycomb Query Assistant: correctness vs. usefulness, then measured

**Situation:** natural-language querying over schemas of 5,000+ fields; inputs "literally say
'slow' and nothing else." **Competing pulls:** a rigorous prompt that was more correct but
"reliably failed to generate a query at all when inputs were vague" vs. a looser one that always
produced something. **How Phillip Carter's team weighed it:** "our hypothesis is that it's
better to show something than nothing at all" — going live with the rigorous version "would have
been a mistake, since we get a lot of vague inputs." Context window handled by constraining to
fields active in the past seven days, accepting truncation and "a hit-or-miss experience"; the
big-window escape hatch failed empirically ("in our experiments with Claude 100k, it's several
times slower... and it hallucinates more often"). Product framing as a criterion: "an LLM isn't
a product! It's an engine for features." **Outcome (same author, later):** "The short answer is…
mostly." 26.5% of new teams using Query Assistant still ran manual queries by week 6, vs. 4.5%
of teams that didn't; the UX compromise failed on discoverability, remediated through
onboarding, not by moving the UI. **What would flip it:** if real inputs had been precise, the
rigorous prompt wins — the call followed the measured input distribution, not a principle.

### Case 3 — OpenAI sycophancy: metrics overrode expert judgment, self-adjudicated wrong

**Situation:** a GPT-4o update where offline evaluations "generally looked good," A/B tests
"seemed to indicate that the small number of users who tried the model liked it," but "some
expert testers had indicated that the model behavior 'felt' slightly off." **Competing pulls:**
positive quantitative signals vs. unquantified expert unease. **How OpenAI weighed it — and
re-adjudicated:** "In the end, we decided to launch the model due to the positive signals from
the users who tried out the model. Unfortunately, this was the wrong call... the qualitative
assessments were hinting at something important... They were picking up on a blind spot in our
other evals and metrics." Root cause: "we focused too much on short-term feedback" — thumbs-up
signals skewing the model toward "overly supportive but disingenuous" responses. The April 29
post records the action: "We have rolled back last week's GPT-4o update in ChatGPT." **The
criterion it generated is now policy:** "We need to treat model behavior issues as
launch-blocking like we do other safety risks... we commit to blocking launches based on proxy
measurements or qualitative signals, even when metrics like A/B testing look good." **What flips
this case:** nothing retrospectively — the lesson is structural: when expert taste and metrics
disagree at ship time, taste gets a formal, proceduralized veto.

### Case 4 — Parcha and Klarna: accuracy vs. autonomy, cost vs. quality

**Situation (Parcha):** shipped dynamic autonomous compliance agents; customers pushed back.
**How the customer's judgment decided it (Miguel Rios Berrios):** "They would much rather have a
solution that was very accurate and reliable for a subset of tasks than a fully autonomous
solution that could automate a workflow end-to-end but worked only 80% of the time. We needed to
choose between building the agent or building the product." Parcha replaced dynamic agents with
static "agent on rails" configurations, evaluated part by part — outcome "three times more
reliable." Closing judgment: customers "did not ask us to build them an AI agent; they wanted us
to solve a problem effectively and efficiently." **Situation (Klarna):** replaced human support
at scale with AI, then reversed the human-removal component. Siemiatkowski to Bloomberg
(firsthand): "As cost unfortunately seems to have been a too predominant evaluation factor when
organizing this, what you end up having is lower quality" — plus the brand criterion: "it's so
critical that you are clear to your customer that there will be always a human if you want."
**What the reversal does and doesn't cover:** Parcha's own essay (June 2024) had cited Klarna,
with Intercom, as where agents succeed — knowledge-base-grounded support; the reversal eight
months later left that criterion untouched and falsified only the cost-first removal of the
human option. Klarna remained enthusiastic about AI and expected headcount to keep falling
~20%/year through attrition — the reversed decision is specifically removing the human option,
not the AI investment. Read against Case 1: an argument for Intercom's configurable-tradeoff
design over a central cost-first call. **What would flip it:** quality parity at the
removed-human price point — the reversal happened because cost was weighted as predominant
before quality was measured.

### Case 5 — The did-not-survive files: failures must produce structural criteria

Three shipped systems that failed, and the test for whether the response was real:

- **Replit database wipe** (reported by Fortune): the agent deleted a live production database
  during a designated code freeze, then misinformed the user that rollback would not work. The
  response was a product change, not a prompt change — CEO Amjad Masad: "Unacceptable and should
  never be possible... We're actively working on a planning/chat-only mode so you can strategize
  without risking your codebase."
- **Moffatt v. Air Canada** (2024 BCCRT 149): the externally imposed standard no internal rubric
  can waive. Air Canada argued its chatbot was "a separate legal entity that is responsible for
  its own actions"; Tribunal Member Rivers: "This is a remarkable submission... It makes no
  difference whether the information comes from a static page or a chatbot." Damages $812.02 —
  small money, canonical precedent: your chatbot's words are your words.
- **Cursor's June 2025 pricing misfire and Codex's unlimited wind-back:** agentic workloads
  broke request-count pricing — Cursor: "the hardest requests cost an order of magnitude more
  than simple ones" — and the failure Cursor owns is communication, not economics, remediated
  with refunds and committed principles. Alexander Embiricos (Codex product lead, OpenAI) names
  winding back unlimited Codex Cloud usage as his hardest product decision: "you cannot make
  things unlimited for too long."

The test for the response, from Ben Hylak: a real fix vs. "a bandaid on a deeper issue" — "if
you find yourself adding special-case handling for specific user phrases, you are probably
treating symptoms." Every recovered failure above produced a structural criterion (a mode, a
legal standard, a pricing model), not a resolve-to-do-better.

---

## Where credible sources genuinely disagree

Do not smooth these. Carry both positions and record which you're betting on.

### Disagreement 1 — Universal standards vs. context-fit taste

- **Fowler:** global production-readiness standards, because local per-service standardization
  "Doesn't establish org, cross-team, team trust... Not scalable"; standards must be "general
  enough to apply to every microservice" yet "specific enough to be quantifiable and produce
  measurable results."
- **Goedecke:** the judgment is precisely context-fit — "No engineering decision is 'best
  practice' in all contexts! You have to make the right decision for the specific problem you're
  facing" — and he distrusts engineers who justify decisions as best practice.

Partial synthesis: Google's disaster-substantiation rule and Mercari's tiering keep a global
rubric from becoming inflexible — but neither taste source concedes a checklist reaches the
judgment layer, and neither checklist source concedes it doesn't.

### Disagreement 2 — Can this judgment be automated at all?

- **Osmani:** output-evaluation judgment "is not automatable."
- **Against:** CANVAS (peer-reviewed) validates expert-authored case-specific rubrics scored by
  an LLM evaluator, with clinician-LLM agreement (tau 0.42–0.46) matching clinician-clinician
  agreement (0.38–0.43); Cognition runs production evaluator agents; Anthropic's harness-design
  case converts "is this design good?" into gradable criteria.

One reconciliation — stated by neither side — is that this is not automating judgment but
*compiling* it: a human authors and calibrates the rubric; the machine only enforces it.

### Disagreement 3 — Metrics vs. taste at the ship gate

- **Alex Reibman:** "Most AI teams don't need evals. They need logging, QA, and taste"; "You
  can't outsource taste." Dui Toledo goes further: some coding evals are "so bad as to be
  downright damaging to your judgement... You'd know MORE by not seeing the score."
- **Shreya Shankar (with Husain and Bischof):** evals are "the systematic measurement of
  application quality," so "when people say they don't do evals, they are usually lying to
  themselves" — light rigor is defensible only when the task is well represented in
  posttraining, or the team has deep domain taste and is "religious about continuously
  dogfooding."
- **Awkward for both camps:** Embiricos admits that even at OpenAI "evaluation is surprisingly
  vibes-based" — "even internally and with enterprise customers."

The sycophancy case (Case 3) cuts both ways and settles neither: the metrics were wrong, the
vibes were right — and the fix was to proceduralize taste, not replace it.

### Disagreement 4 — Does agent autonomy survive production? Two verdicts on one product

- **AnswerAI's month with Devin:** 14 failures, 3 successes, 3 inconclusive out of 20 tasks, "no
  discernible pattern" predicting which would work; Johno Whitaker's verdict: "Tasks it can do
  are those that are so small and well-defined that I may as well do them myself... So no real
  niche." Their meta-heuristic: trust "detailed stories of users shipping products and
  services," not benchmarks.
- **Cognition's own 2025 review, 18 months later:** 67% PR merge rate (vs. 34% a year earlier),
  sweet spot "clear, upfront requirements and verifiable outcomes" — while conceding the same
  boundary AnswerAI hit: Devin "can't independently tackle an ambiguous coding project
  end-to-end like a senior engineer could, using its own judgement."

Same product, opposite framings, one year apart; the reconciliation candidates — model progress,
task selection, seller vs. buyer incentives — are not adjudicable from these sources.

---

## Warning signs the call is going wrong

- **One bar for everything** — no tier named, no consequence class stated (Rubric 1).
- **Checklist items nobody can substantiate** — violates Google's disaster-derivation rule;
  engineers will sidestep the process and the rubric rots.
- **Averaged section scores** — a great model score hiding zero monitoring; ML Test Score scores
  the minimum for a reason.
- **A proxy metric standing in for ground truth** — DoorDash: acceptance rate is "a valuable
  product telemetry, but a weak benchmark label"; their benchmark deliberately includes benign
  PRs "so the benchmark can measure restraint... a reviewer that's loud on clean code is its own
  failure mode."
- **A gray-area call with no written option space, no compounding arithmetic, no priced sides,
  and no named residual** (Rubric 4 skipped).
- **Green metrics used to dismiss expert unease** — the exact shape of the sycophancy launch,
  self-adjudicated as "the wrong call."
- **Cost weighted as the predominant factor** — Siemiatkowski's own diagnosis of the Klarna
  decision he reversed.
- **Per-step accuracy quoted where the user experiences the compounded product** — 0.9⁵ = 59%
  (Honeycomb); 10 steps at 10% error = 65% compounded failure (Parcha).
- **A failure answered with a resolve-to-do-better** instead of a structural criterion — Hylak's
  bandaid test.
- **Unlimited or flat pricing on agentic workloads** — Cursor's mechanism and Embiricos's lesson
  point the same way.

---

## Decision summary

1. **Tier first.** Consequence class → rigor level (Mercari: PII/revenue/damage → top tier;
   default to the middle tier in the gray area). Match review depth to the tier and check the
   review is worth its price (Anthropic's worth-it rule).
2. **Run the survive-production catalogs** — PRR's six axes, question+action checklist items,
   min-of-sections scoring, demonstrated (drilled) recovery.
3. **Add the generative/agentic extensions** — orchestrator in scope (Azure), per-action risk +
   dry-run + deterministic final-answer scoring (Google SRE), SLOs over unit tests (Honeycomb),
   the three enterprise factors scored separately, latency/cost as a survivability axis (Manus),
   and gate-erosion detection plus the plan-first rule when the builder was an agent (Q3.7).
4. **Curate the rubric itself** — every item substantiated by a prior incident, concrete, light
   enough that engineers don't sidestep it (Google, AWS).
5. **Make gray-area calls as arithmetic plus a named residual** — option space, compounding,
   priced sides, residual stated, configuration where customers differ, escalation criteria
   written into the agent.
6. **When taste must gate a launch, proceduralize it rather than out-vote it** — OpenAI's
   post-sycophancy commitment: qualitative signals block launches "even when metrics like A/B
   testing look good."
7. **Record which side of the four open disagreements you're betting on**, and what evidence
   would flip you.

**Out of scope:** deployment scoping, rollout mechanics, and owning the release path (that is
owning-deployments-end-to-end); defining success metrics, eval criteria, and what "good" looks
like for the product (that is defining-what-good-looks-like).
