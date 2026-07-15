---
name: designing-trust-calibrated-ux
description: >-
  Use when the user asks how an agent product earns trust at the interaction
  layer — "should the agent ask clarifying questions before a long run?",
  "should we show the agent's reasoning or citations?", "do we need a chat
  mode alongside the background/async mode?", "should we stream a live
  draft/preview mid-run?", or "why won't users delegate real work to our
  agent?" Walks four surface decisions — upfront clarification and
  research briefs, visible reasoning/citations vs verification burden, pairing
  interactive chat with async ambient modes (agent inbox,
  notify/question/review, notification discipline), and draft-first streamed
  previews vs single-shot output — with fit tests, thresholds, and open
  disagreements. Not for deciding WHICH actions require approval or how
  autonomy is staged and earned (that is staging-agent-autonomy) — this owns
  the interaction surface approvals render through, not permission policy. Stage Hint: spec-time — apply while specifying the product UX,
  before implementation.
---

# Designing Trust-Calibrated UX

The decision: **which interaction-surface patterns your agent product needs so users
actually trust it with delegated work — and which trust patterns quietly hand the work
back to the user.**

Two findings frame the whole decision. The Manus team, reporting from launching a
general-purpose autonomous agent, found the hard problems were **usability and
performance, not raw capability** — their two named core problems were "the agent is
costly and slow" and "users struggle to know what to do with it first." Their
"Capability Paradox": infinite capability creates usability friction, because the gap
between what is technically possible and what users can conceptualize or articulate
overwhelms the user's ability to form a request. And the AI Engineer talk "3 ingredients
for building reliable enterprise agents" names the emotional core: **"cost if wrong" has
an outsized effect in people's minds right now**, mitigated by two levers — make actions
easy to reverse, and keep a human in the loop. Every pattern below is a way of rendering
those levers on the product surface.

Run the four tests in order. Each is a yes/no design decision with fit criteria.

## Test 1 — Upfront clarification: is the run expensive enough to clarify first?

**The pattern.** Practitioner accounts of deep-research agent pipelines open with a
Scope phase: a chat model performs **iterative clarification because users typically
provide insufficient context**, then compresses the conversation into a focused
**research brief** that serves as the "north star" for the rest of the run. The BeOne
AI-agent white paper catalogs Clarification → Plan → Execute → Synthesize as the
simple, modular default architecture for research tasks, and lists among its
engineering best practices a **mandatory human review after planning and before
expensive execution**. One production deep-research team's second-generation pipeline
added exactly that: a human review/refinement step on the research brief before it
reaches the research supervisor.

**Why the threshold is real.** Anthropic reports its multi-agent research system uses
roughly **15x the tokens of a typical chat interaction** — at that cost, launching on a
misunderstood request is the single most expensive UX failure available. Harrison
Chase's ambient-agents framing gives the same rule from the other side: the **question**
pattern exists so the agent asks rather than hallucinates missing information.

**Fit criteria:**

- Run is long, expensive, or hard to redo → clarify first, emit a brief, and offer the
  user a review of the brief before execution starts.
- Run is short and cheap → do not gate it. The same practitioner account holds that the
  system should **adapt depth to request complexity: simple requests should not require
  10+ minute processing**. A clarification interview in front of a 30-second task is
  friction with no risk to offset.
- Users can't even form the request → clarification alone won't fix it. Manus's answer
  to the Capability Paradox is structured guidance: a **Chat Mode** as "a familiar
  interface for requirement clarification and iteration," plus **Playbooks** —
  templates that convert "you can do anything" into "here are known-good things to do,"
  directly countering choice paralysis.

## Test 2 — Visible reasoning and citations: who bears the verification burden?

**The pattern.** Anthropic's Claude Research pipeline ends with a dedicated
**CitationAgent** that attributes claims to sources. The BeOne white paper's best
practices include an **audit pipeline** checking the final report for hallucination,
citation presence, and source diversity. The production v2 pipeline above adds a
**Citation Check Agent** that verifies every citation matches the research notes
exactly. Outside research agents, Ramp's expense-approval agent ships **the reasoning
behind every decision** alongside the decision, and the model declares uncertainty and
escalates rather than bluffing — over 65% of approvals run autonomously under that
regime.

**The antagonist.** Atul (CTO of Filed, a tax AI company), in the talk "Chat and
citations won't save vertical AI," argues that **citations put verification back onto
the user**, who must review the agent's work item-by-item — "extra work" that breaks
the delegation promise in the verticals he names: healthcare, legal, taxes.

**A workable reconciliation** (this skill's synthesis, not a sourced rule): citations build trust when
**the system verifies them and the user samples them**; they destroy the delegation
value when they are homework the user must complete for the output to be usable. Ask
two questions at spec time:

1. Is the citation machine-checked before the user sees it (the Citation Check Agent /
   audit-pipeline pattern), or is the user the checker?
2. Is the user qualified and willing to verify? A clinician reviewing a differential is
   a different surface than a taxpayer being asked to re-derive their own return.

If the answer to both is "the user does the checking," you have not built a trust
surface — you have re-priced the user's own labor as the product's safety margin.
Visible reasoning (Ramp-style: the *why* shipped with the decision) is cheaper for the
user to consume than raw citations, because it can be read rather than re-derived.

## Test 3 — Paired interactive and asynchronous modes: is chat the on-ramp or the destination?

**The pattern.** The strongest product accounts pair a synchronous surface with an
asynchronous one, and are explicit about which is primary:

- **Manus** pairs Chat Mode (clarify, iterate) with autonomous execution, and frames
  chat as **an on-ramp to delegation, not the end state** — the team's desired
  outcome is a shift from human-AI chat interaction to **true task delegation and
  outcome-focused partnership**, under the first principle that autonomous agents are a
  paradigm shift **from AI as assistant to AI as executor**, with humans keeping
  strategic control while the AI handles execution.
- The enterprise-agents talk names the trend plainly: **synchronous agent →
  asynchronous agent**, while insisting **"ambient does not mean fully autonomous"** —
  background operation is a triggering property, not a removal of oversight. Thariq
  Shihipar (Anthropic) corroborates from the product side: the ability for the agent
  "to wake itself up and do work" is what he calls the unlock for the new wave of
  agents.
- **12-Factor Agents (Dex, HumanLayer), Factor 11:** trigger from anywhere, **meet
  users where they already work** — agents triggered by events and crons may run for
  5, 20, or 90 minutes, and when they reach a critical point they **loop in a human**
  for help, feedback, or approval. The payoff named: clear escalation standards buy
  auditability and confidence, which is what lets you grant the agent higher-stakes
  operations at all.

**The async surface has a required component: the inbox.** Harrison Chase's
"Introducing ambient agents" (Jan 2025) defines the escalation vocabulary — **notify**
(flag events the agent can't act on), **question** (ask rather than hallucinate),
**review** (approval before consequential actions) — and the **Agent Inbox**, a UI
modeled on email + ticketing that centralizes every outstanding agent-to-human request
**so nothing is silently dropped**. Its architectural requirement is persistence: the
agent must be able to pause indefinitely awaiting input. LangChain's Deep Agents
material gives the surface its verb set — four human decision patterns over a proposed
action: **approval, edit, reject, respond** (the first three act on a proposed action;
respond is the agent pulling the human in when blocked). Mechanically, one production
browser-agent design implements these gates as three human-in-the-loop tools (guidance,
credentials, confirmation) that pause execution on call and resume when the human
responds (LangGraph interrupt / `Command(resume=...)`).

**Notification discipline is part of the design, not an afterthought.** The OpenClaw
heartbeat docs show a production ambient loop engineering silence: a `HEARTBEAT_OK`
acknowledgment token is stripped and **the reply is dropped entirely if the remaining
content is ≤300 characters**, and heartbeat prompts and OK-only acks are hidden from
the chat UI while the underlying transcript retains them for audit and replay — ambient activity is
audit-visible but socially invisible. An async agent that surfaces every no-op run
trains users to ignore it; one that hides its activity from the audit trail can't be
trusted at all. Spec both: suppress the noise, keep the record.

**Fit criteria:** ship both modes when the product's value is delegation (executor
framing) — chat for requirement formation, async for the work itself, an inbox for the
escalations. Ship chat-only when the task is genuinely conversational. The failure
smell is chat becoming the destination: if users must babysit a conversation to get
output, you built an assistant and priced it like an executor.

## Test 4 — Streamed previews: draft-first or single-shot?

This one is a genuine architectural disagreement, and the UX question rides directly
on it, because **only a draft-first architecture has anything to show mid-run.**

- **Single-shot position** (a practitioner deep-research pipeline account): write the
  report in **one unified pass after research completes**, because parallel or
  incremental section-writing produces disjoint, poorly coordinated reports — the
  writing phase has coordination needs that multi-agent (and by extension incremental)
  generation fails.
- **Draft-first position** (TTD-DR, Google Cloud AI Research): existing deep-research
  agents plateau on complex long-form tasks; the fix is to start from a preliminary
  "noisy" draft and **iteratively denoise it interleaved with retrieval** — the draft
  is "an active participant in discovery, not just an output container," guiding search
  toward gaps in a bidirectional loop. Reported results: **69.1% / 74.5% win rates over
  OpenAI Deep Research** on LongForm Research and DeepConsult; draft-guided denoising
  raised cumulative search novelty by over 12 percentage points; and with only **9
  denoising steps** the evolving draft incorporated 51.2% of the final report's
  information and beat the ablation using the full 20 search steps without draft
  guidance by a 4.2% win-rate gap.
- **A production migration datapoint:** the deep-research team above moved from a v1
  single-shot Report Agent to a v2 **Draft Agent plus Draft Report Refiner** that
  iteratively refines the draft as new findings arrive — landing on the draft-first
  side after shipping the single-shot side.

**The UX reading:** if your runs are long (Test 1's 10-plus-minute, 15x-token regime)
and users are anxious about what they'll get, a draft-first architecture gives you an
honest streamed preview — the artifact the user watches *is* the artifact being built.
A single-shot architecture can stream activity (searches launched, sources found) but
not the deliverable. Do not fake it: showing a "preview" that is discarded and
rewritten single-shot at the end teaches users the preview lies. Choose the
architecture and the preview surface together, at spec time.

## The performance floor (prerequisite, not a pattern)

No trust surface compensates for a product that is too slow and expensive to use
regularly. Manus's performance layer — **2x execution speed, 5x computational cost
reduction** — is what the team credits with removing barriers to experimentation and
regular usage, generalized as a first principle: **performance optimization is a
prerequisite for moving an agent product from novelty to utility**. If users can't
afford to run the agent twice, no amount of clarification, citation, or preview will
make them trust the one run they get.

## Tradeoff axes

| Axis | Cost of too little | Cost of too much |
|---|---|---|
| **Upfront clarification** | Misaimed 15x-token runs; wrong deliverable after 10+ minutes | Interview friction in front of trivial tasks; users bounce before the run starts |
| **Citations / visible reasoning** | Unverifiable output; no trust anchor in high-stakes verticals | Verification burden shifts to the user; delegation promise broken (Atul/Filed) |
| **Human checkpoints on the surface** | Silent failures; no escalation path; nothing to audit | Oversight fatigue — see the disagreement below; attention is a budget, not a free resource |
| **Streamed preview** | Black-box anxiety on long runs | Coordination-broken incremental output (the single-shot camp's charge); or a preview that lies |

## Where credible sources genuinely disagree

Carry all three into your spec. None is settled.

### 1. More human checkpoints ≠ monotonically more safety

- **Checkpoints-everywhere position:** Sydney Runkle (LangChain) argues automation does
  not mean removing humans from the loop — she places one human checkpoint in each of
  four nested loop levels and holds that sensitive actions (financial transactions,
  database operations) require *live* human review.
- **Oversight-fatigue position:** Turan's oversight-capacity model shows an inverted-U —
  realized safety *falls* past the escalation optimum; "more human oversight can make a
  system less safe." Ben Green's survey of 41 human-oversight policies concludes people
  demonstrably cannot perform the desired per-decision oversight, so such policies
  mainly legitimize the systems they gate.

The positions reconcile only on *which* checkpoints and *how many*. For the interaction
surface, the practical consequence is that human attention is the scarce resource your
UX spends. The Agent Inbox's stated purpose is narrower — centralize every outstanding
agent-to-human request so nothing is silently dropped — but read alongside the fatigue
findings (this skill's inference, not the inbox's sourced rationale), it is how you
keep the real asks visible without per-action confirmation spam training users to
click through. (Deciding *which* actions gate is the adjacent autonomy-policy decision,
not this one — but the surface you design determines whether the checkpoints you do
have get real attention.)

### 2. Citations build trust vs citations re-assign the work

Anthropic's CitationAgent, the BeOne audit-pipeline practice, and Ramp's
reasoning-with-every-decision all treat visible evidence as the trust mechanism; Atul
(Filed) argues citations are the delegation promise breaking — the user becomes the
verifier. Both positions come from teams shipping in high-stakes verticals. The
resolution axis in Test 2 (system-verified vs user-verified citations) is a design
choice, not a settled fact.

### 3. Single-shot output vs draft-denoising

The practitioner pipeline account prescribes single-shot writing to protect coherence;
TTD-DR's results argue the evolving draft is what makes the research itself better, not
just previewable. One production team has shipped both sides in sequence (v1 → v2).
Decide per product, and note which bet you made and what evidence would flip you.

## Signs you chose wrong

- **Users don't know what to ask for first** — the Capability Paradox live in your
  product. Add Playbook-style templates and a chat on-ramp; more capability will make
  it worse, not better (Manus: capability breadth requires structured guidance to
  prevent choice paralysis).
- **Simple requests take 10+ minutes** — you gated everything behind the long-run
  ceremony instead of adapting depth to complexity.
- **Users re-verify every output item-by-item** — your citations shifted the work
  instead of removing it; the delegation promise is broken (Atul's charge).
- **Agent questions get silently dropped, or users are spammed by no-op runs** — you
  are missing the inbox, the notify/question/review vocabulary, or an ack-suppression
  contract like OpenClaw's ≤300-character drop rule.
- **Chat became the destination** — users babysit conversations to extract output. You
  shipped an assistant where the spec promised an executor (Manus's paradigm-shift
  framing).
- **Your preview lies** — the streamed draft is discarded and rewritten at the end.
  Pick a side of disagreement 3 and make the surface honest about it.
- **Trust patterns are compensating for cost** — users distrust the agent because they
  can only afford one run. That is the performance floor, not a UX problem.

## Decision summary

1. Price the run. Long/expensive/irreversible (the 15x-token, 10-plus-minute regime) →
   upfront clarification, a brief, and a human review of the brief before execution.
   Cheap → no gate; adapt depth to complexity.
2. Users can't form requests at all → Playbooks/templates plus a chat on-ramp, not more
   clarification questions.
3. Decide who verifies. Machine-check citations before the user sees them; ship
   reasoning with decisions (Ramp-style). If the user is the checker, you've re-assigned
   the work, not earned trust.
4. Pair the modes: chat for requirement formation, async for execution, an Agent Inbox
   (notify/question/review; approval/edit/reject/respond) so escalations are bounded and
   nothing drops. Engineer notification silence (ack suppression) and keep the full
   audit transcript.
5. Choose draft-first vs single-shot output *with* the preview decision — only
   draft-first architectures can stream an honest preview.
6. Verify the performance floor first: if the product is too slow or costly for
   repeated use, fix that before adding trust chrome.
7. Record which side of the three disagreements you bet on, and what evidence would
   flip you.

## Out of scope

The autonomy policy behind the surface — which actions require approval, how permission
gates are set, and how autonomy is staged or earned over time — belongs to
**staging-agent-autonomy**; whether the product should be an agent at all belongs to
**choosing-agent-architecture**. This skill owns only the interaction surface those
decisions render through.
