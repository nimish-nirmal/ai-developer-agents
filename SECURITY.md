# Security Policy

## Reporting Security Vulnerabilities

We take security seriously. If you discover a security vulnerability in any agent prompt, skill, or associated tooling, please report it responsibly.

**Do not** open a public issue for security vulnerabilities.

Instead, please email us at **nimishnirmallab@gmail.com** with:
- A description of the vulnerability
- Steps to reproduce (if applicable)
- Potential impact
- Suggested remediation (if any)

We will acknowledge receipt within **48 hours** and provide a detailed response within **7 days**.

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |
| 0.2.x   | :white_check_mark: |
| 0.1.x   | :x: (EOL)          |

## Agent & Skill Security Guidelines

When contributing new or updated agents, skills, or steering documents, ensure:

### Prompt Safety
- No secrets, API keys, or credentials are hardcoded in any agent/skill file
- No instructions that could lead to unsafe code generation (e.g., `eval`, shell injection)
- Clear boundaries around system commands and file operations
- Explicit safety guards in agent definitions (input validation, error handling)

### Supply Chain
- All external skill references use pinned versions/content hashes
- No unverified third-party prompts loaded at runtime
- Skills loaded only from configured `skills/` paths

### Agent Behavior
- Agents must follow the **Ponytail Decision Ladder** (prefer stdlib/platform over new code)
- Safety guards are **never simplified away** (input validation, error handling, security controls)
- Output format is structured — no conversational filler that could leak context
- Tool invocations are explicit and validated

## Steering Document Compliance

All agents implicitly inherit these steering rules:
- `secure-coding.md` — Authentication, input validation, encryption, secrets management
- `implementation-pitfalls.md` — 13 critical pitfalls (mutation, rate limits, timezone, etc.)
- `validation.md` — Requirements traceability, evidence-tiered decisions, escalation rules
- `development-principles.md` — YAGNI, minimal changes, no over-engineering

## Dependency & Tooling Security

- Periodically scan agent dependencies and tooling with your organization's vulnerability scanners
- The validation script (`scripts/validate_agents.py`) must pass on all PRs
- CI workflow (`.github/workflows/lint-agents.yml`) enforces agent format validation
- Kilo config (`global-kilo.json`, `kilo.jsonc`) uses least-privilege permissions

## Multi-Tool Considerations

This framework works across 7 AI tools (GitHub Copilot, Cursor, Windsurf, Claude, Cline, Kiro, Kilo).
Security expectations:
- Agent definitions are **tool-agnostic** — no tool-specific secret handling
- MCP (Model Context Protocol) is **not configured in this repo** — users configure at host tool level
- Never assume a specific tool's sandbox/permissions — agents must be defensive

## Security-Related Agents

This repository includes specialized security agents:
- `security_auditor.md` — Threat modeling, vulnerability assessment, compliance
- `security_reviewer.md` — Security review of code/design
- `security_assessor.md` — Threat models, control mapping, testing frameworks
- `cyber_security_expert.md` — Offensive security, pentesting, incident response
- `compliance_specialist.md` — SOC 2, ISO 27001, HIPAA, GDPR, PCI-DSS controls

Use these agents to review your own agent/skill contributions before submitting.

## Disclosure Policy

- We follow **Coordinated Vulnerability Disclosure (CVD)**
- Public disclosure only after fix is available and users have time to update
- Credit given to reporters (unless anonymity requested)
- CVE requested for significant vulnerabilities

## Contact

Security team: **nimishnirmallab@gmail.com**  
GPG key: Available on request  
Response SLA: 48h acknowledgment, 7-day detailed response