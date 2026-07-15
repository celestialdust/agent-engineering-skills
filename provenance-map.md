# Provenance Map

One row per shipped skill. `Competency` names the single build decision the skill encodes
(IDs come from the 42-competency rubric this plugin was built against). `Adapted from`
records external prior-art lineage (source, license, attribution) when a skill builds on
an existing open skill or resource, or `none` when the prior-art survey found no existing
skill encoding the decision. Skill bodies are distilled from public production-team and
frontier-lab sources; positions are attributed to their public authors in prose inside
each skill. A skill without a row here fails the release check.

| Skill | Competency | Adapted from |
|---|---|---|
| choosing-agent-architecture | C1 — select the right agent architecture | none — prior-art survey (high-star skills collections, 2026-07-14) found no existing open skill encoding this decision |
| designing-the-agent-harness | C2 — design the harness around the model | none |
| budgeting-the-context-window | C6 — engineer the context window | none |
| designing-the-tool-surface | C10 — design the agent-computer interface | none |
| defining-what-good-looks-like | C14 — turn ambiguous quality into metrics and gates | none |
| building-the-eval-platform | C15 — build the eval anatomy end to end | none |
| choosing-and-calibrating-graders | C16 — design and validate graders | none |
| gating-prompt-changes | C8 — govern prompts as production code | none |
| containing-agent-blast-radius | C23 — design blast-radius containment | none |
| sizing-and-trusting-eval-results | C17 — statistical reading of eval results | none |
| instrumenting-agent-traces | C19 — instrument agent traces | none |
| running-trace-error-analysis | C20 — run trace error analysis | none |
| threat-modeling-prompt-injection | C24 — threat-model injection and toxic flows | none |
| staging-agent-autonomy | C25 — stage autonomy through evidence gates | none |
| gating-agent-changes | C28 — gate every intelligence-affecting change | none |
| monitoring-production-agents | C29 — monitor agents in production | none |
| structuring-agent-delegation | C36 — use agents as engineering leverage | obra/superpowers (Jesse Vincent, MIT): fresh-subagent-per-task loop with two-stage review, task-brief-not-session-history dispatch discipline, durable progress ledger, independent-problem-domain fit test, one-response parallel dispatch, post-return conflict/full-suite verification — attributed in prose beside each adapted claim |
| bisecting-production-degradation | C21 — localize production degradation across the stack | none |
| budgeting-the-performance-envelope | C31 — engineer the production performance envelope and its unit economics | wshobson/agents (MIT): five-tier model-routing table (frontier/Opus/inherit/Sonnet/Haiku by task criticality) adapted as the backbone of the routing step, and its plugin-eval three-layer cost-vs-confidence ladder (static checks free / LLM judge / Monte Carlo runs) generalized as the match-evaluation-spend-to-stakes pattern — attributed by project name in prose; the Long Form Guide to Claude Code's coarser-tiers counterposition carried as an explicit disagreement |
| closing-the-improvement-loop | C32 — run the closed improvement loop as one system | none |
| owning-deployments-end-to-end | C39 — own an agent deployment end-to-end | none |
| judging-production-survivability | C40 — exercise the architectural and product judgment agents lack | none |
| deciding-single-vs-multi-agent | C3 — decide when to split a monolithic agent into coordinated sub-agents and pick the execution model | none |
| keeping-the-harness-minimal | C5 + C38 (merged) — hold the harness to the simplest option that works; absorb new model capabilities on release cadence | none |
| staging-model-swaps | C30 — manage the model-dependency lifecycle | none |
| hardening-long-horizon-loops | C4 — build failure-tolerant long-horizon loop machinery | none |
| externalizing-agent-memory | C7 — engineer externalized memory and long-horizon state | none |
| scoping-instruction-files | C9 — encode project and team context into scoped instruction files under an instruction budget | awesome-claude-code curated list: the would-the-agent-err-without-this-line admission test and instruction-budget/progressive-disclosure framing (attributed to HumanLayer's "Writing a Good CLAUDE.md" essay as catalogued there) plus enforcement-tooling pointers; awesome-cursorrules collection (PatrickJS): the description/globs/alwaysApply frontmatter scoping scheme (alwaysApply:false for scoped rules) and its team-alignment rationale — both adapted into the decision procedure with in-prose attribution by project name |
| productionizing-mcp-integrations | C11 — build and operate MCP servers and clients at production grade | none |
| designing-retrieval-pipelines | C13 — build retrieval and RAG pipelines treating source-data quality as the first-order lever | none |
| designing-eval-environments | C18 — build eval environments with production fidelity | none |
| verifying-agent-claims | C22 — anticipate and detect agent-native failure modes | none |
| layering-output-guardrails | C26 — layer supervision and output guardrails above the model floor | none |
| running-agent-red-teams | C27 — red-team agent systems continuously | Trail of Bits security skills as catalogued in the VoltAgent awesome-agent-skills collection: the packaged, versioned, re-runnable probe shape (semgrep-rule-creator, variant-analysis, differential-review, insecure-defaults, property-based-testing) as the artifact a CI/CD red-team gate holds, and the rule-creator→variant-analysis chain as a code-form break-fix ratchet — attributed in prose; the sources' necessary-but-insufficient pushback (CSA/OWASP) carried alongside |
| designing-label-capture | C33 — scale feedback-loop data systems by embedding collection in the product | none |
| deciding-when-to-train | C34 — decide when to escalate beyond prompting into fine-tuning, distillation, or RL | none |
| authoring-and-certifying-skills | C37 — codify working patterns into reusable, discoverable skills and playbooks | Anthropic's skill-creator (anthropics/skills): the paired with-skill/baseline eval loop, 20-query 60/40-split description optimizer, and the pushy-description/explanatory-body split; wshobson/agents (MIT): the three-layer certification ladder (static lint <2s / LLM judge ~30s / Monte Carlo 50–100 runs) as the certification-gate spine plus multi-harness generation patterns; agnix (agent-sh, as catalogued in awesome-claude-code): standalone Layer-1 lint/LSP tooling — all attributed in prose by project name |
| translating-performance-to-business | C41 — translate agent performance into business terms and feed field insight back into roadmaps | none |
| designing-trust-calibrated-ux | C42 — design the agent's interaction surface for calibrated user trust | none |
| choosing-tool-execution-modality | C12 — choose tool-execution modality deliberately | none |
| gating-self-improvement-loops | C35 — operate agent-driven self-improvement loops under human gates | none |
