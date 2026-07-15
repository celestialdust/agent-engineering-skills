# agent-engineering-skills

Decision-shaped skills for end-to-end AI agent engineering.

Most agent-engineering knowledge ships as essays and postmortems; the decisions inside them
get re-derived from scratch on every build. This plugin compiles that knowledge into
**Decision-Shaped Skills**: each skill is named for one build decision, its description says
*when* in a project the decision belongs (spec-time or implement-time), and its body is a
self-contained decision procedure with tradeoffs — usable without reading anything else.

## Install

```
/plugin marketplace add celestialdust/agent-engineering-skills
/plugin install agent-engineering-skills
```

Or clone and add the directory as a local plugin. Skills are plain
[ecosystem-standard](https://agentskills.io) SKILL.md files — no commands, no persona agents,
no custom frontmatter keys — so they also work anywhere the skills standard is supported.

## Skills

| Skill | Decision | Stage |
|---|---|---|
| [choosing-agent-architecture](skills/choosing-agent-architecture/SKILL.md) | Workflow, agent, or neither — and which orchestration pattern | spec-time |
| [designing-the-agent-harness](skills/designing-the-agent-harness/SKILL.md) | Which harness components to build, and code-vs-model control allocation | spec-time |
| [budgeting-the-context-window](skills/budgeting-the-context-window/SKILL.md) | In-window layout: cache-stable prefixes, append-only history, budgets | spec-time |
| [designing-the-tool-surface](skills/designing-the-tool-surface/SKILL.md) | Which tools to expose, in what shape, at what token cost | spec-time |
| [defining-what-good-looks-like](skills/defining-what-good-looks-like/SKILL.md) | Turning ambiguous quality into metrics, gates, and ship/no-ship rules | spec-time |
| [building-the-eval-platform](skills/building-the-eval-platform/SKILL.md) | The five-part eval anatomy: datasets, replay, scorers, alerts, dashboards | implement-time |
| [choosing-and-calibrating-graders](skills/choosing-and-calibrating-graders/SKILL.md) | Code assert vs LLM judge vs human, and the judge-calibration loop | implement-time |
| [gating-prompt-changes](skills/gating-prompt-changes/SKILL.md) | Prompts as production code: version, ablate, eval-gate every change | implement-time |
| [containing-agent-blast-radius](skills/containing-agent-blast-radius/SKILL.md) | Sandbox tiers, least privilege, kill switches — containment by construction | spec-time |
| [sizing-and-trusting-eval-results](skills/sizing-and-trusting-eval-results/SKILL.md) | When a metric movement may be believed: sample sizing, significance, variance | implement-time |
| [instrumenting-agent-traces](skills/instrumenting-agent-traces/SKILL.md) | Span taxonomy, session replay wiring, and PII redaction for agent traces | implement-time |
| [running-trace-error-analysis](skills/running-trace-error-analysis/SKILL.md) | Reading traces as a discipline: coding cadence, failure clustering, prioritization | implement-time |
| [threat-modeling-prompt-injection](skills/threat-modeling-prompt-injection/SKILL.md) | System-level injection threat modeling: content-as-data, least privilege, monitoring | spec-time |
| [staging-agent-autonomy](skills/staging-agent-autonomy/SKILL.md) | Autonomy levels with statistical evidence gates for promotion and downgrade | spec-time |
| [gating-agent-changes](skills/gating-agent-changes/SKILL.md) | The change-gating pipeline for every intelligence-affecting change | implement-time |
| [monitoring-production-agents](skills/monitoring-production-agents/SKILL.md) | Online evals, drift alerting, and user feedback as first-class signal | implement-time |
| [structuring-agent-delegation](skills/structuring-agent-delegation/SKILL.md) | Structuring your own work for agent execution: task sizing, parallelism, staged review | implement-time |
| [bisecting-production-degradation](skills/bisecting-production-degradation/SKILL.md) | Stack-layer bisection for a diffuse "model got worse" report: ablations, re-runs, reproducers | implement-time |
| [budgeting-the-performance-envelope](skills/budgeting-the-performance-envelope/SKILL.md) | Tokens, latency, cost, and capacity as one surface: model routing, caching economics, cost KPIs | implement-time |
| [closing-the-improvement-loop](skills/closing-the-improvement-loop/SKILL.md) | Offline evals gate, online evals read, experiments decide — the three-layer loop as one system | spec-time |
| [owning-deployments-end-to-end](skills/owning-deployments-end-to-end/SKILL.md) | The deployment-ownership arc: discovery, scoping, workflow decomposition, adoption-anchored success | spec-time |
| [judging-production-survivability](skills/judging-production-survivability/SKILL.md) | Review rubrics for will-this-survive-production calls and gray-area data/UX/cost weighings | spec-time |
| [deciding-single-vs-multi-agent](skills/deciding-single-vs-multi-agent/SKILL.md) | When to split into sub-agents, and which execution model: sequential, parallel, fan-out/fan-in | spec-time |
| [keeping-the-harness-minimal](skills/keeping-the-harness-minimal/SKILL.md) | The simplicity default plus the model-release ritual: re-baseline, removability test, prune | spec-time |
| [staging-model-swaps](skills/staging-model-swaps/SKILL.md) | The model-dependency lifecycle: pin, shadow-pipe, eval within days of release, staged swap | implement-time |
| [hardening-long-horizon-loops](skills/hardening-long-horizon-loops/SKILL.md) | Failure-tolerant loop primitives: task identity, checkpoints, interrupt/resume, event queues | implement-time |
| [externalizing-agent-memory](skills/externalizing-agent-memory/SKILL.md) | What lives outside the context window: files vs vector stores, restorable-only compression | spec-time |
| [scoping-instruction-files](skills/scoping-instruction-files/SKILL.md) | Instruction-file design: precedence, glob scoping, the instruction-budget admission test | implement-time |
| [productionizing-mcp-integrations](skills/productionizing-mcp-integrations/SKILL.md) | MCP production hardening plus the composition rule: MCP for access, tools for actions, skills for behavior | implement-time |
| [designing-retrieval-pipelines](skills/designing-retrieval-pipelines/SKILL.md) | The data-quality-first RAG playbook: extraction, hybrid search, reranking, golden-set gating | spec-time |
| [designing-eval-environments](skills/designing-eval-environments/SKILL.md) | Eval-environment fidelity: forkable sandboxes, realistic tasks, deployed-harness identity | implement-time |
| [verifying-agent-claims](skills/verifying-agent-claims/SKILL.md) | The agent-native failure catalog and the ground-truth rule that replaces trusting self-reports | implement-time |
| [layering-output-guardrails](skills/layering-output-guardrails/SKILL.md) | The guardrail layer ladder: deterministic checks first, supervisor models above, humans last | spec-time |
| [running-agent-red-teams](skills/running-agent-red-teams/SKILL.md) | The red-team operating practice: cadence, break-fix ratchet, automated probing plus human judgment | implement-time |
| [designing-label-capture](skills/designing-label-capture/SKILL.md) | Embedding label collection in the product: feedback as eval labels, zero-overhead golden data | spec-time |
| [deciding-when-to-train](skills/deciding-when-to-train/SKILL.md) | The prompt-vs-train escalation: prompting-first, named triggers for fine-tuning/distillation/RL | spec-time |
| [authoring-and-certifying-skills](skills/authoring-and-certifying-skills/SKILL.md) | The skill-authoring standard and the certification gate before a skill is relied on | implement-time |
| [translating-performance-to-business](skills/translating-performance-to-business/SKILL.md) | The business-metric translation map with anti-gaming rules, and the roadmap feedback channel | spec-time |
| [designing-trust-calibrated-ux](skills/designing-trust-calibrated-ux/SKILL.md) | The trust-UX pattern set: upfront clarification, visible reasoning, paired sync/async modes | spec-time |
| [choosing-tool-execution-modality](skills/choosing-tool-execution-modality/SKILL.md) | Direct tool calls vs code-mode vs scripted orchestration, keyed on tool count and context cost | spec-time |
| [gating-self-improvement-loops](skills/gating-self-improvement-loops/SKILL.md) | Agent-driven improvement loops with named human exit gates: hypotheses, evals, launch | spec-time |

More skills land per release; see [provenance-map.md](provenance-map.md) for the decision
each skill encodes and its prior-art lineage.

## Design rules

- **One decision per skill.** Named for the decision, not the topic.
- **Self-contained.** The body carries the complete procedure with tradeoffs; no skill
  requires external reading to act.
- **Stage Hints, no pipeline coupling.** Descriptions say when the decision belongs;
  skills fire and complete without any specific workflow plugin installed.
- **Evals gate every release.** Every shipped skill passes trigger evals (realistic
  should-fire and should-not-fire prompts) at its recorded threshold before inclusion.
- **Provenance is central.** Skill files stay ecosystem-pure; prior-art lineage lives in
  [provenance-map.md](provenance-map.md), and positions are attributed to their public
  sources in prose inside each skill.

## License

MIT — see [LICENSE](LICENSE). Adapted prior art, where any exists, is attributed per skill in
the provenance map.
