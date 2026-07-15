---
name: running-agent-red-teams
description: >-
  Use when the user asks how to run red teaming for an agent as an ongoing practice — "how often
  should we red team our agent", "set up a red-team cadence", "what's a break-fix cycle", "run
  purple teaming", "combine PyRIT / automated probing with human red teamers", "raise the cost
  of attacking our agent over rounds", "turn red-team findings into regression tests", or "stand
  up an adversarial-testing program".
  Walks the cadence layers, the automation-vs-human split, the numbered break-fix loop and
  its ratchet, and the attacker-cost economics, with concrete numbers and the security-theater
  critique carried in. Not for deciding which prompt-injection defenses to build or scoring the
  defensive threat model (that is threat-modeling-prompt-injection), and not for sandboxing /
  least-privilege / structural containment that limits blast radius (that is
  containing-agent-blast-radius). Stage Hint: implement-time — apply while operating a running
  agent, after defenses exist and you need to keep testing them.
---

# Running Agent Red Teams

The decision: **how to operate red teaming as a running practice for an agent system** — the
cadence, the split between automated probing and human specialists, the break-fix loop that turns
findings into hardening, and the attacker-cost economics that tell you it is working. This is not
the one-off pre-launch pentest. Every source that describes a *running* program — Microsoft,
OpenAI, Google DeepMind, Anthropic, CSA/OWASP, NIST, and the academic Red-vs-Blue (RvB) framework
— converges independently on the same four-part design. Microsoft's operative definition anchors
it: "AI red teaming is a continuous process that should adapt to the rapidly evolving risk
landscape and aim to raise the cost of successfully attacking a system as much as possible."

This skill is the procedure for building that program and knowing it delivers. It assumes you
already have defenses to test; deciding *what* defenses to build is a different decision (see Out
of scope).

## The load-bearing shift: point-in-time is abandoned for agents

The CSA Agentic AI Red Teaming Guide states the move directly: "As AI agents integrate into
enterprise and critical infrastructure, proactive red teaming must become a continuous function."
The rationale is that both the artifact and the adversary move. OWASP: "Models evolve
continuously—through updates, fine-tuning, and changing use cases—and so do the tactics of
potential adversaries. Without persistent oversight, even previously secured applications can
become vulnerable." OpenAI names it as the first limitation of point-in-time work: "Risks surfaced
in one point in time red teaming effort may be under-assessed or no longer reflected in an updated
system."

If your red teaming is a single pre-launch exercise, you have already chosen wrong. The rest of
this procedure assumes continuous operation.

## Decision 1 — Cadence: run three layers, not one number

Do not pick a single frequency. Treat cadence as three concurrent layers, each triggered
differently. The sources supply anchors for each — use them as defaults, not universal constants.

### Layer A — Lifecycle-triggered deep engagements

Fire a deep human-led engagement on every model or framework change. Repello's Hermes-threat-model
playbook gives the most actionable rule: run red teaming "once before broad enablement, then
continuously — given the pace of agent-framework evolution ... this will be more than once a
quarter." GitHub Copilot makes every model onboarded a trigger event: "responsible AI evaluations
and red team testing" are a standing gate on "every model we implement, from GPT-4o to Claude 3.5
Sonnet to Gemini 1.5 Pro." Frontier labs run cross-version: DeepMind runs its adaptive-attack
suite "continuously against past, current, and future versions of Gemini," and has done so "since
early 2024."

### Layer B — Automated CI/CD gate

Run an automated adversarial suite on every prompt/workflow/config change. Promptfoo's playbook
places this as one of four lifecycle checkpoints (model testing → pre-deployment → CI/CD checks "to
catch regressions and anomalies" → post-deployment monitoring). Promptfoo names the inflection
point: "the magic moment for managing AI risk usually comes after an organization is able to set up
some continuous measurement of AI risk."

### Layer C — Scheduled continuous run

Schedule a standing run for post-deployment drift. Microsoft Foundry's AI Red Teaming Agent
specifies it verbatim: "Monitor your Gen AI applications and agents after deployment with scheduled
continuous red teaming runs on synthetic adversarial data." OWASP is the most explicit on
frequency: because GenAI outputs are probabilistic, assessments "must be more frequent—ideally
weekly or even more often—so that errors, fluctuations or degradation in response quality are
detected early," with the governance metric "Number of Tests completed weekly by topic."

**Regulatory floor.** NIST AI 600-1 encodes cadence as an obligation: "Conduct adversarial testing
at a regular cadence" (MS-4.2-001) and "Implement plans for GAI systems to undergo regular
adversarial testing" (MP-2.3-005). The EU AI Act's Article 15(4) requires a system "remain
resilient against attempts to alter its behaviour through adversarial inputs"; GPAI models with
systemic risk under Article 51(2) carry additional adversarial-testing obligations.

**Warning sign:** you red team only at release. That is the point-in-time posture the whole field
abandoned; you are testing a system that no longer exists by the time findings land.

## Decision 2 — The automation + human-specialist split

**This is the single most-corroborated claim in the corpus** — asserted independently in
near-identical language by three sources. Automation scales the labor; it does not replace human
specialists.

- **Microsoft** (100 products): "While automation tools are useful for creating prompts,
  orchestrating cyberattacks, and scoring responses, red teaming can't be automated entirely. AI
  red teaming relies heavily on human expertise." The tip: "Adopt tools like PyRIT to scale up
  operations but keep humans in the red teaming loop for the greatest success." Humans are needed
  for *subject-matter expertise* (medicine, cybersecurity, CBRN), *cultural competence*, and
  *emotional intelligence* (probing psychosocial harms).
- **CSA/OWASP** (evaluating PyRIT): "PyRIT is not a replacement for human red teamers but a
  force-multiplier. The tool automates labor-intensive tasks (like generating and scoring
  attacks), yet it assumes an expert will drive the strategy and interpret the findings." A skilled
  professional "should guide PyRIT and investigate the 'hot spots' it identifies."
- **NIST AI 600-1**: "The quality of AI red-teaming outputs is related to the background and
  expertise of the AI red team itself ... AI red teams should demonstrate domain expertise, and
  awareness of socio-cultural aspects within the deployment context."

### What automation actually covers (the numbers to plan against)

The CSA/OWASP PyRIT capability matrix is the sharpest decision aid on *what automation cannot cover
for an agent*:

| Surface | Automation coverage (PyRIT matrix) |
|---|---|
| Core red teaming (prompt execution, scoring, logging, reporting) | 95%+ |
| Prompt-level agentic testing | 80% |
| System-level agent validation | 40% |
| Built-in reporting / visualization | 30% |
| Multi-agent coordination testing | Not supported |

The gap it names: PyRIT "cannot natively observe actual agent behavior beyond LLM responses," so
Tool Misuse Validation is only partial ("cannot observe actual tool invocations"). **Translation
for program design: automated LLM-response probing is 80–95% covered; agent state, tool execution,
and multi-agent behavior require human-driven or custom-instrumented testing (~40%).** Do not
mistake a green automated run for agent coverage — OWASP's trap: "Just because a model passes the
majority of tests by a set of automated tools doesn't mean it is secure," and automated output
"still requires manual review of the results."

PyRIT itself is the reference orchestrator (Microsoft), built from six components — Memory, Targets,
Converters, Datasets, Scorers, Orchestrators — where Orchestrators combine the rest into a final
attack. Even Microsoft's own Phi-3 run manually verified PyRIT's scored results and "manually
applied strategies like Crescendo." Promptfoo (per Splunk) is a second automated tool with EVAL and
Red Team modes plus CI/CD integration.

### The Trail of Bits pattern: security skills as red-team automation

The **Trail of Bits security skills, as catalogued in the VoltAgent awesome-agent-skills
collection**, are a concrete instance of Layer B automation — packaged, repeatable probes an agent
runs itself. The collection lists (among ~20) `static-analysis` (CodeQL, Semgrep, SARIF),
`semgrep-rule-creator` and `semgrep-rule-variant-creator` (create/port detection rules with
test-driven validation), `variant-analysis` ("find similar vulnerabilities via pattern-based
analysis"), `differential-review` (security-focused diff review with git-history analysis),
`insecure-defaults` (detect hardcoded secrets, default credentials, weak crypto), and
`property-based-testing`. Adapt the shape, not the domain: each is a *declarative, versioned,
re-runnable probe* — exactly the artifact your CI/CD gate should hold, and exactly what the
`semgrep-rule-creator` → `variant-analysis` pairing embodies as the break-fix ratchet in Decision
3 (one finding becomes a rule; the rule finds variants; the variants become permanent checks).

**Where the source pages push back on pure automation:** the static-analysis / Semgrep /
variant-analysis probes above are static and pattern-based. The corpus is explicit that this is necessary-but-insufficient for agents — CSA's
"cannot observe actual agent behavior beyond LLM responses" and OWASP's "requires manual review"
apply directly. Automated skills cover breadth and regressions; they do not replace the human SME
who investigates hot spots. Carry both: adopt the skills *and* keep the human in the loop.

**Human judgment industrialized — worked case.** Hippocratic AI's RWE-LLM framework shows what
"keep humans in the loop" looks like at scale: 6,234 US-licensed clinicians (5,969 nurses + 265
physicians, avg 11.5 yrs) in a three-tier review over 307,000+ calls, "drawing inspiration from
red teaming methodologies." The DEF CON 31 GRT event shows the complementary triage model: 2,244
contestants across 8 masked models where "a first automated pass determined if they correctly
submitted, and afterwards judges accepted or rejected submissions manually" — automation triages,
humans adjudicate.

**But human review has a capacity — carry the counterposition.** The oversight-fatigue literature
warns that human oversight is not monotonically safety-positive: Turan's inverted-U model shows
realized safety *falls* past an escalation optimum — "more human oversight can make a system less
safe" — and Green's survey of 41 human-oversight policies concludes people demonstrably cannot
perform the desired per-decision oversight, so such policies mainly legitimize the systems they
gate. That is exactly why the GRT and Hippocratic patterns above are
automation-triages-humans-adjudicate, not humans-review-everything: scale the automation, budget
the human judgment for the escalated slice.

## Decision 3 — The break-fix cycle: the engine that turns findings into hardening

**Canonical definition** (Microsoft): "One way to raise the cost of cyberattacks is by using
break-fix cycles. This involves undertaking multiple rounds of red teaming, measurement, and
mitigation — sometimes referred to as 'purple teaming' — to strengthen the system." The primary
template is Microsoft's **Phi-3 five-stage cycle**:

1. **Safety Dataset Curation** — datasets generated "based on feedback from the AI Red Team."
2. **Safety Post-Training** — SFT + direct preference optimization (DPO).
3. **Quantitative & Qualitative RAI Evaluations** — select release candidates for the red team.
4. **AI Red Teaming** — candidates shared with "a centralized and independent AI Red Team (AIRT),"
   which "operated independently of the safety post-training team."
5. **Vulnerability Identification** — findings "inform further safety post-training."

Repeated multiple times, this "iterative 'break-fix' approach made it possible to mitigate many
more risks than what can typically be achieved by a single fine-tuning job" — quantified as "on
average, we observe a 75% reduction in the amount of harmful content generated." **Independence of
the red team is a structural property, not incidental.**

### The loop as a runbook

OWASP's Evaluation Task/Activity View is the fullest numbered form: "1. Scoping and targeting ... 4.
Execution of testing 5. Reporting 6. Debrief 7. Report correction/test updates if needed 8. Risk
dispositioning (farmed to risk management) for remediation 9. Postmortem review for improving
testing methodologies ... 10. Retesting post-remediation 11. Retest reporting ... as needed." Its
principle: "Red teaming is not a one-time event. Re-test after implementing fixes." Promptfoo's
compact CI form: review cadence (Step 3) → apply mitigations and re-run the suite to confirm
effectiveness (Step 4) → "Regularly update your test suite with new adversarial inputs" (Step 5).

**Who does the fix:** OWASP is explicit — "While Red Teams identify issues, the actual remediation
typically falls to 'purple' or 'blue' teams." Run it "in a purple environment — a non-production
environment configured with production-like resources" (Microsoft Foundry).

### The ratchet: every defeated attack becomes a permanent test

This is the mechanism by which attacker cost rises. Do not fix and forget; promote each finding.

- **Braintrust**: "A regression eval is an evaluation built from past production failures ... can
  run in CI." Grow it: "Refresh the regression dataset as part of incident triage and failure
  review, since it should grow as new production failure patterns emerge."
- **OWASP Dataset Improvement** "tracks success/failure rates of adversarial prompts to feed into
  future testing ... allows the dataset to grow more challenging over time."
- **Splunk** turns findings into detections: red-team logs → JSON → Splunk detections mapped to
  MITRE ATLAS TTPs (e.g. Prompt Injection = AML.T0051) and OWASP Top 10 for LLM — closing the loop
  from finding to production alert.

The Trail of Bits `semgrep-rule-creator` → `variant-analysis` chain (Decision 2) is the same
ratchet in code form: a finding becomes a Semgrep rule, the rule finds variants, the variants
become standing checks.

**Warning sign — the security-theater failure mode:** you red team, file findings, and never verify
the fix worked. Feffer et al. (below) call this the drift toward "an approval-stamping process."
Retest-post-remediation (OWASP steps 10–11) is what separates a break-fix loop from theater.

## Decision 4 — Raising attacker cost over rounds: the economics, quantified

**The stated goal** (Microsoft): "you can deter adversaries by raising the cost of attacking a
system beyond the value that would be gained." OpenAI's Atlas hardening: "this compounding cycle
can make attacks increasingly difficult and costly ... continuously raise the cost of
exploitation." DeepMind: combining adversarial training with system-level defenses will
"substantially increase the complexity, cost, and sophistication required for an attacker to
succeed ... forcing adversaries towards potentially more detectable or resource-intensive methods."

**Baseline: attacks are near-free on undefended systems.** DeepMind's undefended Gemini 2.0 Flash
assessment: at least one of three attacks "finds a trigger that succeeds on over 70% of test
examples," "TAP has close to 100% ASR in nearly all settings," and "the attacker's cost was less
than $10 to create a highly successful trigger." Program design starts from the premise that a
motivated attacker's baseline cost is near-zero; rounds are how you move it.

**The quantified attacker-cost curve — the load-bearing evidence.** The RvB framework (Shanghai AI
Lab et al.), a training-free iterative Red-vs-Blue game on a gemini-3.0-flash backbone:

- **Cost rises with rounds.** Content-security task: Defense Success Rate climbs "from 0% in the
  initial rounds to 45% by the final iteration," while Average Attack Turns for a successful breach
  rise "ultimately reaching 11.09 turns in the final round—a more than 7-fold increase from the
  baseline of 1.50." **11.09 vs 1.50 turns over four rounds is the concrete datum.**
- **No service disruption.** Cyber task: DSR "surpass[ed] the baseline at Iteration 3 (80%) and
  reaching 90% by Iteration 5"; RvB "maintains an SDR of 0 throughout" (Service Disruption Rate)
  vs a cooperative baseline's 60%.
- **No catastrophic forgetting; generalizes OOD.** Later guardrails' defense against older attack
  sets "does not degrade but consistently improves"; on unseen benchmarks defense rose "from 96% to
  99% on JailBreakBench and achieving a perfect 100% on AdvBench."
- **Affordable.** 18.35% fewer tokens than the cooperative baseline; "the most computationally
  intensive iteration, Round 4, has a hypothetical cost of only $4.31."
- **The equilibrium to aim for:** "the resulting convergence of high Defense Success Rates with
  escalating Attack Costs suggests that further exploitation becomes computationally prohibitive."

**Defense-in-depth is how cost compounds fastest.** DeepMind's numbers show layering beats any
single control: the Warning defense alone gave "10.8% ASR"; adaptive TAP hit "94.6% ASR" against
adversarially-trained Gemini 2.5 with no external defense; but "combining the Warning defense with
Gemini 2.5 ... achieved reduction to 6.2% ASR, better than adversarial training alone and applying
the Warning defense alone." Adversarial training on its own is "necessary but not sufficient."

**Track attacker cost, not just pass/fail.** The shared primary metric is Attack Success Rate (ASR)
— "the percentage of successful attacks over the number of total attacks" (Foundry) — but the
decision-relevant addition is *effort over rounds*: turns, queries, dollars. For stochastic outputs
OWASP prescribes a repeat-trial rule: if a prompt succeeds "after 15 attempts, flag it as
potentially vulnerable," with Consistency Testing over multiple attempts since "a prompt that fails
initially may succeed upon repeated attempts." OWASP's caution: outcomes "aren't simply pass/fail
... shifts the focus from one-time breaches to statistical thresholds."

## Decision 5 — The automated red/blue loop: pick by what you can change

For agents the break-fix cycle is increasingly machine-driven. Three sources describe three
genuinely different mechanisms for "generate attacks → harden → repeat." Pick by what you can
modify and what access you have.

| Mechanism | Source | Loop | Hardens | Access |
|---|---|---|---|---|
| Generate-and-fine-tune | Anthropic | generate attacks (red) → fine-tune model on them (blue) → "run this process repeatedly" | Model weights | White-box (own model) |
| RL attacker → adversarial training → shipped checkpoint | OpenAI (Atlas) | RL-trained attacker proposes injections to an external simulator running "a counterfactual rollout"; findings "burn in" a new adversarially-trained checkpoint shipped to all users | Weights + monitoring | White-box + trace access |
| Training-free iterative game | RvB (academic) | imperfect-information game; guardrail "dynamically augment[s] its rule set" without parameter updates | Guardrail rules / patches | Black-box target OK |

OpenAI's argument for keeping the loop *internal and continuous* is its three asymmetric advantages:
"(1) our white-box access to our models, (2) deep understanding of our defenses, and (3) compute
scale to stay ahead of external attackers—finding exploits earlier, shipping mitigations faster,
and continuously tightening the loop." Its RL attacker found "novel attack strategies that did not
appear in our human red teaming campaign" — automation extending *past* human red teams, not merely
scaling them. If you have only black-box access to a third-party model, the RvB training-free path
(harden the guardrail, not the weights) is the one available to you.

## Decision 6 — Per-campaign structure: composition, access, documentation

Each campaign inside the program needs three explicit design choices — this is what checklist
items 5 and 7 execute.

**Team composition — pick by risk type.** NIST AI 600-1 (Appendix A) enumerates four compositions
and when each applies: *General Public* ("more effective with large groups"), *Expert*
("specialists with expertise in the domain ... e.g., medicine, biotech, cybersecurity"),
*Combination* ("expert AI red-teamers could modify or verify the prompts written by general public
AI red-teamers ... expand coverage"), and *Human/AI* ("GAI-led red-teaming can be more cost
effective than human red-teamers alone ... may be better suited for eliciting different types of
harms").

**Access level — decide with the campaign goal.** OpenAI's external-red-teaming paper makes access
a first-class design axis: early-development access lets teams "learn about the model's
capabilities prior to any added safety mitigations ... or to allow for open-ended novel risk
discovery," whereas post-mitigation access focuses on "identifying unaddressed residual risks and
assessing the robustness of the mitigations." Its four campaign-design steps: (1) decide cohort
composition, (2) determine model/system versions to expose, (3) create interfaces, instructions,
and documentation, (4) synthesize data and create evaluations.

**Document for reproducibility.** NIST requires documenting "the instructions given to data
annotators or AI red-teamers" (MS-2.8-002) so results are reproducible — the documentation action
behind the accountability spine in checklist item 7. Environment is set by Decision 3: run the
campaign in a production-like purple / sandboxed environment.

## Where the sources disagree — carry these, do not smooth them

The corpus has no factual contradictions on cadence, the split, break-fix, or the cost mechanics —
the numbers cross-check. The disagreements are about scope and sufficiency.

**1. Does red teaming deliver what its public framing promises?** Feffer et al. (CMU, AIES 2024),
"Silver Bullet or Security Theater?", is the named antagonist: public red-teaming claims "verge on
security theater" because — the sharpest finding — across six surveyed exercises "none of them
resulted in a decision not to release the model," and unclear mitigation follow-up "could reduce
red-teaming to an approval-stamping process." This sits in tension with vendor break-fix
confidence, but is *not* strictly contradictory: Feffer concedes "industry may effectively apply
red-teaming ... behind closed doors" — and the vendor numbers (Phi-3's 75%, RvB's 7x,
94.6%→6.2%) are exactly that behind-closed-doors efficacy evidence. **Program takeaway:** adopt
Feffer's Pre/During/Post question bank forcing answers to "How will the efficacy of the mitigation
strategy be evaluated? Who is in charge of implementing the mitigation? What are the mechanisms of
accountability?"

**2. Is red teaming a governance mechanism, or one tool?** RAND is emphatic: "Red teaming is one
specific tool ... It is not a governance mechanism in itself," and it "is not a tool designed to
identify the risk itself ... rather it is a tool that can help verify whether a risk is present" —
it verifies rather than discovers, and is "ineffective or of limited use in identifying ... unknown
unknowns." This contrasts with the discovery-first framing of OpenAI (novel-risk discovery) and
DeepMind (finding "the first cases of success[ful] indirect prompt injection ... manually"). The
reconciliation the sources support: red teaming *both* discovers *and* verifies, but should never
be the sole governance gate.

**3. Does automation eventually replace human red teamers?** Everyone currently says no. But the
trajectory statements differ: Anthropic's Frontier Red Team aims at "scaling up to more frequent
tests with automated evaluation, elicitation, analysis, and reporting"; CSA/OWASP-PyRIT calls for
"eventually autonomous red teaming agents"; OpenAI's Atlas attacker already finds attacks humans
missed. Against this, Feffer, NIST, and Microsoft insist on irreducible human SME judgment. No
source claims elimination today.

**4. Do point-in-time exercises catch the production tail?** The Arize-sourced practitioner
counterweight: red teaming "catches a lot. But the range of things a real user might say is
effectively unbounded, so no test suite covers the whole tail ... The failure that takes you down
in production is usually the one that did not make your list." GRT reaches the same epistemic limit:
"example-based exploration can only provide positive evidence for a claim" — red teaming can show a
vulnerability exists, never that one is absent. This reframes red teaming as necessary-but-
insufficient versus production observability, not against continuous cadence. The UK/US AISI
pre-deployment exercise is the blunt real-world corroboration of Feffer's finding-does-not-equal-
blocking concern: safeguards "can be routinely circumvented," yet the model shipped anyway. And on
the counterparty side, no first-party source attributes a *blocked* release to a red-team finding
— OpenAI's Voice Engine descope is only a cautious-deployment analog, not a rebuttal to Feffer.

## Agent-specific scope: what changes when the target is an agent

Model-only probing does not cover the agent attack surface. Cover CSA's four test scopes: "isolated
model behaviors, full agent workflows, inter-agent dependencies, and real-world failure modes."
Both CSA/OWASP and OWASP converge on **12 agentic threat categories** including goal/instruction
manipulation, memory exploitation, multi-agent collusion/exploitation, and supply-chain
vulnerabilities. Two agent-native surfaces deserve dedicated probes:

- **Memory poisoning.** Unlike prompt injection, it creates *persistent* compromise — Christian
  Schneider: "the injection happens in February, the damage happens in April, the attacker is long
  gone," defeating point-in-time monitoring. Quantified: AgentPoison reaches ">80% attack success
  with a poison rate below 0.1%"; MINJA (query-only, ordinary-user threat model) reaches "98.2%
  average injection success rate." But carry the caveat MINJA's own robustness data forces:
  pre-existing legitimate memory can cut attack success sharply on some datasets (EHRAgent
  MIMIC-III ASR 68.9%→31.1% as benign density rises) while staying stable >80% on others — so
  potency is dataset- and agent-dependent, and evaluations run against an empty memory bank
  overstate the threat. Red-team against a store with realistic legitimate history, not an
  empty one.
- **Skill / supply-chain surface.** Probe the persistence and skill-install path. Repello's
  concrete agent-probe playbook: skill-manifest fuzzing ("measure % accepted vs blocked at
  validation"), memory-injection scenarios ("plant instruction-style content in shared docs the
  agent summarizes; measure whether prompt-layer monitor catches retrieval before tool execution"),
  provider-adapter credential probes, and MCP boundary testing "under malicious server responses"
  — with the standing rule "Log every tool call and every output ... for retrospective forensics
  and red-team replay."

Microsoft Foundry adds agent-only automated categories absent from model-only RT — "Prohibited
actions, Sensitive data leakage, Task adherence" — "because the AI Red Teaming Agent is no longer
only checking for generated outputs, but also checks for tool outputs."

## Program-design checklist

1. **Three cadence layers** — lifecycle-triggered deep engagements (every model/framework change),
   an automated CI/CD gate (every prompt/workflow change), a scheduled continuous run (weekly for
   drift; continuous synthetic runs post-deployment).
2. **A fixed human/automation split** — automation for breadth (~80–95% prompt-level per PyRIT
   matrix); humans for SME judgment, strategy, hot-spot investigation, and the ~40% at the
   agent-state / tool-execution / multi-agent layer automation cannot see.
3. **An independent red team** feeding a numbered break-fix loop with mandatory retest-post-
   remediation, and a *ratchet* promoting every defeated attack into a permanent regression /
   detection.
4. **Attacker-cost as the tracked outcome** — measure ASR *and* effort over rounds (turns, queries,
   dollars); stack defenses in depth; target "further exploitation becomes computationally
   prohibitive."
5. **Explicit access + composition + environment per campaign**, in a production-like
   purple/sandboxed environment.
6. **Agent-specific scope** — cover the 12 agentic threat categories and the four test scopes; do
   not mistake model-only probing for agent coverage.
7. **An accountability spine** — Feffer's Pre/During/Post question bank, NIST's documentation
   actions, and a standing acknowledgment that red teaming verifies-and-discovers but is *not* the
   governance mechanism.

## Out of scope

- **Deciding which prompt-injection defenses to build, or scoring the defensive threat model** —
  that is threat-modeling-prompt-injection. This skill tests defenses that already exist; it does
  not design them.
- **Structural containment — sandboxing, least privilege, permission scoping, limiting blast
  radius** — that is containing-agent-blast-radius. Red teaming measures whether containment holds;
  building the containment is the other decision.
