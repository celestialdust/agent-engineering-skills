---
name: choosing-agent-architecture
description: >-
  Use when the user asks whether to build an AI agent, an LLM workflow/pipeline, or neither
  for a task — any "do we need an agent?", "agent vs workflow", "single LLM call or
  multi-step?", "how autonomous should this be?", or "is this design over-/under-agentic?"
  question — or when scoping a new AI feature's architecture or choosing among orchestration
  patterns (prompt chaining, routing, parallelization, orchestrator-workers,
  evaluator-optimizer). Walks the escalation ladder (plain code → single LLM call → workflow
  → agent) with explicit tests per rung, per-pattern fit criteria, latency/cost/
  predictability/error-recovery tradeoffs, and over-/under-agentic warning signs. Stage
  Hint: spec-time — apply while scoping what to build, before implementation.
---

# Choosing an Agent Architecture

The decision: **workflow, agent, or neither — and if a workflow, which orchestration
pattern.** Anthropic's "Building Effective Agents" (Erik Schluntz and Barry Zhang) reports,
from working with dozens of teams, that the most successful agent implementations used
simple, composable patterns rather than complex frameworks — success is not building the
most sophisticated system but the right system for your needs. This skill is the procedure
for finding that right system.

Two definitions used throughout (Anthropic's taxonomy, under the umbrella "agentic systems"):

- **Workflow** — LLMs and tools orchestrated through predefined code paths. The developer
  wrote the control flow.
- **Agent** — the LLM dynamically directs its own process and tool usage. The model decides
  the path.

## The decision procedure: an escalation ladder

Start at rung 1. Escalate one rung at a time, and only when the current rung demonstrably
fails a test below. Anthropic's rule: find the simplest solution possible and increase
complexity only when needed. Agentic systems trade latency and cost for better task
performance — the trade must be worth it before you pay it.

### Rung 1 — Plain deterministic code (no LLM)

OpenAI's agent-building guide gives a three-characteristic test. An agent (or any LLM
component) is warranted only when the task involves:

1. **Complex reasoning** — nuanced judgement, exceptions, context-sensitive decisions.
2. **Difficult-to-maintain rules** — extensive, intricate rulesets that are brittle to
   encode and maintain by hand.
3. **Heavy reliance on unstructured data** — interpreting natural language.

If none of these hold, the guide says it explicitly: "it might be more suitable to use
traditional or deterministic solutions." Stop here. Rule-based automation is cheaper and
more predictable.

### Rung 2 — A single LLM call (the augmented LLM)

If the task does involve language or judgement, try one call first. Anthropic: for many
applications, optimizing single LLM calls with retrieval and in-context examples is enough —
"which might mean not building agentic systems at all." The building block is the
**augmented LLM**: one model enhanced with retrieval, tools, and memory, able to generate
its own search queries, select tools, and decide what to retain.

Escalate past this rung only when a well-prompted single call, with retrieval and examples,
demonstrably falls short on evaluation.

### Rung 3 — A workflow (predefined code paths)

Choose a workflow when the task **decomposes into steps you can enumerate in advance**.
Anthropic: workflows offer predictability and consistency for well-defined tasks. Pick the
pattern from the catalog in the next section.

12-Factor Agents (Dex, HumanLayer) supplies the deflationary support for this rung: most
products billing themselves as "AI agents" are mostly deterministic code with LLM steps
sprinkled in at the right points. Keep the deterministic graph where it earns reliability,
and reach for the LLM only at the steps that need it.

### Rung 4 — An agent (model-driven control flow)

Choose an agent when the task is **open-ended: the number of steps can't be predicted and
no fixed path can be hardcoded** (Anthropic). Agents are optimal when flexibility and
model-driven decision-making are needed at scale. A concrete diagnostic from deep-research
systems: the strategy itself cannot be predetermined — different request types demand
different approaches, and the right approach isn't known until the request is seen. That is
exactly the condition under which both Anthropic and OpenAI say an agent earns its
complexity.

Unpredictable step count alone is not enough. Anthropic's proven-applications criteria add
the positive preconditions: agents add the most value for tasks that combine conversation
and action with **clear success criteria, feedback loops, and meaningful human oversight**.
Coding is the canonical fit precisely because code solutions are verifiable through
automated tests — the agent iterates using test results as feedback. An open-ended task
with no verifiable feedback signal is a poor agent candidate no matter how unpredictable
its path.

The cost of this rung: autonomy means higher cost and the potential for compounding errors,
so Anthropic recommends extensive testing in sandboxed environments with appropriate
guardrails.

Anthropic's companion principle makes the ladder's spirit explicit: **"don't build an agent
for everything."** Agents scale complex and valuable tasks; they are not a drop-in upgrade
for every use case. Deciding to build one is a deliberate choice, not a default.

## Choosing a workflow pattern (rung 3)

Anthropic catalogs five composable patterns, roughly simplest to most flexible.

### 1. Prompt chaining

Decompose the task into a fixed sequence where each LLM call processes the previous call's
output, optionally with programmatic "gate" checks on intermediate steps.

- **Fit:** the task cleanly decomposes into fixed subtasks. Example: generate marketing
  copy, then translate it.
- **Trade:** latency for accuracy — each call becomes an easier task.

### 2. Routing

Classify an input and direct it to a specialized follow-up task.

- **Fit:** distinct input categories are better handled separately and classification can
  be done accurately. Example: distributing customer-service queries by category.
- **Bonus:** route easy inputs to cheaper models and hard ones to more capable models
  (Anthropic's example: Claude Haiku 4.5 vs Claude Sonnet 4.5).
- **Enables:** separation of concerns and specialized prompts.

### 3. Parallelization

Run LLM calls simultaneously, in two variations: **sectioning** (independent subtasks in
parallel) and **voting** (same task run multiple times for diverse outputs and higher
confidence).

- **Fit:** speed matters, or confidence matters, and the subtasks are **pre-defined**.
- **Rationale (Anthropic):** LLMs generally perform better when each consideration is
  handled by a separate focused call.

### 4. Orchestrator-workers

A central LLM dynamically breaks down the task, delegates to worker LLMs, and synthesizes
results.

- **Fit:** complex tasks where you can't predict the subtasks needed. Anthropic's examples:
  coding changes across multiple files (the number of files and nature of each change
  depend on the task), and multi-source search.
- **Key difference from parallelization:** subtasks aren't pre-defined; the orchestrator
  determines them from the specific input (Anthropic). Practical consequence: if you're
  here, re-check whether rung 4 is the honest answer.

### 5. Evaluator-optimizer

One LLM call generates a response; another provides evaluation and feedback in a loop.

- **Fit:** there are **clear evaluation criteria** and iterative refinement provides
  measurable value. Anthropic's two signs of good fit: responses demonstrably improve when
  a human articulates feedback, and the LLM can provide such feedback itself.
- **Examples:** literary translation (evaluator catches nuances the translator missed),
  complex search requiring multiple rounds.

## Building the agent (rung 4)

Mechanically, an agent is simple: **LLMs using tools based on environmental feedback in a
loop** (Anthropic). 12-Factor Agents reduces the loop to three steps — the LLM outputs
structured JSON choosing the next step, deterministic code executes it, the result is
appended to context — repeating until "done."

For the loop to stay controllable, Anthropic names three practices as crucial:

1. **Ground truth each step** — tool-call results and code-execution output let the agent
   assess its own progress.
2. **Human checkpoints** — pause for human feedback at checkpoints or when blocked.
3. **Stopping conditions** — e.g. a maximum number of iterations — to maintain control.

Autonomy is not "let it run free"; it is a bounded loop. The four traits that mark a
genuinely autonomous agent (per the BeOne AI-agent white paper, following Anthropic's
framing): independent operation after an initial command, integration of environmental
feedback, integration of human checkpoints, and clear stopping conditions. The same source
adds that autonomous agents are frequently not monolithic but a combination of the workflow
patterns above.

**Start with one agent.** OpenAI's guidance: maximize a single agent's capability — one
model with the right tools and instructions in a loop — before moving to multi-agent. Move
to multiple agents only when prompts accumulate too many branching statements to scale, or
when tool overload degrades performance even after tool descriptions are cleaned up.
12-Factor Agents converges from the other direction (Factor 10): prefer small, focused
agents that do one thing well, because LLMs lose focus as context grows, and treat each
agent as one building block in a larger, mostly deterministic system.

**Frameworks are not the default starting point.** Anthropic: frameworks ease getting
started but add abstraction layers that obscure the underlying prompts and responses,
making debugging harder and tempting unnecessary complexity — start with LLM APIs directly
(many patterns are a few lines of code), and if you adopt a framework, understand the
underlying code. 12-Factor Agents reports the failure mode concretely: the framework-first
journey stalls at a 70–80% quality bar, and getting past 80% requires reverse-engineering
the framework's prompts and flow. Its prescription: incorporate small, modular concepts
into your existing product rather than rewriting on a framework.

## The tradeoff axes

Score every candidate architecture on four axes before committing.

| Axis | Workflows | Agents |
|---|---|---|
| **Latency** | Fixed and predictable; chaining deliberately trades latency for accuracy | Open-ended step count → unbounded and higher |
| **Cost** | Bounded by the predefined path; routing can push easy inputs to cheap models | Higher by construction; Anthropic: agentic systems trade cost for task performance |
| **Predictability** | The developer wrote the control flow; consistent for well-defined tasks | The model decides the path; errors can compound — hence sandboxed testing and guardrails |
| **Error recovery** | Weak: Cal (Anthropic Applied AI) — "if something goes wrong in the middle… probably the workflow is going to finish running and your final output isn't going to be very good" | Strong: an agent notices a weird tool result and adapts; 12-Factor Agents (Factor 9) frames this as self-healing — feed compacted errors back into context, escalate to a human at a consecutive-error threshold |

The error-recovery asymmetry is the least obvious and most decision-relevant: it is the
main argument for agents on messy tasks, and it is what the customer-support dispute below
turns on.

## Where credible sources genuinely disagree

Do not expect a settled answer on these two. Carry both positions into your decision.

### Disagreement 1: Deterministic workflows first vs agents win on complex support

The same concrete task — customer support — is claimed by both camps.

- **Workflow camp:** applied-llms.org's stated default is "prioritize deterministic
  workflows for now." An AI-agent white paper following Anthropic's own framing holds that
  a customer-service task is best served by a workflow precisely because it is predictable
  and well-defined. And Heller built a $650M-exit product on pipelined workflows.
- **Agent camp:** Cal (Anthropic Applied AI), arguing from a real production migration,
  reports that a customer's support system of "50 different prompts chained together"
  (intent router, branching trees) was "very hard to keep together," that workflows do
  poorly at error recovery, and that the agent won. Bret Taylor's Sierra configures
  support agents as "goals and guardrails, not the sequence of steps."

The reconciliation the sources themselves offer is **predictability plus step count** — or
equivalently, the **policy-space complexity** of the specific support workflow. A narrow,
genuinely predictable support flow fits a workflow; a support domain with a large policy
space and many edge cases is exactly where chained prompts collapse and an agent's
error-recovery wins. But the disagreement over customer support *specifically* is genuine
and unresolved: both camps have production evidence. Practical consequence: do not decide
"support → workflow" or "support → agent" by category. Estimate the policy space — count
the branches your chained prompts would need. A workflow that would take dozens of chained
prompts to cover its edge cases is evidence you are on the agent side of the line.

### Disagreement 2: Structure now vs the bitter-lesson bet

- **Structure camp (12-Factor Agents):** the pure "give the LLM a goal and let it figure
  out the path" approach doesn't work as well as we want it to. Good agents are mostly
  deterministic software; own your prompts, own your context window, own your control
  flow. Dex's explicit bet: even if LLMs continue to get exponentially more powerful,
  core engineering techniques will remain that make LLM software more reliable, more
  scalable, and easier to maintain.
- **Bitter-lesson camp (after Rich Sutton):** structures imposed due to compute
  limitations must be removed as models become more capable. Methods with more structure
  perform better initially but plateau as compute increases; less-structured approaches
  scale better long-term. Manus's application: don't hardcode task-specific logic — the
  boundary is shifting, and "what required custom training two years ago now works with
  good context engineering." LangChain's application to harnesses: where possible, "get
  out of the way and take advantage of improvements in the underlying reasoning models."

These are opposite bets on the same future, and both are held by teams shipping production
systems. The bitter-lesson camp's own hedge is the usable middle: the optimal amount of
structure is compute-dependent, so any structure you add for today's model limits should be
**explicitly designed for later removal** — a temporary crutch, not permanent architecture.
If you take the structure side today (often correct for production reliability), write down
which pieces of scaffolding exist only to compensate for current model limits, and plan to
re-test them as models improve.

## Signs you chose wrong

### Over-agentic (you built too far up the ladder)

- You are paying agent-level latency and cost with no measured task-performance gain over
  a workflow or a single call — the trade Anthropic says must justify itself.
- The task was predictable and well-defined all along; the model "decides" the same path
  every time. That is a workflow wearing an agent costume.
- Errors compound across steps and you're adding guardrails to contain behavior a
  predefined path would never have exhibited.
- You reached for a framework first and are now stuck at the 70–80% quality bar,
  reverse-engineering its prompts to go further (the 12-Factor Agents stall).
- Your architecture is impressive rather than right — the exact reflex Anthropic's guide
  opens against.

### Under-agentic (you stopped too low on the ladder)

- Your rule set has become extensive, intricate, and brittle to maintain by hand —
  OpenAI's second characteristic, and its signal to move up.
- Your single agent's prompts accumulate branching statements that no longer scale —
  OpenAI's trigger for moving from one agent to multiple.
- Your chained-prompt workflow has grown toward the "50 different prompts chained
  together" shape that Cal reports was "very hard to keep together."
- Mid-workflow failures run to completion and quietly produce bad output, because a
  predefined path can't notice and adapt the way an agent loop can.
- The right strategy genuinely depends on each request and can't be predetermined — the
  condition under which both Anthropic and OpenAI say an agent earns its complexity.

## Decision summary

1. Run OpenAI's three-characteristic test. No hit → plain code. Done.
2. Try a single augmented LLM call (retrieval, examples, tools). Passes evals → done.
3. Steps enumerable in advance → workflow. Pick the cheapest pattern that fits: chaining
   (fixed sequence) → routing (distinct categories) → parallelization (pre-defined
   independent subtasks or voting) → orchestrator-workers (subtasks unpredictable) →
   evaluator-optimizer (clear criteria + iterative gains).
4. Step count and path genuinely unpredictable, or the policy space too large to chain →
   agent — but only if the task offers clear success criteria and a feedback loop the
   agent can iterate against (Anthropic's proven-applications preconditions). Then: one
   small focused agent, ground truth each step, human checkpoints, stopping conditions.
   Sandbox and evaluate before scaling.
5. Record which side of the two open disagreements you're betting on, and what evidence
   would flip you.
