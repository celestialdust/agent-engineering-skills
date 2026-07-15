---
name: keeping-the-harness-minimal
description: >-
  Use when the user asks how much scaffolding their agent harness should carry, or what to do
  with it when a new model ships — "should we rip out this workaround now that the new model
  is out?", "a new model just dropped, what happens to our harness?", "is our harness
  over-engineered?", "how minimal should the harness be?", "which of our scaffolds are dead
  weight?" — or when defining a standing model-release response ritual. Walks
  the simplicity default (each scaffold earned by a real failure, built for removal), the
  removability test, and a four-step release ritual: re-baseline evals within
  days, stress-test each component's assumption, prune what the new model absorbed, scan for
  product overhang. Not for choosing which harness components to build in the first place
  (that is designing-the-agent-harness), and not for the production protocol of swapping the
  model behind a live deployed agent (that is staging-model-swaps). Stage Hint: spec-time —
  apply while scoping harness ambition, before implementation.
---

# Keeping the Harness Minimal

The decision: **how much scaffolding your harness carries, and what you do with all of it
every time a more capable model ships.** The governing principle is Rich Sutton's Bitter
Lesson as agent builders apply it: structure added to compensate for a model's current
limits becomes dead weight — and then a bottleneck — once the model improves. Hyung Won
Chung's formulation (quoted by Han Lee): "add structure for the level of compute you have,
then remove it, because the structure becomes the bottleneck for the next level of compute."
Philipp Schmid's version is the operational slogan: **"Build to Delete"** — "If you
over-engineer the control flow, the next model update will break your system."

This skill has two halves that share one discipline: a **design-time default** (minimal,
failure-earned, removal-ready) and a **model-release response ritual** (re-baseline, prune,
scan for overhang). Teams that do the first half well find the second half cheap; teams that
skip the first half discover on release day that their scaffolding is load-bearing debt.

## Why minimal is the default, not an aesthetic

Three arguments, each independently sourced:

1. **The scaling argument.** The Bitter Lesson's application to agent systems (ThinkDepth.ai's
   self-balancing framing): methods with more structure perform better initially but plateau
   as compute increases; less-structured approaches scale better long-term. The optimal
   amount of structure is therefore *compute-dependent*, which means any structure added for
   a current-model constraint must be **explicitly designed for later removal** — a temporary
   crutch, not architecture. Manus's application-layer version: don't hardcode task-specific
   logic — "the boundary is shifting; what required custom training two years ago now works
   with good context engineering." LangChain's harness-layer version: where possible, "get
   out of the way and take advantage of improvements in the underlying reasoning models."

2. **The empirical argument — minimal harnesses already win head-to-head.** Terminal-Bench
   2.0's authors (Merrill, Shaw et al.) built Terminus 2 as a deliberately minimal neutral
   testbed — a single headless-terminal tool — and it *beat the vendors' own production
   harnesses on their own models*: Claude Opus 4.5 scored 57.8% under Terminus 2 vs 52.1%
   under Claude Code; Gemini 2.5 Pro scored 32.6% vs 19.6% under Gemini CLI. Cost was not
   even close: Opus 4.5 consumed 3.9M input tokens under Terminus 2 against 256.9M under
   Claude Code for a similar score. Han Lee's distribution-shift version of the same point:
   "A thin harness with fat skills loses a few benchmark points on niche tasks and wins
   everywhere the distribution shifts."

3. **The unmeasured-scaffolding argument.** Scaffolding you never measured is frequently
   net-zero or net-negative. SWE-Skills-Bench found 39 of 49 public SWE skills yield zero
   pass-rate improvement (average gain +1.2%), three actively degrade performance (up to
   −10%), and token overhead runs up to +451% with pass rate unchanged. Nick Nisi measured
   one skill at 77% task success loaded versus 97% unloaded — worse than nothing, discovered
   only by measuring. The default posture toward any scaffold is *presumed useless until its
   marginal lift is measured*.

## Rule 1 — every scaffold earns its place from a real failure (the ratchet)

Addy Osmani names the core habit a **ratchet**: treat every agent mistake as a permanent
signal and encode a constraint so it never recurs — but **add constraints only after a real
failure, and remove them only when a capable model has made them redundant**. (The Deep Feed
traces the operational definition to Mitchell Hashimoto: "anytime you find an agent makes a
mistake, you take the time to engineer a solution such that the agent never makes that
mistake again.") Every line of a good harness config traces to a specific thing that went
wrong; Osmani reports HumanLayer keeps its AGENTS.md under 60 lines, every line earned by a
past failure or hard constraint — a pilot's checklist, not a style guide.

Viv Trivedy's derivation test is the admission gate: start from the behaviour you want (or
want to fix) and derive the harness piece that delivers it. If you can't name the behaviour
a component exists to deliver, it probably shouldn't be there.

Speculative scaffolding — added for failures you *imagine* the model will have — fails both
tests. It never had a failure to trace to, so the release ritual below can never tell you
when it became removable.

## Rule 2 — the removability test, on every scaffold

Han Lee's test, verbatim: ask how long it would take to remove a piece of scaffolding.
**"If the answer is 'an hour,' you have an option. If the answer is 'a week,' you have a
debt."** Run it on every component at design time, and re-run it whenever the harness grows.

Pair it with the assumption ledger. Prithvi Rajasekaran (Anthropic Labs) and Anthropic's
harness write-ups state the underlying fact: **every component in a harness encodes an
assumption about what the model can't do on its own — and those assumptions are worth stress
testing**, because they may be wrong now and they go stale as models improve. The practical
move: write down, next to each component, the specific model deficiency it compensates for.
A component whose assumption you can't articulate is Trivedy's test failing; a component
whose assumption you can articulate is one you can re-test mechanically on release day.

Schmid documents what "designed for removal" looks like in production practice: Manus
refactored its harness five times in six months; LangChain re-architected Open Deep Research
three times in a year; Vercel removed 80% of its agent's tools. Churn at that rate is only
survivable if each piece was an hour-option, not a week-debt.

## The model-release response ritual

Run this within days of any frontier release on your provider — not next quarter. Two facts
set the urgency. First, vendors ship new models as immediate drop-ins: Anthropic released
Claude Sonnet 4.5 "available everywhere today," at unchanged pricing ($3/$15 per million
tokens), recommending it "for all uses" as "a drop-in replacement" — the swap costs nothing
but the re-evaluation. Second, capability moves in jumps, not drift: Anthropic reported
OSWorld going from 42.2% to 61.4% in four months, and Thariq Shihipar (Anthropic, Claude
Code team) reports capability arriving in "spiky" ways — which is why (this skill's
inference) no changelog will enumerate the jumps for you.

### Step 1 — re-baseline your evals

Run your existing eval suite on the new model, harness unchanged, and compare against the
old model's numbers. The Sonnet 4.5 announcement's customer quotes show what re-baselining
looks like (each figure is that customer's own claim, not an independent benchmark): Replit
re-ran its internal code-editing benchmark (9% error rate on Sonnet 4 → 0%); Cognition
measured +18% planning performance and +12% end-to-end; HackerOne reported 44% faster
vulnerability intake. If you have no suite to re-run, that is the finding — Anthropic's
skill-creator tooling exists in part because authors otherwise have no way to tell "whether
a skill still works with a new model."

Then run the conditions that make pruning decidable: **baseline-without-scaffold runs** —
measure the marginal lift of the artifact by running the same tasks with and without it,
holding everything else fixed. Anthropic's skill-creator guidance draws the key distinction
for skills: **capability-uplift** skills (techniques the model lacked) become unnecessary as
the base model improves — *if the baseline passes the evals without the skill, the technique
was absorbed* — while **encoded-preference** skills (your conventions, your workflow) are
durable regardless of model capability. Anthropic states this for skills; extending the same
logic to every other harness component is this skill's move, and it holds for the same
reason — a scaffold is a technique the model may absorb. Scott Spence's activation measurements show the
baseline genuinely climbing under you between releases (Sonnet 4.5 skill activation at ~55%
with no hook, "climbing with each model release"): a number you measured two models ago is
not a number.

### Step 2 — stress-test every scaffold's assumption

Walk the assumption ledger from Rule 2 and ask, per component: does the new model still have
the deficiency this compensates for? The canonical worked example is Rajasekaran's
long-running-coding harness: built for Opus 4.5 as a planner / generator / evaluator system
with a 10-sprint decomposition and a per-sprint evaluator, then re-examined on Opus 4.6 —
**the sprint construct was removed entirely** because the model natively handled the job
without that decomposition, and the per-sprint evaluator collapsed to a single final pass.
The reasoning given: "every component in a harness encodes an assumption about what the
model can't do on its own, and those assumptions are worth stress testing." Osmani's
parallel example: Opus 4.6 killed the context-anxiety failure mode seen in Sonnet 4.5 —
whatever scaffolding existed to manage that failure mode became dead code overnight.

Also check what the *platform* absorbed: alongside Sonnet 4.5, Anthropic shipped context
editing and a memory tool in the API — vendor features that may make hand-rolled context
and memory scaffolds redundant; check yours against them.

### Step 3 — prune what the model absorbed

Remove the scaffolds whose assumptions failed the stress test. This is the ratchet's
under-used second clause — constraints are removed when a capable model makes them redundant
— and it happens at every layer. Shihipar reports Anthropic removed **80% of Claude Code's
system prompt**, with a generational account of why: the Sonnet 3.5-era best practice was
small prompt / few tools / many examples; mid-generation models wanted larger prompts; the
newest class wants a *smaller* prompt again: "the examples tend to constrain it, because it's
actually more imaginative than the examples we give it." His prescription for the new class:
"context, not just constraints," dropping the "do not do this" phrasing older models needed.

Lee's history is the macro version of the same pruning: 2023's RAG pipelines existed because
context windows were small; 2024's workflows existed because tool-calling in a loop was
unreliable; by early 2025 interleaved reasoning and tool use was native model behavior. Each
dissolved structure had been somebody's harness code. Pruning is not free-fall minimalism —
the leaner harness should be *re-measured* (Step 1's suite again) before it ships. What the
leaner shape buys, in Rajasekaran's V2 numbers: on Opus 4.6 his de-sprinted harness ran a
browser-DAW build in 3 h 50 m for $124.70, the builder staying coherent for over two hours
with no sprint decomposition at all.

### Step 4 — scan for product overhang

The release ritual is not only subtractive. Shihipar's term is **capability overhang**:
models get smarter in spiky ways, and the question after each release is "what is now
possible?" — capabilities that existed but that your harness (or your product's ambition)
was suppressing. His tracked example: Claude Code's ask-a-question tool, which Opus 4 "could
barely call," Opus 4.5 could drive as a 40-question spec interview, and the next generation
could turn into a full HTML report with embedded questions — the same tool, re-scoped upward
at each release. Output formats climbed the same curve (markdown → plan mode → in-depth HTML
reports). His framing of why this scan is on *you*: "what contains them is us" — the harness
and prompts are a function of your understanding of the model, so a release invalidates your
understanding, not just your scaffolds. And his economic nudge: the new class changes the
implicit trade-off math ("good, fast, cheap — now it's pick three"), so product decisions
that were priced under the old model deserve re-pricing.

## What survives pruning

Pruning is a test, not a purge. The calibrating counter-datum: on Opus 4.5, the same harness
whose sprint construct 4.6 later made removable had beaten the solo baseline decisively —
Rajasekaran's first-hand benchmark had the solo run finish in 20 minutes for $9 with a
*broken play mode*, while the full planner/generator/evaluator harness took 6 hours and $200
(over 20× the cost) and produced a working, playable game. "Minimal by default" means
failure-earned scaffolds, not zero scaffolds, on tasks beyond the model's solo reliability.
Rajasekaran's Opus 4.6 pass removed the sprint construct but
**kept the planner** — without it the generator under-scoped and built a less feature-rich
app — and **kept the evaluator as a single final pass**. His rule for the keep decision: a
component like the evaluator is worth its cost only when the task sits *beyond what the
current model does reliably solo*, and that boundary moved outward from 4.5 to 4.6 — so the
same component can be load-bearing on this release and dead code on the next. Other
categories the sources mark durable: encoded-preference scaffolds (Anthropic's skill-creator
distinction — your conventions don't get absorbed into anyone's weights); sub-agents, which
probably survive "for true parallelism and for context isolation" (Lee, even in his maximal
dissolve forecast);
and the substrate underneath the harness — for Lee, "training/evaluation data, environments,
tasks, and infrastructure… the durable substrate that lets you rebuild harnesses as models
change"; for Schmid, "Competitive advantage is no longer the prompt. It is the trajectories
your Harness captures." Your eval suite is the one asset the ritual makes *more* valuable
with every release.

## The tradeoff axes

| Axis | Maximal harness | Minimal harness |
|---|---|---|
| **Reliability today** | Higher on your current model and current task distribution — every scaffold patches a real observed failure | Lower on niche tasks; Lee concedes it "loses a few benchmark points" |
| **Riding the model curve** | Each scaffold risks becoming the bottleneck for the next capability level (Chung); over-engineered control flow breaks on model updates (Schmid) | Improvements land for free — LangChain's "get out of the way" |
| **Distribution shift** | Overfit to the tasks the scaffolds were tuned on | "Wins everywhere the distribution shifts" (Lee) |
| **Model coupling** | Deepens co-evolution lock-in: models are post-trained against harness actions, so swapping a tool like `apply_patch` for `str_replace` can regress performance (Trivedy, via Osmani) | Less surface to be coupled to |
| **Token economics** | Can be orders-of-magnitude heavier (256.9M vs 3.9M input tokens for a similar Terminal-Bench score) | Cheap by construction |
| **Release-day cost** | Every component needs the assumption stress test; week-debt scaffolds stall the ritual | Ritual is fast; fewer assumptions to re-test |

## Where credible sources genuinely disagree

Do not smooth these; carry both positions into the decision.

### Disagreement 1: Does the harness dissolve into the model, or persist?

- **Dissolve camp.** Pierre-Carl Langlais (Vintage Data): "the model is the product" — his
  exhibit is OpenAI's DeepResearch, "an entirely new model, able to perform search
  internally, without any external calls, prompts or orchestration"; the application layer
  gets automated first. Han Lee forecasts the terminus within two years — "The model ate the
  harness" — with nothing durable but data, environments, tasks, and infrastructure, and
  treats the harness as a 90-day artifact; Gregor Zunic's ~600-line Browser Use harness (a
  helpers file the agent itself edits) is his exhibit that "the harness shrinks; the model
  fills the gap."
- **Persist camp.** Osmani: as models improve, the space of interesting harness combinations
  "doesn't shrink, it moves" — improved capability makes some scaffolding dead code while
  opening new failure modes needing new scaffolding. Zhang et al. (the harness-disclosure
  position paper) cite the empirical trend running his way: "Claude Code redesigned rather
  than removed harness components as capability grew." Rajasekaran's first-hand version: on
  each new model, strip pieces no longer load-bearing *and add new pieces for greater
  capability* — the interesting work is finding the next combination.
- **The usable middle.** Schmid straddles both camps — the harness is essential precisely
  because benchmarks "rarely test how a model behaves after its 50th or 100th tool
  call/turn," *and* you must Build to Delete. Both camps converge on what survives: the
  trajectories, evals, and environments. For this skill's purposes the dispute changes the
  *stakes* of pruning, not the procedure: if the dissolve camp is right, aggressive pruning
  is survival; if the persist camp is right, pruning is routine maintenance that frees
  budget for the new scaffolds each release demands. Either way you run the ritual.

### Disagreement 2: Does the harness even dominate performance?

This bears on how much total investment harness minimalism is arbitrating over.

- **Model-first.** Terminal-Bench 2.0's authors conclude, hedge included, that "model
  selection is usually more important than agent scaffold when optimizing for performance"
  — Codex CLI gained 52% moving GPT-5-Nano → GPT-5.2 while Gemini 2.5 Pro gained only 17%
  swapping scaffolds.
- **Harness-first.** Zhang et al.'s Binding Constraint Thesis: for long-horizon tasks with
  comparable frontier models, harness-induced variance is "often comparable to or larger
  than" model-induced variance — their 3×3 factorial measured harness variance at 7.80× model
  variance with six ranking reversals (a ratio they explicitly do not claim is universal).
- **The published partial reconciliation.** Claw-SWE-Bench's controlled numbers: among
  functional harnesses on a strong model the model axis (29.4pp) exceeds the harness axis
  (12.5pp), but the harness spread widens to 27.4pp on a weaker model, and a broken output
  adapter alone swings 54.3pp. Zhang et al. scope their thesis to long-horizon tasks and
  comparable frontier models. Practical consequence: the stronger your model and the more
  standard your task horizon, the more the Bitter Lesson math favors staying minimal and
  spending on the model.
- **But the weak-model gradient is itself contested.** Harness *variance* matters more on
  weak models (Claw-SWE-Bench's 27.4pp vs 12.5pp spread; HarnessX reports harness-evolution
  gains "largest where baselines are lowest") — yet Writer's "Harness Effect" finds the
  opposite gradient: quality gains correlate r=0.99 with baseline model strength, and Qwen
  3.6 actively *degrades* (−0.031) under the orchestration-heavy harness, because "the same
  richer harness that a strong model converts into quality, a weaker model experiences as
  load." No committed source reconciles the two gradients; Writer's own partial
  reconciliation separates the axes — efficiency gains are model-invariant (every model in
  its grid gets 33–61% cheaper) while quality gains are "earned by capability." So on a
  weaker/cheaper model, harness choice moves outcomes the most in *both* directions: do not
  read "harness matters more on weak models" as license to pile on scaffolding there.

## Warning signs

### You are over-scaffolded (design-time failures)

- A component exists whose behaviour you cannot name — Trivedy's derivation test failing.
- A constraint traces to no specific past failure — speculative scaffolding the ratchet
  never admitted.
- Removing any given scaffold would take a week, not an hour — Lee's debt condition.
- Your instruction files read as style guides rather than failure checklists (HumanLayer's
  60-line AGENTS.md is the calibration point).
- Nobody has ever run the baseline-without condition — you are carrying scaffolds whose
  marginal lift may be +1.2% or negative (the SWE-Skills-Bench base rate).

### Your release response is failing (ritual failures)

- A new frontier model shipped and your eval numbers are still from the old one.
- Scaffolds are still running whose target failure mode the new model no longer exhibits
  (the context-anxiety pattern: dead code nobody deleted).
- Your prompts still carry "do not do this" constraints and dense examples tuned for a
  model two generations back — Shihipar's signal that the examples are now constraining a
  more imaginative model.
- No one asked "what is now possible?" — the overhang scan never ran, and features the new
  model could carry (richer outputs, interview flows, proactive work) stay unbuilt.
- A cautionary tale about *declared* minimalism: pi's author publicly waved compaction off
  as a personal non-problem ("Missing compaction hasn't been a problem for me personally" —
  notably a hedge, not one of his flat "does not and will not" rejections) and shipped
  compaction, enabled by default, four days later, with no public statement framing it as a
  change of mind. Minimalism is an empirical posture, not a manifesto — let the failure
  data, not the identity, decide what the harness carries.

## Decision summary

1. **At spec time, default minimal.** Admit a scaffold only via the ratchet (a real, observed
   failure) and Trivedy's derivation test (you can name the behaviour it delivers).
2. **Attach two artifacts to every scaffold you admit:** the assumption it encodes about
   what the model can't do (Rajasekaran), and its removal cost — keep it an hour-option,
   never a week-debt (Lee).
3. **On every frontier release, run the ritual within days:** re-baseline your eval suite on
   the new model, including baseline-without-scaffold conditions; stress-test each
   component's assumption; prune what the model absorbed (capability-uplift scaffolds whose
   baseline now passes); keep what still earns its cost (components beyond the model's solo
   reliability, encoded preferences, parallelism/isolation machinery).
4. **Scan for product overhang:** ask what the new model makes possible that the old harness
   or old ambition was suppressing, and re-price trade-offs made under the old model.
5. **Protect the durable substrate** — evals, environments, tasks, captured trajectories —
   which both the dissolve and persist camps agree outlives any harness version.
6. **Record which side of the dissolve-vs-persist bet you're taking**, and what evidence
   from your own re-baselines would flip you.

Out of scope: which harness components to build in the first place (see
designing-the-agent-harness) and the production protocol for swapping the model version
behind a live deployed agent — staging, rollback, traffic-shifting (see
staging-model-swaps).
