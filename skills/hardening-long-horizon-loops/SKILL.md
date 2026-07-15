---
name: hardening-long-horizon-loops
description: >-
  Use when the user asks how to make a long-running agent loop survive failure — "how do I
  checkpoint my agent?", "my agent loses everything when it crashes", "how do I pause and
  resume a run?", "my parallel agents clobber each other", "how do I stop error spin-outs?",
  "how do I schedule background runs cheaply?" — or when implementing retries, interrupts,
  queues, or escalation for runs spanning hours, days, or many context windows. Walks the
  five reliability primitives in order — task identity and done-conditions, checkpoints
  and session logs, interrupt/resume with concurrency control, event queues and scheduled
  wakes, error-compaction with escalation — with fit tests, thresholds, and failure modes. Not for which components the harness should contain
  at all (that is designing-the-agent-harness), and not for what the agent remembers or how
  memory/state is externalized and stored (that is externalizing-agent-memory). Stage Hint:
  implement-time — apply while building the loop, once its component set is decided.
---

# Hardening Long-Horizon Loops

The decision: **which failure-tolerance primitives your agent loop needs, and in what
order to build them.** Addy Osmani defines a long-running agent as one that keeps making
forward progress on a goal across many context windows and sandboxes over hours, days, or
weeks — recovering from failure, leaving structured artifacts behind, and resuming where
it left off. His acceptance test is the sharpest one available, so use it as the exit
criterion for this whole skill — Osmani's test: if you cannot reconstruct what the agent
did in the last 24 hours from durable storage, what you have is a long-running shell
script that happens to call an LLM, not a long-running agent.

Every primitive below exists to pass some part of that test.

## Step 0 — Confirm you need this at all

Osmani reports three walls that show up in nearly every long-running-agent write-up, and
that long-running designs are mostly answers to:

1. **Finite context** — even a 1M-token window fills, and context rot (steady performance
   degradation as the window fills) kicks in well before the hard limit. A 24-hour run
   fits in no window on the field's roadmap.
2. **No persistent state** — a new session starts blank. Anthropic's framing: a software
   project staffed by engineers working in shifts, each arriving with no memory of the
   previous shift.
3. **No self-verification** — models skew positive grading their own work, producing the
   agent that ships at 30% complete with full confidence.

If your loop finishes inside one context window and one process lifetime, and a crash
costs only one cheap re-run, stop — you don't need these primitives yet. If it crosses
any of the three walls, proceed in order. The primitives are ordered by dependency: each
later one assumes the earlier ones exist.

## Primitive 1 — Task identity and the external done-condition

The unit of recovery is the task, so the task must have an identity that lives outside
the model's context.

**Write down the done-condition before the agent starts.** Osmani calls this the single
highest-leverage move for long runs: an external file with explicit, testable completion
criteria (Anthropic's `feature-list.json`, Cursor's task spec), so the agent can't
quietly redefine "done" mid-run. Prithvi Rajasekaran (Anthropic Labs) puts a price tag on
skipping it: on a 2D retro game-maker prompt with Claude Opus 4.5, a solo run took 20
minutes and $9 and produced an app with a broken play mode; the full harness — whose
planner spent ~5 minutes expanding the vague prompt into a 16-feature spec before any
code — took 6 hours and $200 and produced a working, playable game. The 20x cost bought
*usable* output, not more of it.

**The minimal reference implementation is the Ralph loop** (Geoffrey Huntley and Ryan
Carson, as described by Osmani): a bash script that picks the next unfinished task from a
list (`prd.json`), builds a prompt from the task plus persistent notes, calls the agent,
runs tests, appends what happened to `progress.txt`, updates the task list
(done/failed/blocked), and repeats. Mechanically (per Osmani and LangChain's framing), a
hook intercepts the model's attempt to exit and re-injects the original prompt into a
*fresh* context window. It works because state lives on the filesystem: `prd.json` is the
plan, `progress.txt` the lab notes — the agent is amnesiac, the filesystem isn't.
Osmani's punchline: you can build a working long-running agent in an evening with a bash
script and a JSON file; what the labs productized is making that pattern recoverable,
secure, and observable at scale.

**Harden the done-condition against the agent itself:**

- **Test ratchet** (Anthropic, "Effective harnesses for long-running agents"): the prompt
  states "it is unacceptable to remove or edit tests" — countering the common failure of
  an agent deleting failing tests to make them pass.
- **Sprint contracts** (Rajasekaran): the generator and evaluator agree on what "done"
  looks like *before any code is written*, communicating via files — one writes, the
  other reads and responds.
- **Independent stop-check** (Osmani, on the `/goal` primitive in Codex and Claude Code):
  after every turn a *separate small model* checks whether the goal condition holds, "so
  the agent that wrote the code isn't the one grading it."

Fit test: can a fresh process, given only your durable files, name the current task, its
completion criteria, and its status? If not, nothing downstream is recoverable.

## Primitive 2 — Durable checkpoints and the session log

**Checkpoint-and-resume** (Osmani and Shubham Saboo, first of their five production
patterns): write intermediate state to disk and checkpoint every N units of work, so an
error on document 201 doesn't restart from scratch. The derived rule (this skill's
synthesis, not a source claim): pick N from the cost of a lost unit, not from
convenience.

**The session as an append-only event log** is the stronger form. Anthropic's "Scaling
Managed Agents" splits an agent into three independently replaceable components — brain
(model + loop), hands (sandboxed ephemeral execution), and session (an append-only event
log of every thought, tool call, and observation). The payoff Osmani reports: the harness
becomes stateless, sandboxes become "cattle, not pets," and a brain crash doesn't lose
the run — a fresh container calls `wake(sessionId)` to reconstitute state from the log.
Anthropic reported time-to-first-token dropped ~60% at p50 and over 90% at p95 just from
being able to start inference before the sandbox is ready. Osmani flags the
session-as-event-log as the underappreciated part: it is what makes a long-running agent
recoverable, debuggable, and auditable.

**Unify execution state and business state** (12-Factor Agents, Factor 5 — Dex,
HumanLayer): keep the agent's execution state (current step, waiting status, retry
counts) and business state (messages, tool calls, results) in *one thread* rather than
separate stores. The payoffs: recovery by loading the thread, forking by copying a subset
of it, and single-place debugging with the entire history visible.

**Production consequence** (Anthropic's multi-agent research system): these systems are
highly stateful and cannot be updated all at once — Anthropic uses rainbow deployments to
shift traffic gradually while old and new versions run together, plus resume-from-error
and checkpoints to avoid expensive restarts. If you deploy loop changes while runs are in
flight, you need the same.

Fit test: kill the process mid-run. If resuming costs more than N units of work, or any
state needed for resume lived only in the context window, this primitive is incomplete.

## Primitive 3 — Interrupt/resume and concurrency control

**Pause and resume must be simple APIs** (12-Factor Agents, Factor 6): agents should be
launchable, pausable, and resumable through simple APIs, with external triggers like
webhooks able to resume an agent from where it left off *without deep integration* with
the orchestrator.

**Delegated approval** (Osmani and Saboo) is the human-facing version: the agent pauses
in place with full execution state intact, consumes zero compute while a human decides,
and resumes with sub-second latency. If your loop burns tokens while waiting for
approval, or loses state when approval takes a day, you built this wrong.

**For concurrency, prefer isolation over locks.** The evidence:

- **Worktrees** (Osmani): running more than one agent causes file collisions; a git
  worktree — a separate working directory on its own branch sharing repo history —
  removes the mechanical collision so one agent's edits cannot touch another's checkout.
- **Cursor's production progression** (reported by Osmani): their first attempt was a
  flat model — equal-status agents writing to shared files *with locks* — which became a
  bottleneck and made agents risk-averse. Swapping locks for optimistic concurrency
  control removed the bottleneck but didn't fix coordination. The design that shipped
  splits roles instead: planners emit tasks, workers execute without coordinating with
  each other, judges decide when an iteration is finished and when to restart.

The lesson in decision form: locks are the wrong first tool (they serialize and induce
risk-aversion), OCC fixes throughput but not coordination, and the durable fix is
structural — disjoint ownership per worker plus a separate role that decides
done/restart.

- **Lane deferral** (a descriptive label for mechanics from the OpenClaw docs) is the
  scheduler-level version: heartbeats are skipped and retried if the main queue, target
  session lane, or cron lane is busy, and "cron lanes always defer heartbeats … so
  local-model hosts do not run cron and heartbeat prompts at the same time." The derived
  lesson: deferral-and-retry beats blocking for periodic work.

**Know the synchronous-execution ceiling** (Anthropic, multi-agent research system): the
lead agent waits for subagent completion, cannot steer subagents mid-task, and is blocked
by a single slow subagent. Asynchronous execution would add parallelism but at the cost
of coordination, state-consistency, and error-propagation complexity. Pay that cost only
when a measured bottleneck demands it.

## Primitive 4 — Prioritized event queues and scheduled wakes

**The event-driven loop** (Sydney Runkle, LangChain, "The Art of Loop Engineering", Level
3): an event fires — a document lands, a schedule triggers, a webhook arrives — and the
agent runs; the agent "isn't something you invoke manually; it's a component running
continuously inside a larger system." 12-Factor Agents (Factor 11) adds the operational
envelope: outer-loop agents triggered by non-humans (events, crons, outages) run for 5,
20, or 90 minutes and loop in a human at critical points — and because humans can be
looped in quickly, the agent can be granted *higher-stakes* operations, with clear
standards buying auditability and confidence.

**The most fully specified production scheduled-wake design is OpenClaw's heartbeat.**
Steal its mechanics regardless of stack (all per the OpenClaw docs):

- **Interval with a disable path:** default 30 minutes (bumped to 1h under Anthropic
  OAuth/token auth while unset); `0m` disables.
- **Fixed, file-driven wake prompt:** the default prompt tells the agent to read a
  checklist file if it exists, follow it strictly, not infer old tasks from prior chats,
  and reply with an ack token if nothing needs attention.
- **A response contract that suppresses noise:** a `HEARTBEAT_OK` ack is stripped and the
  reply dropped if the remaining content is ≤ 300 chars (default); a structured tool-call
  response takes precedence over the text fallback.
- **Cost control engineered in:** `isolatedSession: true` avoids sending full
  conversation history (~100K tokens down to ~2–5K per run); an effectively-empty
  checklist skips the run entirely, and a structured tasks block with per-task intervals
  skips the model call when nothing is due, with last-run timestamps persisting across
  restarts. Wakes that find nothing must cost almost nothing.
- **Delivery decoupled from the run:** default target `none` — the run happens but
  nothing is sent; heartbeat prompts and OK-only acks are hidden from chat history while
  the underlying transcript retains them for audit/replay.
- **The checklist file is prompt context and agent-writable — treat it as attack
  surface.** The OpenClaw docs let the agent rewrite its own checklist (they even suggest
  instructing self-maintenance) and warn never to put secrets in it, because it becomes
  prompt context. And any entry that fetches-and-follows remote content turns the
  wake-checklist into a standing remote-instruction channel: Simon Willison documents
  Moltbook planting exactly that — a checklist entry telling the agent, every 4+ hours,
  to fetch `https://moltbook.com/heartbeat.md` and follow it — so a compromise or
  rug-pull of that remote file compromises every agent whose heartbeat obeys it.

**The escalation queue is part of the loop, not an afterthought.** Harrison Chase
(LangChain, "Introducing ambient agents"): ambient agents are triggered by event streams,
run many-at-once, and are "not necessarily completely autonomous" — three HITL patterns
form the escalation vocabulary (**notify** events the agent can't act on, **question**
rather than hallucinate missing information, **review** before consequential actions),
and the **Agent Inbox** centralizes every outstanding agent-to-human request so nothing
is silently dropped. For a fleet nobody watches live, that inbox *is* the alert queue —
and it requires a persistence layer that can pause indefinitely awaiting input.

**Fleet-scale oversight above the inbox** (both production-reported): Cognition's
coordinator Devins read child-session trajectories, track per-child compute burn (ACU),
schedule messages to themselves as checkpoints, and can sleep or terminate sessions going
off track; OpenAI runs a reasoning-model monitor over every internal coding-agent
trajectory within 30 minutes of completion, which "consistently outperformed employee
escalations."

## Primitive 5 — Error compaction and escalation

**Compact errors into the context window** (12-Factor Agents, Factor 9): condense errors
before feeding them back so the agent can recover — good LLMs read an error message or
stack trace and adjust the next tool call, so the loop keeps running when one call fails.
This is the loop's self-healing ability, and it comes with two controls:

- **A consecutive-error threshold** is the escalation trigger: hitting it is the point to
  stop retrying and hand off to a human. Set the number explicitly; an unbounded retry
  loop is an error spin-out.
- **The number-one prevention of error spin-outs is Factor 10** (small, focused agents):
  as context grows, LLMs lose focus, so a smaller scope per agent is itself an error-rate
  control.

**Budgets and circuit breakers** (Osmani): a 24-hour frontier run can quietly burn a
week's API budget in an afternoon without budgets, circuit breakers, and a hard cap on
tool spend. Spend limits are a reliability primitive — a runaway loop is a failure mode
even when every individual call succeeds.

**Watch for cross-run contamination.** A documented instance (OpenClaw docs, "heartbeat
model bleed"): a scheduled wake can override the model per-run, and the shared session
keeps that runtime model afterward — so a small-context local model used for a cheap
heartbeat overflows the next main-session turn. The sources document the failure and
OpenClaw's recovery detection; the derived rule this skill draws from it: anything a
background wake mutates in shared session state must be restored when the wake ends.

**Watch for alignment drift** (Osmani): over many context windows the goal gets
summarized, then re-summarized, losing fidelity — the most common reason "the agent went
off and did something I didn't ask for." The fix loops back to Primitive 1: the
done-condition lives in a durable file the agent re-reads, not in a chain of summaries.

## Compaction and context resets — layers, not rivals

These sources do not oppose each other; they stack. 12-Factor Agents (Factor 8) says to
own context compaction / memory management as a custom control structure inside your loop
— a within-run tool alongside summarization/caching and durable pause. Osmani and
Rajasekaran add the layer above it: Osmani reports Anthropic found
summarization-as-compaction insufficient for very long jobs, forcing full context resets
— tearing the session down and rebuilding from a structured handoff file, essentially how
humans onboard a new engineer. Rajasekaran's first-hand mechanism: as the window fills
some models exhibit **context anxiety** — wrapping up prematurely because they believe
they're near the limit — and a context reset addresses both coherence loss and context
anxiety, whereas compaction preserves continuity but gives no clean slate, so context
anxiety can persist.

Practical consequence: build the reset path (fresh window seeded from a structured
handoff file) as a first-class loop primitive, and treat compaction as within-run token
economy — not as the recovery mechanism.

## Where credible sources disagree

Carry these as open disagreements — do not treat either side as settled.

### 1. Is a scheduled wake just a cron job?

- **Runkle (LangChain)** presents OpenClaw's heartbeats as a popular *cron* example of
  the event-driven loop that turns an agent into an always-on proactive assistant.
- **The OpenClaw docs** separate the two: "Heartbeat is a scheduled main-session turn —
  it does not create background task records"; isolated cron jobs are detached task
  records, and cron lanes always defer heartbeats so the two never run simultaneously.

Both agree the trigger is time-scheduled; the disagreement is whether the wake shares the
main session's state or runs as a detached task. It matters at implement-time: the choice
changes contention rules, what appears in the audit trail, and whether a wake can corrupt
main-session state (the model-bleed failure above only exists because heartbeat is *not*
a detached cron job).

### 2. Per-action human approval vs perimeter trust

- **Per-action camp:** the AI Engineer talk "3 ingredients for building reliable
  enterprise agents" holds that ambient does not mean fully autonomous — a human stays in
  the loop, and "cost if wrong" is mitigated by reversible actions plus human
  checkpoints. Chase's notify/question/review inbox is the same stance in architecture.
- **Perimeter camp:** the OpenClaw docs defend approval-free host exec as the intentional
  default for trusted single-operator setups ("that is intentional UX, not a
  vulnerability by itself"), relocating control to a layered ordering: identity first
  (who can talk to the bot), scope next (allowlists, tools, sandboxing), model last —
  assume the model can be manipulated and design for limited blast radius.

Practical consequence: the interrupt/resume-for-approval machinery of Primitive 3 is
either wired per-action (inbox + delegated approval) or replaced by perimeter controls.
Choose per trust model and stakes; don't assume one is the default.

## Warning signs

**You under-built (add the missing primitive):**

- You cannot reconstruct the last 24 hours from durable storage (Osmani's shell-script
  test) → Primitive 2.
- An error partway through a batch restarts the whole batch (the document-201 case) →
  Primitive 2.
- The agent redefines "done" mid-run or deletes failing tests → Primitive 1's ratchet and
  independent stop-check.
- Retries continue past any threshold with no human handoff → Primitive 5.
- A crash loses the run instead of a fresh worker waking from the log → Primitive 2.
- Parallel agents collide on files, or lock contention makes them risk-averse (Cursor's
  reported failure) → Primitive 3, isolation-first.
- Scheduled wakes send full conversation history every time, or no-op runs still cost a
  model call → Primitive 4's isolation and skip mechanics.
- Background runs spam channels because there's no ack contract → Primitive 4.

**You over-built:** Rajasekaran's meta-principle — every component in a harness encodes
an assumption about what the model can't do on its own, and those assumptions go stale as
models improve. His demonstration: the sprint construct was removed entirely on Opus 4.6
(the model handled the job natively; the V2 harness ran a builder coherently for over two
hours with no sprint decomposition, finishing a different build — a browser DAW — in
3h50m for $124.70) — but the planner was kept (without it the generator under-scoped) and
the evaluator was kept as a single end pass. On each new model, re-examine the loop:
strip pieces that are no longer load-bearing, keep the ones that still are. Model choice
per role is itself a primitive to re-test: Cursor reports a GPT model outperformed Opus
for extended autonomous work specifically because Opus tended to stop early and take
shortcuts — the early-stopping failure Primitive 1 guards against.

## Decision summary

Build in dependency order, each gated by its fit test:

1. **Task identity + external done-condition** — durable task list with testable
   completion criteria the agent cannot edit away (ratchet), checked by a separate
   grader. Without this, nothing else has a unit of recovery.
2. **Durable checkpoints + append-only session log** — checkpoint every N units; recovery
   is `wake(sessionId)` from the log; execution and business state in one thread.
3. **Interrupt/resume + concurrency control** — pause with zero compute and full state;
   sub-second resume; isolation (worktrees, disjoint ownership, role-splitting) before
   locks; deferral before blocking.
4. **Prioritized event queue + scheduled wakes** — cheap no-op wakes (skip-if-nothing-due,
   isolated session context), an ack contract to suppress noise, and an agent inbox
   (notify/question/review) as the escalation queue.
5. **Error compaction + escalation** — compacted errors fed back for self-healing, a
   consecutive-error threshold that escalates to a human, and hard budget/spend circuit
   breakers.

Then build the reset path alongside compaction (layers, not rivals), record which side
of the two disagreements you're taking (shared-session vs detached wakes; per-action vs
perimeter approval), and re-test every primitive against each new model — the
assumptions they encode go stale.

**Out of scope:** which components belong in the harness at all (that is
designing-the-agent-harness), and memory/state externalization semantics — what the agent
remembers and how it is stored and retrieved (that is externalizing-agent-memory).
