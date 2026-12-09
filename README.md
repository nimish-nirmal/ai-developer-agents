# AI Developer Agents

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![CI](https://img.shields.io/github/actions/workflow/status/nimish-nirmal/ai-developer-agents/lint-agents.yml?branch=main)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)

A production-ready suite of **48 specialized AI software engineering agents** for orchestrating complex development workflows. Each agent is a self-contained, markdown-defined prompt optimized for use in AI IDEs and chat tools (GitHub Copilot, Cursor, Windsurf, Claude Code, Kiro, Kilo, Cline).

---

## What is This?

Imagine you have a big software project to build—a website, a mobile app, or a backend API. Normally, you'd need a whole team: an architect to design the system, a developer to write code, a tester to check for bugs, a security expert to lock it down, a DevOps engineer to deploy it, and more.

This repository gives you that entire team—as AI prompts you load into tools like GitHub Copilot, Cursor, Windsurf, Claude Code, Kiro, Kilo, and Cline. Each "agent" is a specialized AI persona with expert knowledge in a specific domain. You talk to the **Orchestrator** (the team lead), and it automatically delegates tasks to the right specialists, then combines their work into a final result.

---

## Core Features

- **Orchestrator + Subagents Model**: Central Orchestrator decomposes tasks, dispatches to specialized subagents, synthesizes unified deliverable
- **48 Specialized Agents**: Full SDLC coverage—architecture, implementation, testing, documentation, review, security, DevOps, performance, IoT, integration, debugging, refactoring, ML, mobile, GraphQL, event-driven, modernization, platform, SRE, FinOps, chaos, compliance, business communication, and a general-purpose solo engineer
- **IDE-Agnostic Prompts**: Markdown-based agent definitions load directly into GitHub Copilot, Cursor, Windsurf, Claude Code, Kiro, Kilo, Cline, and similar tools
- **CI Validation**: Automated linting and validation of agent definitions on every PR
- **Extensible**: Add custom agents by following the established schema and conventions

---

## Skills (56)

This repository includes 56 reusable skills mapping to specialist agents and utility workflows.

### Agent-Based Skills (48)
One skill per specialist agent. Each skill loads the corresponding agent definition and applies its expertise. See [skills/README.md](skills/README.md) for the full list.

### Utility Skills (8)
- **agent-browser** — Browser automation
- **cross-review** — Code review with specified model
- **frontend-design** — Production-grade UI mockups
- **graphify** — Knowledge-graph codebase exploration (query instead of grepping)
- **init** — Repo initialization
- **plan** — Task breakdown & planning
- **research** — Fast codebase exploration
- **skill-creator** — Create/modify/benchmark skills

### Using Skills
In **GitHub Copilot**, skills are referenced in `.github/copilot-instructions.md`.

---

## Supported AI Coding Tools

The order below is used consistently throughout all documentation and does not indicate preference.

| AI Coding Tool | Config Location | Status |
|----------------|----------------|--------|
| **GitHub Copilot** | `.github/copilot-instructions.md` | ✅ Configured |
| **Claude Code** | `CLAUDE.md` | ✅ Configured |
| **Cursor** | `.cursor/rules/*.mdc` | ✅ Configured |
| **Kiro** | `.kiro/steering/*.md` | ✅ Configured |
| **Windsurf** | `.windsurf/rules/*.md` | ✅ Configured |
| **Kilo** | `~/.config/kilo/kilo.jsonc` | ✅ Configured |
| **Cline** | `.clinerules` | ✅ Configured |

All tools share the same agent definitions, steering rules, and skills from this repository.

---

## MCP (Model Context Protocol) — Not Configured in This Repo

**This repository does not include MCP configuration.** Here's why:

This repo is an **agent framework** — it provides the prompts/agents/skills that run *inside* an AI tool. MCP is a **runtime capability of the host tool**, not part of the agent definitions.

- Agents in this repo are **tool-agnostic** — they work with or without MCP
- MCP servers extend the **host AI tool's** capabilities (file access, GitHub, databases, web search, etc.)
- MCP is configured at the **host tool level**, not in agent definitions

### If You Want MCP
Add MCP servers to your **tool's config** (e.g., Cursor: `.cursor/mcp.json`, Windsurf: `.windsurf/mcp_config.json`) — not in this repository.

```jsonc
{
  "mcp": {
    "servers": {
      "github": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"] },
      "filesystem": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "/allowed/path"] }
    }
  }
}
```

### Popular MCP Servers (Reference)

| Server | Purpose | Package |
|--------|---------|---------|
| **GitHub** | Repos, issues, PRs, actions | `@modelcontextprotocol/server-github` |
| **Filesystem** | Read/write files in allowed dirs | `@modelcontextprotocol/server-filesystem` |
| **PostgreSQL** | Query PostgreSQL databases | `@modelcontextprotocol/server-postgres` |
| **SQLite** | Query SQLite databases | `@modelcontextprotocol/server-sqlite` |
| **Brave Search** | Web search | `@modelcontextprotocol/server-brave-search` |

> **Note**: Use `${env:VAR_NAME}` for secrets — never hardcode tokens. Restrict filesystem servers to specific directories for security.

---

## How It Works — Simple Explanation

### What is an "Agent"?
An agent is a file (`.md`) that tells an AI tool how to behave in a specific role. It's like giving the AI a job description and expertise before it starts helping you. For example:
- The **Code Reviewer** agent knows how to spot bugs, security issues, and bad code patterns.
- The **Database Expert** agent knows how to design efficient database schemas.
- The **Security Auditor** agent knows how to find vulnerabilities and fix them.

### What is the "Orchestrator"?
The Orchestrator is the "project manager" agent. When you give it a big task like *"Build a REST API with authentication"*, it:
1. Breaks the task into smaller pieces (design, code, test, secure, deploy)
2. Sends each piece to the right specialist agent
3. Collects all the results
4. Combines them into a complete, working solution

### Why Use Multiple Agents?
Specialized AI agents produce better results than a single general-purpose AI because each agent has deep, focused expertise in its domain. Just like a real software team, specialists collaborate to build high-quality software.

---

## Architecture Overview

The system follows a **hub-and-spoke architecture with intelligent routing**:

```mermaid
flowchart TD
    User[User Command] --> Orch[Orchestrator]
    
    Orch -->|1. Classify & Decompose| Routing[Routing.md<br/>Domain Routing Rules]
    Routing -->|2. Match Skills & Task| AgentSel[Agent Selection<br/>Primary + Supporting]
    
    subgraph Planning["📐 Planning & Research<br/><i>System design, requirements analysis, architecture decisions, technology research, spec-driven agentic development</i>"]
        direction TB
        A1[Architect]
        A2[Architecture Reviewer]
        A3[Architecture Peer Reviewer]
        A4[Requirements Engineer]
        A5[Requirements Reviewer]
        A6[Researcher]
        A7[Spec-Driven Agentic]
    end
    
    subgraph API["🔌 API & Data<br/><i>API design & validation, database schema, GraphQL federation, data modeling</i>"]
        direction TB
        B1[API Specialist]
        B2[API Reviewer]
        B3[Database Expert]
        B4[GraphQL Specialist]
    end
    
    subgraph Implementation["🛠 Implementation<br/><i>Code generation, frontend, mobile, ML, IoT, event-driven, modernization, integration</i>"]
        direction TB
        C1[Code Generator / Developer Agent]
        C2[Coding Expert]
        C3[Builder]
        C4[General Engineer]
        C5[Frontend Reviewer]
        C6[Integration Reviewer]
        C7[IoT Specialist]
        C8[Mobile Expert]
        C9[ML Engineer]
        C10[Modernization Specialist]
        C11[Event Architecture Specialist]
    end
    
    subgraph Quality["✅ Quality & Testing<br/><i>Code review, refactoring, debugging, test generation, performance analysis, chaos engineering</i>"]
        direction TB
        D1[Code Reviewer]
        D2[Refactoring Specialist]
        D3[Debugger]
        D4[Test Writer]
        D5[Performance Analyst]
        D6[Chaos Engineer]
    end
    
    subgraph Security["🔒 Security & Compliance<br/><i>Security auditing, threat modeling, vulnerability assessment, offensive security, regulatory compliance</i>"]
        direction TB
        E1[Security Auditor]
        E2[Security Reviewer]
        E3[Security Assessor]
        E4[Cyber Security Expert]
        E5[Compliance Specialist]
    end
    
    subgraph Cloud["☁️ Cloud & DevOps<br/><i>AWS/GCP/Azure architecture, CI/CD, deployment, platform engineering, SRE, FinOps</i>"]
        direction TB
        F1[AWS Expert]
        F2[GCP Expert]
        F3[Azure Expert]
        F4[DevOps Reviewer]
        F5[Deployment Reviewer]
        F6[Pipeline Manager]
        F7[GitHub Expert]
        F8[Platform Engineer]
        F9[SRE Engineer]
        F10[FinOps Expert]
    end
    
    subgraph Documentation["📚 Documentation & Visualization<br/><i>Technical docs, business materials, architecture diagrams, Mermaid diagrams</i>"]
        direction TB
        G1[Document Creator]
        G2[Business Doc Specialist]
        G3[Diagram Expert]
        G4[Mermaid Expert]
    end
    
    AgentSel --> Planning
    AgentSel --> API
    AgentSel --> Implementation
    AgentSel --> Quality
    AgentSel --> Security
    AgentSel --> Cloud
    AgentSel --> Documentation
    
    Planning -->|Skills| SkillPool[(Skills Registry<br/>56 skills)]
    API -->|Skills| SkillPool
    Implementation -->|Skills| SkillPool
    Quality -->|Skills| SkillPool
    Security -->|Skills| SkillPool
    Cloud -->|Skills| SkillPool
    Documentation -->|Skills| SkillPool
    
    Planning --> Synth[Synthesis]
    API --> Synth
    Implementation --> Synth
    Quality --> Synth
    Security --> Synth
    Cloud --> Synth
    Documentation --> Synth
    
    Synth --> Orch
    Orch -->|Final Deliverable| User
    
    classDef planning fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef api fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
    classDef impl fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef quality fill:#fff3e0,stroke:#ef6c00,stroke-width:2px;
    classDef security fill:#fce4ec,stroke:#c62828,stroke-width:2px;
    classDef cloud fill:#f1f8e9,stroke:#558b2f,stroke-width:2px;
    classDef docs fill:#fafafa,stroke:#616161,stroke-width:2px;
    classDef core fill:#fafafa,stroke:#333,stroke-width:3px;
    
    class A1,A2,A3,A4,A5,A6,A7 planning;
    class B1,B2,B3,B4 api;
    class C1,C2,C3,C4,C5,C6,C7,C8,C9,C10,C11 impl;
    class D1,D2,D3,D4,D5,D6 quality;
    class E1,E2,E3,E4,E5 security;
    class F1,F2,F3,F4,F5,F6,F7,F8,F9,F10 cloud;
    class G1,G2,G3,G4 docs;
    class Orch,AgentSel,SkillPool,Synth,User core;
```

The **Orchestrator** receives high-level user tasks, classifies them, consults `routing.md` to identify the appropriate specialists and their skills, dispatches subtasks in parallel where possible, and synthesizes all results into a final deliverable. Each agent loads its specific skill from the skills registry for domain-specific workflow guidance.

---

## Domain Groups

| Domain | Agents | Purpose |
|--------|--------|---------|
| **Planning & Research** | Architect, Architecture Reviewer, Architecture Peer Reviewer, Requirements Engineer, Requirements Reviewer, Researcher, Spec-Driven Agentic | System design, requirements analysis, architecture decisions, technology research, spec-driven agentic development |
| **API & Data** | API Specialist, API Reviewer, Database Expert, GraphQL Specialist | API design & validation, database schema, GraphQL federation, data modeling |
| **Implementation** | Code Generator, Coding Expert, Builder, General Engineer, Frontend Reviewer, Integration Reviewer, IoT Specialist, Mobile Expert, ML Engineer, Modernization Specialist, Event Architecture Specialist | Code generation, frontend, mobile, ML, IoT, event-driven, modernization, integration |
| **Quality & Testing** | Code Reviewer, Refactoring Specialist, Debugger, Test Writer, Performance Analyst, Chaos Engineer | Code review, refactoring, debugging, test generation, performance analysis, chaos engineering |
| **Security & Compliance** | Security Auditor, Security Reviewer, Security Assessor, Cyber Security Expert, Compliance Specialist | Security auditing, threat modeling, vulnerability assessment, offensive security, regulatory compliance |
| **Cloud & DevOps** | AWS Expert, GCP Expert, Azure Expert, DevOps Reviewer, Deployment Reviewer, Pipeline Manager, GitHub Expert, Platform Engineer, SRE Engineer, FinOps Expert | AWS/GCP/Azure architecture, CI/CD, deployment, platform engineering, SRE, FinOps |
| **Documentation & Visualization** | Document Creator, Business Doc Specialist, Diagram Expert, Mermaid Expert | Technical docs, business materials, architecture diagrams, Mermaid diagrams |

---

## Agent Directory

| Filename | Role | Typical Input | Typical Output |
|----------|------|--------------|----------------|
| `orchestrator.md` | Central task coordinator and synthesizer | High-level task description | Integrated final deliverable with summary |
| `general_engineer.md` | End-to-end solo engineer for any task | Task description, existing code | Complete solution: code, tests, docs, deployment |
| `debugger.md` | Root cause analysis and minimal bug fixes | Bug description, stack traces, logs | Root cause, minimal fix, prevention tests |
| `refactoring_specialist.md` | Legacy code modernization and debt reduction | Code to refactor, pain points | Refactoring plan, safe changes, test coverage |
| `cyber_security_expert.md` | Offensive security, pentesting, threat hunting, hardening | Scope, architecture, code, configs | Security assessment, exploits, remediation plan |
| `business_documentation_specialist.md` | Marketing, sales docs, PPTs, presentations, content scraping | Source material, audience, format | Business docs, slide decks, transformed content |
| `api_specialist.md` | Validates OpenAPI specs and API design | API endpoints, OpenAPI YAML/JSON | API assessment with consistency score and recommendations |
| `architecture_reviewer.md` | Evaluates system design, scalability, reliability | HLD/LLD, architecture diagrams | Assessment report with trade-offs and recommendations |
| `code_reviewer.md` | Reviews code for quality, bugs, and security | PR diffs, source code | Structured review with severity-ranked findings and fixes |
| `database_expert.md` | Designs schemas and optimizes queries | SQL schema, ORM models, query code | Schema definitions, migration scripts, index recommendations |
| `developer_agent.md` | Generates production-ready code implementations | Requirements, existing code examples | Production-ready code with design decisions and testing strategy |
| `devops_reviewer.md` | Reviews infrastructure, CI/CD, and deployments | Dockerfiles, K8s manifests, Terraform | Infrastructure maturity assessment with automation opportunities |
| `document_creator.md` | Generates HLD, LLD, and API specifications | Requirements, architecture notes | Structured technical documents with full traceability |
| `frontend_reviewer.md` | Reviews UI/UX, accessibility, and frontend code | HTML, CSS, JS/TS, React/Vue components | Frontend quality assessment with UX and accessibility findings |
| `integration_reviewer.md` | Reviews system integrations and middleware | Architecture diagrams, event schemas, integration code | Integration maturity assessment with coupling and observability analysis |
| `iot_protocol_specialist.md` | Reviews IoT architectures and protocol implementations | IoT architecture, MQTT/OPCUA/Modbus configs | Protocol analysis with edge processing and reliability recommendations |
| `performance_analyst.md` | Analyzes performance bottlenecks and scalability | Code, architecture, API implementations | Performance baselines, bottlenecks, and load testing scenarios |
| `security_auditor.md` | Audits security posture and compliance gaps | Architecture, code, deployment configs | Threat landscape, vulnerabilities, and prioritized remediations |
| `test_writer.md` | Generates comprehensive test scenarios and cases | Requirements, API specs, feature details | Test cases, edge cases, negative scenarios, and automation suggestions |
| `platform_engineer.md` | Designs IDPs, golden paths, and developer experience | Platform capabilities, pain points, team structure | Platform maturity, self-service coverage, DORA metrics |
| `sre_engineer.md` | Designs observability, SLI/SLO, incident response, chaos | Observability stack, SLOs, incident history, topology | Reliability posture, error budgets, chaos experiments |
| `finops_expert.md` | Cloud cost optimization, rightsizing, commitments | Spend breakdown, utilization, commitments, tagging | Cost posture, savings, rightsizing, governance recommendations |
| `chaos_engineer.md` | Chaos experiments, fault injection, resilience validation | System architecture, failure modes, SLOs, risk tolerance | Maturity assessment, experiment coverage, findings |
| `compliance_specialist.md` | SOC 2, ISO 27001, HIPAA, GDPR, PCI-DSS compliance | Frameworks, controls, evidence, audit history, vendors | Compliance posture, evidence readiness, vendor risk |
| `modernization_specialist.md` | Legacy modernization, strangler fig, monolith decomposition | Current architecture, debt hotspots, constraints, team | Modernization assessment, decomposition, migration patterns |
| `ml_engineer.md` | ML pipelines, MLOps, model serving, feature engineering | ML use case, data, pipeline, targets, compliance | ML system assessment, pipeline, serving, MLOps gaps |
| `mobile_expert.md` | iOS, Android, cross-platform mobile development | Platforms, codebase, performance, store requirements | Mobile architecture, platform strengths, store readiness |
| `graphql_specialist.md` | GraphQL schema, federation, subscriptions, performance | Schema, federation config, resolvers, benchmarks | GraphQL assessment, schema design, N+1, security |
| `event_architecture_specialist.md` | Event-driven, event sourcing, CQRS, saga patterns | Domain model, events, streaming, consistency | Event design, streaming, saga workflows, consistency |
| `spec_driven_agentic.md` | Spec-driven development for agentic systems | Requirements, agent/skill specs, protocols | Agent specs, skill contracts, test contracts, migration plans |

> **Full details**: See [docs/agents.md](docs/agents.md) for categorized breakdown with usage tips.

---

## Quickstart

### Step 1: Clone the Repository
```bash
git clone https://github.com/nimish-nirmal/ai-developer-agents.git
cd ai-developer-agents
```

### Step 2: Validate Agents (Optional)
```bash
python scripts/validate_agents.py
```

### Step 3: Load the Orchestrator into Your Tool
Copy the contents of `agents/orchestrator.md` into your AI tool's system prompt or instructions, then provide your high-level task.

**Example**:
```
User: Build a REST API for a task management app with authentication, tests, and documentation.

Orchestrator: I'll decompose this into subtasks and dispatch them to the appropriate agents...
[Dispatches to architecture-reviewer, api-specialist, developer-agent, database-expert, test-writer, document-creator, code-reviewer, security-auditor, devops-reviewer, performance-analyst]
Orchestrator: Here is the integrated final deliverable...
```

### Step 4: Tool-Specific Setup
Each agent is a standalone markdown file. Load them into your preferred AI tool:

| Tool | Setup |
|------|-------|
| **GitHub Copilot** | Create `.github/copilot-instructions.md`, paste agent content |
| **Cursor** | Copy agent `.md` files to `.cursor/rules/` |
| **Windsurf** | Copy agent `.md` files to `.windsurf/rules/` |
| **Claude Code** | Create `CLAUDE.md`, paste agent content |
| **Kiro** | Use `.kiro/steering/ai-developer-agents.md` which references agents |
| **Kilo** | Configure paths in `~/.config/kilo/kilo.jsonc` |
| **Cline** | Paste agent content in chat prompt or instructions |

### Step 5: Use `prompt.md` to Auto-Configure Agents in Your AI Tool

The [`prompt.md`](prompt.md) file is a **prompt you give to your AI coding tool** (Chat, Copilot, Claude, etc.) to tell it: *"Read this protocol and automatically configure all agents, skills, and steering documents in my local repo as per your tool's config format."*

#### How to Use It

1. **Open your AI tool's chat** (GitHub Copilot Chat, Cursor Chat, Claude, etc.)
2. **Paste this prompt**:
   ```
   Read prompt.md in this repository. Follow the Agent Self-Configuration Protocol 
   to configure all 48 agents, 56 skills, and 9 steering documents in my local 
   repo using my tool's native configuration format (copilot-instructions.md, 
   .cursor/rules/, CLAUDE.md, .kiro/steering/, .windsurf/rules/, .clinerules, 
   or kilo.jsonc). Create the necessary config files and folder structure.
   ```
3. **The AI will automatically**:
   - Create tool-specific config files (`.github/copilot-instructions.md`, `.cursor/rules/`, etc.)
   - Set up folder structure for agents, skills, steering
   - Reference all agents, skills, routing, and steering in the config
   - Make agents self-loading per the `prompt.md` protocol

#### What `prompt.md` Defines (Agent Startup Sequence)

Once configured, **each agent automatically** performs on invocation:
1. Read `prompt.md` — the universal self-configuration protocol
2. Read its agent definition — e.g., `agents/architect.md`
3. Read all steering docs — `steering/*.md`
4. Read routing rules — `routing.md`
5. Read orchestrator registry — `agents/orchestrator.md`
6. Load applicable skills — `skills/<skill_name>/SKILL.md`
7. Configure behavior — model, temperature, tokens, execution rules, quality gates
8. Read project-specific context — your `PRD.md`, `Architecture.md`, `Plan.md`, `Flowdiagram.md`

This means **zero manual setup per agent** — just invoke the Orchestrator and start working.

### Step 6: Generate Tool Config from Project Docs (Optional)

If you have project documents, use the Orchestrator to generate a tailored config:

#### Required Project Files (for generating tool config)

Place these in your workspace root for the Orchestrator to reference:

| File | Purpose | Required |
|------|---------|----------|
| `PRD.md` | **Project Requirements Document** — Business requirements, user stories, acceptance criteria | ✅ Yes |
| `Architecture.md` | System design, tech stack, data models, API contracts | ✅ Yes |
| `Plan.md` | Phased implementation plan, milestones, dependencies | ✅ Yes |
| `Flowdiagram.md` | Mermaid/PlantUML diagrams for data flows | Optional |

#### Generate Config

```
User: I have PRD.md, Architecture.md, Plan.md, and Flowdiagram.md. 
Generate a tool-specific config for [GitHub Copilot / Cursor / Windsurf / Claude / Kiro / Cline / Kilo] 
that sets up the Orchestrator and references all project context.

Orchestrator: [Analyzes your docs, identifies needed agents/skills, 
generates the appropriate config file with project-specific references]
```

The Orchestrator creates the right config format for your tool (`.github/copilot-instructions.md`, `.cursor/rules/`, `CLAUDE.md`, `.kiro/steering/`, `.windsurf/rules/`, `.clinerules`, `kilo.jsonc`) with references to your project files and the agent/skill/steering directories.

> **Detailed guide**: See [docs/usage.md](docs/usage.md) for step-by-step instructions per tool.

---

## How Tools Load Agents & Steering

This repository provides **source files** — each AI tool requires its own setup to load them. There is no auto-discovery.

| Tool | Mechanism | Setup Location |
|------|-----------|----------------|
| **GitHub Copilot** | Reads `copilot-instructions.md` → you reference agents/steering by path | `.github/copilot-instructions.md` |
| **Claude Code** | Reads `CLAUDE.md` → references agents/steering by path | `CLAUDE.md` |
| **Cursor** | Copies agent `.md` files → loads as `.mdc` rules | `.cursor/rules/*.mdc` |
| **Kiro** | Creates steering file that imports agent definitions | `.kiro/steering/*.md` |
| **Windsurf** | Copies agent `.md` files → loads as project rules | `.windsurf/rules/*.md` |
| **Kilo** | Configures explicit paths in `kilo.jsonc` — loads all at startup | `~/.config/kilo/kilo.jsonc` |
| **Cline** | Concatenates agent definitions into single rules file | `.clinerules` |

### Key Files by Tool

| File | Copilot | Claude | Cursor | Kiro | Windsurf | Kilo | Cline |
|------|---------|--------|--------|------|----------|------|-------|
| `agents/orchestrator.md` | ✅ ref in instructions | ✅ ref in CLAUDE.md | ✅ copy to rules | ✅ ref in steering | ✅ copy to rules | ✅ in config | ✅ concat |
| `steering/*.md` | ✅ ref in instructions | ✅ ref in CLAUDE.md | ✅ copy to rules | ✅ ref in steering | ✅ copy to rules | ✅ in config | ✅ concat |
| `routing.md` | ✅ ref in instructions | ✅ ref in CLAUDE.md | ✅ copy to rules | ✅ ref in steering | ✅ copy to rules | ✅ in config | ✅ concat |
| `skills/*/SKILL.md` | ⚠️ manual | ⚠️ manual | ⚠️ manual | ⚠️ manual | ⚠️ manual | ✅ auto-load | ⚠️ manual |
| `prompt.md` | ✅ ref in instructions | ✅ ref in CLAUDE.md | ✅ copy to rules | ✅ ref in steering | ✅ copy to rules | ✅ first in config | ✅ concat |

> **Note**: Skills are auto-loaded only in Kilo (via `skills.paths` config). Other tools require manual skill invocation.

---

## Example End-to-End Workflows

See the [examples/workflows/](examples/workflows/) directory for detailed workflow files:

| Workflow | Description | File |
|----------|-------------|------|
| **1. User Authentication Microservice** | JWT, rate limiting, PostgreSQL, full SDLC | [workflow-1-auth-microservice.md](examples/workflows/workflow-1-auth-microservice.md) |
| **2. Multi-Tool SaaS Product** | Copilot, Cursor, Claude, ChatGPT, Kilo, Windsurf | [workflow-2-multi-tool.md](examples/workflows/workflow-2-multi-tool.md) |
| **3. Debugging Production Incident** | 500 errors, payment service down | [workflow-3-debugging.md](examples/workflows/workflow-3-debugging.md) |
| **4. Legacy Code Modernization** | 5-year-old codebase, strangler fig pattern | [workflow-4-modernization.md](examples/workflows/workflow-4-modernization.md) |
| **5. Startup Pitch & Investor Materials** | AI-powered SaaS investor package | [workflow-5-investor.md](examples/workflows/workflow-5-investor.md) |
| **6. IoT Edge Gateway** | MQTT/Modbus, security, business materials | [workflow-6-iot.md](examples/workflows/workflow-6-iot.md) |

### Additional Example Files
See the `examples/` directory for copy-paste workflow examples:
- `examples/basic-workflow.md` — password reset feature implementation
- `examples/iot-workflow.md` — IoT edge gateway design and implementation
- `examples/multi-cloud-review.md` — AWS and GCP architecture review
- `examples/diagram-review.md` — architecture diagram and Mermaid review
- `examples/git-workflow-review.md` — Git branching and CI/CD pipeline review

---

## Per-Agent AI Model Selection

This framework is **tool-agnostic** and **model-agnostic**. Agent definitions are independent of the underlying AI model. Model selection is a capability of the **host tool**, not the agent definition.

### Quick Comparison

| Tool | Per-Agent Model Support | Config Mechanism |
|------|------------------------|------------------|
| **GitHub Copilot** | ✅ Native | `.github/agents/*.agent.md` frontmatter `model:` |
| **Claude Code** | ✅ Native | `.claude/agents/*.md` frontmatter `model:` |
| **Cursor** | ⚠️ Not verified | Manual model selector |
| **Kiro** | ✅ Native | `.kiro/agents/*.md` frontmatter `model:` |
| **Windsurf** | ⚠️ Limited | Manual in Cascade |
| **Kilo** | ✅ Native | `kilo.jsonc` → `agent.<name>.model` |
| **Cline** | ⚠️ Workflow-based | Separate CLI configs |

### Example Model Mapping (Illustrative)

| Agent | Example Provider | Example Model | Rationale |
|-------|------------------|---------------|-----------|
| Orchestrator | Anthropic | Claude Opus | Complex reasoning, synthesis |
| Architecture Reviewer | Anthropic | Claude Opus | Deep architectural analysis |
| Security Auditor | Anthropic | Claude Opus | Security reasoning |
| Code Reviewer | Anthropic | Claude Sonnet | Balanced code analysis |
| Developer Agent | OpenAI | GPT-5.4 | Implementation speed |
| Test Writer | Google | Gemini Flash | Fast test generation |
| Documentation Agent | Anthropic | Claude Haiku | Fast, concise docs |
| General Engineer | OpenAI | GPT-5.4 | General purpose |

> **Per-agent model selection is entirely optional.** All agents work with your tool's default model. Configure only when your tool supports it and you have a specific need.

### Orchestrator Integration

```mermaid
flowchart LR
    User[User Request] --> Orch[Orchestrator<br/><small>agent definition in repo</small>]
    Orch --> Select[Agent Selection<br/><small>routing.md in repo</small>]
    Select --> Model[Model Resolution<br/><small>HOST TOOL CAPABILITY</small>]
    Model --> Agent[Specialized Agent<br/><small>agent definition in repo</small>]
    Agent --> Synth[Result Synthesis<br/><small>Orchestrator in repo</small>]
    Synth --> Deliver[Final Deliverable]

    classDef repo fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef tool fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,stroke-dasharray: 5 5;
    class Orch,Select,Agent,Synth repo;
    class Model tool;
```

- **Green (repo)**: Agent definitions, routing, orchestration, synthesis
- **Orange dashed (tool)**: Model resolution, per-agent binding, switching
- **Not implemented**: Automatic model routing (host tool feature)

### Detailed Configuration
See [examples/config-examples.md](examples/config-examples.md) for step-by-step setup per tool with copy-paste examples.

---

## Validation

Run the validation script to ensure all agent files adhere to formatting guidelines:
```bash
python scripts/validate_agents.py
```

This checks:
- Legacy `SYSTEM PROMPT` format integrity
- Required sections (`Role`, `Task`, `Output Format`, `Input`)
- New YAML frontmatter format (if applicable)
- File completeness and non-emptiness

---

## Documentation

| Document | Purpose |
|----------|---------|
| [docs/agents.md](docs/agents.md) | Categorized agent reference with usage tips |
| [docs/usage.md](docs/usage.md) | Step-by-step loading instructions per tool |
| [docs/references.md](docs/references.md) | Official documentation links and references |
| [examples/config-examples.md](examples/config-examples.md) | Per-agent model configuration examples |
| [examples/workflows/](examples/workflows/) | Detailed end-to-end workflow files |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Adding agents, improving prompts, reporting bugs |

---

## Contribution Guidelines

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on:
- Adding new agents
- Improving existing prompts
- Reporting bugs or requesting features

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## References

Official documentation references are consolidated in [docs/references.md](docs/references.md):

- **Per-Agent Model Config**: GitHub Copilot, Claude Code, Kiro, Kilo (native) • Cursor, Windsurf, Cline (limited/manual)
- **Agent Loading**: Setup guides for all 7 supported tools
- **MCP**: Config locations per tool
- **Model Providers**: Anthropic, OpenAI, Google catalogs
- **Validation & CI**: Python 3.11+, PyYAML, GitHub Actions