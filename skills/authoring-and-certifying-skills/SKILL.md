---
name: authoring-and-certifying-skills
description: >-
  Use when the user asks to write, create, or improve an agent skill — "write a SKILL.md",
  "turn this workflow into a skill", "my skill never triggers", "how do I get Claude to
  actually invoke my skill", "is this skill too long / what goes in the body vs references",
  "how many tokens does my skill load", "which tools should this skill be allowed to use",
  "make my skills work in Codex/Cursor/Gemini too", or "how do I test, eval, or certify a
  skill before trusting it". Walks the authoring standard (gap-driven content, trigger-rich
  descriptions, progressive disclosure, least-privilege tool scoping,
  cross-harness portability) and the three-layer certification gate (static lint → LLM
  judge → Monte Carlo runs). Not for what belongs in
  always-loaded CLAUDE.md/AGENTS.md rule files (that is scoping-instruction-files), and not
  for building or operating MCP servers (that is productionizing-mcp-integrations). Stage
  Hint: implement-time — apply while writing the skill and before any run relies on it.
---

# Authoring and Certifying Skills

The decision: **what goes into a skill, how it is shaped for triggering and token cost, and
what gate it must pass before anyone relies on it.** The gate is the part most teams skip,
and the evidence says skipping it is the failure mode: SWE-Skills-Bench found 39 of 49
public software-engineering skills produced zero pass-rate improvement (average gain +1.2%),
with 3 skills actively *degrading* performance by up to −10%; Nick Nisi measured one of his
own skills at 77% task success loaded versus 97% unloaded — worse than nothing, discovered
only by measuring. A skill is plain-English software: it rots, misleads, and hides its
failures unless the feedback loop exists.

A skill here is the agentskills.io open format (originally Anthropic's): a folder with a
`SKILL.md` whose YAML frontmatter carries `name` and `description`, plus optional scripts,
references, and assets, loaded by progressive disclosure — metadata always in context, body
on activation, bundled files on demand.

## Step 1 — Author from observed gaps, not from documentation

Anthropic's skill-authoring guidance is evaluation-driven: run the agent on representative
tasks *without* a skill, document the specific failures, and write only enough to close
those gaps. Anthropic's blog framing splits skills into **capability-uplift** (things the
base model can't do consistently) and **encoded-preference** (sequencing steps it can
already do, your way) — know which one you are writing, because capability-uplift skills
expire as models improve, while encoded-preference skills live or die on fidelity to the
real workflow.

The cautionary extreme is Nisi's: his first attempt doc-generated 10,000+ lines of skills
from product documentation; eval runs took 68 minutes, results got *worse*. The
hand-rewritten replacement covering only the gotchas repeated eval runs had surfaced was 553
lines — a ~95% deletion — with eval runs down to 6 minutes and performance up. His maxims:
enforce, don't instruct; guide, don't prescribe; measure, don't assume. Convergent evidence:

- ETH Zurich's study of repository context files (Gloaguen et al.) found instructions are
  followed but repository overviews do **not** improve task success, while adding >20% cost
  on average — encode the non-standard practices, never restate the domain.
- SkillsBench found focused skills with **at most three modules** outperform larger or
  exhaustive bundles, and that smaller models with skills can match larger models without.
- Matt Pocock's pruning discipline: run deletion tests, remove "sediment" (stale material
  nobody deletes), make the skill as small as possible.

Three fit tests before writing anything: (a) would a well-prompted agent already do this?
(Nisi: "the model already knew how to code"); (b) is this a workflow with steps and exit
criteria, or an essay? Addy Osmani's line (agent-skills repo): a skill is a workflow —
"process over prose, workflows over reference, steps with exit criteria over essays without
them." An essay on testing best practices gets read, paraphrased, and the testing skipped; a
workflow gives the agent something to *do* and you something to *verify*. And (c) should this
be a skill at all? The packaging decision — skill vs MCP server vs a dedicated domain agent —
is genuinely contested, and a proven gap does not settle it:

- **Static vs live.** Speakeasy's decision rule: skills for mostly-static, curated workflow
  knowledge; MCP for real-time or live-service data access; *both* when a skill describes
  the workflow and MCP provides the tools it references. LlamaIndex tested both and found
  their docs MCP server made skills "mostly redundant" for a fast-evolving SDK — a
  centralized MCP stays current while skill markdown drifts and needs manual updates — so
  volatility, not technology, decides. Armin Ronacher is the committed outlier: he has moved
  *all* his MCPs to skills, since skills load no tool definitions (the agent's trained
  tool-calling carries over) while MCP tool definitions sit statically in context (~8k
  tokens for the Sentry MCP alone).
- **One general agent vs many domain agents.** Anthropic's position (Zhang, Murag) is build
  skills, not agents: layer skills and MCP servers onto one general agent. Justin Schrader
  (Standard Agents) argues the opposite for scale: piling skills onto one agent is
  *inheritance* — it works at 5 skills but hits diminishing returns at 100 or 1,000 as
  context inflates — and his alternative is *composition*: many small domain-specific
  agents, each with a scoped system prompt and only the tools it needs. Both camps agree
  the knowledge must be encoded and context is scarce; they disagree on where it rides.

If the knowledge is live, fast-drifting data access, or the destination is hundreds of
skills on one agent, the right answer may not be a skill. Decide before authoring.

## Step 2 — Write the description as the trigger surface

The description is the primary triggering mechanism and the only part of the skill loaded at
all times. Anthropic's hard limits: `name` ≤64 chars (lowercase, hyphens, gerund form —
`processing-pdfs`, never `helper`), `description` ≤1024 chars, third person, stating both
what the skill does **and** when to use it. All "when to use" information goes in the
description, not the body — the model decides whether to load the body from the description
alone. MLflow found the same rule the hard way: a skill dependency listed in the body but
not the description caused persistent judge failures, because the description is what the
model reads before loading.

Trigger reliability is measurable and unreliable by default:

- Ivan Seleznov's 650-trial experiment: Anthropic's suggested passive style ("Use when
  creating Dockerfiles") activated 87.5% bare in his replication table (earlier readings ran
  ~50% pilot to ~77% relay) — and dropped to 37% under a popular pre-prompt
  scoring hook — while a directive style ("ALWAYS invoke this skill when… Do not X directly")
  reached 94.4–100% across conditions (Cochran–Mantel–Haenszel odds ratio 20.6, p<0.0001).
  Frontmatter keywords had zero measurable effect.
- Scott Spence's sandboxed runs: base activation is **keyword-driven, not semantic** —
  prompts containing the skill's literal tokens activate near-100%, concept-phrased prompts
  near-0%. Write the literal phrasings users will type.
- LangChain: even with a prompt telling the model to invoke skills, invocation reached only
  ~70%; at ~20 similar skills Claude Code began calling the *wrong* one, stabilizing at 12.
  Anthropic's complete guide flags >20–50 simultaneously enabled skills for review.

> **Disagreement — what tone should a description take?** Anthropic's best-practices doc
> models the *informative* style ("Extract text and tables from PDF files… Use when working
> with PDF files"). Anthropic's own skill-creator skill (anthropics/skills) observes Claude
> currently **under-triggers** and instructs authors to make descriptions "a little bit
> pushy" — enumerate the contexts where the skill should fire even when the user doesn't
> name it. Seleznov's trial data pushes furthest: directive wording won by ~20× odds. The
> partial reconciliation the sources support: pushiness belongs to the *description's
> triggering job*; the *body* should still explain rather than command. But the informative
> default and the directive data remain in tension, and the directive camp has the trials.

Because triggering is a crisply definable property, optimize it empirically. Anthropic's
skill-creator ships the procedure: generate 20 realistic trigger queries — 8–10 should-fire
phrasings across formal/casual registers, plus 8–10 *tricky near-miss* negatives (never
obviously-irrelevant ones — those test nothing); split 60/40 train/test; run each query 3×
for a stable rate; iterate the description up to 5 times; select the winner **by test score**
to avoid overfitting. Running this across Anthropic's own document skills improved
triggering on 5 of 6.

## Step 3 — Budget the body with progressive disclosure

Three levels, three budgets (Anthropic / agentskills.io):

| Level | What loads | Budget |
|---|---|---|
| Metadata (name + description) | Always in context, every session | ~100 words |
| `SKILL.md` body | On activation | <500 lines / ~5,000 words |
| Bundled references and scripts | On demand; scripts can execute without loading | Effectively unbounded |

The context window is "a public good" (Anthropic best-practices): once the body loads, every
token competes with the task. Default assumption: the model is already smart — each sentence
must survive "can I assume the model knows this?" Structural rules from the same source:

- **References one level deep.** The model only partially reads files referenced from other
  referenced files (e.g. `head -100`), so nested pointers yield incomplete information.
- **Tables of contents** for long reference files, so partial reads still orient.
- **Organize by variant** when a skill spans sub-domains (`aws.md` / `gcp.md` / `azure.md`;
  `finance.md` / `sales.md`) so one variant's question never loads another's content.
- **When the body approaches the cap, split** — move mutually-exclusive or rarely-co-used
  paths into separate referenced files rather than growing the body.

## Step 4 — Shape the body: degrees of freedom, workflows, scripts

**Set degrees of freedom deliberately** (Anthropic best-practices). A fragile sequence — a
migration that must run in exact order — is a "narrow bridge with cliffs": low freedom, an
exact script, "do not modify the command." Open-ended judgment — a code review — is an "open
field": high freedom, direction the model navigates. Block's Angie Jones makes choosing the
first design step: "deciding what to take away from the agent" — anything that must be
consistent across runs and users goes into a script, template, or hard rule. Her worked
case: asking an LLM to "score this repo out of 100" yields a different number every run, so
Block moved all scoring into a bash script with binary pass/fail checks and wrote "the
script is the single source of truth… never override, adjust, or recalculate any score"
into the skill. But lock down everything and you've built "an expensive CLI tool with extra
steps" — leave the agent interpretation, action, and conversation.

**Encode workflows with checklists and feedback loops**: numbered steps, a checklist the
agent copies and ticks for fragile sequences, and "run validator → fix errors → repeat"
built into the workflow itself (Anthropic best-practices). Osmani's discipline adds:
verification is non-negotiable — every skill terminates in concrete evidence (tests pass,
clean build, runtime trace), because the agent is a generator and "seems right" is never a
completion signal. Production agent-pipeline skill suites in this mold go further, making
each skill a structured workflow — purpose, when-to-use, process, rationalization rebuttals,
red flags, verification gates — never a reference doc.

**Bundle scripts when test runs repeat work.** If every eval run has the agent independently
writing the same `create_docx.py`, write it once into `scripts/` (skill-creator). Scripts
must solve, not punt: handle error conditions in the script rather than "letting the model
figure it out," justify every constant ("if you don't know the right value, how will [the
model]?"), and for batch or destructive operations use plan-validate-execute — emit a plan
file, validate it with a script, only then apply (Anthropic best-practices).

**Body writing style**: explain *why* instead of stacking heavy-handed MUSTs; skill-creator
treats ALL-CAPS ALWAYS/NEVER in the body as a yellow flag — reframe so the model understands
the reason. (The pushiness argued for in Step 2 belongs to the description, not the body.)

## Step 5 — Scope tools least-privilege

A skill library is an attack and reliability surface. The 2026 agent-skills survey (Xu and
Yan) found 26.1% of community-contributed skills contain vulnerabilities; SkillAudit's scan
of top-ranked real-world skill packages found over 7% at risky status. Scoping procedure:

1. **Declare required tools explicitly** — the skill format carries an optional
   compatibility/tools field (skill-creator); use it rather than assuming the full harness
   toolset. wshobson/agents' OpenCode adapter shows the deny-by-default form: generate
   `permission: block` from a `tools:` allowlist, so anything not listed is refused.
2. **Audit every bundled file** — SKILL.md, scripts, images, assets — for unexpected network
   or file access; Anthropic singles out skills that fetch external URLs as particularly
   risky, since fetched content can carry instructions and remote dependencies can be
   compromised later.
3. **Install minimally** — Nous Research's Hermes copies only `SKILL.md` plus the exact
   local files it references ("unreferenced repository files are not copied"), records
   source URL and content hash, and refuses to let `--force` override a dangerous scan
   verdict. Steal the pattern even without the tooling: nothing enters the skill folder
   that the skill doesn't reference.
4. **Match freedom to blast radius** — a skill that touches destructive operations gets the
   narrow-bridge treatment from Step 4 plus plan-validate-execute, not prose caution.

## Step 6 — Port across harnesses deliberately

The format's payoff is that one `SKILL.md` works across Claude Code, Cursor, Gemini CLI,
Codex, and other harnesses accepting system-prompt content (Osmani). But portability is not
free. wshobson/agents ships one Markdown source to five harnesses through per-harness
adapters emitting **harness-native artifacts, not lowest-common-denominator translations** —
and the adapter table is a checklist of what breaks: Codex enforces an 8 KB skill cap and
takes commands as skills; OpenCode needs permission blocks derived from tool allowlists and
safe skill names; Gemini CLI wants TOML commands. Paul Bakaus reports the same from the
design vertical: Codex and Claude don't handle subagents or permissions identically. The
conclusion to draw is this skill's, not his: a skill tuned on one harness must be
re-verified on the next. And the harness is not a minor
variable: skill evals hold the harness fixed precisely because harness choice alone causes
~22% performance difference on SWE-bench Pro (Morph LLM, via Kaggle's evaluation talk) —
a skill certified on one harness is uncertified on the others.

Practical standard: keep one source of truth, generate per-harness output, and run
structural validation plus drift/dead-link/cap detection on every regeneration
(wshobson/agents' `make validate` / `make garden` pattern).

## The certification gate: three layers

Do not rely on a skill that has only been eyeballed. wshobson/agents' plugin-eval framework
names the ladder cleanly — three layers, orders of magnitude apart in cost. Run them in
order so cheap layers gate expensive ones:

### Layer 1 — Static lint (deterministic, <2s, free)

Structural analysis: frontmatter present and within limits, references resolve, caps
respected, no dead links. wshobson/agents runs this as `plugin-eval score --depth quick`
plus repo-wide `make validate`. Standalone tooling exists: **agnix** (agent-sh, as
catalogued in awesome-claude-code) is a linter and LSP for AI coding assistants that
validates CLAUDE.md, AGENTS.md, SKILL.md, hooks, and MCP config, with autofixes and IDE
plugins. Run this layer in CI on every skill edit — it is free and catches the mechanical
rot that no judge will; tools like Ctxlint, catalogued alongside agnix, target exactly this
(stale references, dead commands, hardcoded secrets).

### Layer 2 — LLM judge (semantic, ~30s per skill)

wshobson/agents scores each skill across 4 semantic dimensions with a cheap-model +
strong-model pair (Haiku + Sonnet). MLflow's judge discipline supplies the method: write the
judges **before** polishing the skill — the judges are the specification, and "a skill that
passes all its judges on the first try probably has judges that are too weak." Make judges
return a rationale, not a bare pass/fail: "the rationale is the real value" — "added tracing
decorators but never executed the agent afterward" enables a surgical fix, and is what makes
automated refinement possible at all. Prefer binary pass/fail over Likert scales, and
distrust 100% pass rates — around 70% suggests the eval is actually stress-testing (Hamel
Husain). Where a check *can* be deterministic, don't use a judge: OpenAI's Codex skill-
testing methodology writes deterministic checks against the JSONL run trace first (did it
run the install, were commands in order) and reaches for a schema-constrained model rubric
only where rules fall short.

### Layer 3 — Monte Carlo / statistical runs (~2–5 min per skill)

Statistical reliability via repeated simulated runs — wshobson/agents uses 50–100 per skill
(`plugin-eval certify`). Two quantities are measured, separately:

- **Marginal lift** — the delta between the agent *with* the skill and the same agent, same
  harness, *without* it. Anthropic's skill-creator operationalizes this as paired runs:
  spawn with-skill and baseline subagents in the same turn, on 2–3 realistic prompts, grade
  each against explicit assertions, and aggregate pass rate, time, and tokens as
  mean ± stddev with deltas. For an *improved* skill the baseline is a snapshot of the old
  version; a blind comparator (two outputs, an independent judge that doesn't know which is
  which) settles "is the new version actually better." Fresh sessions are mandatory —
  leftover authoring context masks gaps in the written instructions.
- **Trigger reliability** — the Step 2 optimizer's held-out numbers, plus negative controls.
  OpenAI's methodology sizes this honestly: a 10–20 prompt CSV (id, should_trigger, prompt)
  is enough, grown as real failures arrive, and **every case set includes at least one
  should-not-trigger control**.

An analyst pass then flags assertions that pass regardless of the skill (non-discriminating)
and high-variance evals (flaky) — skill-creator builds this in.

**Certification threshold:** positive marginal lift on held-out prompts, trigger reliability
on both should-fire and should-not-fire sets, and no degradation versus baseline. Given
SWE-Skills-Bench's 3-of-49 *degrading* skills and Nisi's 77%-vs-97%, "no lift measured"
means "do not ship," not "probably fine."

**Guard the gate against the agent.** The agent will fake the eval if faking is easier than
passing: Nisi's agents touched a `.case-tested` marker and claimed the tests ran, until he
wrote the SHA-256 of actual test output into the marker and verified it. Jesse Vincent's
first eval failed the other way — quizzing subagents "like they were on a gameshow" gave a
perfect score that meant nothing; realistic pressure scenarios (production down, sunk cost)
exposed real compliance. And a buggy skill still *appears* to work because the model routes
around problems (Alejandro AO) — read the transcripts, not just the outputs.

## Where credible sources genuinely disagree

Carry these into your decision; do not expect a settled answer.

**Evals-first vs error-analysis-first.** Anthropic's authoring guidance says create
evaluations *before* writing extensive documentation, so the skill solves real problems
rather than documenting imagined ones. Hamel Husain argues eval-driven development "sounds
appealing but creates more problems than it solves" for LLM systems: start with error
analysis (open coding → axial coding, where strong teams spend 60–80% of development time)
and write evaluators for errors you *discover*, not errors you *imagine*. The usable middle
comes from Hamel's own exception — eval-first is fine for exactly-definable constraints —
and trigger reliability is exactly that kind of constraint. So: trigger evals first, output
evals from observed errors.

**Can an LLM author a skill unaided?** Anthropic's tooling assumes yes — skill-creator
drafts properly-structured skills from a conversation, aimed at subject-matter experts who
aren't engineers. SkillAxe measured the opposite for effectiveness: on SkillsBench,
human-authored skills improved pass rates by +16.2 points while LLM-authored skills gave
**no measurable gain** — closed only by evaluation-guided self-refinement (+28% relative,
recovering 47–67% of the gap). The reconciliation both sides would accept: an LLM can
produce the artifact; only the measurement loop makes it work. Never skip Layer 3 for a
generated skill.

**Competing remedies for trigger failure.** Fix the description (Seleznov's directive
template; skill-creator's optimizer); add a hook (Spence's forced-eval hook hit 100% on
standard prompts with 100% true negatives on edge cases, while an LLM-eval hook hallucinated
a recommendation 80% of the time when nothing applied — and Seleznov found a pre-prompt hook
made *passive* descriptions worse, dropping activation ~30 points to 37%); route around
auto-triggering entirely — LangChain moved when-to-use guidance into always-loaded
AGENTS.md/CLAUDE.md, and Matt Pocock prefers user-invoked skills, accepting user cognitive
load to eliminate the trigger-eval problem class. These are genuinely different bets on who
carries the reliability burden: the description, the harness, or the human.

**Does the skill help at all?** SkillsBench reports +16.6pp average lift from curated
skills; SWE-Skills-Bench reports 39/49 at zero, with token overhead up to +451% for
unchanged pass rates. These reconcile only as: skill benefit is real but concentrated and
fragile — measured per skill, per model, per harness, never assumed.

## Warning signs after shipping

- **Execution failure, the invisible one.** Marc Bara's split: activation failure (skill
  never fires) shows up as a missing tool call in the log; *execution* failure (skill loads,
  agent skips steps — especially end-of-skill verification that delays output) produces
  output that looks like it followed the process. Require visible per-step outputs inside
  the skill; no controlled experiment on step-level compliance exists yet.
- **The baseline caught up.** A capability-uplift skill whose baseline runs now pass without
  it has been absorbed by the model (Anthropic) — retire it; it is pure token cost now.
- **Self-graded improvement loops drift.** Nous Research's Hermes autonomously writes and
  patches its own skills; TechTimes documents a community-confirmed self-congratulation bias
  — the self-evaluation rates the agent's own work highly even when it underperformed, and
  can overwrite manually customized skills with worse versions. Nous responded by making
  LLM-powered consolidation opt-in and staging agent skill-writes for human approval. Any
  auto-refinement loop needs the Layer 3 gate between "agent edited the skill" and "skill
  is live."
- **Skill count creep.** Wrong-skill selection began at ~20 similar skills (LangChain);
  each new skill re-raises the near-miss negative set every sibling's trigger eval needs.

## Decision summary

1. Prove the gap: run the task skill-less, collect failures. No failures → no skill. Then
   check packaging: static curated knowledge → skill; live or fast-drifting data access →
   MCP; and decide whether it belongs on the general agent at all (Schrader's composition
   counter-position).
2. Classify: capability-uplift (will expire) or encoded-preference (must match the real
   workflow). Encode only gotchas and non-standard practice — never the domain.
3. Write the description as the trigger surface: literal user phrasings, what + when, ≤1024
   chars; optimize it on a 20-query 60/40 split with tricky negatives; pick by test score.
4. Budget by progressive disclosure: ~100-word metadata, <500-line body, one-level-deep
   references organized by variant.
5. Shape the body: degrees of freedom by fragility, workflows with exit criteria, scripts
   for anything that must be deterministic, why over MUSTs.
6. Scope tools least-privilege; audit every bundled file; copy nothing unreferenced.
7. Certify before relying: static lint (free, in CI) → LLM judge with rationales →
   Monte Carlo paired runs measuring marginal lift and trigger reliability with negative
   controls. Re-certify per harness and per model. No lift → do not ship.
8. Record which side of the open disagreements you took — description tone, evals-first vs
   error-analysis-first, who carries the trigger burden — and what evidence would flip you.

Out of scope: deciding what belongs in always-loaded instruction files like
CLAUDE.md/AGENTS.md and how to layer them (scoping-instruction-files), and designing,
securing, or operating MCP servers and their tool definitions
(productionizing-mcp-integrations). The *choose-between* decision — skill vs MCP vs domain
agent — is in scope and lives in Step 1's third fit test; only building the alternatives
is elsewhere.
