# agent-engineering-skills

**41 decision-shaped skills for engineering agentic systems end-to-end — each one puts a
complete, sourced decision procedure in front of you at the moment that decision goes live.**

```
      ╴╴╴╴╴ SPEC-TIME — design the system ╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴▶
  ┌───────┐   ┌──────────────┐   ┌───────────────┐   ┌────────────────┐   ┌───────────────────┐
  │ Scope │──▶│ Architecture │──▶│ Core surfaces │──▶│ Safety · trust │──▶│ Improvement loop  │
  │       │   │              │   │               │   │ · autonomy     │   │ + the ship call   │
  └───────┘   └──────────────┘   └───────────────┘   └────────────────┘   └───────────────────┘
      ╴╴╴╴╴ IMPLEMENT-TIME — build, gate, operate ╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴▶
  ┌──────────────────┐   ┌───────────────────────────┐   ┌──────────────────────────────────┐
  │ Build the system │──▶│ Evaluate & gate every     │──▶│ Observe, operate, and defend in  │
  │                  │   │ change                    │   │ production                       │
  └──────────────────┘   └───────────────────────────┘   └──────────────────────────────────┘
```

## Install

In Claude Code:

```
/plugin marketplace add celestialdust/agent-engineering-skills
/plugin install agent-engineering-skills@agent-engineering-skills
```

Or clone and add the directory as a local plugin. Skills are plain
[ecosystem-standard](https://agentskills.io) SKILL.md files — no commands, no persona agents,
no custom frontmatter keys — so they also work anywhere the skills standard is supported.

---

## What: one skill per build decision

Most agent-engineering knowledge ships as essays, postmortems, and lab guides. The decisions
inside them get re-derived from scratch on every build. This plugin compiles that knowledge
into **Decision-Shaped Skills**. Each skill:

- **Is named for one build decision, verb first** — `deciding-single-vs-multi-agent`,
  `gating-prompt-changes` — never for a topic. The decision is the unit of retrieval: it is
  the thing you are actually staring at mid-build, so it is the thing the skill is shaped
  around.
- **Carries a trigger contract in its description.** Every description opens with the literal
  questions that mean the decision is live ("do we need an agent?", "is prompt caching worth
  it for our traffic?", "my skill never triggers") and ends with a **Stage Hint** placing the
  decision at spec-time or implement-time. Where a neighboring decision could catch the same
  question, the description declares its negative space, usually naming the sibling skill
  that owns it — productionizing-mcp-integrations, for instance: "Not for designing tool
  names, schemas, or the tool surface itself (that is designing-the-tool-surface)".
- **Is a self-contained decision procedure.** The body carries the options, the tradeoffs,
  the named positions of named public sources — and where those sources disagree — plus a way
  to decide. It is usable without reading anything else: no skill depends on another skill, a
  specific workflow plugin, or this README.

The collection was built against a 42-competency rubric of end-to-end agent engineering (two
competencies merged into one skill), spanning the first scoping conversation through
architecture, evals, safety, and production operation.
[provenance-map.md](provenance-map.md) maps every skill to its competency and records
prior-art lineage.

## Why: the shape is the point

Four failure modes drove the design.

- **Re-derived decisions.** The knowledge needed for almost every agent-build decision
  already exists — but it lives in prose that is never open at the moment the decision is
  being made, so teams re-derive sandbox tiers, grader choice, and caching economics per
  build. Naming each skill for a decision and loading it by trigger phrasing puts the
  procedure into context exactly when the question is asked.

- **Mis-firing knowledge.** A skill that activates on the wrong question pollutes context; a
  skill that misses its own question may as well not exist. Triggering is therefore an
  engineered, tested surface: descriptions enumerate literal phrasings for every sub-area the
  skill owns, declare negative space where a sibling decision could catch the same question,
  and **every skill passed trigger evals before inclusion**: 20 realistic queries (10
  should-fire, 10 should-not-fire)
  against thresholds recorded before the first run (≥18/20 overall AND ≥9/10
  should-not-fire).

- **Right decision, wrong stage.** Guardrails designed after launch and model routing tuned
  before any eval exists are both expensive rework. Every description ends with a Stage Hint
  — spec-time (design) or implement-time (build and operate) — so each decision arrives at
  the point in the project where taking it is still cheap.

- **Consensus mush.** Real sources disagree — on when to split into multiple agents, on how
  coarse model-routing tiers should be, on whether automated probing is sufficient for
  red-teaming. Skills keep positions attributed to their public sources and carry
  disagreements as explicit counterpositions instead of averaging them into advice that
  belongs to no one. Prior-art lineage lives in [provenance-map.md](provenance-map.md).

## How: designing an agentic system end-to-end

There are two ways to use the plugin, and they compose.

**Ambient — the default.** Install it and design in your own words. Descriptions carry the
trigger phrasings, so asking "should this be multi-agent?", "is the batch API
discount worth it?", or "how do we gate consent on a dangerous MCP tool?" loads the right
procedure at the moment the decision is live. Nothing to memorize, no order to follow.

**As a design review.** The 41 skills also read as an end-to-end checklist, grouped below
into the eight phases of a real build. Phases 1–5 are spec-time: cover them before committing
the design, ending with the ship call. Phases 6–8 are implement-time: they govern the build
and the production life that follows. Every skill stands alone — open any one directly.

### Spec-time — design the system

#### 1. Scope the deployment and define success

Which workflow are we automating, what does "good" concretely look like, and how will the
agent's performance read in business terms?

| Skill | Decision |
|---|---|
| [owning-deployments-end-to-end](skills/owning-deployments-end-to-end/SKILL.md) | The deployment-ownership arc: discovery, scoping, workflow decomposition, adoption-anchored success |
| [defining-what-good-looks-like](skills/defining-what-good-looks-like/SKILL.md) | Turning ambiguous quality into metrics, gates, and ship/no-ship rules |
| [translating-performance-to-business](skills/translating-performance-to-business/SKILL.md) | The business-metric translation map with anti-gaming rules, and the roadmap feedback channel |

#### 2. Choose the architecture

Does this need an agent at all — and if so, one or many, with how much harness around the
model, held to the simplest design the current model generation allows?

| Skill | Decision |
|---|---|
| [choosing-agent-architecture](skills/choosing-agent-architecture/SKILL.md) | Workflow, agent, or neither — and which orchestration pattern |
| [deciding-single-vs-multi-agent](skills/deciding-single-vs-multi-agent/SKILL.md) | When to split into sub-agents, and which execution model: sequential, parallel, fan-out/fan-in |
| [designing-the-agent-harness](skills/designing-the-agent-harness/SKILL.md) | Which harness components to build, and code-vs-model control allocation |
| [keeping-the-harness-minimal](skills/keeping-the-harness-minimal/SKILL.md) | The simplicity default plus the model-release ritual: re-baseline, removability test, prune |

#### 3. Design the core surfaces

How does the agent execute tool work, what does each tool's contract look like, how does it
retrieve knowledge, and how are its context window and external memory laid out?

| Skill | Decision |
|---|---|
| [choosing-tool-execution-modality](skills/choosing-tool-execution-modality/SKILL.md) | Direct tool calls vs code-mode vs scripted orchestration, keyed on tool count and context cost |
| [designing-the-tool-surface](skills/designing-the-tool-surface/SKILL.md) | Which tools to expose, in what shape, at what token cost |
| [designing-retrieval-pipelines](skills/designing-retrieval-pipelines/SKILL.md) | The data-quality-first RAG playbook: extraction, hybrid search, reranking, golden-set gating |
| [budgeting-the-context-window](skills/budgeting-the-context-window/SKILL.md) | In-window layout: cache-stable prefixes, append-only history, budgets |
| [externalizing-agent-memory](skills/externalizing-agent-memory/SKILL.md) | What lives outside the context window: files vs vector stores, restorable-only compression |

#### 4. Design safety, trust, and autonomy

What is the agent structurally unable to destroy, how are injection threats modeled and
outputs gated, how much autonomy does it earn, and how does the product surface all of that
so users can calibrate trust?

| Skill | Decision |
|---|---|
| [containing-agent-blast-radius](skills/containing-agent-blast-radius/SKILL.md) | Sandbox tiers, least privilege, kill switches — containment by construction |
| [threat-modeling-prompt-injection](skills/threat-modeling-prompt-injection/SKILL.md) | System-level injection threat modeling: content-as-data, least privilege, monitoring |
| [layering-output-guardrails](skills/layering-output-guardrails/SKILL.md) | The guardrail layer ladder: deterministic checks first, supervisor models above, humans last |
| [staging-agent-autonomy](skills/staging-agent-autonomy/SKILL.md) | Autonomy levels with statistical evidence gates for promotion and downgrade |
| [designing-trust-calibrated-ux](skills/designing-trust-calibrated-ux/SKILL.md) | The trust-UX pattern set: upfront clarification, visible reasoning, paired sync/async modes |

#### 5. Design the improvement loop — and make the ship call

How does the system get better after launch — what the product captures, which loops humans
keep, when training beats prompting — and, with the whole design now on the table, will it
survive production?

| Skill | Decision |
|---|---|
| [closing-the-improvement-loop](skills/closing-the-improvement-loop/SKILL.md) | Offline evals gate, online evals read, experiments decide — the three-layer loop as one system |
| [designing-label-capture](skills/designing-label-capture/SKILL.md) | Embedding label collection in the product: feedback as eval labels, zero-overhead golden data |
| [deciding-when-to-train](skills/deciding-when-to-train/SKILL.md) | The prompt-vs-train escalation: prompting-first, named triggers for fine-tuning/distillation/RL |
| [gating-self-improvement-loops](skills/gating-self-improvement-loops/SKILL.md) | Agent-driven improvement loops with named human exit gates: hypotheses, evals, launch |
| [judging-production-survivability](skills/judging-production-survivability/SKILL.md) | Review rubrics for will-this-survive-production calls and gray-area data/UX/cost weighings |

### Implement-time — build, gate, operate

#### 6. Build the system

How do we assemble the runtime — resilient long-horizon loops, hardened MCP integrations,
scoped instruction files, certified skills, enforced budgets — while verifying, rather than
trusting, the claims of the coding agents doing the work?

| Skill | Decision |
|---|---|
| [structuring-agent-delegation](skills/structuring-agent-delegation/SKILL.md) | Structuring your own work for agent execution: task sizing, parallelism, staged review |
| [hardening-long-horizon-loops](skills/hardening-long-horizon-loops/SKILL.md) | Failure-tolerant loop primitives: task identity, checkpoints, interrupt/resume, event queues |
| [productionizing-mcp-integrations](skills/productionizing-mcp-integrations/SKILL.md) | MCP production hardening plus the composition rule: MCP for access, tools for actions, skills for behavior |
| [scoping-instruction-files](skills/scoping-instruction-files/SKILL.md) | Instruction-file design: precedence, glob scoping, the instruction-budget admission test |
| [authoring-and-certifying-skills](skills/authoring-and-certifying-skills/SKILL.md) | The skill-authoring standard and the certification gate before a skill is relied on |
| [budgeting-the-performance-envelope](skills/budgeting-the-performance-envelope/SKILL.md) | Tokens, latency, cost, and capacity as one surface: model routing, caching economics, cost KPIs |
| [verifying-agent-claims](skills/verifying-agent-claims/SKILL.md) | The agent-native failure catalog and the ground-truth rule that replaces trusting self-reports |

#### 7. Evaluate and gate every change

Can we believe our own measurements — platform, environments, graders, statistics — and does
every prompt, tool, and harness change pass a gate before it ships?

| Skill | Decision |
|---|---|
| [building-the-eval-platform](skills/building-the-eval-platform/SKILL.md) | The five-part eval anatomy: datasets, replay, scorers, alerts, dashboards |
| [designing-eval-environments](skills/designing-eval-environments/SKILL.md) | Eval-environment fidelity: forkable sandboxes, realistic tasks, deployed-harness identity |
| [choosing-and-calibrating-graders](skills/choosing-and-calibrating-graders/SKILL.md) | Code assert vs LLM judge vs human, and the judge-calibration loop |
| [sizing-and-trusting-eval-results](skills/sizing-and-trusting-eval-results/SKILL.md) | When a metric movement may be believed: sample sizing, significance, variance |
| [gating-prompt-changes](skills/gating-prompt-changes/SKILL.md) | Prompts as production code: version, ablate, eval-gate every change |
| [gating-agent-changes](skills/gating-agent-changes/SKILL.md) | The change-gating pipeline for every intelligence-affecting change |

#### 8. Observe, operate, and defend in production

Can we see everything the agent does, catch and root-cause quality regressions, survive the
model changing underneath us, and keep raising the cost of attacking the system?

| Skill | Decision |
|---|---|
| [instrumenting-agent-traces](skills/instrumenting-agent-traces/SKILL.md) | Span taxonomy, session replay wiring, and PII redaction for agent traces |
| [monitoring-production-agents](skills/monitoring-production-agents/SKILL.md) | Online evals, drift alerting, and user feedback as first-class signal |
| [running-trace-error-analysis](skills/running-trace-error-analysis/SKILL.md) | Reading traces as a discipline: coding cadence, failure clustering, prioritization |
| [bisecting-production-degradation](skills/bisecting-production-degradation/SKILL.md) | Stack-layer bisection for a diffuse "model got worse" report: ablations, re-runs, reproducers |
| [staging-model-swaps](skills/staging-model-swaps/SKILL.md) | The model-dependency lifecycle: pin, shadow-pipe, eval within days of release, staged swap |
| [running-agent-red-teams](skills/running-agent-red-teams/SKILL.md) | The red-team operating practice: cadence, break-fix ratchet, automated probing plus human judgment |

More skills land per release.

## License

MIT — see [LICENSE](LICENSE). Adapted prior art, where any exists, is attributed per skill in
the provenance map.
