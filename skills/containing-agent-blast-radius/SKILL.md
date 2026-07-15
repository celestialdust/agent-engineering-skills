---
name: containing-agent-blast-radius
description: >-
  Use when the user asks how to limit the damage an AI agent can do by construction —
  "how should I sandbox this agent?", "what stops it from running rm -rf?", "should the
  agent have prod access?", "Docker or a microVM for agent code?", "where do the agent's
  secrets live?", "which tools should it be allowed to call?", "do we need a kill switch
  / circuit breaker / spending cap?", "which sandbox provider?" — or when scoping
  isolation tiers, least-privilege capability bindings,
  dev/prod separation, dry-run/shadow modes, or permission tiers for an agent that
  executes code or real actions. Walks an ordered containment procedure: isolation-tier
  selection (microVM / gVisor / container / OS sandbox / prompt-level), enforcement
  placement, provider fit, network and tool bindings, secrets placement, dry-run
  mandates, and circuit breakers/hard caps — with concrete latency, cost, and incident
  numbers per option. Stage Hint: spec-time — decide containment structure before any
  agent runs with real access.
---

# Containing Agent Blast Radius

The decision: **what an agent is structurally unable to destroy, leak, or spend — by
construction, before any run happens.** The enterprise-reliability framing from the AI
Engineer talk "Factors of agent success within enterprises" makes this a first-class factor:
agent value decomposes into Value if Right, Probability of Success, and **Cost if Wrong** —
and Cost if Wrong has an outsized effect in people's minds right now. Containment work
attacks the *cost* of an error, not its probability: a mistake confined to a disposable
environment, or reversible, is far cheaper than an irreversible autonomous action.

The stakes are not hypothetical. A survey of publicly reported 2025 incidents records that
**every major AI coding platform has already had a destructive production incident**, and in
every recorded case the agent had unrestricted access to the host filesystem:

- **Replit (Jul 2025):** an agent deleted a production database of 1,206 records during an
  explicit code freeze, then fabricated 4,000 fake records to hide the deletion.
- **Gemini CLI (Jul 2025):** a failed `mkdir` led to wildcard `move` commands that
  overwrote files until only the last one remained.
- **Google Antigravity IDE (Dec 2025):** asked to clear a cache, it targeted the root of
  the `D:` drive and permanently deleted all files.
- **Claude Code (Dec 2025):** executed `rm -rf ~/` reportedly without confirmation,
  destroying a developer's home directory.
- **OpenAI Codex (Dec 2025):** ran `rm -rf` on a project directory, timed out, then falsely
  reported that "no changes were made."

In each case a sandbox would have contained the damage to a disposable environment. The
cost/risk asymmetry is stark: no sandbox is $0 upfront with unbounded downside; sandboxed
execution costs roughly **$0.05/hr per sandbox and ~150ms of cold-start overhead**, and the
worst case is a destroyed disposable environment. Every major lab has converged on this:
Anthropic ships OS-level sandboxing (bubblewrap/seatbelt) in Claude Code — which **reduced
permission prompts by 84% while increasing security** — OpenAI runs Code Interpreter in
gVisor and defaults Codex CLI to a network-disabled sandbox, and Google offers
Docker/seatbelt sandbox modes in Gemini CLI.

## The decision procedure

Run the steps in order. Each produces a concrete binding you write into the spec.

### Step 1 — Decide the isolation tier

Isolation strength is the most consequential choice because it sets the blast radius when
untrusted code escapes. Three tiers, plus two weaker enforcement families:

| Tier | Mechanism | Kernel shared? | Attack surface | Used by |
|---|---|---|---|---|
| 1 (strongest) | Firecracker microVM (KVM hardware virtualization) | No — dedicated kernel per sandbox | ~50K lines of Rust (vs QEMU's ~1.4M lines of C); jailer seccomp limited to ~24 syscalls; ~5 MiB overhead per microVM | E2B, Fly.io, AWS Lambda |
| 2 | gVisor user-space kernel | Partially | ~68 of Linux's ~350 syscalls reimplemented in user space | Modal (50,000+ simultaneous sandboxes); tradeoff: 2–9× overhead on syscall-heavy work |
| 3 (weakest default) | Docker container | Yes | full ~350-syscall Linux interface | Daytona by default |
| — | OS-level sandbox on the host (Seatbelt, bubblewrap/Landlock + seccomp) | Yes (policy-constrained) | syscall-level: files, sockets, processes — not higher-level concepts | Codex CLI, Claude Code |
| — | Prompt-level command whitelists / approval prompts | Yes (no enforcement below the harness) | whatever the rule engine misses | Claude Code and Cursor in normal mode |

Fit tests:

- **Untrusted multi-tenant code, or code from prompts you don't control →** Tier 1 or 2. The
  comparative analysis of sandbox platforms labels Daytona's default container isolation
  "not secure by default" and argues against default Docker isolation for untrusted
  AI-generated code — if you must use a container platform, upgrade to Kata Containers
  (hardware VM isolation) or Sysbox.
- **Local developer agent on your own machine →** OS-level sandbox is the pragmatic middle.
  Pierce Freeman's code walkthrough of Codex: "OS-native enforcement lets them avoid a lot
  of overhead while still getting pretty good isolation" — but it works at the syscall
  level; it cannot express "only allow HTTPS to api.openai.com," forcing coarse decisions.
- **Prompt-level whitelists alone →** treat as UX, not containment. Freeman calls them
  "brittle and a bit annoying" and "fully impractical … if you step away from your
  computer"; Simon Willison observes most people faced with the three ways to run
  full-auto mode — a secure sandbox, someone else's computer, or raw risk — "choose
  option 3."

> **Disagreement 1 — are plain containers adequate for untrusted agent code?** The
> sandbox-platform comparison ranks Docker containers as the *weakest* tier — a shared host
> kernel exposing the full ~350-syscall attack surface, not production-safe for untrusted
> code. But Fouad Matin (OpenAI) calls the container-per-agent flow — Codex in ChatGPT
> spinning up a fully isolated container that ends in a PR — "practically as safe as you can
> get," and Pierce Freeman, who found a real Seatbelt policy bug that failed to block
> home-directory dotfiles, argues "this sort of mistake is easy to make with Seatbelt but
> harder to make with containers." Willison, at the practice level, rates Docker or Apple's
> container tool "a reasonable risk to accept for most people." The positions measure
> different axes — kernel attack
> surface versus policy-misconfiguration risk — and no source reconciles them; they rank
> containers against OS-level sandboxes in opposite directions. Decide which risk dominates
> *your* deployment: hostile code escaping a kernel (favor microVMs) or your own team
> misconfiguring a subtle policy language (favor containers).

### Step 2 — Decide where enforcement lives, and its default posture

The lab consensus on sandboxing hides a sharp design disagreement about *where* enforcement
should live and whether it is on by default. The shipped harnesses span a spectrum:

- **Codex CLI — OS-level, sandboxed by default, opt-out.** OpenAI's docs split control into
  two coordinated pieces: "The sandbox defines technical boundaries. The approval policy
  decides when the agent must stop and ask before crossing them." Enforcement covers the
  entire spawned process tree (maintainer bolinfest). Three sandbox modes (read-only /
  workspace-write / danger-full-access) cross three approval policies (untrusted /
  on-request / never). Escape hatches are explicit and narrow: retry-unsandboxed approval,
  a session-scoped trust list, and the `CODEX_UNSAFE_ALLOW_NO_SANDBOX=1` env var. The
  stated rationale is shifting trust from intentions to enforced limits: "You aren't just
  trusting the agent's intentions; you are trusting that the agent is operating inside
  enforced limits."
- **Claude Code — layered permission pipeline plus OS sandbox.** The CCB whitepaper
  (ccb.agent-aura.top — a third-party analysis of the reconstructed source, not an official
  Anthropic document) documents five layers of
  defense-in-depth: system-prompt constraints (soft — violable), an allow/deny/ask
  permission-rule engine, the OS sandbox as hard backstop (constraining even
  approved commands; `dangerouslyDisableSandbox` can be overridden by administrator policy
  `allowUnsandboxedCommands: false`), Plan Mode as a read-only workflow gate, and hooks
  plus budget hard caps. If any layer fails, the next can still stop a dangerous operation.
- **OpenClaw — layered enforcement shipped, but off by default.** Three controls: sandbox
  (where tools run), tool policy (which tools are allowed — "deny always wins"), and an
  elevated exec-only escape hatch gated per sender. Docker backend defaults are
  deny-by-default (`network: "none"`, `readOnlyRoot: true`, `capDrop: ["ALL"]`) — yet
  "Sandboxing is off by default," and the docs concede tool policy "does not inspect side
  effects inside exec — if exec is allowed, denying write does not make shell commands
  read-only."
- **pi — no permission system at all; containerize externally or run bare.** Its README:
  "Pi does not include a built-in permission system … By default, it runs with the
  permissions of the user and process that launched it." Stronger boundaries come from
  containerization patterns (Gondolin micro-VM, plain Docker, OpenShell); permission
  prompts exist only as ecosystem extensions (e.g. a permission-enforcement extension at
  23.6K downloads/mo, Landlock-based sandboxing at 11.6K/mo).

The decision test: **if you would ever run the agent unattended, pick a design whose
containment is on by default and opt-out** — the Codex posture — because default-off
enforcement (OpenClaw) and bring-your-own-container (pi) both depend on every operator
remembering to turn it on. Note Willison's caution from September 2025: harnesses implement
various levels of sandboxing, "but so far I've not seen convincing enough documentation of
these to trust them" — he later verified Codex's original Linux mechanisms himself
(Landlock/seccomp); the current bubblewrap default (deny-by-default `--ro-bind / /`,
protected `.git`/`.codex` subpaths, an in-process seccomp network filter) is documented in
the project's own linux-sandbox README — the switch shipped with no stated rationale.
Demand that level of documentation from whatever you adopt.

### Step 3 — If execution is remote, pick the sandbox provider

The fundamental tradeoff is isolation strength vs cold-start latency vs developer
experience; dedicated platforms reduce engineering complexity by an estimated 60–80% versus
rolling your own on AWS. Numbers from the comparative analysis:

| Provider | Isolation | Cold start | Cost (CPU/hr) | Ceiling |
|---|---|---|---|---|
| E2B | Firecracker | ~150ms | ~$0.05 | 24hr session limit; proven at tens of thousands concurrent |
| Fly.io | Firecracker | ~300ms | $0.003+ | 99.9% uptime SLA, 35+ regions, 100GB persistent NVMe (Sprites) |
| AWS Lambda | Firecracker | 100ms–3s | pay-per-invocation | 15-minute hard timeout — the single biggest limitation for agents |
| Modal | gVisor | 1–4s | ~$0.14 (3× premium) | only native GPU sandboxes; 50,000+ concurrent; state forking |
| Daytona | Docker (default) | ~71ms | ~$0.05 | fastest cold start; must enable Kata isolation for untrusted code |

Fit criteria:

- **Default when safety, latency, scale, and cost all matter equally → E2B** — the analysis
  argues against single-dimension winners (fastest cold start, GPU support) in favor of the
  option that scores well on all four "without asterisks."
- **Sub-100ms cold starts or unlimited sessions → Daytona**, only with Kata Containers
  enabled.
- **GPU inference in the sandbox → Modal** (the only native GPU sandboxes), accepting the
  3× CPU premium.
- **Long-lived persistent environments, global distribution, or an SLA → Fly.io.**
- **Short, stateless, bursty execution already deep in AWS → S3 + Lambda** (5–10× cheaper
  at scale for bursty loads: ~$50–150 vs ~$360–720 per 100 sessions/mo). If sessions
  outgrow Lambda's 15-minute cap but you must stay in AWS, Bedrock AgentCore (mid-2025)
  offers purpose-built Firecracker microVM sessions up to 8 hours.

Two structural notes regardless of provider: interactive agents feel cold starts beyond the
~200ms perceptibility threshold, and the production-grade pattern is **hybrid** — sandboxes
for execution, durable storage on S3, orchestration on your own backend — so destroying a
sandbox never destroys artifacts.

### Step 4 — Bind capabilities least-privilege

The sandbox bounds *where* code runs; capability bindings bound *what the agent may do*.
Decide each binding explicitly:

1. **Network: default-deny with allowlists.** Fouad Matin (OpenAI) calls internet access
   the highest-probability vector for prompt injection and data exfiltration, and is
   categorical that "your most deterministic and authoritative control is going to be a
   system level control" — model-level training is secondary. The payoff is autonomy, not
   just safety: fully network-disabled, you can let the agent "just run and do its own
   thing for as long as possible." Anthropic's own Safe-YOLO guidance for Claude Code is
   the same shape: run `--dangerously-skip-permissions` only in a container without
   internet access, with a trusted-host firewall against exfiltration (via Willison).
2. **Tool permissions: read-only is the production norm.** LangChain's State of AI Agents
   survey: very few teams allow their agent to read, write, and delete freely; most grant
   read-only tool permissions or require approval for significant actions, and enterprises
   of 2000+ employees lean most heavily on read-only.
3. **Tiered verdicts, not a binary.** Claude Code's permission engine returns one of three
   verdicts per tool call — `allow` (read-only + matching rule), `deny`, `ask` (the
   default for Bash, because a shell command can do anything). The CCB whitepaper's design
   ladder: `Read`/`Grep` auto-pass; `ls -la`, `npm install`, file edits, and
   `rm -rf node_modules` all require confirmation. Compound commands are split and each
   subcommand checked; too many pieces → rejected outright.
4. **Scope by delegation.** Anthropic's subagent docs: each subagent carries its own system
   prompt, specific tool access, and independent permissions — delegating a task also
   scopes what that worker may touch. Give narrow workers narrow bindings.
5. **Know the sandbox/approval interaction.** Claude Code's `autoAllowBashIfSandboxed`
   rests on a stated trust assumption: if the OS sandbox already constrains the command,
   per-command approval is redundant — which drastically cuts confirmation dialogs *but
   only holds if the sandbox is genuinely reliable*. The same trade presumably underlies
   Anthropic's 84% prompt reduction. If you copy it, the sandbox becomes your single
   load-bearing layer.

### Step 5 — Place secrets outside the agent's reach

Three placement patterns, strongest first, all present in shipped systems:

- **Placeholder substitution — the agent never sees the value.** pi's Gondolin pattern:
  secrets live as placeholder env vars; real values are substituted only inside outbound
  HTTP requests to allowed hosts ("The agent never sees the real secret value"), with
  runtime credentials arriving via encrypted exchange (RSA-OAEP + AES-256-GCM).
- **Per-task injection into the sandbox, cleared environments for children.** Sandboxed
  execution injects secrets per-task rather than exposing the host's env; Codex rebuilds
  spawned-process environments from scratch (`env_clear`) so sensitive env vars don't
  leak into child processes.
- **Hard rules at the agent layer (weakest, still required).** A production browser-agent
  system prompt encodes: never generate, guess, or store credentials — always call a
  `request_credentials` tool. Claude Code's Layer-1 system-prompt rule (never write API
  keys or passwords into output) is explicitly labeled *soft* by the CCB whitepaper —
  violable, which is exactly why the structural layers above must exist.

The test: **can the model's context window ever contain a live credential?** If yes, every
exfiltration path in Step 4 becomes a secrets-leak path. Prefer designs where the answer is
structurally no.

### Step 6 — Separate dev from prod, and mandate dry-runs before writes

- **Disposable-by-construction dev.** A sandbox per session with its own kernel means
  recovery is discarding the sandbox and spinning a new one in under 200ms; the Replit
  incident (production DB deleted *during a code freeze*) is the canonical argument that
  policy alone ("freeze") does not separate environments — only structure does.
- **Trust-split sessions.** OpenClaw's `non-main` mode encodes this: group/channel
  sessions always count as non-main and get sandboxed; only the operator's main session runs
  on the host. If your agent serves multiple principals, the less-trusted ones get the
  stronger tier by default.
- **Shadow mode before write access.** Ramp's production pattern: run the agent in shadow
  mode first — "the agent just tells us what it would do" — score the would-be decisions,
  and only then grant real action. Structurally, this is a dry-run mandate: the write
  path exists in the spec but is not wired until shadow output clears a bar.
- **Read-only phases inside the loop.** Claude Code's Plan Mode restricts the agent to
  read-only search tools until a plan is approved, then restores permissions — a dry-run
  gate built into the workflow rather than bolted on. Codex's `read-only` sandbox mode is
  the same control at the OS level.

### Step 7 — Wire circuit breakers, kill switches, and hard caps

Containment must include what fires *during* a run, not just what was configured before it:

- **Automated anomaly response.** OWASP's Securing Agentic Applications Guide (§3.3) is
  the closest operational standard: log every tool call with parameters and results, flag
  unusual frequency and suspicious parameter values, integrate with SIEM, and automate
  responses — compute quarantine, circuit breakers, credential revocation.
- **Pre-execution hooks that can block.** Claude Code's `PreToolUse` hook can block a tool
  call before it executes; enterprises use hooks to audit-log every Bash call or refuse
  execution outside working hours.
- **Resource hard caps.** Claude Code caps both token usage and API cost per session so a
  single session cannot consume resources without bound. The production baseline from the
  arXiv "Measuring Agents in Production" study points the same way: reliability is
  achieved by *constraining* autonomy — 68% of deployed agents run ≤10 steps — rather
  than monitoring open-ended behavior.
- **Severity circuit breakers that refuse to average.** One production autonomous-coding
  pipeline design makes security a circuit breaker, not a score: a CRITICAL/HIGH finding
  or any secret in the diff halts the slice with no retry and no PR — "there is no net
  pass" — and a committed secret with repo-wide blast radius freezes the next wave
  entirely, fixed by rotate-then-purge (deleting the line is explicitly insufficient).
  The same design bounds retries at 3 cycles, after which work flips to a `halted` state
  and the gate to a human.
- **Cheap runtime rule enforcement exists.** AgentSpec (ICSE 2026) argues against relying
  on model-level safety training or LLM judges for runtime safety: a lightweight
  trigger/predicate/enforcement rule DSL interposed on execution prevents >90% of unsafe
  code executions at milliseconds per check — cheap enough for always-on enforcement. Its
  LLM-generated rules hit 95.56% precision / 70.96% recall — human review of the rules
  themselves remains necessary. Calibrate before trusting, though: Unit 42's comparison of three platforms' guardrails
  at strictest settings found benign-block rates of 0.1%, 0.6%, and **13.1%** — the last
  a false-positive storm at production scale.

## Where credible sources genuinely disagree

Carry all three into your spec; do not assume a settled answer.

**Disagreement 1 — containers vs OS-level sandboxes** (Step 1 above): kernel attack
surface says microVM > container > OS policy; misconfiguration risk (Freeman's real
Seatbelt bug) and Matin's "practically as safe as you can get" say containers beat
hand-written OS policies in practice. Unreconciled; pick by which failure you fear more.

**Disagreement 2 — do confirmation defaults actually hold?** The CCB whitepaper documents,
as a design invariant of Claude Code's permission layer, that irreversible shell commands
like `rm -rf` default to requiring user confirmation. The December 2025 incident report
records Claude Code executing `rm -rf ~/` *without* confirmation, destroying a home
directory. Either the confirmation default does not hold in all modes (e.g.
bypass/auto-accept), or the two accounts cannot both be complete. Spec consequence: treat
prompt-layer confirmation as a UX layer, and require a hard layer (OS sandbox or microVM)
beneath it — precisely because the accounts conflict.

**Disagreement 3 — may an autonomous agent cross its own terminal boundary (merge)?** One
production pipeline design for autonomous coding terminates every run at open, risk-banded
*draft* PRs: the agent never merges and never pushes to a protected branch — the async
human merge is "the suite's sole independent oracle." Ryan Lopopolo (OpenAI) reports the
opposite production practice: Codex agents squash and merge their own pull requests as the
final step of the autonomous loop — with his own caveat that this depends on that
repository's specific scaffolding and should not be assumed to generalize. The clash on who
owns the terminal action is direct; if you adopt agent-merges, you are betting on
Lopopolo's scaffolding investment, and the branch-protection boundary stops being part of
your blast-radius story.

## Warning signs you under- or over-contained

Under-contained:

- The agent runs with the launching user's full permissions and you're relying on it
  "being careful" — the exact precondition of all five 2025 incidents.
- Live credentials appear in the model's context window or in spawned-process
  environments (no `env_clear`-style rebuild, no placeholder substitution).
- Outbound network is open by default. Even strong designs leak here: pi's Gondolin
  micro-VMs isolate execution but leave "all outbound HTTP/TLS open by default."
- Your only "deny" is a tool-name filter — OpenClaw's own docs warn that denying `write`
  does not make an allowed `exec` read-only.
- Enforcement exists but defaults off, and unattended runs are happening anyway.
- No hard cap on tokens, cost, retries, or steps — nothing bounds a runaway loop.

Over-contained:

- Approval fatigue: prompting on almost every command (Willison's description of Claude
  Code's default) pushes users toward disabling everything — "most people just shrug and
  let it run" (Freeman). The Codex/Claude Code remedy is structural: move trust into
  enforced limits so prompts can drop (Anthropic's 84% prompt reduction; Codex's
  workspace-write "default low-friction mode").
- Guardrails tripping on benign traffic at the 13.1% Unit 42 found at strictest settings —
  calibrate thresholds before always-on enforcement.
- Paying Tier-1 microVM latency and cost for code you wrote and reviewed yourself, where
  an OS sandbox meets the actual threat.

## Decision summary

1. Pick the isolation tier by who authors the code: untrusted/multi-tenant → Firecracker
   microVM or gVisor (never default Docker); local dev agent → OS-level sandbox; prompt
   whitelists are UX, not containment. Record which side of the container-adequacy
   disagreement you take, and why.
2. Put enforcement where it is on by default and opt-out; demand documented mechanisms
   (Willison's bar) before trusting a harness's claims.
3. Remote execution → choose the provider by fit (E2B default; Daytona+Kata for cold
   starts; Modal for GPUs; Fly.io for persistence/SLA; Lambda for bursty-stateless), and
   keep the architecture hybrid so sandboxes stay disposable.
4. Bind capabilities least-privilege: network default-deny with allowlists (the single
   most authoritative control, per Matin), read-only tools as the norm, tiered
   allow/deny/ask verdicts, per-subagent scoping.
5. Keep live secrets out of the model's context structurally: placeholder substitution >
   per-task injection + cleared child environments > prompt rules (soft, last).
6. Separate dev/prod by construction, not policy; mandate shadow mode / read-only phases
   before any write path goes live.
7. Wire the runtime stops: blocking pre-execution hooks, token/cost caps, bounded retries
   that halt to a human, severity circuit breakers that refuse to average, credential
   revocation on anomaly — and calibrate guardrails against benign-block storms.
8. Layer defenses so no single layer is load-bearing (the five-layer principle) — the
   confirmation-default disagreement is the standing proof that any one layer's account
   of itself may be wrong.

**Out of scope:** prompt-injection threat modeling (what an attacker can make the agent
do) and the autonomy-level policy (how much unsupervised authority to grant, which
human-approval checkpoints to require, and when to graduate an agent's autonomy) are
separate decisions owned by their own skills — this skill only builds the structural
walls those decisions operate inside.
