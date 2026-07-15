---
name: instrumenting-agent-traces
description: >-
  Use when the user asks how to instrument an AI agent with traces — "what spans should my
  agent emit?", "how do I add OpenTelemetry to my agent?", "OTel GenAI or OpenInference?",
  "how do I group traces into sessions for replay?", "should I log prompts and completions?",
  "how do I redact PII from LLM traces?" — or is wiring span attributes, session IDs, or
  trace-payload redaction into an agent codebase. Walks the decisions in order: which span
  convention to adopt, span taxonomy and required attributes per span type, session/replay
  wiring, the content-capture choice, the PII-redaction playbook (choke-point
  processor, detection tiers, gateway-vs-app placement), and instrumentation placement. Not for
  debugging or analyzing traces already collected (that is running-trace-error-analysis),
  and not for alerting, monitors, SLOs, or budget kill-switches on top of traces (that is
  monitoring-production-agents). Stage Hint: implement-time — apply while writing the
  instrumentation code, after the architecture is chosen.
---

# Instrumenting Agent Traces

The decision: **which span convention, what attributes each span type must carry, how
sessions wire together for replay, and where prompt content and PII get handled** — settled
before the first span is emitted, because a redaction layer or session model is far cheaper
to ship with the first exporter than to retrofit after traces are flowing.

The working vocabulary, used by LangChain and Braintrust alike, is three primitives:

- **Run/span** — one LLM call or tool call.
- **Trace** — one end-to-end execution.
- **Thread/session** — all traces of a multi-turn interaction.

The session layer earns its place because errors in a late turn often originate turns
earlier — a trace-only model cannot show you that.

Work the five decisions in order; each constrains the next.

## Decision 1 — Pick the span convention

Two published conventions compete, plus a documented gap in the OTel GenAI conventions.

### Option A: OpenTelemetry GenAI semantic conventions

The emerging community default. Know its maturity before betting on it: the conventions live
in a dedicated repository (`open-telemetry/semantic-conventions-genai`) and remain in
**Development status** — every `gen_ai.*` attribute carries a Development stability badge;
only borrowed attributes (`error.type`, `server.address`) are Stable. The GenAI SIG formed
April 2024; v1.37 revamped chat-history capture, v1.41 added reasoning-token attributes and
`invoke_workflow`; as of May 2026 there is still no formal release and no public
stabilization timeline (per Greptime's walkthrough of the conventions).

- **Fit:** stack-wide community defaults, simple agents, and anywhere you want portability
  across backends. Adoption is led by coding agents (OTel project blog): VS Code Copilot
  emits OTel traces, metrics, and events; OpenAI Codex exports structured logs and metrics;
  Claude Code exports metrics and logs with trace support in beta.
- **Cost:** attribute names may still change; content capture is opt-in (see Decision 4),
  so you get no prompts/completions until you deliberately enable them.

### Option B: OpenInference (Arize's convention)

- **Fit:** explicit span kinds (LLM, TOOL, AGENT, CHAIN, RETRIEVER) with first-class
  retrieval/re-ranking spans and explicit document types — built for RAG-heavy agent
  workloads. Ships auto-instrumentors for LangChain, LlamaIndex, OpenAI, Google ADK, Mastra,
  AWS Strands, and CrewAI. Captures prompts/completions **by default** with message typing,
  token counts, cost, and model parameters.
- **Cost:** default content capture means the PII playbook in Decision 5 is mandatory on
  day one, not optional.
- Both conventions ride OTel transport and stay backend-portable — this is a schema choice,
  not a lock-in choice.

The published recommendation split comes from Arthur AI's June 2026 head-to-head — read it
knowing Arthur is vendor-interested (it favors OpenInference, and names its antagonist: the
assumption that OTel GenAI suffices for production agents today). Arthur's split: **OTel
GenAI for stack-wide community defaults and simple agents; OpenInference if building
production agents today with RAG-heavy workloads.**

### The gap AgentTelemetry documents — a live disagreement, not a settled fact

AgentTelemetry (AIware 2026) argues the OTel GenAI conventions are **structurally
insufficient** for agents: five orchestration phases — planning, reasoning, guardrails,
delegation, memory — have no span-level representation. In its 2,940-configuration fault
harness, vanilla OTel/OTel+GenAI detected only **0.429 of 14 fault types versus 1.000** for
its full 9-span-kind taxonomy, and reasoning loops — **75% of agent failures on 112
SWE-bench Lite instances** — are invisible to vanilla OTel. Carry the caveats with the
claim: the 1.000 detection rate is a structural upper bound (the spans were designed for the
paper's own fault taxonomy), and the work is single-author and unreplicated. The OTel side
is absorbing the critique rather than rebutting it: the paper's author proposed a `plan`
operation span (semantic-conventions PR #3594), which was redirected to the dedicated GenAI
repo and merged there as PR #97, with CrewAI and LangChain reference scenarios. The critique
is documented against OTel GenAI only; no source extends it to OpenInference or records the
Arize side responding. (Labeled inference, not a documented finding: OpenInference's span
kinds — LLM, TOOL, AGENT, CHAIN, RETRIEVER — likewise include no planning, guardrails,
delegation, or memory kinds.)

**Practical consequence:** if your agent does planning, delegation, or memory operations,
adopt a standard convention as the base and add custom spans for those phases now — do not
wait for the standard to cover them.

## Decision 2 — Span taxonomy and required attributes per span type

The canonical trace shape (OTel project blog): a top-level `invoke_agent` span with child
`chat` spans (LLM calls) and `execute_tool` spans.

### Inference spans (LLM calls)

- **Name:** `{gen_ai.operation.name} {gen_ai.request.model}`; span kind CLIENT.
- **Required (only two):** `gen_ai.operation.name` (chat, generate_content,
  text_completion) and `gen_ai.provider.name` (openai, anthropic, aws.bedrock…).
- **Recommended, not Required:** token usage — `gen_ai.usage.input_tokens` /
  `output_tokens`, plus cache-aware `cache_creation.input_tokens` /
  `cache_read.input_tokens`. Set these anyway — the monitoring layer computes per-request
  cost from token usage (see `monitoring-production-agents`).
- **Sampling-critical rule:** five attributes (operation, provider, request model, server
  address/port) must be set **at span creation**, not at span end, so head-sampling can
  decide before content capture. Setting them late silently breaks samplers.

### Agent spans

Five categories in the OTel GenAI conventions: `create_agent {gen_ai.agent.name}` (CLIENT),
`invoke_agent` (CLIENT and INTERNAL variants), `invoke_workflow {gen_ai.workflow.name}`
(INTERNAL), and `plan {gen_ai.agent.name}` (INTERNAL — the PR #97 addition).
`execute_tool` spans nest under agent/inference spans. `gen_ai.conversation.id` is
Conditionally Required only "when the system maintains conversation history with available
identifiers" — note it for Decision 3.

### MCP tool calls

Their own new conventions, also Development status: `mcp.method.name`, `mcp.session.id`,
`mcp.protocol.version`.

### Metrics that ride along

`gen_ai.client.operation.duration` (latency histogram) and `gen_ai.client.token.usage`
(token histogram with exponential buckets 1 → 67,108,864).

### What the standard doesn't tell you to capture — Braintrust's per-span prescriptions

Braintrust's agent-tracing guidance fills in the content each span type needs to be
debuggable:

- **Tool-call spans:** arguments, raw outputs **including empty/partial results and error
  messages**, latency, cost, and retries. Braintrust specifically calls out capturing
  empty/partial results and error messages — not just successful outputs.
- **Memory operations, two-sided:** reads capture query + returned entries + relevance
  scores; writes capture what was written, where, and what triggered it. This is what
  catches stale reads and cross-session leakage.
- **Multi-step workflows:** decision reasoning, branching with correlation IDs, and
  repetitive stuck states.

## Decision 3 — Session replay wiring

This layer is **not standardized at all** — plan for it explicitly. The only standardized
multi-turn threading hook is `gen_ai.conversation.id`, and it is merely Conditionally
Required "when available"; every platform rolls its own session model above it. Braintrust
states the three-layer need (spans → traces → sessions) from the vendor side.

The concrete wiring pattern, documented by Langfuse's OTLP integration:

1. **Mint a session ID at conversation start.** Any sessionId string under 200 US-ASCII
   characters groups traces into a replayable session (Langfuse's constraint).
2. **Propagate it to every span.** Langfuse maps OTel spans into a proprietary
   session/trace/observation model with two-level attributes (`langfuse.session.id` and
   `langfuse.user.id` at trace level; `langfuse.observation.*` below) — and to filter by
   user or session, those attributes must be present on **every span in the trace**. The
   documented fix is an OTel `BaggageSpanProcessor` that propagates the session/user pair
   to all downstream spans automatically.
3. **Do not hand-set session attributes per call site.** That is how you get the
   partial-filter failure mode below.

**Warning sign:** session filtering returns some spans of a trace but not others → baggage
propagation is missing on a code path.

## Decision 4 — Content capture: whether and where prompts/completions live

**The spec default is no content.** Prompt/completion content (`gen_ai.input.messages`,
`gen_ai.output.messages`, `gen_ai.system_instructions`, `gen_ai.tool.definitions`) is
**Opt-In** in the OTel GenAI conventions with an explicit PII warning: instrumentations
"SHOULD NOT capture them by default, but SHOULD provide an option for users to opt in."
The env-var opt-in is `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true` (Greptime).

If you opt in, the spec blesses two capture modes, and where large payloads should live is
a genuine, unresolved disagreement:

- **On-span JSON:** VS Code Copilot puts content directly on span attributes
  (`github.copilot.chat.otel.captureContent=true`).
- **External storage with a reference URL on the span:** Greptime recommends this for
  production.
- No source publishes retention-cost numbers to settle it. The scale data argues for
  external storage as payloads grow: LangChain's Interrupt 26 keynote reported P50 trace
  payloads growing 6KB→37KB and P99 364KB→12MB in two years, with one customer shipping
  50TB of trace data a day; Braintrust's Brainstore post reports typical spans ~50KB and
  traces ~10MB — 2–3 orders of magnitude larger than APM data.

**The third position — capture no content at all:** Anthropic's multi-agent research
system monitors **decision patterns rather than conversation contents** to preserve
privacy. If your privacy posture forbids payload capture, this is the published
precedent: you can still debug from span structure, tool names, timing, and status.

If you chose OpenInference in Decision 1, remember it captures content **by default** —
Decision 5 stops being optional the moment the first span exports.

## Decision 5 — The PII-redaction playbook

Two practitioner sources converge on the same architecture: Gabriel Anhaia (Monta) on the
mechanics, TrueFoundry on the latency/placement numbers.

### The architecture (Anhaia)

1. **Redact at a single choke point** — a SpanProcessor / custom SpanExporter wrapper that
   every span passes through before export. Never scatter redaction across call sites.
2. **Two-pass detection:** regex inline on everything (emails, cards, phones); NER via
   Microsoft Presidio on sampled spans (names, locations, SSNs).
3. **Replace identifiers with deterministic HMAC-SHA256 tokens** — same input → same
   token, irreversible — so per-user correlation survives without storing PII.
4. **Keep the debuggability skeleton:** span names, timing, status, tool names, token
   counts, model ID, cost, and derived attributes (text length, presence flags) stay.
5. **Default-deny field policy:** a written per-field policy of
   {field, classification, action, retention}; **unlisted attributes are dropped**.

The fields that actually need redaction (Anhaia): `gen_ai.prompt`, `gen_ai.completion`,
tool-call arguments, system prompts carrying retrieved context, and error messages with
interpolated inputs.

### The numbers (TrueFoundry, on a 500-token payload)

| Detection tier | P99 latency |
|---|---|
| Regex + entropy | ~3ms |
| NER | ~70ms |
| External PII APIs | 400ms+ |

Mutation (rewrite the payload) adds directly to time-to-first-token; validation (block the
request) can run concurrently at zero happy-path latency.

### The coverage trap

TrueFoundry names four PII insertion points — **user input, RAG context, tool results,
model output** — and observes that "most pipelines guard only point 1." The choke-point
processor (Anhaia) is the natural answer to TrueFoundry's four points, since it sits after
all of them — that pairing is this skill's inference; the sources state each half
separately.

### Gateway vs application layer — a real tradeoff, not a default

- **Gateway-layer redaction** wins for uniform compliance and centralized audit
  (TrueFoundry).
- **Application-layer** wins when redaction needs app context or authorized de-redaction.
- A third placement exists at the backend: some observability platforms scrub at ingest —
  Datadog's Sensitive Data Scanner redacts PII by default (see
  `monitoring-production-agents` for the platform layer).

### Semantic distortion

Generic `[PERSON]` placeholders collapse distinct people and corrupt the trace's meaning —
use `[PERSON_1]` / `[PERSON_2]` or session-scoped maps (TrueFoundry).

## Decision 6 — Where the instrumentation code lives

Placement splits three ways, and the OTel project itself documents baked-in-vs-external as
an open architectural question:

1. **Framework-baked-in OTel** (e.g. CrewAI).
2. **External instrumentation libraries** (Traceloop/OpenLLMetry; OpenInference
   auto-instrumentors).
3. **Gateway/proxy capture** — pairs naturally with gateway-layer redaction (Decision 5).
   An adjacent, sourced caution: OWASP's Securing Agentic Applications Guide warns that
   network-layer guardrails miss multi-turn injection for lack of session context — weigh
   the same session-blindness before making the gateway your only capture point (that
   transfer to trace capture is this skill's inference).

## Warning signs you instrumented wrong

- Session filters match some spans of a trace but not others → missing
  `BaggageSpanProcessor` propagation (the Langfuse-documented failure).
- Sampling-critical attributes set at span end → head-sampling silently can't use them.
- Content flowing to spans with no redaction choke point — especially after adopting
  OpenInference, whose default is capture-on.
- Redaction logic duplicated across call sites instead of one SpanProcessor/Exporter.
- Only user input is PII-guarded while RAG context, tool results, and model output flow
  through raw — TrueFoundry's "most pipelines guard only point 1."
- Tool-call spans that omit empty/partial results and error messages — Braintrust's
  per-span prescription explicitly includes them.
- Memory instrumented one-sided (writes but not reads, or vice versa) — stale reads and
  cross-session leakage become invisible.
- Planning/reasoning/delegation phases emit no spans — the 57%-of-faults blind spot
  AgentTelemetry measured in vanilla OTel GenAI.

## Out of scope

This skill owns the instrumentation spec only. **Not** what to do with collected traces —
error analysis, failure clustering, trace triage (that is `running-trace-error-analysis`) —
and **not** alerting, monitors, SLOs, or budget enforcement built on top of the telemetry
(that is `monitoring-production-agents`).

## Decision summary

1. Pick the convention: OTel GenAI for stack-wide defaults and simple agents;
   OpenInference for RAG-heavy production agents today (Arthur's split — vendor-interested).
   Either way, if your agent plans, delegates, or uses memory, add custom spans for those
   phases now (the AgentTelemetry gap; `plan` is already upstreamed as PR #97).
2. Emit the canonical shape — `invoke_agent` → `chat` + `execute_tool` — with the two
   Required inference attributes plus token usage, and set the five sampling-critical
   attributes at span creation.
3. Enrich per Braintrust: tool args + raw outputs including empties/errors + retries;
   two-sided memory instrumentation; decision reasoning and correlation IDs on branches.
4. Wire sessions yourself (nothing standard exists): mint a sessionId (Langfuse caps it
   at 200 US-ASCII chars; check your backend's limit), propagate via
   `BaggageSpanProcessor` to every span.
5. Decide content capture deliberately: default off (OTel spec); if on, choose on-span vs
   external storage knowing no consensus exists and payload scale favors external; or
   follow Anthropic and trace decision patterns without contents.
6. If content is captured, ship the redaction playbook with the first exporter: one
   choke-point processor, regex-everything + NER-on-samples, HMAC-SHA256 tokens,
   default-deny field policy, all four insertion points covered, and a deliberate
   gateway-vs-application placement call.
