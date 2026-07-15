---
name: translating-performance-to-business
description: >-
  Use when the user asks how to translate agent performance into business metrics — "what
  business metrics should our agent report?", "what's a good resolution / deflection /
  containment rate?", "how should we define a resolution?", "is our solve rate good?",
  "what time-to-mitigation gain can an ops agent deliver?", "can this metric be gamed?",
  "our numbers look great but customers are unhappy" — or how field insight becomes
  priorities — "how do we route production feedback or customer complaints into the
  roadmap?", "how should field failures feed model and product priorities?". Walks through
  picking 1–2 top-line metrics per domain, anti-gaming definitions, benchmark bands, and
  the roadmap feedback channel. Not for defining the engineering quality metrics or rubrics
  (that is defining-what-good-looks-like), nor cost economics like per-query cost or spend
  budgets (that is budgeting-the-performance-envelope). Stage Hint: spec-time — apply while
  writing the spec's success metrics.
---

# Translating Agent Performance to Business Metrics

The decision: **which one or two business metrics the agent commits to, how each is defined
so it cannot be gamed, what bands to expect against published numbers — and how field
insight gets routed back into model and product priorities.** Engineering quality scores
(pass rates, judge scores, eval suites) do not speak the language a customer or an executive
buys with; this skill is the translation layer. Get it wrong and you either ship a metric
that can be inflated without helping anyone, or you drown in field feedback that never
changes what gets built.

## Step 1 — Pick one or two top-line metrics, jointly with the customer

Christopher Lovejoy (Anterior, clinical-reasoning AI serving US health insurers) is explicit
on both the count and the process: define the **one or two** metrics users care about most —
a collaboration between in-house domain experts and customers — rather than pursuing
comprehensive coverage. His per-industry map:

| Domain | Top-line business metric |
|---|---|
| Healthcare (medical-necessity review) | Minimize **false approvals** (unnecessary treatments) |
| Legal (contract analysis) | Minimize **missed critical terms/clauses** |
| Fraud detection | Prevent **dollar loss** from fraud |
| Education | Optimize **test-score improvements** |

Extend the map with the metric families production teams actually report:

- **Customer support:** resolution rate, deflection rate, containment rate, CSAT
  (Rasa's contact-center KPI formulas; Lyft; Intercom).
- **Ops/SRE agents:** time-to-mitigation (MTTM), incidents handled autonomously, developer
  hours saved (Microsoft's Azure SRE Agent Customer Zero program).
- **Coding-agent fleets:** PR merge rate (Cognition) — genuinely contested; see the
  disagreements section before committing to it.
- **Finance/trading agents:** outcome metrics — cumulative return, maximum drawdown,
  Sortino ratio. STOCKBENCH's finding is the argument: strong static-QA accuracy does not
  necessarily translate into effective trading behavior, so measure the outcome, not the
  answer.

**Pair a customer-centric signal with a business-centric one.** The best-documented
production practice is Intercom's Fin (via the Honeycomb case study): the root span of every
trace is a customer-centric signal — time from user message to first token rendered — with
**cost per interaction attached to every trace in real time** and correlated with cost per
resolution, their billing unit. Engineer Kesha Mykhailov's design principle: "combine a
customer-centric signal with a business-centric one... updated real-time and connected to
highly-detailed, low-level tracing telemetry." The cautionary tale from the same case study:
Intercom's **finance team spotted LLM waste in quarterly review before engineering had any
visibility** — if the business metric isn't on the engineering dashboard, someone else finds
it first.

## Step 2 — Write the anti-gaming definition for each metric

A business metric without an anti-gaming rule is an invitation to inflate it. Six rules,
each attested by a team that learned it:

1. **Deflection is not containment (Rasa).** Deflection = the agent didn't hand off.
   Containment = the customer didn't need more help within 24–48 hours. They are distinct
   and both must be tracked — "an agent can deflect while failing the user." The gaming
   signature: **high deflection + low CSAT = you're blocking access to help**, not
   resolving issues.

2. **Define resolution strictly (Lyft).** Lyft's resolution rate is deliberately defined as
   *solving the issue*, not blocking the user from support — a strict 35% resolution
   tracked alongside 65% deflection. Write the strict definition into the spec so nobody
   can later swap in the loose one.

3. **Distinguish confirmed from assumed resolution (Intercom).** Intercom counts a Fin
   resolution as either **confirmed** (customer affirms) or **assumed** (customer exits
   without asking for more), billed at $0.99 and retroactively reversible if the customer
   returns. Competitors attack exactly this seam: CloneDesk's founder claims 45–53% field
   performance versus the 76% Intercom markets, arguing the "didn't-escalate" definition
   overstates customer success by ~25–35 points (competitor-authored, unsourced figures).
   If your spec adopts an assumed-resolution definition, also report the confirmed-only
   number.

4. **Audit the denominator (the Intercom redefinition case).** Intercom's
   Automation Rate = Involvement Rate × Resolution Rate, with "Fin Involved" redefined to
   *exclude* "Fin Constrained" conversations where Fin never had the opportunity to answer.
   The denominator shrink mechanically raises Resolution Rate — Intercom's own worked
   example: 33% → 50% — while Intercom simultaneously asserts "the definition of a
   resolution is not changing." Rule: whenever a metric definition changes and the number
   improves, recompute under the old definition before celebrating.

5. **Acceptance telemetry only fills two of four confusion-matrix cells (DoorDash).**
   Against merge/acceptance rate as a fleet quality metric, DoorDash argues it cannot see
   missed bugs. Their alternative: an adjudicated ground-truth set (DashBench, 105 cases;
   severity-weighted recall 53.6% vs 30.7% baseline at $3.91/PR) plus **disagreement
   audits** between human feedback, production behavior, and agent judges. If you report a
   human-acceptance metric, budget for a periodic adjudicated audit of what it misses.

6. **The optimizer never grades its own work (Google's agent-quality flywheel).** Whatever
   proposes a fix never scores it, because a self-grading optimizer "learns to game the
   metric instead of improving the agent." Their AutoRaters case shows why blended scores
   deceive: a 0.80 task-success score hid an ignored-revision failure until a promoted
   `revision_honored` rubric made it countable (21% → 5%) — with the first-party caveat to
   "trust the deltas between runs more than any single number."

## Step 3 — Set expectations against published benchmark bands

Numbers to calibrate the spec against — treating every vendor-self-reported or internal
figure as a directional band, never a target:

**Customer support.**
- Rasa's benchmark bands: **70–80% deflection**, **CSAT 65–85%** for AI agents.
- Lyft: **35% strict resolution** (up from 10% since 2024), 65% deflection.
- Intercom's marketed figures are reported as 76% (per CloneDesk) and "up to 50%" (per
  Builts AI's test framing); third-party field measurements land lower: Builts AI's 60-day,
  4-client, 500-ticket test measured **38% average resolution**, and found **knowledge-base quality — not the AI — split clients
  into 47–52% vs 28–31% bands** (agency selling competing builds). The spread between
  marketed and field numbers is itself the lesson: spec against the field band.

**Ops/SRE.** Microsoft's Azure SRE Agent Customer Zero figures (~9 months, internal,
explicitly directional): **35,000+ incidents** handled autonomously, **50,000+ developer
hours** saved, Azure App Service time-to-mitigation cut to **3 minutes from a 40.5-hour
human-only average**, and 89% positive Azure Container Apps engineer ratings on RCA covering
90%+ of incidents. Microsoft frames the patterns as the transferable lesson, not the exact
metrics. Per the same source, the agent's biggest lever is **collapsing investigation time
under human approval, not removing humans** — engineers resume from a strong starting point
while still approving and deciding — so spec MTTM as time-to-engineer-ready-RCA, not
autonomous resolution.

**Coding fleets.** Cognition headlines Devin's PR merge rate at **67%, up from 34%** a year
earlier (first-party; see the DoorDash objection above). Uber's dev-tools presentation at
LangChain Interrupt claims AutoCover delivers **2–3x more test coverage in 50% less time**
versus industry tools, and that a **10% platform coverage increase equated to 21,000
developer hours saved** — the canonical hours-saved translation for an internal-tools agent.

**Clinical (the outcome-study gold standard).** The Penda Health / AI Consult study —
39,849 patient visits across 15 clinics, with *independent physicians*, not LLM judges,
rating visits — measured **16% fewer diagnostic errors and 13% fewer treatment errors**
for clinicians with the tool. When the stakes justify it, this is what a real business-
outcome eval looks like: measured in the deployed workflow, graded by independent experts.

**An online failure signal worth stealing.** Uber watches **average turns per session** as
a business-adjacent health signal — it jumped from ~4 to 15–20 when their support agent
broke (conference notes, secondhand but well-attributed).

## Step 4 — Wire the roadmap feedback channel

The translation map is half the decision; the other half is the channel that turns field
insight into model and product priorities. Six attested designs, roughly cheapest first —
pick by volume and by who holds the domain expertise:

1. **The fire-hose channel (Boris Cherny, Claude Code).** A single internal Slack channel
   running as "this fire hose, just nonstop," with fixes commented back to reporters — and
   production tool failures (repeated "failed to replace string" errors) becoming
   model-training signals. Fits orgs with intense internal dogfooding; does not scale past
   what a team can read.

2. **Complaint → eval (Jake Heller, Casetext/CoCounsel).** Every customer complaint becomes
   a new eval, so real failures eventually outnumber lab-invented ones. The cheapest
   durable channel: the field literally writes your regression suite.

3. **The domain-expert PM loop (Lovejoy, Anterior).** Plot the top-line business metric
   against failure modes — false approvals per failure mode — so a PM sees which failure
   modes cost the most and fixes those first. The PM prioritizes, tasks an engineer to
   raise a specific failure-mode dataset's score to a threshold (e.g. 10% → 50%), and
   decides go-live. Failure-mode labeling yields ready-made datasets drawn from production
   — more representative than synthetic data — and tooling for non-technical domain
   experts enables a same-day loop: production issue → analysis → fix → deployment.

4. **Triage-agent clustering (Cisco).** At 16M interactions/year: every thumbs-down or
   errored trace goes to a triage agent that clusters thousands of signals into **3–10
   real issues** — "not a thousand Jiras" — a coding agent drafts the fix, a human
   approves. Fits high volume where no human can read the stream.

5. **The business-metric-calibrated flywheel (Shopify Flow).** An LLM judge calibrated on
   hundreds of human annotations *and validated against production activation rate* — the
   business metric is a calibration input, not just a dashboard — auto-routing high scorers
   into the weekly retrain pool and quarantining low scorers; closed a 35% activation-rate
   gap in two weeks. Requires a business signal crisp enough to validate a judge against.

6. **The promotion guard (Braintrust).** Whatever the channel, promote **one representative
   case per failure-mode cluster** into the regression suite, not every failure — the
   overfitting guard that keeps the roadmap channel from flooding the eval suite.

## Where credible sources genuinely disagree

Carry these into the spec as open bets, not settled facts.

### Disagreement 1: Merge rate vs missed bugs as the coding-fleet metric

Cognition headlines **PR merge rate** (67% vs 34%) as the fleet quality metric; DoorDash
argues acceptance/merge telemetry "only ever populates two of the four cells" of the
confusion matrix — it cannot see missed bugs — and built an adjudicated benchmark instead.
Both positions are first-party and unreconciled. If you spec merge rate, spec the
adjudicated audit beside it.

### Disagreement 2: Whose resolution number is real

Intercom markets 76% resolution and asserts its redefinition changed nothing; CloneDesk
(competitor) claims 45–53% field performance and a ~25–35-point definitional inflation;
Builts AI's field test measured 38%. Every party is commercially interested. The usable
residue: the *definition* moves the number by tens of points, so the spec must pin the
definition before it pins the target.

### Disagreement 3: Perceived quality vs measured quality

In healthcare the two flatly diverged: Penda clinicians unanimously reported improved care
(75% "substantial"), and UCLA physicians' burnout improved under *both* scribe vendors in a
randomized trial — while UCLA's EHR telemetry showed a null efficiency effect for one vendor
(Nabla cut time-in-note 9.5%; DAX −1.7%, P=0.66) and the OHSU/MedStar simulation study
measured a mean **26.3% of key clinical elements omitted or erroneous** across five
platforms. Stakeholder satisfaction is a real signal, but it cannot stand in for the
measured business metric — spec both and expect them to disagree.

## Warning signs you translated wrong

- Headline metric up, CSAT down — Rasa's gaming signature: you're deflecting, not resolving.
- A metric definition changed and the number improved — recompute under the old definition
  (the Intercom denominator case).
- One blended score is hiding a regression — trust deltas between runs over any single
  number (Google).
- The finance team finds the cost or quality problem before engineering does (Intercom) —
  the business signal never made it onto the engineering dashboard.
- Field feedback flows in but model and product priorities never change — you built a
  complaint inbox, not a roadmap channel (contrast Cisco's 3–10-issue clustering and
  Shopify's weekly retrain routing, which both close the loop).
- Turns per session spikes while your quality scores hold steady (Uber's ~4 → 15–20 during
  an incident) — the business-adjacent signal saw what the eval didn't.

## Decision summary

1. Pick **1–2 top-line business metrics jointly with the customer** (Lovejoy) from the
   domain map: false approvals, missed clauses, dollar loss, resolution, MTTM, hours saved,
   outcome returns.
2. Pair a customer-centric signal with a business-centric one on the same telemetry
   (Intercom/Honeycomb).
3. Write the **anti-gaming definition** per metric: deflection ≠ containment, strict
   resolution, confirmed vs assumed, denominator audits, adjudicated audits beside
   acceptance metrics, no self-grading optimizers.
4. Spec targets against **field benchmark bands** (70–80% deflection, CSAT 65–85%; for
   resolution the band is definition-dependent — 35% strict resolution (Lyft) vs ~38–53%
   field-measured assumed-resolution (Builts AI, CloneDesk) — plus directional
   MTTM/hours-saved figures) — never against vendor marketing numbers.
5. Choose the **roadmap channel** by volume and expertise: fire-hose → complaint-to-eval →
   PM loop → triage-agent clustering → business-calibrated flywheel, with
   one-case-per-cluster promotion.
6. Record which side of the three open disagreements the spec bets on, and what evidence
   would flip it.

## Out of scope

Adjacent decisions this skill deliberately does not own: defining the engineering quality
metrics and eval rubrics themselves (that is defining-what-good-looks-like), and cost
economics — per-query cost, token spend, and budget envelopes (that is
budgeting-the-performance-envelope).
