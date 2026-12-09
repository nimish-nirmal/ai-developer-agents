# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-09

### Added
- **48th agent: `spec_driven_agentic`** — Spec-driven development for agentic systems (agent/skill specification design, multi-agent protocols, test contracts), with `steering/spec-driven-development.md` governance and `docs/agent-spec-template.md`
- **Graphify skill** (`skills/graphify/SKILL.md`) — Knowledge-graph codebase exploration available to all agents; skills count now **56** (48 agent-based + 8 utility)
- **Graphify-first exploration** — `routing.md` Explore Policy rewritten (graphify structural queries first, Explore agent reserved for semantic synthesis) and `agents/orchestrator.md` updated (graphify dispatch in Skills & Subagents; exploration sequencing in Task Decomposition)
- **Example workflows** in `examples/workflows/` (6): auth microservice, multi-tool SaaS, debugging, modernization, investor materials, IoT edge gateway
- **Per-tool config examples** (`examples/config-examples.md`, including per-agent model selection) and **reference links** (`docs/references.md`)
- **`comparisons/` folder** — internal, common-template comparisons vs AWS AI-DLC (`awslabs/aidlc-workflows`), BMAD Method, Ponytail (`DietrichGebert/ponytail`), and `mattpocock/skills`; each with TL;DR and Note on intent
- **Git templates refreshed** (`gitignore-files/`): branch name, commit message, and PR details updated for v1.1.0

### Changed
- **`prompt.md` rewritten (v2.0)** as an actionable auto-configuration prompt: paste into any AI tool's chat to create tool-specific configs (agents, skills, steering, routing) and embed the agent startup protocol
- **README.md optimized**: examples/config/references moved to linked files; colorized Architecture Overview (LR mermaid, subgraph descriptions, Domain Groups table); Quickstart Steps 5–6 document the `prompt.md` self-configuration flow and generating tool config from `PRD.md`, `Architecture.md`, `Plan.md`, `Flowdiagram.md`
- **Tool order standardized** across all docs: GitHub Copilot → Cursor → Windsurf → Claude Code → Kiro → Kilo → Cline (Kilo no longer prioritized; removed from skills/MCP highlights)
- **Skills count** updated repo-wide: 54 → 56
- **SECURITY.md** contact email updated to nimishnirmallab@gmail.com
- **docs/agents.md, docs/usage.md, CODE_OF_CONDUCT.md** updated to current counts and wording

### Fixed
- Tool-order inconsistencies and a duplicated "Windsurf" entry in README.md / PROMPT.md
- Validation now passes for all **48 agents** (47 legacy count in 1.0.0 notes superseded)
- Typo fix in `comparisons/ai-developer-agents-vs-mattpocock-skills.md`

## [1.0.0] - 2026-12-07

### Added
- **10 new specialized agents** (total now 47):
  - `chaos_engineer.md` — Chaos engineering, fault injection, resilience validation, blast radius control
  - `compliance_specialist.md` — SOC 2, ISO 27001, HIPAA, GDPR, PCI-DSS, FedRAMP compliance controls
  - `event_architecture_specialist.md` — Event-driven architecture, event sourcing, CQRS, saga patterns
  - `finops_expert.md` — Cloud cost optimization, rightsizing, commitment planning, FinOps culture
  - `graphql_specialist.md` — GraphQL schema design, federation, subscriptions, performance, security
  - `ml_engineer.md` — ML model development, training pipelines, MLOps, model serving, feature engineering
  - `mobile_expert.md` — iOS (Swift/SwiftUI), Android (Kotlin/Jetpack Compose), cross-platform (React Native, Flutter, MAUI)
  - `modernization_specialist.md` — Legacy modernization, strangler fig, monolith decomposition, database migration
  - `platform_engineer.md` — Internal developer platforms, self-service, golden paths, DORA metrics
  - `sre_engineer.md` — SRE, observability, SLI/SLO/SLA, incident response, chaos engineering, capacity planning

- **New architecture diagram** in README showing complete flow: Command → Orchestrator → Routing.md → Agent Selection (Primary + Supporting) → Domain Groups with Skills Registry → Synthesis → Final Deliverable

- **Agent self-configuration protocol** (`prompt.md`) — Standardized initialization for all AI tools (Kilo, GitHub Copilot, Cursor, Claude, Windsurf, Cline, Kiro)

- **Updated kilo configs** (`global-kilo.json` and `~/.config/kilo/kilo.jsonc`) with all 47 agents + prompt.md loading priority

- **Expanded routing.md** with 10 new domain routing entries

- **Updated orchestrator.md** registry with 10 new agents and 8 new dispatch examples

### Changed
- **README.md** completely rewritten: updated agent count (14 → 47), skills count (44 → 54), provider status, new architecture diagram, fixed all UTF-8 encoding issues
- **Kilo configs** now load `prompt.md` first in instructions array for agent self-configuration
- **All 10 new agents** use complete template with Input, Output Format, Execution Workflow, Ponytail Decision Ladder, Safety Guards, Guidelines
- **Validation script** passes for all 47 agents (47 legacy, 0 new, 0 unknown)

### Fixed
- Removed `.Trim()` artifacts from all 10 new agent files (template bug)
- Fixed all UTF-8 encoding issues in README.md (em dashes, checkmarks, etc.)
- Skills count updated to 54 (47 agent-based + 7 utility)

## [0.2.0] - 2026-09-02

### Added
- **3 new agents**:
  - `general_engineer.md` — End-to-end solo engineer for any task
  - `debugger.md` — Root cause analysis and minimal bug fixes
  - `refactoring_specialist.md` — Legacy code modernization and technical debt reduction
- **Ponytail Decision Ladder** added to `developer_agent.md`, `code_reviewer.md`, and `architecture_reviewer.md` to prevent over-engineering and bloat.
- **2 new specialized agents**:
  - `cyber_security_expert.md` — Offensive security, penetration testing, threat hunting, and hardening
  - `business_documentation_specialist.md` — Marketing, sales docs, PPTs, presentations, and content scraping
- **Multi-agent workflow examples** in README showing how to use multiple AI tools (Cursor, Copilot, Kilo, Claude) together.
- **Expanded usage guide** (`docs/usage.md`) with detailed instructions for Kiro, Kilo, GitHub Copilot, Cline, Cursor, Claude Projects, ChatGPT, and Windsurf.
- **Expanded agent reference** (`docs/agents.md`) with beginner-friendly descriptions, key concepts, and workflow examples.

### Changed
- Updated `orchestrator.md` to dispatch to all 20 agents.
- Updated README.md with Mermaid diagram, status badges, and expanded examples.
- Updated all documentation to reference the full 20-agent suite.

## [0.1.0] - 2026-08-20

### Added
- Initial release of the AI Developer Agents suite.
- Orchestrator agent for central task coordination.
- 13 specialized subagents:
  - Code Generator (`developer_agent.md`)
  - Test Writer (`test_writer.md`)
  - Documentation Creator (`document_creator.md`)
  - Code Reviewer (`code_reviewer.md`)
  - Architecture Reviewer (`architecture_reviewer.md`)
  - Database Expert (`database_expert.md`)
  - Security Auditor (`security_auditor.md`)
  - DevOps Reviewer (`devops_reviewer.md`)
  - Performance Analyst (`performance_analyst.md`)
  - API Specialist (`api_specialist.md`)
  - Frontend Reviewer (`frontend_reviewer.md`)
  - Integration Reviewer (`integration_reviewer.md`)
  - IoT Protocol Specialist (`iot_protocol_specialist.md`)
- CI workflow for agent validation (`.github/workflows/lint-agents.yml`).
- Validation script (`scripts/validate_agents.py`).
- Issue and PR templates.
- Comprehensive README with quickstart and example workflow.