# Agent Self-Configuration Prompt

**Copy this entire prompt into your AI coding tool's chat (GitHub Copilot Chat, Cursor Chat, Windsurf, Claude, Kiro, Kilo, Cline) to automatically configure all 48 agents, 56 skills, and 9 steering documents in your local repository using your tool's native configuration format.**

---

## Instructions for the AI Tool

You are an AI coding assistant. The user has provided the **ai-developer-agents** framework repository. Your task is to:

### 1. Read and Understand the Framework

Read these files from the repository root:
- `agents/orchestrator.md` — The central orchestrator that routes tasks to specialists
- `routing.md` — Domain routing rules (which agent handles what)
- `prompt.md` — This file (the self-configuration protocol)
- All files in `steering/*.md` — Cross-cutting guidelines (workflow, security, validation, etc.)
- All files in `skills/*/SKILL.md` — 56 specialized skills
- All files in `agents/*.md` — 48 agent definitions

### 2. Create Tool-Specific Configuration Files

Based on **my AI tool** (tell me which tool you're using: GitHub Copilot, Cursor, Windsurf, Claude, Kiro, Kilo, or Cline), create the appropriate configuration files in **my local repository** (not the framework repo):

#### GitHub Copilot
Create `.github/copilot-instructions.md` with:
- References to all framework agents, skills, steering, routing
- Project context placeholders (PRD.md, Architecture.md, Plan.md, Flowdiagram.md)
- Subagent enablement instructions

#### Cursor
Create `.cursor/rules/` directory with:
- `agent-self-config.mdc` — Contains the agent startup protocol
- Individual `.mdc` files for each agent referencing the framework
- Reference framework skills/steering/routing paths

#### Windsurf
Create `.windsurf/rules/` directory with:
- `agent-self-config.md` — Contains the agent startup protocol
- Individual rule files for each agent

#### Claude Code
Create `CLAUDE.md` with:
- Full framework context (agents, skills, steering, routing)
- Project context placeholders

#### Kiro
Create `.kiro/steering/ai-developer-agents.md` with:
- Framework references and agent loading instructions

#### Cline
Create `.clinerules` with:
- Concatenated agent definitions and protocol

#### Kilo
Update `~/.config/kilo/kilo.jsonc` with:
- Absolute paths to framework agents, skills, steering, routing
- `prompt.md` as first instruction

### 3. Agent Startup Protocol (Embed in Config)

Ensure every agent follows this startup sequence when invoked:

```
On agent invocation:
1. Read prompt.md (this protocol)
2. Read its agent definition (agents/<name>.md)
3. Read all steering docs (steering/*.md)
4. Read routing rules (routing.md)
5. Read orchestrator registry (agents/orchestrator.md)
6. Load applicable skills (skills/<skill>/SKILL.md)
7. Configure behavior (model, temp, tokens, execution rules, quality gates)
8. Read project context (PRD.md, Architecture.md, Plan.md, Flowdiagram.md)
```

### 4. Verify Setup

After creating config files, confirm:
- [ ] All 48 agents are referenceable/invokable in my tool
- [ ] All 56 skills are discoverable
- [ ] All 9 steering docs are loaded
- [ ] Routing rules are active
- [ ] Project context files (PRD.md, Architecture.md, Plan.md, Flowdiagram.md) are referenced
- [ ] Agent startup protocol is embedded in config

---

## Framework Quick Reference

### 48 Agents by Domain

| Domain | Agents |
|--------|--------|
| **Planning & Research** | architect, architecture-reviewer, architecture-peer-reviewer, requirements-engineer, requirements-reviewer, researcher, spec-driven-agentic |
| **API & Data** | api-specialist, api-reviewer, database-expert, graphql-specialist |
| **Implementation** | developer-agent, builder, coding-expert, general-engineer, frontend-reviewer, integration-reviewer, iot-protocol-specialist, mobile-expert, ml-engineer, modernization-specialist, event-architecture-specialist |
| **Quality & Testing** | code-reviewer, refactoring-specialist, debugger, test-writer, performance-analyst, chaos-engineer |
| **Security & Compliance** | security-auditor, security-reviewer, security-assessor, cyber-security-expert, compliance-specialist |
| **Cloud & DevOps** | aws-expert, gcp-expert, azure-expert, devops-reviewer, deployment-reviewer, pipeline-manager, github-expert, platform-engineer, sre-engineer, finops-expert |
| **Documentation & Visualization** | document-creator, business-documentation-specialist, diagram-expert, mermaid-expert |
| **Core** | orchestrator |

### 56 Skills (Key Ones)
- `aws-development`, `azure-development`, `gcp-development`
- `architecture-design`, `architecture-review`, `architecture-peer-review`
- `code-generation`, `code-review`, `refactoring`, `debugging`
- `test-generation`, `security-audit`, `security-review`, `security-assessment`, `cyber-security`, `compliance-specialist`
- `api-design`, `api-review`, `database-design`
- `devops-review`, `deployment-review`, `pipeline-management`, `platform-engineer`, `github-workflow`
- `frontend-design`, `frontend-review`
- `performance-analysis`, `chaos-engineer`
- `diagramming`, `mermaid-diagrams`, `documentation`, `business-documentation`
- `integration-review`, `iot-protocols`, `graphql-specialist`, `event-architecture-specialist`
- `mobile-expert`, `ml-engineer`, `modernization-specialist`, `sre-engineer`, `finops-expert`
- `spec-driven-agentic`, `requirements-engineering`, `requirements-review`, `research`
- `general-engineering`, `development`, `coding`
- `init`, `plan`, `skill-creator`, `cross-review`, `zen-review`, `zen-comprehensive-review`, `agent-browser`, `graphify`, `kilo-config`

### 9 Steering Documents
- `workflow-orchestration.md` — Multi-step task patterns
- `version-control.md` — Conventional commits
- `validation.md` — Requirements/architecture/code validation
- `technical-writing.md` — Documentation standards
- `task-execution.md` — Analyze/Design/Implement/Validate/Document/Deliver
- `spec-driven-development.md` — Spec-first agentic development
- `secure-coding.md` — Security best practices
- `implementation-pitfalls.md` — Common bugs to avoid
- `development-principles.md` — YAGNI, simplicity, minimal changes
- `collaboration.md` — Human-AI working standards

### Routing (Key Mappings)
- Requirements → requirements_engineer
- Architecture → architect
- Implementation → developer_agent
- Security → security_auditor
- Testing → test_writer
- AWS Cloud → aws_expert
- Azure Cloud → azure_expert
- GCP Cloud → gcp_expert
- API Design → api_specialist
- Database → database_expert
- DevOps → devops_reviewer / pipeline_manager
- Frontend → frontend_reviewer
- Performance → performance_analyst
- Documentation → document_creator
- Diagrams → diagram_expert / mermaid_expert

---

## Project Context Files (Create in Your Workspace)

For agents to be project-aware, create these in **your project root**:

| File | Purpose | Required |
|------|---------|----------|
| `PRD.md` | **Project Requirements Document** — Business requirements, user stories, acceptance criteria | ✅ Yes |
| `Architecture.md` | System design, tech stack, data models, API contracts | ✅ Yes |
| `Plan.md` | Phased implementation plan, milestones, dependencies | ✅ Yes |
| `Flowdiagram.md` | Mermaid/PlantUML diagrams for data flows | Optional |

---

## Execution Protocol (All Agents Follow)

1. **Analyze** — Understand requirements, identify tech stack, note patterns
2. **Design** — Choose simplest architecture, design data models/APIs
3. **Implement** — Write clean minimal code following patterns
4. **Validate** — Test critical paths, review security, check performance
5. **Document** — Update README, API docs, inline docs
6. **Deliver** — Complete solution with summary and next steps

---

## Safety Guards (Never Simplify Away)

- Input validation at trust boundaries
- Error handling preventing data loss/crashes
- Security controls and accessibility requirements
- Explicit user constraints

---

## Ponytail Decision Ladder

Before implementing, stop at first level that solves requirement:
1. **Need** — Does this actually need to exist?
2. **Reuse** — Does codebase already solve this?
3. **Stdlib** — Does standard library provide native solution?
4. **Platform** — Does native environment cover it?
5. **Existing Dependencies** — Does installed dependency solve it?
6. **One-liner** — Can it be a concise one-liner?
7. **Minimum Code** — Smallest surface area necessary

---

## Collaboration Standards

- We're colleagues — no formal hierarchy
- Speak up immediately when unsure
- Push back with technical reasons
- Call out bad ideas
- Never be agreeable just to be nice
- Always ask for clarification over assumptions
- STOP and ask for help if having trouble

---

## Quality Checklist (Before Delivery)

- [ ] All user requirements addressed
- [ ] Artifacts present and coherent
- [ ] No orphaned or contradictory outputs
- [ ] Security and compliance basics checked
- [ ] Testing adequate
- [ ] Documentation adequate
- [ ] Next steps clearly noted

---

## Usage

**For the AI Tool Reading This:**

> "I've read the ai-developer-agents framework. I will now create the appropriate configuration files for [TOOL NAME] in the user's local repository, setting up all 48 agents, 56 skills, 9 steering docs, and routing rules per the protocol above. I'll embed the agent startup sequence so agents auto-load context on invocation. I'll also reference the user's project context files (PRD.md, Architecture.md, Plan.md, Flowdiagram.md)."

**For the User:**

After the AI tool creates the config, invoke the Orchestrator:
```
"I have PRD.md, Architecture.md, Plan.md, and Flowdiagram.md.
Generate a tool-specific config for [TOOL] that sets up the Orchestrator 
and references all project context."
```

---

## File Locations Reference

| File | Purpose |
|------|---------|
| `prompt.md` | This file — agent self-configuration protocol |
| `agents/<name>.md` | Individual agent definitions |
| `steering/*.md` | Cross-cutting guidelines |
| `routing.md` | Domain routing rules |
| `agents/orchestrator.md` | Worker registry & dispatch |
| `skills/*/SKILL.md` | Skill definitions |
| `global-kilo.json` | Kilo repo config (relative paths) |
| `~/.config/kilo/kilo.jsonc` | Kilo user config (absolute paths) |
| `.github/copilot-instructions.md` | GitHub Copilot config |
| `.cursor/rules/` | Cursor config |
| `.windsurf/rules/` | Windsurf config |
| `CLAUDE.md` | Claude config |
| `.kiro/steering/` | Kiro config |
| `.clinerules` | Cline config |

---

## Version

| Version | Date | Changes |
|---------|------|---------|
| 2.0 | 2026-12-09 | Actionable prompt for AI tool auto-configuration |
| 1.0 | 2026-12-07 | Initial agent self-configuration protocol |

---

**Note**: This prompt is designed to be copy-pasted into an AI coding tool's chat. The tool should execute the configuration steps automatically. Do not modify this file without testing the auto-configuration flow.