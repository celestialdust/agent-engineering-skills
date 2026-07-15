---
name: productionizing-mcp-integrations
description: >-
  Use when the user asks how to productionize or harden an MCP integration — "which MCP
  transport should we use?", "how do I pin OAuth scopes?", "MCP output is blowing out
  context", "how does MCP reconnection work?", "how do we gate consent on a dangerous
  MCP tool?", "should this be MCP, a CLI, or a skill?" — or when wiring or reviewing MCP
  servers in an agent harness. Walks transport
  ranking (HTTP over deprecated SSE; WebSocket only for push; stdio local), OAuth scope
  pinning, output/token limits, reconnection, consent and trust gates, and the composition
  rule — MCP for access, tools for actions, skills for behavior — with thresholds and the
  MCP-vs-CLI and skills-vs-MCP disputes. Not for designing tool names,
  schemas, or the tool surface itself (that is designing-the-tool-surface), and not for
  writing or testing the skills layer (that is authoring-and-certifying-skills). Stage
  Hint: implement-time — apply while wiring the integration, after surface design.
---

# Productionizing MCP Integrations

The decision: **how to take an MCP integration from "it connects" to production-hardened —
transport, auth scope, output budget, reconnection, and consent — and what belongs in the
MCP layer at all.** MCP (the Model Context Protocol, Anthropic's open standard for
AI-tool integrations) solves the N×M integration problem: per the DeepLearning.ai MCP
course, without a standard protocol developers "have to reinvent the wheel again and
again" for every (application × tool) pair; with it, one application connects to many
servers and many agents connect to one server. This skill is the hardening procedure for
after you've decided to use it — plus the test for whether you should.

Most of the concrete thresholds below are from Anthropic's Claude Code documentation,
which is the most fully documented production MCP client; treat its numbers as a reference
implementation of what a hardened MCP client does, and check your own harness for the
equivalents. A second set of numbers comes from the CCB whitepaper — a third-party,
Chinese-language architectural analysis of a *reconstructed* Claude Code source tree
(~v2.x), not official Anthropic documentation — and is marked as such.

## Step 0 — Confirm MCP is the right access layer at all

Before hardening an MCP server, run the fit test. Mario Zechner's 120-run benchmark
(3 tasks × 4 tools × 10 repetitions, fresh Claude Code per run, comparing MCP and CLI
variants of his own terminalcp tool) names where MCP is the right call:

- **No easy CLI equivalent** exists for the capability.
- **The CLI equivalent is verbose** and burns tokens.
- **The client has no built-in shell tool** — MCP is then the only option.
- **The tool is stateful** — "MCP servers are stateful by default."

A fifth tell — the one first-party positive trigger, from Anthropic's Claude Code docs:
connect a server **"when you find yourself copying data into chat from another tool"** —
once connected, Claude "can read and act on that system directly instead of working from
what you paste."

Zechner's build recommendation for everyone else: if users already have a shell tool, "just
make a good CLI" first — wrapping a well-designed CLI in an MCP server afterwards is
straightforward.

> **DISAGREEMENT — is MCP worth running at all?** The same author holds both published
> positions. **Zechner (Nov 2025)**, building the pi coding agent, refuses MCP outright:
> "overkill for most use cases" — popular servers like Playwright MCP (21 tools, 13.7k
> tokens) and Chrome DevTools MCP (26 tools, 18k tokens) dump their tool descriptions into
> context every session, "7-9% of your context window gone" before any work starts; MCP
> results are also non-composable ("results returned by an MCP server have to go through
> the agent's context to be persisted to disk or combined with other results"), whereas
> CLI output pipes and saves. **Zechner (Aug 2025)**, from the benchmark above, concluded
> "MCP vs CLI truly is a wash" — both variants hit 100% success, and "the MCP version was
> 23% faster (51m vs 66m) and 2.5% cheaper ($19.45 vs $19.95)." His own bridge between the
> two: "The problem with many MCPs isn't the protocol — it's that they're badly designed
> wrappers that dump unnecessary JSON everywhere." The benchmark MCP was deliberately
> token-efficient (single tool with an action parameter, plain-text replies, output
> trimmed to the last N lines); the November attack targets multi-tool definition dumps.
> Postscript: on pi's own package registry, the community's third-most-downloaded package
> (124.5K downloads/month) is pi-mcp-adapter — the ecosystem overrode the refusal.

Two Zechner data points worth carrying into the decision:

- **Safety-check economics cut both ways.** Claude Code runs a Haiku-model
  malicious-command check on every Bash invocation; in his benchmark the CLI runs
  consumed 1.3–2M Haiku tokens versus ~35k for the MCP variant. "MCP bypasses this
  overhead entirely" — fewer round trips, but MCP tool calls also skip a per-invocation
  safety check that Bash commands receive.
- **What actually predicts success is not the protocol** but tool design, documentation
  quality, and token efficiency (Zechner's benchmark conclusion).

If the fit test fails and your harness has code execution, the CLI-plus-README pattern is
the documented alternative; if it passes, proceed to hardening.

## Step 1 — Choose the transport

Anthropic's Claude Code docs rank the options:

| Transport | Verdict | Why |
|---|---|---|
| **HTTP** (`streamable-http` is an accepted alias) | Recommended for remote servers | "The most widely supported for cloud-based services" |
| **SSE** | **Deprecated** | The docs explicitly say to "use HTTP instead where available" |
| **WebSocket** | Only for servers that push events unprompted | Persistent bidirectional, but supports **neither OAuth nor the `--transport` flag**; for request-response-only servers, use HTTP |
| **stdio** | Local servers only | Runs the server as a local process; note it is **not reconnected** on failure (Step 4) |

Two configuration gotchas from the same docs: **a JSON entry with a `url` but no `type`
is an error** — Claude Code reads a typeless entry as a stdio server and skips it. And
for stdio servers, the double dash `--` separates Claude's own options (`--transport`,
`--env`, `--scope`) from the command that runs the server — without it the client tries
to parse the server's flags as its own.

Also pin your config scope deliberately. Anthropic documents three installation scopes —
local (private, `~/.claude.json`), project (team-shared `.mcp.json` in version control),
and user (all your projects) — and when the same server is defined in more than one
place, the client connects **once** from the highest-precedence source with **no field
merging across scopes**.

> **DISAGREEMENT — which scope wins.** Anthropic's official Claude Code docs state the
> precedence order **local → project → user → plugin-provided → claude.ai connectors**
> (local wins), with local scope in `~/.claude.json`. The CCB whitepaper's reading of the
> reconstructed ~v2.x source ranks **project scope highest** (project > local > user),
> places local scope at `<project>/.claude/settings.local.json`, and adds that an
> enterprise `managed-mcp.json`, when present, is **exclusive** — all other sources
> ignored. One of the two orderings must be wrong for any given version; the whitepaper
> reads a reconstructed tree while Anthropic documents the shipping product. Production
> consequence: do not rely on cross-scope shadowing at all — define each server in
> exactly one scope, and verify empirically which definition your client actually
> connects if you can't avoid duplicates.

Secrets in config: Anthropic documents `${VAR}` and `${VAR:-default}` expansion in
`.mcp.json` (`command`, `args`, `env`, `url`, `headers` fields); a required variable
that is unset with no default causes the whole config to fail to parse — so a missing
secret fails loudly at startup, not silently at call time.

## Step 2 — Pin the auth scope

For remote servers, Anthropic's Claude Code supports OAuth 2.0: a server returning
**401 or 403** is marked as needing auth, tokens are stored securely and refreshed
automatically, and `claude mcp login <name>` runs the flow from the shell.

The hardening move is **scope pinning**: `oauth.scopes` pins the scopes requested during
authorization and **takes precedence over both `authServerMetadataUrl` and
server-discovered scopes** — per the docs, this is the supported way to restrict a server
to a security-approved subset. Never let a production server self-discover a broader
grant than your security review approved.

For non-OAuth schemes (Kerberos, short-lived tokens, internal SSO), the docs provide
`headersHelper`, which generates request headers at connection time. Know its properties
before you approve one: it runs **fresh on every connection with no caching**, it
**executes arbitrary shell commands**, and at project/local scope it runs only after the
workspace-trust dialog is accepted. Treat a `headersHelper` in a repo's config as code
under review, not configuration.

The CCB whitepaper adds one internal detail from the reconstructed source: on a 401, the
client writes a needs-auth cache entry with a **15-minute TTL** to avoid re-prompting —
so an auth fix may not be picked up instantly.

## Step 3 — Budget the output and the definitions

Two distinct token problems: what tools *return*, and what tool *definitions* cost.

**Output limits (Anthropic Claude Code docs):** the client warns when any MCP tool output
exceeds **10,000 tokens**; the default maximum is **25,000 tokens**, adjustable via
`MAX_MCP_OUTPUT_TOKENS`; a server author can raise one tool's threshold with `_meta`
`anthropic/maxResultSizeChars`, up to a hard ceiling of **500,000 characters**. If your
server routinely trips the warning, fix the server's output format rather than raising
the ceiling — Zechner's terminalcp shows the pattern: plain-text replies and output
trimmed to the last N lines / new-output-only streaming.

**Definition cost:** tool definitions compete with the conversation for context.
Documented magnitudes: Playwright MCP 21 tools / 13.7k tokens, Chrome DevTools MCP
26 tools / 18k tokens (Zechner); the Sentry MCP ~8k tokens out of the box (Armin
Ronacher); GitHub's MCP "famously consumes tens of thousands of tokens" (Simon Willison).
Two mitigations converge on the same rule — don't put every tool definition in the
prompt:

- **Deferred loading (Claude Code tool search, on by default):** loads only tool *names*
  and server instructions at session start, fetching definitions on demand, so adding
  servers has minimal context impact. Constraints: requires `tool_reference` support
  (Haiku models lack it; disabled by default behind non-first-party proxies);
  `ENABLE_TOOL_SEARCH` tunes it (`auto` loads upfront only if tools fit within 10% of the
  context window); `alwaysLoad:true` exempts a server but blocks startup until it
  connects (capped at the 5-second connect timeout) — reserve it for a small number of
  every-turn tools.
- **Retrieval-based selection (RAG-MCP, Tiantian Gan and Qiyao Sun, arXiv:2505.03275):**
  semantic retrieval picks the relevant MCP(s) from an external index *before* engaging
  the LLM, passing only the selected descriptions. Reported against a
  pass-all-descriptions baseline: prompt tokens cut by over 50%, and tool-selection
  accuracy more than tripled — **43.13% vs a 13.62% baseline** — with gains holding as
  tool count scales.

The definition-side failure mode is real: the CCB whitepaper reports MCP tool
descriptions capped at 2,048 characters in the reconstructed source, having observed
OpenAPI-generated MCP servers shipping **15–60KB description documents**. If you generate
your server from an API spec, audit the description sizes.

## Step 4 — Plan for disconnects

Reconnection behavior is asymmetric by transport (Anthropic Claude Code docs):

- **HTTP/SSE servers** that disconnect mid-session are reconnected with **exponential
  backoff up to five attempts**, starting at a one-second delay and doubling each time.
- **stdio servers are local processes and are not reconnected.** If a local server must
  survive crashes, supervision is on you.
- On **initial connection**, authentication and not-found errors are **not retried**
  (they need a config change to fix); transient errors (5xx, connection-refused,
  timeout) are retried up to three times.

Internals from the CCB whitepaper's reconstructed source, useful as a model of what a
production client should do even if yours differs: remote transports keep a
consecutive-error counter and proactively close after **3 consecutive terminal errors**
(ECONNRESET, ETIMEDOUT, EPIPE) to force a clean reconnect; HTTP session expiry is
detected via `404 + JSON-RPC code -32001` and the call retried **exactly once** after
rebuilding the connection; stdio cleanup escalates SIGINT (100ms) → SIGTERM (400ms) →
SIGKILL, capping total cleanup at 600ms so a hung server can't block exit; and connection
concurrency defaults to **3** for local stdio servers (heavyweight subprocesses) vs
**20** for remote ones (lightweight HTTP).

## Step 5 — Gate consent and trust

Anthropic's docs make trust the gating step: **verify you trust each server before
connecting it** — servers that fetch external content expose you to prompt-injection
risk. The documented enforcement mechanisms:

- **Project-scoped servers require approval**, and a cloned repository **cannot approve
  its own servers** — `enableAllProjectMcpServers` or `enabledMcpjsonServers` committed
  to project settings is ignored in an untrusted folder. A repo you just cloned cannot
  grant itself tool access.
- **Per-tool forced consent:** a server author sets `_meta`
  `anthropic/requiresUserInteraction: true` to force a permission prompt on **every**
  call — it prompts even in `acceptEdits`, `auto`, and `bypassPermissions` modes, and
  denies the call in `dontAsk` mode. Use it for consent or access-grant steps where
  auto-approval would mean no human ever agreed.
- Per the CCB whitepaper, external MCP tools default to passthrough into the permission
  flow (permission rules match the `mcp__` prefix), while the client's own built-in MCP
  servers are auto-authorized — the asymmetry to replicate: your platform's vetted
  servers may skip prompts; third-party ones must not.

And remember from Step 0: if your harness applies per-command safety checks to shell
invocations (as Claude Code's Haiku check does), MCP calls bypass that layer — consent
prompts and scope pinning are what stand in its place.

## The composition rule: MCP for access, tools for actions, skills for behavior

Where the MCP layer stops. The consistent line from the format's own builders: "MCP
provides the connection to the outside world while skills provide the expertise" (Mahesh
Murag, Anthropic) — Anthropic's operational recipe for equipping a new vertical is
explicitly "the right MCP servers + the right skill library." Angie Jones (Block/Goose)
supplies the mechanism: "Skills describe the workflow. MCP provides the runner" — like
GitHub Actions and Bash, skills changed *expression*, not *execution*; even when a skill
bundles runnable files, execution still flows through tools provided elsewhere. Han Lee
(O'Reilly) adds the organizational split: MCP is "USB-C for AI" answering *what tools*
an agent has — infrastructure work — while skills are training materials answering *how
the agent should think* — knowledge work by domain experts, under different governance.

Practical decision rule (Speakeasy, who call skills-vs-MCP a false dichotomy):
**real-time, live-service data → MCP; static, curated institutional knowledge → skills;
both when a skill describes a workflow that references MCP-provided tools.** Speakeasy
also argues the "skills + code sandbox replaces MCP" shortcut breaks at org scale on four
axes — credentials, black-box code, blast radius, and centralized-updates-vs-drift — so
governance pushes the *access* layer toward MCP even when skills carry the judgment.

> **DISAGREEMENT — the complementary framing is contested from both directions by
> practitioners who measured it.** **Armin Ronacher** replaced his MCPs with skills
> entirely — the Sentry MCP cost ~8k tokens out of the box, and after its query syntax
> changed under him he now has Claude maintain a Sentry *skill* instead; skills load no
> tool definitions (the agent keeps using bash and its existing tools), and he offers no
> scenario where MCP currently wins. **LlamaIndex** found the mirror image: building
> LlamaAgents Builder, their documentation MCP's context alone was often enough — skills
> were rarely invoked and often did not yield substantially better results, and skills
> add a second misinterpretation surface on top of tool selection. Their volatility rule:
> a fast-evolving surface favors a centralized single source of truth (MCP, which stays
> current) over skill markdown that drifts and needs manual updates; a stable one favors
> lightweight skills. Jones and Anthropic hold the complementary-layers middle. Carry the
> disagreement: measure whether each layer is earning its context cost in *your* traces
> rather than assuming the three-layer stack.

## Warning signs you hardened wrong

- **A server connects but its tools never appear** — check for a `url` entry with no
  `type` (parsed as stdio and skipped); a cross-scope duplicate where a
  different-scope definition won (see the precedence dispute in Step 1); or, if it's a
  claude.ai connector, the auth method — connectors are auto-available only when the
  active authentication is the claude.ai subscription, and are not loaded under
  `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `apiKeyHelper`, or a third-party
  provider (Amazon Bedrock, Google Cloud).
- **The server's OAuth grant is broader than the review approved** — you relied on
  server-discovered scopes instead of pinning `oauth.scopes`.
- **Repeated 10k-token output warnings** — the server's output format is the bug;
  reshape it (plain text, last-N-lines) before touching `MAX_MCP_OUTPUT_TOKENS`.
- **7–9% of the context window gone at session start** (Zechner's measured magnitude for
  two popular servers) — you're loading full definitions upfront; enable deferred
  loading or retrieval-based selection, or reconsider Step 0.
- **A local stdio server silently stays down** after a crash — stdio is not reconnected;
  you assumed remote-transport backoff semantics.
- **An auto-approved call that should have had a human** — a consent-shaped tool without
  `requiresUserInteraction`, running under `bypassPermissions`.
- **A cloned repo's `.mcp.json` "just worked"** — your harness lacks the
  can't-self-approve gate Claude Code applies to untrusted folders.
- **Workflow prose accumulating inside MCP server descriptions**, or live API access
  being hand-maintained inside skill markdown — the composition rule inverted; per
  LlamaIndex, drifting skill markdown for a fast-moving surface is the tell.

## Decision summary

1. Run the Step-0 fit test (stateful? no CLI equivalent? no shell tool? verbose CLI?).
   No hit and you have code execution → a good CLI may beat an MCP server; record which
   side of the Zechner dispute you're betting on.
2. Transport: HTTP for remote (SSE is deprecated; WebSocket only for unprompted push);
   stdio for local — with your own supervision, since it isn't reconnected.
3. One scope per server, no cross-scope shadowing; secrets via `${VAR}` expansion that
   fails loudly.
4. Pin `oauth.scopes` to the security-approved subset; treat `headersHelper` as code
   under review.
5. Budget both directions: outputs against the 10k-warn/25k-max reference thresholds;
   definitions via deferred loading or retrieval (RAG-MCP: >50% token cut, 3× selection
   accuracy).
6. Plan disconnects per transport: 5-attempt exponential backoff is the remote reference
   behavior; initial-connect auth failures don't retry.
7. Gate consent: untrusted projects can't self-approve; force per-call prompts on
   consent-shaped tools; remember MCP may bypass your shell-level safety checks.
8. Compose the three layers — MCP for access, tools for actions, skills for behavior —
   and re-check each layer's context cost against your own traces, because the
   skills-vs-MCP boundary is genuinely contested.

**Out of scope:** designing the tool surface itself — tool names, schemas, parameter
shapes, and which capabilities to expose (see `designing-the-tool-surface`) — and
authoring or certifying the skills layer (see `authoring-and-certifying-skills`).
