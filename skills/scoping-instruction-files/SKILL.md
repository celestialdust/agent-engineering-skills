---
name: scoping-instruction-files
description: >-
  Use when the user asks how to write, scope, or organize agent instruction files —
  "what should go in my CLAUDE.md?", "should I split CLAUDE.md into a rules folder?",
  "how do I scope rules to certain files or directories?", "CLAUDE.md or AGENTS.md?",
  "why does the agent ignore my rules?", "one big file or many small ones?" Walks
  through the instruction-budget ceiling and the
  would-the-agent-err-without-this-line test for every candidate line, precedence and
  nesting schemes (closest-file-wins vs concatenated hierarchies), glob-conditional
  loading (Amp @-mention globs, Cursor description/globs/alwaysApply), and
  single-file-vs-modular tradeoffs for team alignment. Not for runtime context-window
  layout, compaction, or deciding what loads into a live session (that is
  budgeting-the-context-window), and not for packaging or certifying reusable
  SKILL.md skills (that is authoring-and-certifying-skills). Stage Hint:
  implement-time — apply while authoring the instruction files a repo ships.
---

# Scoping Instruction Files

The decision: **which instruction file(s) a repo ships, what earns a line in them, and
how each line is scoped so it loads only where it prevents an error.** Instruction files
(CLAUDE.md, AGENTS.md, Cursor's `.cursor/rules/*.mdc`) are the always-available steering
surface for coding agents — the AGENTS.md spec frames its file as "a README for agents: a
dedicated, predictable place to provide the context and instructions to help AI coding
agents work on your project," used by over 60k open-source projects. The failure mode is
symmetric: too little and the agent repeats the same mistakes every session; too much and
the file silently stops working. This skill is the procedure for landing between the two.

## Why every line is contested: the instruction budget

Dex Horthy (HumanLayer, "From RPI to CRISPY"), citing instruction-budget research, reports
that frontier LLMs reliably follow only **~150–200 instructions across the entire context
window** — and that ordinary scaffolding alone nearly exhausts it: system prompt ~20 +
CLAUDE.md ~30 + tools/MCP definitions ~40–60 + task prompt ~50 ≈ **~160 instructions,
leaving nothing for reasoning**. Worse, when the budget is exceeded the model does not
error — it **silently skips instructions**, and tends to skip the high-leverage ones
buried inside a monolith. His prescription for any single-purpose prompt: keep it **under
~40 instructions**.

Two consequences for this decision:

1. Your instruction file competes for the same budget as everything else. Its realistic
   share is on the order of ~30 instructions, not 300.
2. An oversized instruction file doesn't degrade gracefully — it degrades invisibly.
   "The agent ignores my CLAUDE.md" is plausibly a budget symptom, not a model defect
   — the sources document the silent-skipping mechanism, though not how often it is the
   culprit.

## The decision procedure

### Step 1 — Apply the line test: would the agent err without this line?

The core admission test, per HumanLayer's essay "Writing a Good CLAUDE.md" (as catalogued
by the awesome-claude-code curated list): for each candidate line, ask **whether Claude
would actually err without it**. If the agent would do the right thing anyway — because
the behavior is obvious from the code, the framework's conventions, or the model's
defaults — the line is spending budget to purchase nothing. The same essay grounds the
file in instruction-budget reasoning and progressive disclosure: don't front-load what can
be discovered on demand.

Supporting tests from the sources:

- **Content, not constraints.** Thariq Shihipar (Anthropic, Claude Code team) reports that
  Anthropic removed **80% of Claude Code's own system prompt** because newer models want a
  smaller prompt whose content is "context, not just constraints," avoiding the "do not do
  this" phrasing earlier models required. Prefer lines that inform ("tests run via
  `uv run pytest`") over lines that forbid.
- **Routing rules over content dumps.** Nate Herk ("Every Level of a Claude Second Brain
  Explained") treats the root file as a **router**: role, priorities, and pointers — "if
  you ever need to find information about [X], look in this folder." His rationale: the
  agent "is not just going to go search your entire code base automatically — you wouldn't
  want it to... If it doesn't know something lives somewhere, it's probably not going to
  find it." Properly routed, "you will stop having to re-explain things." A pointer costs
  one instruction; the content it points to costs nothing until followed.
- **What the AGENTS.md spec recommends** (advisory, not required — the format is
  deliberately schema-free): project overview, build/test commands, code style, testing
  instructions, security considerations — "anything you'd tell a new teammate." Note the
  spec's loop-behavior commitment on test commands: if you list them, "the agent will
  attempt to execute relevant programmatic checks and fix failures before finishing the
  task" — so a listed command is not documentation, it changes agent behavior.
- **Accrete empirically.** Claude Code's `#` command adds a memory line mid-session; add
  the line at the moment the agent repeats an error — the would-err test applied in
  reverse, with evidence in hand. Lines added this way have already proven they pay rent.

### Step 2 — Pick the file standard: CLAUDE.md, AGENTS.md, or both

- **Not README.md.** The default many repos fall into — folding agent instructions into
  the README — is the branch the AGENTS.md spec explicitly argues against, with three
  stated reasons for a separate file: a clear, predictable place for agent instructions;
  READMEs kept concise for humans; and precise agent-focused guidance that complements
  existing docs. The dedicated file carries "the extra, sometimes detailed context coding
  agents need: build steps, tests, and conventions that might clutter a README or aren't
  relevant to human contributors."
- **AGENTS.md** is the cross-vendor standard — it emerged from OpenAI Codex, Amp, Jules
  from Google, Cursor, and Factory, is now stewarded by the Agentic AI Foundation under
  the Linux Foundation, and its adopter list names 23 tools. But adoption is not uniformly
  native even among adopters: the spec's own FAQ shows Aider needs `read: AGENTS.md` in
  config and Gemini CLI needs a settings entry. And **Claude Code is absent from the
  adopter list** — do not assume it reads AGENTS.md natively.
- **CLAUDE.md** is what Claude Code creates (`/init`) and auto-loads on every launch; the
  pi coding agent and Amp both accept it as a fallback (pi prefers AGENTS.md when both
  exist in a directory).
- **Both, cheaply.** Three portability moves from the sources: the spec's migration idiom
  is a symlink (`mv AGENT.md AGENTS.md && ln -s AGENTS.md AGENT.md`); Herk either
  duplicates CLAUDE.md as AGENTS.md or just references `@AGENTS.md` from inside CLAUDE.md
  so each harness reads its own entry point; either way, maintain **one** source of truth
  and alias the rest — two diverging instruction files is worse than one imperfect one.
- **Cursor rules are a separate, richer format**: per the awesome-cursorrules collection
  (PatrickJS), Cursor Project Rules are Markdown-based `.mdc` files living in
  `.cursor/rules/` with structured frontmatter (see Step 3). If your team uses Cursor
  alongside a CLI agent, the repo ships both surfaces.

### Step 3 — Choose the scoping scheme (the scoping ladder)

Climb only as far as the repo's shape demands. Each rung trades simplicity for a smaller
always-on footprint.

**Rung 1 — one always-on root file.** Fit: small repo, few rules, all genuinely
universal. Failure mode (Herk): when the router file grows too big "it can start to get
messy and feel ignored" — Herk ties this degradation to context rot; the instruction-budget
arithmetic above predicts the same failure by a second mechanism.

**Rung 2 — nested per-directory files.** The AGENTS.md spec's model for monorepos:
"Agents automatically read the nearest file in the directory tree, so the closest one
takes precedence and every subproject can ship tailored instructions." Scale datapoint
from the spec: the main OpenAI repo has **88 AGENTS.md files**. Fit: monorepos or any
repo whose packages have genuinely different conventions. Each subtree pays only for its
own rules.

**Rung 3 — glob-conditional loading.** Guidance attached to file *patterns*, not
directories. Two public schemes:

- **Cursor's `description`/`globs`/`alwaysApply` frontmatter** (per the
  awesome-cursorrules collection): `description` explains the rule's purpose, `globs`
  lists the file patterns where the rule auto-attaches (e.g. `**/*.ts, **/*.tsx`), and —
  the collection's explicit contribution guidance — "use `alwaysApply: false` to keep the
  rule scoped to matching or requested context, and use `alwaysApply: true` only for
  universal guidance that should apply to every request."
- **Amp's glob-scoped @-mentions** (Amp Owner's Manual): AGENTS.md can @-mention other
  files including glob patterns, and "mentioned files with globs will only be included if
  Amp has read a file matching any of the globs" — so, illustratively, glob-scoped React
  rules would load only once the agent has actually read a React file.

Fit: rules relevant to one language, framework, or file type in a polyglot repo. A
Terraform style guide loaded while editing TypeScript is pure budget waste.

**Rung 4 — lazy subtree loading.** Amp goes one further: root-and-parent AGENTS.md files
are always included, but "subtree AGENTS.md files are included when the agent reads a
file in the subtree" — loading keyed to what the agent actually touches, not eager
loading of every nested file. If your harness supports this, deep nesting becomes nearly
free.

**Past the top rung, you've left this decision.** Amp's Owner's Manual draws the boundary
line: "Use AGENTS.md for durable instructions, skills for task-specific agent guidance,
plugins for custom tools or event-driven behavior, and MCP only when integrating an MCP
server." If a chunk of guidance is a *procedure invoked for a kind of task* rather than a
standing rule, it belongs in a skill — that packaging decision is
authoring-and-certifying-skills, not this one.

### Step 4 — Single file vs modular rules folder (team alignment)

The Shorthand Guide to Claude Code offers the two layouts explicitly: **a single
CLAUDE.md** (everything in one file, at user or project level) or **a modular rules
folder** of `.md` files grouped by concern — its example grouping: security,
coding-style, testing, git-workflow, agents, performance.

Tradeoffs to weigh:

- **For modular:** the awesome-cursorrules collection's team case — shared
  `.cursor/rules/*.mdc` files "keep AI assistance aligned across contributors," covering
  framework usage, security requirements, testing conventions, and workflow details, and
  well-scoped rules "reduce repeated manual editing" because suggestions fit the codebase
  on the first pass. Two further points are this skill's own inference, not the sources':
  per-concern modules review cleanly (a security-rules PR touches one file) and pair
  naturally with Rung-3 glob scoping — a testing module attaches to test globs, a styling
  module to CSS globs.
- **For single-file:** one file is one place to look, and its total size is visible at a
  glance — a modular folder hides its aggregate budget. Dex Horthy's per-prompt cap gives
  a usable module ceiling: if any single always-loaded module exceeds **~40
  instructions**, split or trim it; if the *sum* of always-loaded modules approaches the
  file's ~30-instruction realistic share of the budget, modules must become conditional
  (Rung 3) or routed pointers (Step 1), not just reorganized.
- **No proven standard — fit over fashion.** Herk argues explicitly against copying
  anyone's layout as "the right way": "there is not yet a standard way that has been
  proven the best... All that matters is: do you have proper routing in place, and does
  it make sense to you, and does it make sense to your AI?"

### Step 5 — Verify the precedence your harness actually implements

Do not assume the spec's semantics; the sources document at least three loading models,
and your nesting scheme only works under the model your harness runs.

| Harness | Loading model (per its own docs) |
|---|---|
| AGENTS.md spec | "The closest AGENTS.md to the edited file wins; explicit user chat prompts override everything" |
| pi | Concatenates the hierarchy: global `~/.pi/agent/` → parent directories top-most first → current directory; the most specific "overwrites or extends parent/global context"; AGENTS.md preferred over CLAUDE.md per directory |
| Amp | cwd + parent AGENTS.md up to `$HOME` always included, plus system-wide (`/etc/ampcode/AGENTS.md`) and `$HOME/.config/amp/AGENTS.md`; subtree files lazy-loaded on read |
| Claude Code | Launch-directory CLAUDE.md auto-included every session; an `@`-file reference additionally pulls in the CLAUDE.md of that file's directory *and its parent directories* |

> **Disagreement — closest-file-wins vs concatenated hierarchy.** The AGENTS.md spec
> states a single-winner rule: the closest file to the edited file wins. pi's README
> documents the opposite: all levels load and concatenate, with the most specific
> extending or overwriting the rest. Under the spec's rule a subtree file *replaces* the
> root file's guidance; under pi's, the root file is *always present* and the subtree
> adds to it. A nested layout written for one model misbehaves under the other — a root
> rule you expected everywhere may vanish inside a subtree (spec model), or a subtree
> override may arrive alongside the contradictory root rule (concatenation model). Test
> your harness before relying on either.

One more reach limit, from Anthropic's subagent documentation: Claude Code's built-in
**Explore and Plan subagents skip CLAUDE.md files entirely** (to keep research fast and
cheap), while other built-in and custom subagents load them. Instructions you assumed
were universal do not reach every context the harness spawns.

## Where credible sources genuinely disagree

Carry these into your decision; do not smooth them.

### Disagreement 1: Always-loaded file vs dynamic per-session injection

- **Always-loaded camp:** the note owner's notes on the DeepLearning.AI Claude Code
  course present CLAUDE.md's
  automatic inclusion on every launch as its central benefit, and the Shorthand Guide to
  Claude Code keeps best-practice rules in CLAUDE.md/`.rules` for Claude to ALWAYS
  follow.
- **Dynamic-injection camp:** the Long Form Guide to Claude Code (affaan-m) argues
  against "putting everything in CLAUDE.md/`.claude/rules` which loads every session,"
  preferring `claude --system-prompt "$(cat memory.md)"` for surgical per-session
  control. Its mechanism argument: `@file` content enters as *tool output*, whereas
  `--system-prompt` content lands in the actual system prompt, and the instruction
  hierarchy weights system prompt > user messages > tool results — so injection is
  faster (no tool call), more authoritative, and slightly more token-efficient. The same
  author concedes that for most day-to-day work the difference "is marginal and often
  more overhead than it's worth."

Practical reading: default to the always-loaded file for team-shared repo truth (it is
the only mechanism teammates and CI inherit automatically); reach for injection when one
session genuinely needs different standing rules than the repo default.

### Disagreement 2: Durable instruction files vs on-demand freshness

- **Durable-file camp:** the AGENTS.md spec treats the file as "living documentation" of
  everything you'd tell a new teammate, and the awesome-cursorrules collection's whole
  premise is reusable, checked-in project knowledge that keeps output consistent.
- **Freshness camp:** Dex Horthy argues on-demand research beats static onboarding docs —
  static docs go stale and "contain lies faster than code," because code is the source of
  truth; agents should generate a fresh research document per task rather than trust a
  standing description.

The reconciliation the sources point toward — but do not settle — is content class: build
commands, tool mandates, and routing pointers change slowly and belong in the file;
*descriptions of how the code currently works* rot fastest and are the part Horthy's
critique hits hardest. When in doubt, ship the pointer ("architecture docs live in
`docs/`; verify against the code") rather than the claim. The closest-file-wins
disagreement in Step 5 is the third open split.

## Warning signs you scoped wrong

- **The agent ignores rules that are plainly in the file.** Count your instructions —
  past the ~150–200 ceiling the model skips silently, and tends to skip high-leverage
  instructions buried inside a monolith (Horthy); an always-on file competing with heavy
  tool/MCP scaffolding is plausibly among the first to be skipped.
- **You correct the same mistake across sessions.** A line is missing — it fails the
  would-err test in the confirming direction. Add it at the moment of the error (`#` in
  Claude Code).
- **The root file has become long and is visibly drifting out of use** — Herk's "messy
  and feel ignored." Convert content lines to routing pointers; push per-area rules down
  to nested files or globs.
- **Framework-specific rules load on every request** in a polyglot repo — the exact case
  the awesome-cursorrules guidance reserves `alwaysApply: false` + `globs` for.
- **The file describes code behavior that has since changed** — Horthy's staleness
  failure. Descriptions of the code rot; commands and pointers survive.
- **Rules mysteriously absent in some contexts** — check whether the harness spawned a
  context that skips instruction files (Claude Code's Explore/Plan subagents) or whether
  your nesting assumed the wrong precedence model (Step 5).
- **Two instruction files drifting apart** (CLAUDE.md vs AGENTS.md maintained by hand) —
  collapse to one source plus a symlink or `@`-reference (Step 2).

For continuous enforcement, the awesome-claude-code curated list catalogs linters and
scorers for exactly these files — agnix (validates CLAUDE.md, AGENTS.md, hooks, and MCP
config, with autofixes) and Schliff (a deterministic multi-format quality scorer) — worth
wiring into CI once the team depends on the files.

## Out of scope

Runtime context layout — what loads into a live session, compaction, token budgeting —
is **budgeting-the-context-window**. Packaging reusable task procedures as skills and
certifying them is **authoring-and-certifying-skills**. This skill owns only the
instruction files a repo ships.

## Decision summary

1. Budget first: the file's realistic share is ~30 of a ~150–200-instruction ceiling, and
   overruns fail silently (Horthy). Every line must pass the would-the-agent-err test
   (HumanLayer); prefer context over constraints (Anthropic) and routing pointers over
   content dumps (Herk).
2. Pick the standard by what your harnesses actually read: AGENTS.md for the 23-tool
   cross-vendor list (Claude Code not on it), CLAUDE.md for Claude Code — and alias one
   to the other (symlink or `@`-reference) rather than maintaining two.
3. Climb the scoping ladder only as far as the repo demands: one root file → nested
   per-directory files (monorepos; closest-wins per the spec) → glob-conditional rules
   (Cursor's `globs`/`alwaysApply`, Amp's @-mention globs) → lazy subtree loading (Amp).
   Task-shaped guidance graduates out of instruction files into skills.
4. Choose single-file vs modular by team shape — the Shorthand Guide names the two
   layouts: modular concern-grouped rules align contributors (awesome-cursorrules) and,
   as this skill's own inference, review cleanly; cap any always-loaded module near ~40
   instructions and make overflow conditional, not merely reorganized.
5. Verify your harness's precedence empirically — closest-file-wins (spec) and
   concatenated hierarchy (pi) are incompatible models — and note which contexts skip
   instruction files entirely.
6. Record your side of the open disagreements: always-loaded vs injected, durable file
   vs on-demand freshness — and what evidence would flip you.
