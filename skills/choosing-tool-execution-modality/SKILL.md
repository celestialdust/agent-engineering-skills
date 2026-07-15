---
name: choosing-tool-execution-modality
description: >-
  Use when the user asks how an agent should execute its tools — "should the agent
  call tools directly or write code that calls them?", "MCP server or just a CLI the
  agent runs?", "function calling vs code execution / code-mode?", "how many tools is
  too many?", "tool definitions are eating my context window", "the agent pipes huge
  tool outputs through its context", "one tool's output feeds the next — chain via
  the model or via code?", or "should I script the pipeline and only call the LLM at
  some steps?". Walks the direct-tool-calls vs code-mode vs
  deterministic-scripted-orchestration switch keyed on tool count, chaining depth,
  and intermediate-result context cost, with thresholds, fit criteria, and warning
  signs. Not for an individual tool's name, parameters, or output format (that is
  designing-the-tool-surface), nor for building the sandbox the code runs in (that is
  containing-agent-blast-radius). Stage Hint: spec-time — apply while specifying how
  the agent executes, before building tools or orchestration.
---

# Choosing a Tool Execution Modality

The decision: **how tool work gets executed — the model calling tools one at a time,
the model writing code that composes them, or developer-written code running the chain
with the LLM as a step.** Three modalities, each with named proponents:

- **Direct tool calls** — the ReAct loop (reason, act via a tool call, observe, repeat),
  which LangChain's harness-anatomy write-up calls the dominant execution pattern. The
  model emits one tool call per turn; the harness executes it; the full result returns
  into the model's context. MCP-served tools and native function calling both live here.
- **Code mode** — the model writes code or shell commands that compose many operations;
  intermediate results live in the execution environment (variables, files), not in the
  context window. This covers CodeAct-style agents (Nick, LangChain), bash-plus-CLI
  agents (Addy Osmani, citing Simon Willison: give the agent bash and code execution and
  it builds the tools it needs on the fly), and Mario Zechner's CLI-plus-README pattern.
- **Deterministic scripted orchestration** — Anthropic's "workflow" (Erik Schluntz and
  Barry Zhang): LLMs and tools orchestrated through predefined code paths the developer
  wrote, offering predictability and consistency for well-defined tasks.

These are not exclusive at the system level — Manus (Yichao "Peak" Ji) runs a
**hierarchical action space** using all three registers at once: (1) function calling,
(2) sandbox utilities (a full VM with shell, package install, sudo), and (3) packages
and APIs where the agent writes Python scripts, all proxied through standard function
calls, deliberately offloading complexity out of the model context while keeping a clean
interface. The decision below is made **per tool chain**, not once per product.

## The three keys — measure before choosing

Score the tool work you're specifying on three axes. Each has concrete numbers from the
sources.

### Key 1: Tool count

How many tool definitions must the model see to do this work?

- Zechner's context accounting for popular MCP servers: Playwright MCP is 21 tools using
  13.7k tokens (6.8% of Claude's context window); Chrome DevTools MCP is 26 tools using
  18k tokens (9.0%) — "7-9% of your context window gone" before any work starts. He adds
  that many MCP tools confuse the agent, especially combined with other servers and
  built-in tools.
- RAG-MCP (Tiantian Gan and Qiyao Sun, arXiv:2505.03275) measured what tool scaling does
  to selection: with all tool descriptions loaded into the prompt, tool-selection
  accuracy was **13.62%**; retrieving only relevant tools from an external index before
  engaging the LLM more than tripled it to **43.13%** and cut prompt tokens by over 50%.
- Manus reports the counter-threshold: modern models handle **50–100 tools well without
  a separate retrieval layer** — a tool-selection layer earns its keep only past that.
- Anthropic's Applied AI heuristic for the ambiguity ceiling: "if a human engineer can't
  definitively say which tool to use, an AI agent can't be expected to do better."

### Key 2: Chaining depth

Does the output of call N feed call N+1, and how many links deep?

- Galileo (Pratik Bhavsar) reports a typical agent task runs **~50 tool calls**, and
  puts the threshold where context management overhead pays off at tasks needing more
  than **~10 tool calls**.
- Zechner's composability charge against direct MCP-style calls: "Results returned by an
  MCP server have to go through the agent's context to be persisted to disk or combined
  with other results" — whereas CLI output can be saved to files and chained through
  pipes in a single Bash command.
- Nick (LangChain), demonstrating CodeAct: it is "especially useful when the output of a
  first function call is input to a later one," because the variable can be saved in the
  execution environment and reused — the agent writes the whole plan in one response,
  which he argues against ReAct's one-tool-per-turn cadence for multi-step tasks.

### Key 3: Intermediate-result context cost

How large are the results that only exist to feed the next step?

- In direct tool calling, every result lands in context. Anthropic's Claude Code docs
  quantify the pain threshold: it warns when any MCP tool output exceeds **10,000
  tokens** and caps at **25,000 tokens** by default.
- Manus's Offload strategy is the code-mode answer: use the file system as external
  memory — write tool outputs to files and return only references.
- Nick's sandbox-tool instruction, from his ReAct-style tool-calling demo (where the
  sandbox is one code-execution tool among others): always write code with `print`,
  because "what is printed is what the LLM can actually see" — either modality that
  routes execution through code lets you choose what surfaces into context.
- Zechner's output-format control point: "If I find that the output of a tool is not
  token efficient, I can just change the output format. Something that's hard or
  impossible to do depending on what MCP server you use."

The governing principle behind all three keys is Anthropic's: good context engineering
means finding the smallest possible set of high-signal tokens that maximize the
likelihood of the desired outcome. Tool definitions and intermediate results both spend
that budget.

## The decision procedure

### Step 1 — If the chain is enumerable in advance, script it

Before giving the model any control over execution, ask whether the sequence of tool
operations is fixed and known at spec time. If yes, this is Anthropic's workflow
condition — predefined code paths offer predictability and consistency for well-defined
tasks — and the model should not be spending turns (latency, cost, error surface)
re-deriving a chain you could have written. Anthropic's general warning applies:
agentic systems trade latency and cost for better task performance, and the trade must
be worth it.

Anthropic's catalog names the concrete forms scripting takes: **prompt chaining,
routing, parallelization, orchestrator-workers, and evaluator-optimizer**. The fourth
marks the boundary of this step: in orchestrator-workers, subtasks "aren't pre-defined
but are determined by the orchestrator based on the specific input" — if that describes
your chain, it is not enumerable in advance, and Step 2 applies.

Uber's internal dev-tools presentation (LangChain Interrupt) gives the production rule:
**use deterministic tools when reliable output is required, and pass the deterministic
insights into the LLM components for processing.** Their Validator agent composes
LLM-based analysis for best-practice judgments with deterministic components for static
linting — the LLM is a step inside scripted composition, not the driver.

Scripted orchestration's cost is rigidity under model improvement — see Disagreement 2
below before hard-coding a long pipeline.

### Step 2 — Default to direct tool calls, and check the keys

If the model must decide *which* operations to run, start with direct tool calls — the
simplest modality, and per Manus fine up to 50–100 tools without extra machinery. Then
check whether the three keys hold:

- **Tool count within budget?** Below the Manus threshold, and no two tools so
  overlapping that Anthropic's human-engineer test fails.
- **Chaining shallow?** Results are consumed by the model's reasoning, not merely
  relayed into the next call.
- **Results context-sized?** Nothing routinely approaching the 10k-token warning line.

If tool count is the only failing key, try the **mitigations that rescue direct calls**
before switching modality:

1. **Deferred loading** — Anthropic's Claude Code tool search loads only tool names and
   server instructions at session start, deferring definitions until needed, so adding
   more MCP servers has minimal context impact.
2. **Retrieval over tool descriptions** — RAG-MCP's move: select relevant tools outside
   the prompt, pass only those (the 13.62% → 43.13% result above).
3. **Logit masking, not removal** — Manus warns against dynamically deleting tools from
   context mid-task (earlier turns still reference them; it breaks the context and
   confuses the model); instead mask the token logits of irrelevant tools with a state
   machine, leaving definitions in place.
4. **Sub-agent isolation** — Zechner observes that sub-agents can contain the context
   pollution from tool-heavy servers, but they "rope in all the issues that sub-agents
   come with" — a mitigation that trades one cost for another.

### Step 3 — Escalate to code mode when chaining or result size breaks

Switch the chain to code mode when either of the other two keys fails: deep chaining
(intermediate results are plumbing, not evidence) or oversized intermediate results.
The fit signals from the sources:

- **The tools are really CLI invocations.** Osmani (citing Willison): agents already
  excel at shell commands and most tasks collapse to a few well-chosen CLI invocations,
  making bash the default general-purpose strategy — LangChain's framing is "giving
  models a computer."
- **Token economics favor docs-on-demand.** Zechner replaced a browser MCP server with
  four Puppeteer Core CLI scripts documented in a README the agent reads via Bash: "this
  README has a whopping 225 tokens" versus the 13,000–18,000 of the equivalent MCP
  servers.
- **The model profile fits.** Nick's criteria for CodeAct: when the model doesn't
  support tool calling, or is better at writing code — and for multi-turn/multi-step
  tasks where writing the whole plan in one response beats one tool per turn.

Code mode's costs, from the same proponents:

- **You own the structure.** Zechner concedes the trade: more powerful than MCP's "more
  rigid structure," but you must devise your own structure for building and maintaining
  the tools.
- **It presumes an execution environment.** Code mode requires a place to run untrusted
  model-written code — per Osmani, a sandbox with allow-listed commands, network
  isolation, and default tooling. Constructing that boundary is its own decision
  (out of scope here — see containing-agent-blast-radius).
- **Per-invocation safety checks shift.** Zechner's benchmark surfaced one asymmetry
  inside Claude Code: a Haiku-model malicious-command check runs on every Bash
  invocation, so his CLI runs consumed 1.3–2M Haiku tokens versus ~35k for the MCP
  variant — "MCP bypasses this overhead entirely," which is simultaneously a cost saving
  and a skipped per-invocation safety check.

### Step 4 — Respect the residual cases where direct calls stay right

Zechner's own benchmark write-up lists where MCP-style direct tools remain the sensible
choice even for a code-mode-leaning system: **no easy CLI equivalent exists; the CLI
equivalent is too verbose; the client has no built-in shell tool** (MCP is then the only
option); and **stateful tools**, "since MCP servers are stateful by default."

## Tradeoff axes

| Axis | Direct tool calls | Code mode | Scripted orchestration |
|---|---|---|---|
| **Context cost of capability** | Every definition in (or deferred into) the window; 21–26-tool servers measured at 7–9% of context (Zechner) | Docs read on demand (225-token README vs 13.7k–18k tool dumps, Zechner) | Near zero — the chain lives in your code, not the prompt |
| **Intermediate results** | All pass through context; 10k warn / 25k cap (Anthropic Claude Code docs) | Stay in variables/files; agent prints only what it needs seen (Nick; Manus Offload) | Never touch the model unless you pass them in |
| **Composability** | Results must round-trip through context to combine (Zechner) | Pipes, files, one Bash command (Zechner); whole plan in one response (Nick) | Full — it's ordinary code |
| **Flexibility per request** | Model picks tools each turn | Model writes arbitrary compositions | None — fixed path, by design (Anthropic) |
| **Maintenance structure** | Protocol-supplied (MCP's "more rigid structure," Zechner) | You devise your own (Zechner's concession) | Yours, and brittle to model improvement (Schmid) |

## Where credible sources genuinely disagree

Carry these into the decision; do not treat any as settled.

### Disagreement 1: Is direct-call (MCP) overhead disqualifying — Zechner vs Zechner

- **The categorical position (Nov 2025):** Zechner ships his pi coding agent with no MCP
  support, calling MCP servers "overkill for most use cases," on the 7–9%-of-context
  accounting above plus the composability and output-format charges.
- **His own earlier benchmark (Aug 2025):** 120 Claude Code runs comparing his
  terminalcp tool's MCP and CLI variants (3 tasks × 4 tools × 10 repetitions) concluded
  "MCP vs CLI truly is a wash" — both variants hit 100% success, and "The MCP version
  was 23% faster (51m vs 66m) and 2.5% cheaper ($19.45 vs $19.95)."

His published bridge: "The problem with many MCPs isn't the protocol - it's that they're
badly designed wrappers that dump unnecessary JSON everywhere" — the benchmark's MCP was
deliberately token-efficient (single tool with an action parameter, plain-text replies,
output trimmed), while the November posts attack popular multi-tool servers' definition
dumps. His build recommendation follows: if users already have a shell tool, "just make
a good CLI" first; wrapping a well-designed CLI in an MCP server afterwards is
straightforward. One ecosystem datum cuts against the categorical reading: on pi's own
package registry, the pi-mcp-adapter runs at 124.5K downloads/month — the third
most-downloaded package on the no-MCP harness.

### Disagreement 2: How much deterministic orchestration to invest in

- **Persist camp:** Osmani argues the space of interesting harness scaffolding "doesn't
  shrink, it moves" as models improve, and Zhang et al. (the harness-disclosure position
  paper) cite the trend running his way: "Claude Code redesigned rather than removed
  harness components as capability grew."
- **Dissolve camp:** Han Lee's history is that 2024's workflows existed because
  tool-calling in a loop was unreliable, and by early 2025 interleaved reasoning and
  tool use had become native model behavior — his two-year forecast is "The model ate
  the harness." Pierre-Carl Langlais (Vintage Data) declares "the model is the product,"
  exhibiting OpenAI's DeepResearch as "an entirely new model, able to perform search
  internally, without any external calls, prompts or orchestration."

The usable middle, from sources on both sides: Philipp Schmid's "Build to Delete" — "If
you over-engineer the control flow, the next model update will break your system"
(Manus refactored its harness five times in six months; Vercel removed 80% of its
agent's tools) — and Hyung Won Chung's rule as quoted by Lee: add structure for the
level of compute you have, then remove it, because the structure becomes the bottleneck
for the next level. Lee's removability test for any scripted chain you write: if
removing it takes "an hour," you have an option; "a week," you have a debt.

### Disagreement 3: At what tool count do direct calls break

The sources defend materially different thresholds. **Manus**: models handle 50–100
tools well with no extra layer. **Zechner**: 21–26 tools is already unacceptable —
7–9% of context gone and agent confusion in the mix. **Gan & Sun (RAG-MCP)**: selection
accuracy is already down at 13.62% when all descriptions load, and the paper's premise
is that LLMs struggle to utilize a growing number of external tools (its stress test
shows RAG-MCP's gains hold as tool count scales). The positions partly measure
different failure axes — selection reliability (Manus), context-window cost and
confusion (Zechner), and measured accuracy under scaling (RAG-MCP) — but no source
reconciles the numbers. Practical consequence:
do not adopt any single threshold; measure your own tool-definition token share and
selection error rate, and apply Anthropic's human-engineer ambiguity test regardless of
count.

## Warning signs you chose wrong

### Direct calls chosen, but the keys are failing

- Tool definitions consume a measurable share of the window before work starts (the
  Zechner 7–9% pattern), or the agent confuses overlapping tools across servers.
- Large results are relayed verbatim through context to feed the next call — output
  warnings firing, results truncated at the cap (Anthropic Claude Code's 10k/25k lines).
- The transcript shows the model acting as plumbing: copying data from one tool result
  into the next tool's arguments (Zechner's non-composability charge in the wild).

### Code mode chosen, but it isn't earning its keep

- The tasks are actually single, shallow tool calls — code-writing overhead with no
  chaining to amortize it (Nick's CodeAct fit criteria absent).
- Your hand-rolled tool docs and scripts are rotting — the maintenance structure Zechner
  warns you must devise never materialized.
- The client has no shell or execution environment, so you're fighting the harness to
  run code where a direct tool call was the supported path (Zechner's residual case).

### Scripted orchestration chosen, but it's fossilizing

- A model update breaks the pipeline — Schmid's over-engineered-control-flow failure.
- The script encodes decisions the model now makes natively (Lee's dissolve history:
  yesterday's workflow steps becoming native behavior), and removing it would take "a
  week" — Lee's debt test failing.
- Manus's over-engineering list applies — the biggest gains came from removing, and the
  named mistakes are over-compression, over-indexing, over-isolation, and
  over-optimization.

## Decision summary

1. Chain enumerable at spec time → **script it**; put the LLM inside the pipeline only
   at the steps that need judgment (Anthropic's workflow condition; Uber's
   deterministic-when-reliability-matters rule). Apply Lee's removability test to
   whatever you script.
2. Model must choose operations → start with **direct tool calls**. Check the three
   keys: tool count (thresholds contested — see Disagreement 3; apply Anthropic's
   human-engineer test), chaining depth (Galileo's ~10-call line), intermediate-result
   size (the 10k-token warning line).
3. Tool count is the only failing key → **mitigate in place**: deferred loading
   (Claude Code tool search), retrieval over tool descriptions (RAG-MCP's 3× selection
   gain), logit masking instead of tool removal (Manus).
4. Chaining or result size fails → **code mode**: results stay in files/variables
   (Manus Offload; Nick's print-is-what-the-model-sees), docs load on demand (Zechner's
   225-token README), composition happens in code. Budget for owning the tool
   maintenance structure, and for an execution sandbox.
5. Keep direct calls for the residual cases: stateful tools, no shell in the client, no
   reasonable CLI equivalent (Zechner's list).
6. Record which side of Disagreements 1–3 you're betting on and what measurement would
   flip you.

**Out of scope:** the shape of individual tools — naming, parameters, output formats,
error messages (that is **designing-the-tool-surface**) — and constructing the sandbox
or isolation boundary that code mode's execution environment requires (that is
**containing-agent-blast-radius**).
