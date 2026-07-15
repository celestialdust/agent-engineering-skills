---
name: designing-the-tool-surface
description: >-
  Use when the user asks how to design the tools an agent will call — "how many tools should my
  agent have?", "should each API endpoint be its own tool?", "my agent keeps picking the wrong
  tool", "what should this tool return?", "how do I make tool output token-efficient?", "how
  should tool errors read?" — or when defining or consolidating a tool set, writing tool
  descriptions and parameter schemas, or choosing pagination and truncation defaults. Walks a
  seven-step procedure: derive tools from target behaviors, consolidate over one-to-one endpoint
  wrapping, the which-tool ambiguity test, response and error shaping, pagination defaults, a
  tool-count policy, and a tool-eval loop. Starts after tool-mediated execution is chosen: not
  for tools-vs-code-execution (MCP tools vs letting the agent write scripts against an API) and
  not for which access level is safe (full bash vs locked-down tools — blast-radius
  containment). Stage Hint: spec-time — apply while specifying the agent's tool contract, before
  implementation.
---

# Designing the Tool Surface

The decision: **which tools the agent gets, in what shape, returning what.** This is not a
detail to defer to implementation. Anthropic's "Building Effective Agents" (Erik Schluntz
and Barry Zhang) puts it as a first-class principle: invest as much effort in
agent-computer interfaces (ACI) as teams historically put into human-computer interfaces,
and tool definitions deserve as much prompt-engineering attention as the overall prompt.
Their telling anecdote: while building their SWE-bench agent, Anthropic spent more time
optimizing the tools than the overall prompt.

The evidence that tool-surface choices are worth real points comes from the SWE-agent paper
(Yang, Jimenez et al., Princeton, NeurIPS 2024), which priced individual interface
decisions by ablation on SWE-bench Lite (GPT-4 Turbo, full config = 18.0% resolved):

| Interface dimension | Variant | % Resolved | Delta |
|---|---|---|---|
| Editor | consolidated edit + linting | 18.0 | — |
| Editor | edit without linting | 15.0 | −3.0 |
| Editor | no edit command | 10.3 | −7.7 |
| Search | summarized (≤50 results) | 18.0 | — |
| Search | no search tools | 15.7 | −2.3 |
| Search | iterative (one result at a time) | 12.0 | −6.0 |
| File viewer | 100-line window | 18.0 | — |
| File viewer | 30-line window | 14.3 | −3.7 |
| File viewer | full file | 12.7 | −5.3 |

Their purpose-built interface as a whole was worth 10.7 percentage points over the same
agent using only a raw Linux shell — a 64% relative improvement. Every step below exists to
capture deltas of that kind, and the numbers recur throughout.

Two framing rules before the procedure:

- **Tools are a contract, not a feature list.** The Anthropic Applied AI team calls tools
  "the contract between agents and their information/action space"; the "Code as Agent
  Harness" survey (Ning, Tieu et al., UIUC/Meta/Stanford) frames tool use as a governed
  interface, not an auxiliary capability — the harness decides which tools are available,
  how schemas are exposed, and what permissions each receives.
- **Think like your agent.** Anthropic's companion principle: put yourself in the agent's
  position, and evaluate whether the tools you gave it are actually good quality.

## The decision procedure

### Step 1 — Derive tools from behaviors, not from your API

Do not enumerate your endpoints and wrap each one. Viv Trivedy's design method (reported by
Addy Osmani): start from the behavior you want and derive the piece that delivers it — if
you can't name the behavior a component exists to deliver, it probably shouldn't be there.

The floor is smaller than most teams expect. Benjamin Rombaut's source-code taxonomy of 13
open-source coding agents ("Inside the Scaffold") finds tool counts ranging from 0 to 37
action classes, yet all LLM-driven agents converge on the same four capability categories —
**read, search, edit, execute** — and mini-swe-agent covers all four with a single bash
tool. Start from the minimum viable set for your domain and add only against a named
behavior.

### Step 2 — Consolidate; don't ship one tool per endpoint

SWE-agent's design principle 2: "Actions should be compact and efficient" — consolidate
important operations into as few actions as possible, because poor design forces the agent
to compose many simple actions across multiple turns. Principle 1 is the sibling
constraint: actions should be simple and easy to understand, with few options and concise
documentation — unlike bash commands with dozens of flags.

A concrete consolidation pattern from Mario Zechner's terminalcp tool: a **single tool with
an action parameter** rather than a family of near-duplicate tools, plain-text replies, and
output trimmed to the last N lines. The cost of not consolidating is measurable at session
start: Zechner's accounting of popular multi-tool servers — Playwright's browser server at
21 tools / 13.7k tokens, Chrome DevTools' at 26 tools / 18k tokens — is "7-9% of your
context window gone" before any work starts, and he reports that many tools confuse the
agent, especially combined with other tool sets and built-ins.

The consolidation counter-pressure: models are post-trained coupled to specific harness
tools. Trivedy (via Osmani, corroborated in LangChain's "Anatomy of an Agent Harness")
reports that swapping `apply_patch` for `str_replace` can cause regressions even though a
truly general model shouldn't care. The counter-datapoint is SWE-agent's own transfer
result: the ACI developed on GPT-4 Turbo transferred to Claude 3 Opus without retuning —
though that is a 2024 result, from before production harnesses became a dominant source of
model training data (a development the "Code as Agent Harness" survey dates to 2026). When
consolidating, keep the resulting tool's shape close to formats the model has seen — see
Step 4.

### Step 3 — Run the ambiguity test on the full set

The Anthropic Applied AI team's decisive heuristic: **"if a human engineer can't
definitively say which tool to use, an AI agent can't be expected to do better."** The
named failure mode is bloated tool sets that overlap in functionality or create ambiguous
decision points. Their spec for each tool: self-contained, robust to error,
token-efficient, with descriptive parameters and minimal functional overlap.

Harrison Chase (LangChain) adds that tool **input parameters** strongly affect whether LLMs
can use the tools at all — parameter naming and schema design are part of this test, not an
implementation afterthought.

### Step 4 — Shape responses: informative, concise, natural

SWE-agent's principle 3: environment feedback should be **informative but concise** —
substantive information about current state and the effect of the last action, without
unnecessary detail. Concrete response-design rules from the sources:

- **Echo the effect of mutations.** SWE-agent's edit tool automatically re-displays the
  updated file — integrated feedback the authors contrast with "silent" bash editing via
  `sed` or redirection.
- **Never return silence.** SWE-agent replaces empty command output with "Your command ran
  successfully and did not produce any output" to avoid ambiguity.
- **Plain text over structure-for-structure's-sake.** Harrison Chase: "a short but
  descriptive error message goes further than a large JSON blob." Zechner's benchmark
  conclusion generalizes it: "The problem with many [wrapped tool servers] isn't the
  protocol - it's that they're badly designed wrappers that dump unnecessary JSON
  everywhere."
- **Keep formats close to what the model has seen in internet text**, and avoid formatting
  overhead — Anthropic's examples: line counting for diffs, heavy escaping inside JSON.
  Give the model enough tokens to "think" before it writes itself into a corner.
- **Exact-string edits are a repeated independent discovery:** Rombaut finds
  `str_replace_editor`-style exact-string-replacement tools in 5 of 13 independently
  developed agents, "a common discovery that exact string matching is more reliable than
  line-number-based or unified-diff-based editing for LLM-generated patches." (Not settled,
  though — 8 of 13 don't use it, and SWE-agent's own prized edit tool takes start line, end
  line, and replacement text; the convergence postdates it.)

**Error responses deserve the same iteration as success responses.** SWE-agent's linter
error message was iterated empirically: all three parts — the error type, the changed file
as it would look if applied, and the original content — proved necessary; omitting any one
caused misdiagnosis, command re-issuing, or edits against wrongly remembered file content.

### Step 5 — Set token-efficiency defaults: paginate, truncate, cap

The SWE-agent ablations show agents are **sensitive in both directions** on displayed
content: too little (30-line window, −3.7pp) and too much (whole file, −5.3pp) both hurt.
Defaults with published numbers behind them:

- **Windowed reading, not whole files.** SWE-agent's file viewer shows at most 100 lines
  with scroll/goto navigation, plus full path, total line count, and omitted-line counts.
- **Cap search results and push specificity back to the agent.** SWE-agent's search tools
  return at most 50 matches; beyond 50, results are withheld and the agent is told to write
  a more specific query — a deliberate trade of concise observations against extra LM
  calls. The ablation verdict on the alternative is the sharpest in the table: iterative
  one-result-at-a-time search scored *worse than having no search tools at all* (12.0% vs
  15.7%), because agents exhaustively page through every match.
- **Trim streams to the tail.** Zechner's terminalcp returns only the last N lines and
  supports new-output-only streaming.
- **Make search filters default-smart.** Semenov & Dorofeev ("Beyond Compaction") report
  that gitignore-aware glob/grep "alone produced a 3–6× reduction in token consumption
  relative to Codex-style harnesses," singling out a harness that "does not expose pattern
  search and relies on per-line file reads."
- **Hard output caps as backstop.** Anthropic's Claude Code ships them as product defaults:
  a warning when any connected tool server's output exceeds 10,000 tokens, a default maximum of
  25,000 tokens, and a per-tool override ceiling of 500,000 characters. Whatever your
  numbers, the pattern is a per-tool cap the spec declares, not an accident of whatever the
  backend returns.

### Step 6 — Add guardrails that make mistakes physically harder

Anthropic's term is **"poka-yoke" the tools**: change arguments so mistakes are hard to
make. Their example: requiring absolute filepaths fixed a bug where the model erred with
relative paths after the agent had moved out of the root directory.

SWE-agent's principle 4 — guardrails mitigate error propagation and hasten recovery — comes
with the ablation's only isolated guardrail number: the flake8 check that discards
syntax-breaking edits is worth **+3.0pp by itself**. (For rank context: the consolidated
edit action it rides on is worth 7.7pp — the single largest interface effect measured —
so consolidation outranks the guardrail as a lever.) Why the guardrail still matters: 51.7% of
GPT-4 Turbo trajectories contain at least one failed edit, and "any attempt at editing has
a 90.5% chance of eventually being successful. This probability drops off to 57.2% after a
single failed edit" — errors compound, so preventing the first failure is worth far more
than handling the fifth.

The tradeoff is stated by the same authors: the linter forces some edits to happen in a
particular order, so "deciding whether to introduce a guardrail depends on how well it
reduces common model errors compared to whether such restrictions hamper models' preferred
workflows." A guardrail is not free; price it against the failure it prevents.

### Step 7 — Pick a scaling policy for tool count

Thresholds from the sources, in ascending order of tool count:

- **Up to ~50–100 tools: no selection layer needed.** Manus (Yichao "Peak" Ji) reports
  modern models handle 50–100 tools well without a separate retrieval layer; below that
  line, a tool-selection layer is machinery without a behavior. Galileo (Pratik Bhavsar)
  draws the line lower — recommending dynamic tool retrieval beyond ~20 tools — so treat
  the 20–100 band as the zone where you decide by measurement, not by rule. Galileo's
  staged roadmap also orders the investment: tool-description clarity, error retention,
  and guardrails are the low-effort wins delivering ~80% of the benefit for 20% of the
  effort, ahead of dynamic tool retrieval and other infrastructure — do Steps 3, 4, and 6
  before building selection machinery.
- **Past the line: select outside the prompt.** RAG-MCP (Gan & Sun, arXiv 2505.03275)
  retrieves only task-relevant tool descriptions from an external index before engaging the
  LLM: prompt tokens cut by over 50%, and tool-selection accuracy more than tripled —
  43.13% vs a 13.62% baseline of passing all tool descriptions directly. Anthropic's Claude
  Code implements the same insight as deferred loading: only tool *names* load at session
  start, definitions load on demand. The convergent rule: do not put every tool definition
  in the prompt.
- **Never delete tools mid-task.** Manus's specific antagonist: dynamically removing tools
  from context mid-task breaks the context and confuses the model — earlier turns still
  reference tools that have vanished. Manage availability by masking the token logits of
  irrelevant tools while leaving every definition in place.

One structural caveat from Rombaut: a standardized tool protocol "operates at the transport
layer rather than defining semantic contracts for specific tool categories" — adopting a
protocol does not answer any question in Steps 1–6. You still own the semantics.

### The loop — treat every choice above as a hypothesis to measure

This decision is iterated, not settled on a whiteboard. The procedure's outputs are
hypotheses for a tool-eval loop:

1. **Instrument first.** The LangChain team's precondition: before applying context/tool
   optimizations, track token usage and set up evaluation to test whether the change
   actually helps or hurts.
2. **Ablate tools like SWE-agent did.** The Agentic Harness Engineering paper (Lin et al.)
   found, via ablation, that harness-evolution gains localize "to tools, middleware, and
   long-term memory rather than the system prompt" — the tool surface is where the
   measurable deltas live, so it is what you A/B.
3. **Ratchet on failures.** Mitchell Hashimoto's operational rule (quoted by HumanLayer,
   paraphrased by Osmani): any time the agent makes a mistake, engineer a solution such
   that it never makes that mistake again — for tools, that means a schema change, a
   guardrail, or a response-format fix per observed failure, not a prompt apology.
4. **Cut what isn't earning.** Philipp Schmid reports Vercel removed 80% of its agent's
   tools; the Manus team's four named over-engineering mistakes include over-indexing and
   over-optimization, and their biggest gains came from removing rather than adding.
5. **Don't buy your way out with budget.** SWE-agent found "agents succeed quickly and fail
   slowly" — successful runs median 12 steps, unsuccessful mean 21 — and 93% of resolved
   instances submit before budget exhaustion, so raising token budgets is unlikely to fix
   what is actually a tool-surface problem.

## Tradeoff axes

| Axis | One pole | Other pole | Evidence |
|---|---|---|---|
| **Granularity** | Many thin endpoint-shaped tools | Few consolidated actions | SWE-agent: composing many simple actions across turns is the failure poor design forces; but consolidation away from trained-in tool shapes risks the `apply_patch`→`str_replace` regression (Trivedy) |
| **Response size** | Complete payloads | Windowed/truncated | Both directions hurt: −3.7pp too little, −5.3pp too much (SWE-agent); caps trade concise observations for extra LM calls |
| **Guardrail strictness** | Permissive tools, agent self-corrects | Validating tools that reject bad calls | +3.0pp for linting; cost is constrained edit ordering — weigh error reduction against hampering preferred workflows (SWE-agent) |
| **Tool-definition loading** | All definitions upfront | Deferred/retrieved selection | Upfront: 7–9% of context gone at session start (Zechner); retrieval: >50% token cut, 3× selection accuracy (RAG-MCP) — but selection layers below ~50–100 tools are unearned machinery (Manus) |

## Where credible sources genuinely disagree

### Disagreement 1: Purpose-built tool surface vs a bare shell

- **Purpose-built camp:** Yang, Jimenez et al. measured their tailored ACI as worth 10.7pp
  over a raw Linux shell — "Human user interfaces are not always suitable as
  agent-computer interfaces"; LMs in a plain shell fall into inefficient exploration
  (chains of `cd`/`ls`/`cat`) and flood context with irrelevant `grep` output.
- **Minimal camp:** Terminal-Bench 2.0 (Merrill, Shaw et al.) built Terminus 2 with a
  single tool — a headless terminal (though not entirely bare: it retains an LM-based
  context-summarization module and an explicit completion protocol) — and it *outscored*
  rich production harnesses:
  Claude Opus 4.5 at 57.8% under Terminus 2 vs 52.1% under Claude Code; Gemini 2.5 Pro at
  32.6% vs 19.6% under Gemini CLI. Token cost diverged even more: 3.9M input tokens under
  Terminus 2 vs 256.9M under Claude Code for a similar score.

The comparisons are not head-to-head — SWE-agent's ablation is 2024 GPT-4 Turbo against a
bare-shell baseline; Terminus 2's wins are 2026 frontier models against production
harnesses carrying far more than a shell — and neither source reconciles them. Practical
consequence: the richer the model, the harder each purpose-built tool must justify itself
against the bash-can-already-do-this baseline; re-run the comparison on *your* model
rather than inheriting either camp's answer.

### Disagreement 2: Do wrapped tool servers cost too much, or is it a wash?

- **Against rich wrapped tool sets:** Mario Zechner (Nov 2025) refuses them in his own
  agent — "overkill for most use cases," with the 13.7k–18k-token definition dumps above,
  versus a 225-token README documenting four small CLI scripts.
- **It's a wash:** Zechner himself (Aug 2025), after 120 controlled runs comparing his
  terminalcp tool's wrapped-server and CLI variants, found both at 100% success, with the
  wrapped version 23% faster (51m vs 66m) and 2.5% cheaper ($19.45 vs $19.95).

His own published bridge: "The problem with many [wrapped servers] isn't the protocol -
it's that they're badly designed wrappers that dump unnecessary JSON everywhere." The
benchmark's wrapper was deliberately token-efficient (single tool, action parameter,
plain-text replies, tail-trimmed output); the refusal targets popular multi-tool servers'
definition dumps. What the benchmark says actually matters is tool design, documentation
quality, and token efficiency — which is exactly the surface this skill specifies. The
choice of delivery mechanism itself belongs to the execution-modality sibling skill.

## Signs you designed the surface wrong

- **The agent burns turns composing primitives** — many simple calls per logical operation
  (the anti-pattern SWE-agent's consolidation principle targets).
- **A human engineer, shown the tool list, hesitates over which tool applies** — the
  Anthropic ambiguity test fails; expect the agent to fail it too.
- **The agent pages exhaustively through results** — you shipped iterative search, the
  variant measured worse than no search at all.
- **Tool definitions eat a visible slice of the window before work starts** — Zechner's
  7–9% figure is the reference smell.
- **One failed call predicts a failed trajectory** — the 90.5%→57.2% compounding pattern;
  you are missing a guardrail or a recoverable error message.
- **Tool errors return raw backend payloads** — a large JSON blob where a short
  descriptive message was needed (Chase), or an error missing the context the agent needs
  to fix its own call (SWE-agent's three-part error finding).
- **Tools exist that no observed behavior demands** — Trivedy's derivation test fails;
  candidates for the Vercel-style 80% cut.
- **You're raising token budgets to fix quality** — SWE-agent's fail-slowly finding says
  the problem is the surface, not the budget.

## Decision summary

1. List target behaviors; derive the minimum tool set from them (read/search/edit/execute
   is the converged floor for coding-shaped domains). No tool without a named behavior.
2. Consolidate related operations into few, simple actions (action-parameter pattern) —
   but keep shapes near what the model was trained on.
3. Apply the ambiguity test: a human must be able to say definitively which tool to use.
4. Spec every response: echo mutation effects, never return silence, plain concise text,
   no formatting overhead; iterate error messages until the agent recovers from them.
5. Default to windows and caps: ~100-line file views, ~50-result search caps that demand
   a narrower query, tail-trimmed streams, hard per-tool output limits.
6. Poka-yoke the arguments; add a guardrail when a failure class recurs, priced against
   the workflow it constrains.
7. Below ~50–100 tools, no selection layer; above, select/defer definitions outside the
   prompt and mask rather than remove mid-task.
8. Wire the eval loop before optimizing: instrument tokens, ablate tools, ratchet on
   failures, and cut tools that aren't earning their place.
9. Record which side of the minimal-vs-purpose-built dispute your surface bets on, and
   which measurement would flip you.

## Out of scope

This skill does not own the **execution-modality choice** (whether capabilities ship as
protocol-served tools, CLI programs, or code execution) or **tool-transport and
auth hardening** (connection security, credentials, approval flows) — reach for the
sibling skills for those decisions.
