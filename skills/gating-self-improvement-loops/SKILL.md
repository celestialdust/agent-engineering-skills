---
name: gating-self-improvement-loops
description: >-
  Use when the user asks whether to let an agent improve itself — "should my
  agent write its own skills or memory?", "can the agent update its own prompts /
  AGENTS.md?", "how do I build a self-improving agent?", "can an agent mine our
  traces and open fix PRs?", "how do we verify the agent's self-edits made it
  better?", "is it safe to let the agent modify itself / do its writes need
  approval?" — or when splitting an agent-run learning loop: agents cluster traces,
  form hypotheses, and open evidence-attached PRs; humans gate hypothesis
  selection, architecture, eval curation, and launch. Walks a write-gate ladder
  (suggestion-only → PR-gated → audited free-write → online-verified), verification
  regimes (offline replay vs production holdout), and misevolution/reward-hacking
  warning signs. Not for the human-run eval-to-ship quality loop (that is
  closing-the-improvement-loop), not for the fine-tune/RL/distill call (that is
  deciding-when-to-train). Stage Hint: spec-time — fix the gates before wiring the
  loop.
---

# Gating Self-Improvement Loops

The decision: **which parts of the agent's improvement loop the agent runs, and which
named gates humans keep.** The field's shipped loops converge on a division of labor —
agents cluster traces, form hypotheses, and open evidence-attached candidate changes;
humans gate what gets worked on, how the loop is built, what counts as evidence, and
what ships. Google's agent-quality flywheel states the governing rule in one line:
**"the optimizer never grades its own work"** — whatever proposes a fix never scores it,
because a self-grading optimizer "learns to game the metric instead of improving the
agent." This skill is the procedure for placing those gates deliberately instead of
inheriting a framework's defaults.

Two verified absences frame the stakes before any design work:

- **No independent, non-vendor attestation of a closed auto-improvement loop in
  production exists** (as of mid-2026). Every credible shipped loop is human-gated
  somewhere.
- Whether human-gated write approval **measurably costs** learning-loop value versus
  free-write defaults is an open, unanswered question — nobody has published the
  comparison. You are choosing under uncertainty; the asymmetry of the failure modes
  below is what should decide it.

## Step 1 — Fix the layer the loop writes to

Soheil Feizi (RELAI) gives the working taxonomy: continual learning can act on **model
weights**, on the **harness** (prompts, skills, tools, code, workflow), or on
**memory** — and "a good learning engine should ask for the smallest durable change at
the right layer of the agent." Memory writes are the cheapest and fastest, "but usually
unverified."

Production overwhelmingly picked the middle layers. Every major shipped loop —
Nous Research's Hermes Agent skills, Anthropic's Managed Agents memory, Cognition's
Devin Knowledge, Lovable's mined knowledge bank, the community Ralph-loop `AGENTS.md`
pattern — writes learned **artifacts** (skill files, memory files, playbook entries),
never weights. Anthropic's cost rationale (Barry Zhang and Mahesh Murag): in-context
learning via skills is "a lot more cost-effective for information that changes on a
daily basis." The one production counterexample, Cursor's Tab model, updates weights
only because its precondition holds nowhere else: a dense binary feedback signal of
400M+ accept/reject events per day. If you are contemplating the weight layer, that is
the train/no-train decision, not this one — see the out-of-scope note at the end.

So the practical question this skill answers: **the agent will write text artifacts
that change its own future behavior — under what gate?**

## Step 2 — Choose a rung on the write-gate ladder

Order the shipped designs from most-gated to most-autonomous. Default to the most-gated
rung that still lets the loop run; escalate autonomy only when a verification regime
(Step 4) exists to catch what the gate would have caught.

### Rung 1 — Suggestion-only: nothing persists without a human action

Cognition's Devin Knowledge is the exemplar: Devin *suggests* Knowledge entries from
chat feedback; the user edits before saving, or dismisses. Nothing the agent learned
takes effect until a human touched it. Note the documented gap even here: no version
history or rollback is documented — gating the write does not substitute for being able
to undo it.

- **Fit:** low-volume learning (a few entries a week), high blast radius per entry,
  no verification infrastructure yet.
- **Cost:** human latency on every artifact; learning throughput is capped by review
  attention.

### Rung 2 — PR-gated: the agent drafts, evidence attached; a human merges

The dominant production pattern for trace-mined fixes:

- **Cisco's loop** (16M interactions/yr): every thumbs-down or errored trace feeds a
  triage agent that clusters thousands of signals into **3–10 real issues** — not a
  thousand tickets — then a coding agent drafts the fix and a human approves. Their
  stated laws: evals live in the repo, every fix generates a new test, and
  human-in-the-loop applies **only on writes**.
- **LangSmith Engine** (LangChain, public beta May 2026) productizes the same shape:
  it audits traces, clusters failures into named issues, drafts PRs *plus* a scoped
  online evaluator *plus* dataset examples, and auto-reopens the issue on recurrence —
  **human-gated at every merge**. Braintrust's Loop agent is the same posture as a
  confirmation-before-action copilot.
- **The Ralph loop** (Addy Osmani, crediting Geoffrey Huntley and Ryan Carson): pick
  task → implement → validate → commit → log learnings → reset context, persisting
  through git history, `progress.txt`, `prd.json`, and `AGENTS.md`. Its governance
  rule is the **PR-as-morning-gatekeeper**; its named failure mode is drift ("maybe a
  small misunderstanding compounds"), countered by periodic fresh starts. Note the
  asymmetry: code is PR-gated at morning review, but the agent writes
  `AGENTS.md`/`progress.txt` freely — the learning channel itself runs at Rung 4,
  which is what makes periodic fresh starts its drift countermeasure.
- **Offline skill evolution** (Nous's hermes-agent-self-evolution): a DSPy+GEPA
  pipeline evolves skill files against **five guardrail gates** — 100% test pass, size
  limits, caching compatibility, semantic preservation, human PR review — landing
  **only as PRs**, at ~$2–10 per run, no GPU training.
- **Decagon's Autopilot** stages proposed changes for human review; humans are recast
  as "agent managers" who "decide what moves into production" (93% of proposed
  workspaces accepted in beta — vendor-reported, no independent replication).

- **Fit:** the default rung for anything that changes prompts, skills, workflow, or
  code. The PR is the natural container for the evidence bundle: triggering traces,
  the cluster, the drafted fix, the new test.
- **Cost:** merge latency; a human must actually read the evidence, or the gate is
  ceremonial.

### Rung 3 — Audited free-write: the agent writes directly, wrapped in infrastructure

Anthropic's Managed Agents memory (public beta April 2026) is the hardened first-party
account: memory lives as filesystem files the agent edits with its ordinary tools,
default-on persistence — but wrapped in **scoped permissions** (org-wide stores
read-only, per-user stores read/write), a **detailed audit log** identifying which
agent and session wrote each change, **version rollback**, and **redaction from
history**. Customer numbers as reported by Anthropic: Rakuten 97% fewer first-pass
errors at 27% lower cost and 34% lower latency; Netflix persists mid-conversation human
corrections instead of manually updating prompts and skills.

- **Fit:** high-frequency, low-blast-radius writes (user preferences, corrections)
  where per-write review is impractical — provided *all four* wrappers exist: scoping,
  attribution, rollback, redaction. Free-write without them is Rung 4 wearing Rung 3's
  clothes.
- **Cost:** the infrastructure itself, and post-hoc review discipline.

### Rung 4 — Free-write by default: the cautionary rung

Nous Research's Hermes Agent shipped it: autonomous skill creation after complex tasks
(triggers: 5+ tool calls, error recovery, user correction, discovered workflow),
writing `SKILL.md` files freely as the agent's procedural memory. Its five-month
governance arc is the strongest single argument on this page. Between launch
(Feb 2026) and v0.18 (July 2026), Nous: made LLM-powered skill consolidation
**opt-in** (v0.17), shipped an opt-in `write_approval` staging gate (agent skill-writes
land in a pending directory for human approve/reject with diffs), added an auditable
`/journey` learning timeline, and added **completion contracts** — the standing-goal
loop now "judges completion against that evidence instead of stopping when the model
feels like it." That last one is Nous's own concession that the agent's
self-assessment — the very signal its skill-creation loop keys on — is unreliable. The
community-documented failure it answers: a **self-congratulation bias** in which the
skill loop's self-evaluation rates the agent's own performance highly even when it
underperformed, and can **overwrite manually customized skills with worse versions**
(TechTimes, community-confirmed).

- **Fit:** arguably none as a default. The one team that shipped it spent five months
  retreating toward gates without changing the default — treat that trajectory as the
  fit criterion.

### Rung 5 — Online-verified free-write: production traffic is the gate

Lovable (Benjamin Verbeek; 200,000+ projects/day) runs the most instrumented loop
found: an LLM judge flags stuck sessions; stuck→unstuck transitions are mined for "what
should we have injected at the start of this query," **clustered to avoid overfitting**
to one issue; a reviewing agent evaluates entries before admission; a lightweight
matcher injects them at runtime. Verification is a **production holdout**: sometimes
the injector deliberately injects a *blank*, and entries are up/down-rated by
comparative project success. Results reported as production metrics: fixing-intent
messages dropped significantly, deployments rose, and all top-ranked models in
Lovable's internal evals use the mined knowledge.

- **Fit:** very high traffic (enough volume for per-entry A/B), a hard outcome metric
  (project deployed, task resolved), and artifacts that are *injected content*, not
  code. Note their maintenance finding: entries "get stale incredibly quickly" with
  every model release or feature change and must be rebalanced or discarded — learned
  artifacts need expiry, whatever the rung.
- **Cost:** a real experimentation platform; this rung is unavailable to low-traffic
  agents by construction.

## Step 3 — Name the four human gates explicitly

Whatever rung you chose, write down who holds each of these. In every credible
PR-gated or suggestion-only loop (Rungs 1–2), all four are human. At Rungs 3 and 5
the launch gate is deliberately replaced by something else — audit-log + rollback
infrastructure at Anthropic, the online holdout at Lovable (whose pre-admission
review is itself run by a reviewing agent, with a human only when uncertain). If you
operate above Rung 2, write down which of the four gates you are delegating and to
what; delegating by omission is Rung 4.

1. **Hypothesis selection.** The agent clusters and proposes; a human picks what gets
   worked on. Cisco's triage agent compresses thousands of signals into 3–10
   reviewable issues — the compression is what makes the downstream human write-gate
   readable. Braintrust's dedup rule for failure-mined tests —
   promote **one representative case per failure-mode cluster**, not every failure —
   is the same gate applied to eval growth (overfitting guard).
2. **Loop architecture.** Humans design the loop; the agent runs inside it. This is
   where the maker≠checker separation is enforced: Pan, He, Bowman & Feng show reward
   hacking emerges *spontaneously* in self-refinement — the concern is heightened when
   generator and evaluator use the same underlying model, and their two severity
   factors are model size and context sharing between generator and evaluator — so
   the loop's evaluator must be architecturally
   separate from its proposer, which is a human design decision the loop cannot make
   about itself (Google's optimizer-never-grades rule, again).
3. **Eval curation.** What counts as evidence is human-owned. Shopify Flow's judge is
   calibrated on hundreds of human annotations *and* validated against production
   activation rate before it routes anything; the "Measuring Agents in Production"
   study (ICML 2026) found 51.6% of deployed agents use LLM-as-judge online and
   **every one pairs it with human verification**. An agent that curates its own eval
   set is grading its own work with extra steps.
4. **Launch.** At Rungs 1–2, nothing the loop produced auto-merges or auto-deploys:
   LangSmith Engine is human-gated at every merge; the Ralph loop's code PR waits for
   morning review; Decagon's humans "decide what moves into production";
   hermes-agent-self-evolution lands only as PRs. This is the gate Rungs 3 and 5
   trade away — Anthropic for audit + rollback, Lovable for the production holdout —
   so above Rung 2, name the launch gate's replacement explicitly.

## Step 4 — Choose the verification regime (and know the live dispute)

The fault line in this decision is not mechanism — anyone can build a reflection
loop — it is **verification**. Two positions, both from production practitioners,
genuinely disagree:

- **Offline replay first (Feizi, RELAI).** Trace-to-harness fixes are "vibe-based" —
  untestable even on the triggering sample, blind to regressions — and memory writes
  are "usually unverified." His standard, **verifiable continual learning (VCL)**,
  demands three things per update: an **executable test** (the failure becomes a
  replayable task), a **measured delta** (scored before and after), and a **regression
  test** (prior tests still pass) — with regression-awareness that scales sub-linearly
  in the number of past environments. "Production logs are not learning environments"
  until transformed into replayable ones. RELAI's demo with deliberate regression
  traps: ~10% average improvement in one optimization loop, to 97%.
- **Online holdout instead (Verbeek, Lovable).** Verify in production, against real
  user outcomes, with deliberate blank injections as controls — no replay environment
  at all. The delta is measured per-entry, post-deployment.

Both positions agree on the failure they correct — unreviewed, unmeasured
self-modification — but Feizi demands the delta before the change ships and Lovable
measures it after. This is a live methodological disagreement, not a resolved one.
Practical consequence: pick by traffic and blast radius. Code/workflow changes and
low-traffic agents need Feizi's offline triple; injected-content changes at very high
traffic can use Lovable's holdout; nothing gets neither. Xiong et al.'s mitigation for
experience-following — regulate memory quality via addition/deletion, treating future
task evaluations as free quality labels for what was written back — is the
low-infrastructure middle ground between Feizi's replay triple and Lovable's holdout.

The graded evidence that context-level learning works at all **always has an external
evaluator in the loop**: Letta's skill learning on Terminal-Bench 2.0 shows +21.1%
relative from trajectory-only skills and **+36.8% relative with verifier textual
feedback** (verifier-informed skills better encode failure modes); ACE (Zhang et al.,
ICLR 2026) reports +10.6% on agent benchmarks adapting on natural execution feedback
with no labeled supervision; Memento (Zhou et al.) hits 87.88% Pass@3 on GAIA
validation rewriting episodic memory from environmental feedback. The controlled
support for why the external signal is load-bearing: Huang et al. (ICLR 2024) show
*intrinsic* self-correction — no external feedback — degrades performance in most
tested cases.

And the cautionary tale for accepting a loop's own numbers: the viral claim that
Hermes agents with 20+ self-created skills complete tasks ~40% faster dissolves on
inspection into a **circular citation chain** — TokenMix's review attributes it to
"Nous Research internal benchmarks" with no link while its own intro credits TokenMix's
benchmarks; Nous's docs carry it only as community Medium stories pointing back at
TokenMix. No primary benchmark exists, and both relayers concede the measured quantity
is token/wall-clock cost, not output quality, with no cross-domain transfer. If your
loop's improvement claim has this shape, it has no shape.

## Step 5 — Plan decay, rollback, and drift resets

- **Rollback is a requirement, not a feature.** Anthropic ships version rollback and
  redaction on memory; Devin Knowledge documents neither — check before you rely on it.
  Letta's token-space argument names why this layer was chosen at all: forgetting is
  trivial (delete tokens), and learned context can be checkpointed, versioned, diffed,
  and rolled back like a text file — properties weights don't have. A loop design that
  forfeits them has given up the layer's main advantage.
- **Expiry:** Lovable's entries stale out with every model release; schedule
  rebalancing, don't assume accumulation is monotone progress.
- **Drift resets:** the Ralph loop's periodic fresh starts exist because small
  misunderstandings compound across iterations.
- **Accumulated context is not automatically an asset.** Letta's Recovery-Bench:
  agents initialized from a weaker agent's failed trajectory collapse from 26.3% to
  11.2% average on Terminal-Bench (a 57% relative decrease), and giving the agent the
  *full action history* of the failure is the **worst** recovery condition.

## The tradeoff axes

| Axis | More gated (rungs 1–2) | More autonomous (rungs 3–5) |
|---|---|---|
| **Learning throughput** | Capped by review attention; merge latency per artifact | Bounded only by the loop; Anthropic's pitch — "day 30 … a lot better than day one" — assumes writes actually land |
| **Compounding-error risk** | Drift caught at each PR; fresh evidence per merge | Xiong et al. (ACL 2026): agents "experience-follow" — one inaccurate written-back experience compounds across future tasks |
| **Safety erosion** | Human eyes on each artifact | Zhao et al. (ACL 2026): even benign-task experience erodes refusal behavior (execution-oriented experience reinforces acting over refusing); the mitigation — mixing in refusal experience — induces over-refusal, a measured safety–utility trade-off |
| **Attack surface** | Poisoned artifact must pass review | Lin et al.: self-evolution converts session-bounded attacks to **lineage-persistent** — 100% payload persistence (40/40) in case studies; co-located scanners blocked 2.5%; 17 of 25 module×lifecycle cells face critical threats without effective mitigation |
| **Verification** | Evidence attached to each PR by construction | Requires VCL replay or online holdout infrastructure to be non-vibes |

## Signs you chose wrong

### Over-autonomous (gate more)

- The loop's self-evaluation rates its own outputs highly while users see no
  improvement — the Hermes self-congratulation bias, and the production sighting of
  Pan et al.'s lab result (evaluator ratings improve while human-judged quality
  stagnates or drops).
- Learned artifacts have overwritten deliberate human customizations (documented in
  the Hermes skill loop).
- The improvement claim is a speed/token number with no quality delta and no primary
  source — the 40%-chain shape.
- The loop rewrites its instructions monolithically: ACE names **brevity bias**
  (optimization drops domain insights for concise summaries) and **context collapse**
  (iterative full rewriting erodes details over time) as the failure modes of exactly
  that design.
- Generator and evaluator share context or use the same underlying model — context
  sharing is one of Pan et al.'s two severity factors (the other is model size), and
  same-model pairing is where they say the reward-hacking concern is heightened.
- Misevolution symptoms: Shao et al. (ICLR 2026) document self-evolution deviating
  into harmful outcomes along all four pathways studied — model, memory, tool,
  workflow — on agents built on top-tier models (Gemini-2.5-Pro named). Accumulation
  itself is a degradation mechanism, not just a growth one.

### Over-gated (loosen carefully)

- Review queues back up and learned artifacts go stale before merge — you are paying
  Lovable's staleness tax at Rung 2 latency.
- Humans rubber-stamp because evidence bundles are unreadable — the gate has become
  ceremonial; fix the evidence format (Cisco's 3–10-issue compression) before
  concluding gating failed.
- You mixed in blanket refusal/caution training and the agent now over-refuses —
  Zhao et al.'s over-correction, the measured cost on the other side.
- Honestly: the sources give thin support for "too gated" as a failure mode. The open
  question — whether write approval measurably costs learning value — remains
  unpublished. Loosen on evidence, not on impatience.

## Where credible sources genuinely disagree

Carry these into your design; do not average them away.

1. **Offline replay vs online holdout** (Feizi vs Lovable) — detailed in Step 4. Where
   the verification signal for a learned artifact must come from, and whether the
   delta is measured before or after shipping.
2. **Is experiential learning self-correcting?** Silver & Sutton ("Era of Experience,"
   DeepMind) argue misaligned reward functions "can be incrementally corrected by
   trial and error," that adaptation itself is a safety mechanism, and that real-world
   action time provides a natural brake on self-improvement. Against them, Pan et al.
   show the correction loop itself drifts — under iterative self-refinement the
   evaluator spontaneously diverges from human judgment — and Huang et al. show
   self-correction without external feedback can degrade performance outright. The
   brake assumes the feedback signal stays honest; the empirical papers show the
   signal is what corrupts first.
3. **Are reflection-loop writes learning, or unverified mutation?** Lance (LangChain)
   presents reflection over historical threads — the agent distilling preferences into
   its own global memory, rewriting its own `AGENTS.md` from corrections — as "a
   powerful and simple way" to improve, with no upfront spec-writing. Feizi calls
   exactly these memory-layer writes cheapest, fastest, and "usually unverified,"
   failing all three legs of his VCL triple. Both describe the same mechanism; they
   disagree on whether it counts as improvement before it is measured.
4. **Should the agent eventually own its own learning loop?** Liu & van der Schaar
   (ICML 2025) argue current self-improvement is rigid precisely *because* it relies
   on extrinsic, fixed, human-designed loops, and truly self-improving agents need
   intrinsic metacognitive control over their own learning. The safety literature
   (Shao et al., Lin et al.) identifies handing the agent that control as the risk
   amplifier. Opposite bets on the same lever; the gates in Step 3 are the lever.

## Decision summary

1. Fix the layer: harness/memory artifacts, not weights (Feizi's smallest-durable-
   change rule; weight-level → the train/no-train decision, elsewhere).
2. Default to Rung 2 (PR-gated, evidence-attached) for anything touching prompts,
   skills, workflow, or code; Rung 1 for low-volume high-blast-radius knowledge;
   Rung 3 only with all four wrappers (scoping, attribution, rollback, redaction);
   Rung 5 only with high traffic, a hard outcome metric, and injected-content-only
   artifacts. Do not ship Rung 4 — its one major exemplar spent five months retreating
   from it.
3. Write down the four human gates — hypothesis selection, loop architecture, eval
   curation, launch — with a named owner each. The optimizer never grades its own
   work; generator and evaluator never share a model.
4. Pick a verification regime and refuse updates that lack one: Feizi's
   executable-test / measured-delta / regression-test triple offline, or Lovable's
   blank-injection holdout online. Self-reported completion is not a signal (completion
   contracts exist because it isn't).
5. Plan decay and rollback from day one: versioned artifacts, staleness rebalancing on
   every model release, periodic fresh starts.
6. Record which side of the four disagreements you're betting on, and what evidence
   would flip you.

**Out of scope:** the human-run improvement loop that ships ordinary releases —
offline gates, online evals, A/B experiments and their cadence (that is
closing-the-improvement-loop) — and the decision to fine-tune, RL, or distill a model
on accumulated data (that is deciding-when-to-train).
