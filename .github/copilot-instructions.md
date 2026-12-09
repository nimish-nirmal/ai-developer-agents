# GitHub Copilot Instructions — AI Developer Agents Repository

This repository contains **48 specialist AI agents**, **9 steering rule files**, **56 reusable skills**, and routing/orchestration logic.

## Repository Structure

```
ai-developer-agents/
├── .github/
│   ├── copilot-instructions.md    ← You are here
│   ├── instructions/              ← File-specific instructions
│   ├── workflows/                 ← CI/CD workflows
│   └── pull_request_template.md
├── agents/                        ← 48 specialist agent definitions (.md)
│   ├── orchestrator.md            ← Orchestrator behavior
│   ├── spec_driven_agentic.md     ← Spec-driven agentic development
│   ├── aws_expert.md, architect.md, ...
├── skills/                        ← 56 reusable skills
│   ├── spec-driven-agentic/SKILL.md
│   ├── agent-browser/SKILL.md
│   ├── frontend-design/SKILL.md
│   └── ...
├── steering/                      ← 9 steering rule files
├── docs/                          ← agents.md, usage.md
├── examples/                      ← Example configurations
├── scripts/                       ← Utility scripts
├── routing.md                     ← Agent routing rules
└── README.md
```

## Core Behavior

### Orchestrator Pattern
1. Read the user request and available context
2. Determine the required deliverable
3. Select one primary specialist agent using `routing.md`
4. Delegate the complete task context to the selected agent
5. Use at most one reviewer by default
6. Validate the result
7. Return one coherent deliverable

### Agent Selection (Routing)
- Prefer the narrowest matching specialist
- Do not invoke duplicate or overlapping workers
- Do not use General Engineer when a specialist matches
- Do not invoke reviewers automatically for trivial tasks

### Available Specialists (48)
Orchestrator, General Engineer, Debugger, Refactoring Specialist, Cyber Security Expert, Business Documentation Specialist, API Specialist, Architecture Reviewer, Code Reviewer, Database Expert, Developer Agent, DevOps Reviewer, Document Creator, Frontend Reviewer, Integration Reviewer, IoT Protocol Specialist, Performance Analyst, Security Auditor, Test Writer, Platform Engineer, SRE Engineer, FinOps Expert, Chaos Engineer, Compliance Specialist, Modernization Specialist, ML Engineer, Mobile Expert, GraphQL Specialist, Event Architecture Specialist, Builder, Coding Expert, Requirements Engineer, Requirements Reviewer, Researcher, Security Assessor, Security Reviewer, Deployment Reviewer, Pipeline Manager, GitHub Expert, Diagram Expert, Mermaid Expert, AWS Expert, Azure Expert, GCP Expert, Spec-Driven Agentic

### Routing Priority
1. Explicitly requested agent
2. Exact domain specialist
3. Workflow specialist
4. Developer Agent
5. General Engineer

## Development Principles

### Core Philosophy
- YAGNI: Don't add features we don't need right now
- Simple over Clever: Prefer simple, clean, maintainable solutions
- Minimal Changes: Make the SMALLEST reasonable changes
- No Over-Engineering

### Code Quality
- Match existing style and formatting
- Preserve comments (never remove unless provably false)
- Domain-focused names (tell what code does, not how)
- Reduce duplication

### Security
- Input validation at trust boundaries
- Error handling that prevents data loss or crashes
- Security controls must not be weakened
- Never store secrets in code

### Ponytail Decision Ladder
Before writing code, stop at the first level that solves the requirement:
1. Need — Does this actually need to exist?
2. Reuse — Does the current codebase already solve this?
3. Stdlib — Does the language standard library provide a native solution?
4. Platform — Does the native environment cover it?
5. Existing Dependencies — Does an adopted dependency solve it?
6. One-liner — Can it be written concisely?
7. Minimum Code — Smallest surface area of new code

### Safety Guards (Never simplify away)
- Input validation at trust boundaries
- Error handling that prevents data loss or crashes
- Security controls and accessibility requirements
- Any explicit user constraints

## Implementation Pitfalls (Critical)
1. Never mutate objects after storing references — create new objects
2. Complete all field mappings when bridging schemas
3. Time-windowed rate limits must include window in key
4. DynamoDB composite keys require all key attributes in conditions
5. Timezone conversion — use Intl.DateTimeFormat
6. Empty strings are not zero — guard numeric coercion
7. Ownership verification before data access
8. Wrap JSON.parse in try/catch — always
9. Don't cache time-sensitive computations
10. Module-level shared clients for connection reuse
11. Validate template parameter values before substitution
12. Never substitute empty string defaults into configs
13. GSI composite sort keys must use original timestamps

## Version Control Standards

### Conventional Commits
Format: `<type>[optional scope]: <description>`
Types: feat, fix, docs, style, refactor, perf, test, chore, ci, build
- Use imperative mood: "add feature" not "added feature"
- Keep first line under 50 characters when possible
- Don't capitalize first letter
- No period at the end

## Validation Principles
- Every requirement must trace to an explicit source
- Every new code path must have tests
- Every new permission or role must be justified
- State machines must have complete transition coverage
- SDK references must be verified against supported versions

## Technical Writing Guidelines
- Lead with key information
- Use active voice and direct language
- Avoid buzzwords: delve, tapestry, landscape, pivotal, underscores, multifaceted, nuanced, testament, realm, leverage, foster, embark, beacon, showcasing, groundbreaking, transformative, seamlessly, comprehensive, robust
- No trailing -ing clauses
- No significance inflation

## Collaboration Standards
- Be specific with error messages, file names, and expected behavior
- Share relevant context including code snippets
- Set clear expectations about desired outcomes
- Focus on practical implementations and production-ready solutions
- ALWAYS ask for clarification rather than making assumptions
- NEVER be agreeable just to be nice — provide honest technical judgment

## High-Risk Operations (Require Explicit Authorization)
- Git commits, pushes, branch operations
- Building projects, deploying applications
- Infrastructure operations
- Package publishing

## Agent File Locations
All agent definitions are in `agents/`
All steering rules are in `steering/`
Routing rules are in `routing.md`
Orchestrator behavior is in `agents/orchestrator.md`

## Multi-Tool Compatibility
This repository works with: **GitHub Copilot, Cursor, Windsurf, Claude, Cline, Kiro, Kilo**.
All providers share the same agent definitions, steering rules, and skills.