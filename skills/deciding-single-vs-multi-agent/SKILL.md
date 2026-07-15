---
name: deciding-single-vs-multi-agent
description: >-
  Use when the user asks whether to split one agent into sub-agents or keep it monolithic —
  "should this be multi-agent?", "single agent or sub-agents?", "when do I split my agent?",
  "how many agents does this need?", "should the sub-agents run in parallel or one at a
  time?" — or when picking a multi-agent execution model (sequential, parallel-wait-for-all,
  fan-out/fan-in) or deciding what state lives in a durable supervisor vs stateless workers.
  Walks the split triggers (tool overload, branching prompts, context overflow), the
  read-heavy vs write-heavy test, token economics, execution-model fit, and the
  supervisor/worker state split, with failure modes per pattern. Not for the upstream "do we
  need an agent at all?" / agent-vs-workflow question (that is choosing-agent-architecture),
  and not for how you as an engineer parcel out work to your own coding agents (that is
  structuring-agent-delegation). Stage Hint: spec-time — apply while specifying the system's
  shape, before implementation.
---

# Deciding Single vs Multi-Agent

The decision: **one agent or several — and if several, which execution model (sequential,
parallel-wait-for-all, fan-out/fan-in) and where state lives (durable supervisor vs
stateless workers).** Prerequisite: you have already decided the task warrants an agent at
all; that upstream question is a different decision (choosing-agent-architecture).

The field's two landmark posts on this were published within weeks of each other in
mid-2025 and carry opposite titles — Cognition's "Don't Build Multi-Agents" (Walden Yan)
and Anthropic's "How we built our multi-agent research system." Harrison Chase (LangChain)
argues they are not actually in conflict: together they reveal *how and when* to split,
and this skill is that procedure. Both camps agree on one thing — the central challenge is
context engineering regardless of which side you land on.

## Step 1 — Default to one agent; demand a concrete trigger to split

Every source starts here. Do not split on architecture-diagram aesthetics.

- **OpenAI's Agent Cookbook:** maximize a single agent's capability — one model with the
  right tools and instructions in a loop — before moving to multiple agents. Its two named
  triggers for the move: **complex logic** (a prompt with so many branching statements it
  no longer scales) and **tool overload** (adding better names, parameters, and
  descriptions to yet more tools stops improving performance).
- **LangChain:** anecdotally, **5–10 tools is the sweet spot** for a single agent; beyond
  that the agent chooses poorly among tools. Single-agent systems break down for three
  reasons: too many tools, context growing too complex for the context window, and the
  need for multiple specialization areas (planner, researcher, math expert, coder) — for
  performance it is often better to split those specializations into separate agents than
  to cram them into one big prompt. The benefits it claims for splitting: modularity
  (easier to develop/test/maintain), specialization, and control over communication
  patterns.
- **Anthropic ("Multi-agent coordination patterns", Cara Phillips et al.):** multi-agent
  systems are only worth their overhead when they genuinely need **parallelism,
  specialization, or scope beyond a single context window**. The overhead is real:
  coordination cost, harder debugging, more failure modes.
- **The price tag (Anthropic research team):** agents use ~**4x** more tokens than chat;
  multi-agent systems ~**15x** more tokens than chat. Multi-agent requires tasks whose
  value justifies that cost. Cost-sensitive applications fail this gate immediately.

If none of the triggers fire, stop: stay monolithic. LangChain's progression advice is
explicit — start with a single-agent proof of concept and add multi-agent complexity only
when needed.

## Step 2 — Classify the task: read-heavy or write-heavy

This is the sharpest single test in the literature, and it is how Chase reconciles the two
opposing posts: **multi-agent systems that primarily read are far more manageable than
those that write, because read actions are inherently more parallelizable than write
actions.**

- **The write-heavy failure (Cognition):** Yan's illustration is a Flappy Bird clone split
  across two parallel subagents ("background with pipes", "controllable bird"). Each
  subagent, lacking the full picture, makes incompatible implicit decisions — one builds a
  Super Mario-style background, the other a bird in a clashing style — and the halves
  cannot be merged. His Principle 2: **actions carry implicit decisions, and conflicting
  decisions carry bad results.** Critically, the failure persists even when each subagent
  is given the previous agents' context; subagents that cannot see each other's in-flight
  work still diverge. His diagnosis: 2025-era agents lack humans' communication
  efficiency and cannot resolve conflicts through discourse the way humans resolve a merge
  conflict.
- **The read-heavy success (Anthropic):** a multi-agent research system with Claude Opus 4
  as lead and Claude Sonnet 4 subagents **outperformed single-agent Claude Opus 4 by
  90.2%** on Anthropic's internal research eval. On BrowseComp, **token usage alone
  explained ~80% of the performance variance** — the advantage is largely from spending
  more tokens effectively across parallel context windows. Inside that token-scaling
  analysis Anthropic compared levers: **upgrading the model acted as an efficiency
  multiplier delivering larger gains than doubling the token budget.** Since multi-agent
  pays off chiefly by scaling token spend, this skill's inference (not Anthropic's stated
  rule): check whether a model upgrade closes the gap before paying the multi-agent
  multiplier.
- **The synthesis rule:** Anthropic's own system splits along exactly this line — the
  multi-agent architecture handles the *research* (reading) phase, while writing the
  report is deliberately a **single main agent in one unified call**, because
  collaborative writing adds unnecessary complexity.

Fit summary (Chase + Anthropic converge):

- **Split works best:** breadth-first tasks pursuing multiple independent directions;
  high-value, heavily parallelizable problems exceeding one context window, with many
  complex tools; minimal inter-agent dependencies.
- **Split fails:** all agents need the same foundational shared context (synchronizing it
  is expensive and breeds divergent assumptions); tasks are tightly coupled or sequential
  or need real-time coordination — current LLMs "are not yet great at coordinating and
  delegating in real time" (Anthropic); cost-sensitive work (the 15x multiplier). Both
  Chase and Anthropic note **most coding tasks have fewer truly parallelizable subtasks
  than research** — do not apply the research result to coding by category.

## Step 3 — Pick the execution model

### Sequential (single-threaded, or one-at-a-time sub-agents)

Cognition's recommended architecture: a **single-threaded linear agent** with continuous
context. It satisfies both of Yan's principles (share full traces; avoid conflicting
parallel decisions), sacrifices parallelism for context consistency, and is "simple but
effective for most production use cases" — it "gets you very far."

If you run an orchestrator whose sub-agents execute one at a time, know what you are
paying for: Anthropic warns that **unless explicitly parallelized, subagents run
sequentially — you incur multi-agent token costs without the speed benefit.** Sequential
sub-agents therefore need a non-speed justification: context isolation (each subagent gets
its own window and returns distilled findings, keeping the orchestrator's context focused)
or specialization.

- **Fit:** write-heavy work; tightly coupled steps; anything where decision coherence
  matters more than latency.
- **Failure mode:** none specific to the model itself — the risk is staying here when a
  genuinely breadth-first task is starving for parallel token throughput.

### Parallel, wait-for-all (synchronous fan-out)

Anthropic's research system executes **synchronously**: the lead agent fans work out, then
waits for every subagent to complete before proceeding. The documented consequences: the
lead **cannot steer subagents mid-task** and is **blocked by a single slow subagent**.
Anthropic considered asynchronous execution and names its price: more parallelism, at the
cost of coordination complexity, state-consistency problems, and error propagation.

- **Fit:** breadth-first reads with independent partitions; results needed together before
  the next phase.
- **Communication discipline (Manus):** prefer sub-agents that return **only results** to
  a clean main-agent context over forking the full context into each sub-agent — "do not
  communicate by sharing memory; share memory by communicating."
- **Failure modes:** the orchestrator as **information bottleneck** — when subagent A
  discovers something relevant to subagent B it must travel through the orchestrator, and
  after several handoffs critical details get summarized away (Anthropic); tail latency
  set by the slowest worker.

### Fan-out/fan-in (parallel reads, single-writer synthesis)

The composite that both camps endorse: fan out the reading, fan in through **exactly one
writer**. Anthropic's system is the reference implementation — parallel subagents with
isolated context windows explore different aspects, then one main agent writes the report
in a unified call. Cognition's Principle 2 supplies the constraint: never fan out the
writes. A single agent can reconcile contradictory *findings* at synthesis time;
conflicting *write actions* (different coding styles, incompatible design patterns) "create
exponentially worse outcomes and are much harder to merge than conflicting inputs"
(Chase, quoting Cognition). One documented qualifier to the never-fan-out-writes rule:
Cognition's June-2025 description of Claude Code sub-agents (answer questions only, never
parallel work) is contradicted by the CCB whitepaper's later ~v2.x reading, in which
sub-agents write code in parallel inside isolated git worktrees — a year-apart evolution
suggesting parallel writes into disjoint, worktree-isolated file sets are a documented
mitigation, not a refutation of the rule.

- **Fit:** research, investigation, multi-source gathering feeding one artifact.
- **Failure mode:** letting decision-making leak into the fan-out. Manus draws the line
  precisely: context isolation is safe **only for information-gathering sub-agents that
  make no decisions** — isolated decision-makers make conflicting decisions.

### Beyond these three: the pattern menu and its selectors

Anthropic ("Multi-agent coordination patterns") catalogs five patterns —
generator-verifier, orchestrator-subagent, agent teams, message bus, shared state — and
recommends **orchestrator-subagent as the widest-coverage, lowest-overhead default**:
start with the simplest pattern that could work, watch where it struggles, evolve.
Selection follows **three structural questions**, not domain type or team preference:

1. **How long must workers maintain context?** Short, bounded, single-invocation subtasks
   → orchestrator-subagent. Subtasks that benefit from accumulated context across cycles
   → agent teams.
2. **How predictable is the workflow sequence?** Known in advance → orchestrator-subagent.
   Emerging from events, growing agent ecosystem → message bus.
3. **Do agents need each other's findings in real time?** Independent partitions combined
   at the end → agent teams. Findings must flow during execution → shared state — which
   also removes the coordinator as a single point of failure: in orchestrator and
   message-bus systems a coordinator/router failure halts everything, while shared-state
   agents keep reading and writing if one stops (Anthropic).

Per-pattern critical failure modes (Anthropic): generator-verifier with **vague criteria**
rubber-stamps output — the illusion of quality control (and the pattern assumes generation
and verification are separable skills at all); agent teams with **shared resources** lose
the independence the pattern requires and produce edit conflicts; message bus fails
**silently** when the router misclassifies or drops an event — the system handles nothing
without crashing; shared state produces **reactive loops** that burn tokens without
converging. Anthropic's rule for all iterative patterns: **termination is first-class and
designed before the logic is written** — a max-iteration limit, a time budget, a
convergence threshold (no new findings for N cycles), or a designated
termination-decision agent. Reactive loops are behavioral problems that cannot be patched
after deployment.

The underlying decomposition principle (Anthropic): **divide work by what context each
agent needs, not by what type of work it does.** Multi-agent coordination is fundamentally
a strategy for keeping each agent's context window focused. The patterns also compose —
production systems are hybrids (orchestrator overall with shared state for one
collaboration-heavy subtask, etc.).

LangChain names the concrete inter-agent communication fork underneath these patterns:
one agent calls another either by **sharing a full state object** both write to, or by
**passing only tool-call results** (its supervisor vs supervisor-with-tools difference) —
converging with Manus's results-only preference above. Agents with different internal
states can share some state keys and keep the rest private, and a shared message list can
carry either every tool call plus final responses, or final responses only. And a caution
against over-fitting to any named menu: the architecture LangChain most often sees
reaching production is a **completely custom cognitive architecture** that borrows from
supervisor/hierarchical patterns but is specific to its domain.

## Step 4 — The durable-supervisor / stateless-worker split

Once split, decide what persists and what is disposable. Three production systems landed
on the same shape.

**Anthropic ("Scaling Managed Agents"): brain / hands / session.** Three independently
replaceable components: the **brain** (model plus harness loop), the **hands** (sandboxed,
ephemeral execution environments), and the **session** (an append-only event log of every
thought, tool call, and observation). The payoff: the harness becomes stateless, sandboxes
become "cattle, not pets," and a brain crash doesn't lose the run — a fresh container
calls `wake(sessionId)` and reconstitutes state from the log. Anthropic reported
time-to-first-token dropped **~60% at p50 and over 90% at p95** just from starting
inference before the sandbox is ready. Design consequence: **the durable thing is the
session log, not the worker.** Addy Osmani flags the session-as-event-log as the
underappreciated part — it is what makes the system recoverable, debuggable, auditable.

**Stateless vs persistent workers is a real fork (Anthropic coordination patterns).** A
*subagent* is spawned for one bounded task and terminates; a *teammate* (agent teams
pattern) stays alive across many assignments and accumulates domain familiarity — a
dependency graph, test patterns, deployment configuration — that one-shot dispatch cannot
replicate. Choose persistence only when subtasks are independent AND benefit from
sustained multi-step work (e.g., a codebase migration where each teammate owns one
service); persistence plus shared resources is the edit-conflict failure mode.

**Cursor/Anysphere ("Scaling long-running autonomous coding"):** their first attempt was a
**flat** model — equal-status agents writing to shared files with locks — which became a
bottleneck and made agents risk-averse; swapping locks for optimistic concurrency control
removed the bottleneck but didn't fix coordination. The production design splits roles:
**planners** (durable explorers that continuously scan the codebase, emit tasks, and can
spawn sub-planners), **workers** (focused executors that do not coordinate with each
other), and **judges** (decide when an iteration is finished and when to restart). Two
findings that argue against common assumptions: "a surprising amount of the system's
behavior comes down to how we prompt the agents" (against harness-or-model dominance), and
a **GPT model outperformed Opus for extended autonomous work** specifically because Opus
tended to stop early and take shortcuts — model-to-role matching is part of the design
surface.

**Anthropic Labs (Prithvi Rajasekaran, "Harness Design for Long-Running Application
Development"): planner / generator / evaluator.** The planner expands a 1–4 sentence
prompt into an ambitious spec; the generator builds one feature at a time; the evaluator
drives the *running* app via browser automation and fails a sprint on hard thresholds.
Measured on a 2D game-maker prompt with Claude Opus 4.5: a **solo agent ran 20 minutes for
$9 and produced a broken play mode; the full harness ran 6 hours for $200 (>20x cost) and
produced a working, playable game** after the planner spent ~5 minutes expanding the
prompt into a 16-feature spec. Two transferable disciplines: **sprint contracts** —
generator and evaluator agree what "done" looks like *before any code is written* — and
**all inter-agent communication via files** (one agent writes, another reads and
responds). Osmani's generalization of the same move: write the done-condition to an
external file before the agent starts, and separate the evaluator from the generator —
self-grading is the failure mode, even if it's the same model in different roles.

**The split is model-version-dependent.** Rajasekaran's meta-principle: every harness
component encodes an assumption about what the model can't do on its own, and those
assumptions go stale. On Opus 4.6 the sprint construct was **removed entirely** (the model
handled the job natively), the planner was **kept** (without it the generator
under-scoped), and the evaluator was reduced to a single final pass. Re-examine your
supervisor/worker split on every model upgrade: strip pieces that are no longer
load-bearing.

## Sizing the fan-out when a human is the merge point

If the spec has a human reviewing what the agents produce, the fan-out width is bounded by
that human, not by the runtime. Addy Osmani ("The Orchestration Tax", building on Richard
Seroter's line "you can't manage twenty agents successfully in your own brain"): starting
an agent is cheap, closing the loop — verifying and reconciling output — is expensive and
serial. Invoking Amdahl's Law, the serial fraction is the judgement, so adding agents
deepens the queue into the reviewer rather than raising throughput. His prescription:
**scale the fleet to the review rate** (backpressure), which for most people is a **low
single digit** of parallel agents; batch reviews; and never parallelize tasks where
judgement *is* the work. Seroter's framing: this is an architecture problem, not a
discipline problem — spec the bottleneck in, don't plan to out-grind it.

## Where credible sources genuinely disagree

Carry these into the decision; do not smooth them into consensus.

1. **"Don't build multi-agents" vs the 90.2% result.** Walden Yan (Cognition) holds that
   multi-agent architectures are the wrong way to build agents and that libraries like
   OpenAI's Swarm and Microsoft's AutoGen "actively push this incorrect pattern"; running
   multiple agents in collaboration "only results in fragile systems." Anthropic reports a
   multi-agent system beating single-agent Claude Opus 4 by 90.2% on its internal research
   eval. Harrison Chase's reconciliation — Cognition is describing write-heavy coding,
   Anthropic read-heavy research — resolves most cases, but the positions remain opposed
   as *defaults*: Cognition says rule out architectures that violate its principles;
   Anthropic ships one in production.
2. **Context isolation for decision-makers.** Manus discourages isolated contexts for
   decision-making agents ("multiple agents with isolated contexts make conflicting
   decisions") and holds isolation safe only for information-gathering sub-agents;
   Anthropic's research system relies on parallel subagents with separate context windows.
   The tension mostly dissolves under the read/write rule — Anthropic isolates only
   reading subagents, matching Manus's carve-out — but check which side of the line your
   sub-agents sit on before borrowing either design.
3. **Must collaborating agents see each other's traces?** Cognition's Principle 1 says
   share full agent traces and comprehensive state — and rule out architectures that
   don't. Google's A2A protocol is built on the opposite **Opaque Execution** principle:
   collaborating agents deliberately do NOT expose internal reasoning to each other. The
   scopes differ — Yan describes subagents jointly building one artifact inside one
   system; A2A targets delegation between independently built agents across team
   boundaries where trace-sharing is infeasible — but as defaults for inter-agent
   visibility the positions are directly opposed. Decide by scope: same artifact, same
   system → share traces; cross-boundary delegation → results-only interfaces.
4. **Is human review a hard cap on parallelism?** Osmani argues the right number of
   parallel agents is what one human can properly review — a low single digit — and treats
   skipping review as cognitive surrender. The anonymous CEO behind "10 Stages to 10x
   Agentic Coding Throughput" reports five parallel worktree agents landing roughly one
   commit per minute, run by a dispatcher agent whose JSON-log inspection took dispatch
   success to ~95%. They differ on a premise, not a number: the ten-stages author stops
   reading the code at all — removing the bottleneck by removing the review, exactly the
   move Osmani's argument forbids.

## Signs you split wrong

**Over-split (should have stayed closer to one agent):**

- Merged outputs embed incompatible implicit decisions — the Flappy Bird signature
  (Cognition). You fanned out writes.
- You are paying the ~15x token multiplier with no measured gain over a single agent —
  the value-justification gate (Anthropic) fails retroactively.
- Your sub-agents run sequentially anyway: multi-agent cost, no speed benefit (Anthropic).
- Your verifier's criteria are vague and it rubber-stamps everything — the illusion of
  quality control (Anthropic).
- Shared-state agents cycle without converging because termination was an afterthought
  (Anthropic).
- All your agents keep needing the same foundational context, and you spend your effort
  synchronizing it (LangChain's named failure condition).

**Under-split (the monolith is past its limits):**

- Prompt branching no longer scales; tool overload persists after cleaning up tool
  descriptions (OpenAI's two triggers).
- More than ~10 tools and the agent chooses among them poorly (LangChain).
- The task genuinely exceeds one context window, or is breadth-first and high-value with
  independent partitions — the profile where Anthropic measured +90.2%.
- Distinct specializations are crammed into one prompt and degrading each other
  (LangChain).

## Decision summary

1. Default to one agent. Split only on a named trigger: branching-prompt scale-out, tool
   overload past ~5–10 tools, context overflow, or genuine specialization needs (OpenAI,
   LangChain) — and only if the task's value survives ~15x token cost (Anthropic). Since
   the payoff is token scaling and Anthropic found a model upgrade beat doubling the
   token budget, first check whether an upgrade closes the gap (this skill's inference).
2. Classify read-heavy vs write-heavy. Write-heavy → single-threaded (Cognition).
   Read-heavy, breadth-first, beyond one context window → parallel fan-out (Anthropic).
3. Pick the execution model: sequential for coherence; parallel-wait-for-all for
   independent reads (accept slowest-worker blocking and the orchestrator bottleneck);
   fan-out/fan-in with exactly one writer for research-then-synthesize. Never fan out
   writes; isolate only sub-agents that make no decisions (Manus).
4. Split state: durable session log + stateless, disposable workers (Anthropic
   brain/hands/session); persistent teammates only for independent, long-running subtasks
   (Anthropic agent teams); planner/worker/judge or planner/generator/evaluator role
   splits with the done-condition written before code (Cursor; Anthropic Labs). Design
   termination first-class. Match models to roles.
5. If a human merges the output, size the fan-out to their review rate — a low single
   digit for most people (Osmani) — or explicitly take the ten-stages bet and own its
   premise.
6. Re-examine the whole split on every model upgrade: harness components encode
   assumptions that go stale (Rajasekaran).

## Out of scope

Whether to build an agent, a workflow, or neither — and which orchestration pattern a
*workflow* should use — is choosing-agent-architecture. How you as an engineer structure
your own delegation to coding agents (worktrees, task hand-offs, your review workflow) is
structuring-agent-delegation.
