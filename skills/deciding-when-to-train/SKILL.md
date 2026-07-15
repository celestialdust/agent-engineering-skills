---
name: deciding-when-to-train
description: >-
  Use when the user asks whether to train a model or keep prompting — "should we
  fine-tune?", "is prompt engineering enough or do we need to train?", "should we do
  RL on our agent?", "should we distill a smaller/cheaper model?", "can we train on
  our production logs/traces?", "can we swap the expensive model for a fine-tuned
  specialist?", "should we use an LLM to label training data?", "do we need GPUs?",
  or "our pipeline plateaued — is training the way past it?". Covers prompting-first
  defaults, named training triggers (measured plateau, skill-vs-knowledge, feedback
  density, environment control), the GenAI-labeling → human-holdout → distill
  flywheel, and RL environment/reward design. Not for evaluating or shipping
  prompt/instruction edits themselves (that is gating-prompt-changes), and not for
  agents that learn during their own runs via memory or skill files (that is
  gating-self-improvement-loops). Stage Hint: spec-time — decide before committing
  training budget or GPUs.
---

# Deciding When to Train

The decision: **keep prompting, or start training — and if training, which route:
distill a specialist from LLM-generated labels, fine-tune, or do RL on your own
harness.** The 2026 production record is lopsided: every major shipped learning
loop (Hermes Agent's skills, Anthropic's Managed Agents memory, Devin's
Knowledge, Lovable's mined knowledge bank) writes learned
artifacts — skill files, memory files, playbook entries — never weights. The lone
deployed weight-level loop, Cursor's Tab model, exists exactly where its
precondition holds and nowhere else. So training is not the default next step when
prompting disappoints; it is an escalation with named triggers. This skill is the
procedure for checking them.

## Step 1 — Exhaust prompting first (the default)

Run prompted, untrained models before any training. The ART-E email-assistant RL
case study makes this its core principle and gives three reasons:

1. It lets you **debug environment issues separately** from training-loop complexity.
2. The prompted model **may already reach sufficient performance** — no training needed.
3. It **establishes the baseline** without which you cannot measure training gains.

Skipping this step costs you all three, and it removes the only evidence that could
justify the training spend.

The structural case for staying in prompt/context space, per Letta:

- Weight-space continual learning has been studied **since the late 1980s** with
  little to show for it; modern production LLMs ship with **weights frozen at
  deployment**.
- LLM training requires meticulous data curation and human oversight — infeasible
  to repeat per new fact — and mixing users' private experiences into shared
  weights risks **cross-user data leakage**.
- **LoRA does not rescue this**: it cuts compute enough for per-user models, but it
  is built for an offline setting with offline evals, and leaves unanswered where
  the learning signal comes from and how to prevent overfitting, distribution
  shift, and catastrophic forgetting.

Anthropic states the cost rationale for the prompting-first default outright
(Barry Zhang and Mahesh Murag): in-context learning via skills is "a lot more
cost-effective for information that changes on a daily basis." And the Manus team's
position sharpens it for agent builders on foundation models: the frontier labs
(Anthropic, Google) already do RL on tool use at scale — leverage their work, and
pursue **parameter-free adaptation** (personalization through context, not weights)
instead of training your own.

## Step 2 — Test the named triggers

Before testing any trigger, place the failure in Soheil Feizi's (RELAI) three-layer
taxonomy: learning can land in **model weights**, in the **harness** (prompts,
skills, tools, code, workflow), or in **memory** — and "a good learning engine
should ask for the smallest durable change at the right layer of the agent."
Weights are the largest durable change of the three, so they need the strongest
trigger: if the failure is explained at the memory or harness layer, fix it there
and stop — no training trigger applies.

Escalate to training only when at least one of these holds. Each trigger names its
evidence; "prompting feels stuck" is not one of them.

### Trigger 1 — A measured plateau prompt-tuning cannot close

Will Brown (ML researcher, speaking at the AI Engineer Conference) names the
concrete gap: when a pipeline plateaus at roughly **70% accuracy, prompt tuning
cannot reliably push it to 90%**. His broader argument: waiting for a better base
model is insufficient — pre-training shows diminishing returns to capital, RLHF
makes friendlier chatbots rather than smarter ones, and synthetic data is good for
distillation but does not create new capabilities. The trigger requires the
plateau to be *measured* on an eval, not felt — which is why Step 1's baseline is
mandatory.

### Trigger 2 — The missing capability is a skill, not knowledge

Brown's key distinction: **prompts can inject knowledge, but skills require
practice and trial-and-error** — some capabilities cannot be prompted in; the model
must learn by doing. If your failure analysis shows the model *knows* what to do
but lacks a practiced behavior (e.g., multi-step tool-use strategies), that is the
RL case. If it merely lacks facts or instructions, stay in prompt space.

### Trigger 3 — You have a dense, fast feedback signal

Cursor's Tab model is the production existence proof and the bar to measure
against: **400M+ requests/day** of binary accept/reject signal, trained with
online policy-gradient RL, with new checkpoints rolling out every **1.5–2 hours**
because on-policy training demands fresh samples from the deployed policy. Result:
21% fewer suggestions at a 28% higher accept rate. Letta's gloss on why this is
the exception: no learned-context loop has feedback that dense — and the loop is
population-level (improves the model for everyone) and scoped to a narrow domain.
If your feedback signal is orders of magnitude sparser, slower, or fuzzier, this
trigger does not fire.

### Trigger 4 — You control the environment and the action space

The Manus team declines to do RL on its own environment and explains the boundary:
RL works for a system like Claude Code precisely because it **controls the
environment and has a fixed action space**; with MCP supporting arbitrary tools,
the action space is dynamic, balanced rollouts become impossible, and the approach
becomes much harder — which is why Manus declines to train a custom model on its
own environment. Test yourself against that line: a stable,
owned harness with a bounded tool set can be trained against; a plugin-extensible
surface cannot.

### Trigger 5 — You need to jointly optimize objectives prompting handles one at a time

The ART-E case study's strongest claim: RL can jointly optimize **accuracy, cost,
latency, and hallucination rate** via "extra credit" rewards — presented as more
powerful than the single-objective optimization available with prompted models.
(This claim is disputed; see the disagreements section.) Its concrete results:
rewarding fewer tool-calling turns made the agent construct better keywords and
beat all prompted models on efficiency while cutting latency and token cost; and
penalizing wrong answers more heavily than "I don't know" produced a significantly
lower hallucination rate than GPT-4o.

### Trigger 6 — High per-call cost on a stable, narrow, high-volume task

The distillation trigger. Daniel M. Ringel's "synthetic experts" methodology
(building on Ringel 2023) targets exactly this shape: a classification-like task
where the frontier model is accurate but **expensive per call**, and a fine-tuned
smaller open-weights model (RoBERTa Large, a domain-adapted BERT) can approximate
the frontier labeler **at near-zero marginal cost and high throughput**. The
stated goal is a smaller task-specific model that *matches or exceeds* GenAI
labeling quality — posed directly against the assumption that the large model is
necessarily superior. If your task is stable and narrow enough to define with a
rubric, and volume is high, route by trigger shape: when the trigger is per-call
cost rather than a missing capability, the distillation flywheel (Route A) is the
route that matches.

## Route A — The distillation flywheel (synthetic experts)

The blueprint, ordered. It is data-quality-first by construction: most of the
steps are label-quality gates, and the sources are explicit that label reliability
upstream is what caps model quality downstream.

1. **Pilot on 100–200 examples** before committing resources — confirm the
   construct actually appears in the data, labels are workable, and the
   prompts/schema hold up before spending money (Ringel's course materials).
2. **Write the rubric/codebook first.** Ringel: the labeling rubric — construct
   definitions, anchor examples, boundary cases, a decided unit of analysis — is
   **the single most important artifact for label quality**. It must include a
   label set, decision rules for borderline cases, a "none/other" policy (flagged
   as very important), 2–3 example texts per label, and an explicit
   multi-class-vs-multi-label decision.
3. **Resolve human disagreement before scaling.** If humans disagree a lot, the
   model will struggle — fix definitions *before* scaling the labeling operation.
4. **Build a locked human holdout.** Ringel's minimums: a **1.2K human-coded
   holdout** (the course assignment's variant: 1,000 texts), labeled by **at
   least 3 people each**, with an agreement report (Krippendorff's alpha
   recommended) or documented consensus. **Lock it early and never tune on it.**
5. **Benchmark the GenAI labelers against the holdout** — at least 6 models from
   at least 3 suppliers, with fixed prompts so they stay comparable. Optionally
   use multi-model consensus with an LLM-as-judge adjudicating disagreements
   (the EvasionBench strategy — Ma, Lin, and Yang, 2026), especially for
   abstract or subjective constructs.
6. **The hard gate: F1 ≥ .9.** Ringel's threshold: if the best GenAI labeler's F1
   on the human holdout is **below .9, the resulting training data carries too
   much label noise to fine-tune a reliable vertical model**. Below the gate,
   fix the rubric or the task — do not proceed to training on noisy labels.
7. **Label the training set at scale** — 20K training examples minimum, 50k+
   recommended (assignment variant: 15,000 train/test), oversampling rare
   classes. Two cautions from the same source: synthetic data done poorly
   creates biases and overfitting so the fine-tuned model generalizes poorly;
   and blending human-curated with synthetic data measurably improves
   performance over either alone (Kiefer et al., 2025, on ESG text).
8. **Fine-tune the specialist** — at least one pretrained model, at least four
   configurations, and **evaluate on the holdout only at the very end**.
9. **Report the full evaluation package**: macro-F1 and per-class F1,
   Krippendorff's alpha versus human annotators, AUC where applicable, MCC,
   calibration plots, robustness checks across time/sources — and never hide
   class imbalance behind accuracy.
10. **End with a deploy decision, not a leaderboard**: which approach is better
    on the holdout and by how much, which is cheaper per 10,000 calls, which is
    faster, which is more reproducible — and what the firm should actually
    deploy and why.

Two production-log extensions of the same flywheel appear in the agent sources.
Letta predicts token-space learning and weights will eventually reconnect through
exactly this mechanism: learned context **distilled into model weights** by using
it to generate synthetic data — hypothetical conversations for SFT, or evaluation
rubrics for RL — so the learned context survives each model release and seeds the
next. And Soheil Feizi (RELAI) supplies the guard for anyone tempted to train
directly on traces: **"production logs are not learning environments"** until
transformed into replayable ones with an executable test and a measured delta.

## Route B — RL on your own harness

If Triggers 1–5 point at RL rather than distillation, the ART-E case study frames
the work as **two problems that must be solved simultaneously**: a realistic
environment and a reward function. A poor environment causes deployment mismatch;
a poor reward causes optimization for the wrong objective.

- **Environment.** ART-E used the Enron email dataset — 500,000 real emails —
  as a realistic environment. The generalizable observation: building RL
  environments closely resembles building evals, which makes preparing for RL
  low-regret — Brown's list of what transfers: building environments is like
  building evals, designing rubrics is like writing prompts, and monitoring and
  tooling remain essential.
- **Reward via the inverted problem.** Rather than scoring free-form answers,
  ART-E generated verifiable questions *from* known content (batches of 20
  emails, Gemini 2.5 Pro generating realistic questions, filtered to ones humans
  would ask), forming a golden dataset scored by LLM-as-judge. The
  generalization: **turning subjective tasks into verifiable problems is what
  enables RL**.
- **Rubric engineering.** Brown's frontier: move beyond binary rewards to graded
  scoring — his example: XML structure +1, integer answer format +1, showing
  work +2, correct final answer +10 — with the explicit warning that **avoiding
  reward hacking is critical** as rubrics get richer.
- **Mechanics.** The post-DeepSeek-R1 recipe (Brown): sample N completions,
  score them all, push the model toward the high scorers (GRPO); long reasoning
  chains emerged as a *learned* strategy, not a programmed one. A different RL
  flavor for preference signals: Agent Q combines Monte Carlo Tree Search and
  self-critique with process supervision, trained via DPO — glossed as RLHF
  without a reward model.
- **Economics and the dip.** ART-E's reported cost: roughly **$80 in GPU time
  and about one week of an experienced ML engineer's time** — with a warning
  that training shows an initial performance *dip* before rapid improvement, so
  budget patience, and expect the ROI timeline to keep shrinking as patterns
  emerge. A side benefit: the smaller specialized model cut cost and latency
  (fewer matrix multiplies, and speculative decoding works better on small
  task-specific models).
- **Infrastructure reality check.** Brown flags that most RL tooling is built
  for single-turn RLHF; good APIs for multi-step agent RL did not exist at the
  time of his talk. Price that immaturity into the estimate.

## Where credible sources genuinely disagree

Carry both positions into the decision; do not average them.

### Disagreement 1 — Multi-objective RL power vs "RL is overkill on capable models"

- **RL camp (ART-E case study):** jointly optimizing accuracy, cost, latency,
  and hallucination rate via extra-credit rewards is *more powerful* than the
  single-objective optimization available with prompted models — and it has the
  measured turn-efficiency and hallucination results to show.
- **Overkill camp (system-prompt-learning line of work):** when building on
  already-capable foundation models, RL may be **overkill** — the models are
  competent and need *guidance on how to apply their capabilities*, not
  fundamental re-training, and RL is sample-inefficient.

Practical consequence: the dispute is really about where your task sits relative
to the base model's competence. If failure analysis shows a competence gap on a
practiced behavior (Trigger 2), the RL camp's evidence applies; if it shows a
guidance gap, the overkill camp is right and you are still in prompt space.

### Disagreement 2 — Context-level consensus vs the era-of-experience bet

- **Context camp (Letta, plus the shipped-production record):** learning should
  land in token space — interpretable, portable across model generations,
  trivially rolled back — and "the weights are temporary; the learned context is
  what persists." Every major production learning loop surveyed in 2026 writes
  context artifacts, not weights. Teknium (Nous Research) even claims the RL-like
  gains without training — "solve it once and you unlock huge efficiency gains…
  I sometimes call this linearized RL," locked in through skills and in-context
  learning rather than weight updates.
- **Experience camp (Silver & Sutton, "Welcome to the Era of Experience"):**
  agents will acquire superhuman capabilities by learning predominantly from
  experience, because high-quality human data approaches its limit and rewards
  grounded in human prejudgement impose "an impenetrable ceiling" — the
  weight-level future is the destination, and RLHF "threw out the baby with the
  bathwater."

These are opposite bets on the same future, both held by serious practitioners —
and Nous Research itself runs weight-level RL infrastructure *beside* its
context-level agent loop without a published mechanism connecting them. Letta's
own hedge is the usable middle: expect *both*, with token-space learnings
eventually distilled into weights via synthetic data. If you take the context
side today (the production-record default), record what feedback-density or
plateau evidence would flip you to training.

## Signs you chose wrong

### Trained too early

- No prompted baseline exists, so the training gain cannot be measured — the
  ART-E first principle was skipped.
- Your feedback signal is nowhere near the density that justified the one
  production weight-level loop (Cursor's 400M+ events/day, 1.5–2h retrain
  cadence), so on-policy training starves.
- Your action space is dynamic (MCP-style arbitrary tools) — the exact condition
  under which the Manus team says balanced rollouts, and therefore training,
  break down.
- You distilled from labels that never cleared the F1 ≥ .9 human-holdout gate,
  and the specialist inherited the noise (Ringel's threshold).
- You abandoned an RL run during the initial dip that ART-E documents as the
  normal learning curve — or, conversely, you kept tuning a rubric while the
  reward-hacking warning signs Brown flags went uninvestigated.
- You are re-training the model to inject *knowledge* that a prompt could carry —
  the wrong side of Brown's skills-vs-knowledge line.

### Trained too late

- The pipeline sits at Brown's ~70% plateau on a measured eval, prompt iterations
  no longer move it, and the 90% target is business-critical — the exact gap
  he argues prompting cannot close.
- You are paying frontier per-call prices at high volume on a narrow, stable,
  rubric-definable task — the shape where Ringel's distilled specialist matches
  the labeler at near-zero marginal cost.
- The missing capability is a practiced multi-step behavior the model never
  exhibits no matter how it is instructed — Brown's skill, not knowledge.
- You own the harness, the action space is fixed, and a verifiable reward is
  available — the Claude-Code-shaped condition where even the RL-skeptical Manus
  team concedes training works.

## Decision summary

1. Run prompted models first; establish the baseline (ART-E). Sufficient → stop.
2. Test the six triggers: measured 70→90-style plateau (Brown), skill-not-
   knowledge gap (Brown), Cursor-grade feedback density, owned environment with
   a fixed action space (Manus's boundary), multi-objective targets (ART-E),
   or high per-call cost on a stable narrow task (Ringel). None fire → stay in
   prompt/context space; that is where the 2026 production record says learning
   lives.
3. Cost trigger → distillation flywheel: pilot → rubric → locked ≥3-labeler
   human holdout → benchmark ≥6 labelers → **F1 ≥ .9 gate** → 20K–50K+ labels →
   fine-tune (≥4 configs, holdout last) → full metrics package → an explicit
   deploy decision.
4. Capability trigger → RL on your harness: solve environment and reward
   simultaneously; invert the task to make it verifiable; grade rewards via
   rubric engineering and watch for reward hacking; budget ~$80 GPU + ~1 week
   engineer — the demonstrated cost in the one documented case (ART-E) — plus
   immature-infrastructure overhead; expect the early dip.
5. Record which side of the two open disagreements you are betting on, and what
   evidence would flip you.

Out of scope: how to evaluate and roll out prompt or instruction changes
themselves (gating-prompt-changes), and improvement loops where the deployed
agent learns during its own runs via memory, skills, or self-modification
(gating-self-improvement-loops).
