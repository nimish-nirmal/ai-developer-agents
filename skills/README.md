# Skills

This directory contains **56 reusable skills** for AI-assisted development. Each skill is a self-contained directory with a SKILL.md file that defines when and how to use it.

## Skill Categories

### Agent-Based Skills (48)
One skill per specialist agent. Each skill loads the corresponding agent definition and applies its expertise.

| Skill | Agent | Description |
|-------|-------|-------------|
| api-design | api_specialist | REST API design, OpenAPI, schema validation |
| api-review | api_reviewer | API design review, consistency, governance |
| architecture-design | architect | System design, HLD/LLD, ADRs |
| architecture-peer-review | architecture_peer_reviewer | Architecture validation, feasibility |
| architecture-review | architecture_reviewer | Architecture review, scalability, reliability |
| aws-development | aws_expert | AWS services, Lambda, DynamoDB, S3 |
| azure-development | azure_expert | Azure services, AKS, Cosmos DB |
| business-documentation | business_documentation_specialist | Marketing, sales, executive summaries |
| chaos-engineer | chaos_engineer | Chaos experiments, fault injection, resilience |
| code-generation | builder | Code generation, feature implementation |
| code-review | code_reviewer | Code quality, bugs, security |
| coding | coding_expert | Multi-language coding, optimization |
| compliance-specialist | compliance_specialist | SOC 2, ISO 27001, HIPAA, GDPR, PCI-DSS |
| cyber-security | cyber_security_expert | Penetration testing, threat hunting |
| database-design | database_expert | Schema design, query optimization |
| debugging | debugger | Bug diagnosis, root cause analysis |
| deployment-review | deployment_reviewer | Deployment, infrastructure review |
| development | developer_agent | Feature implementation, scaffolding |
| devops-review | devops_reviewer | CI/CD, containers, IaC review |
| diagramming | diagram_expert | Architecture diagrams, flowcharts |
| documentation | document_creator | HLD, LLD, API specs, READMEs |
| event-architecture-specialist | event_architecture_specialist | Event-driven, CQRS, saga patterns |
| finops-expert | finops_expert | Cloud cost optimization, FinOps, rightsizing |
| frontend-design | frontend_design | Production-grade HTML mockups/UI design |
| frontend-review | frontend_reviewer | UI/UX, accessibility, frontend quality |
| gcp-development | gcp_expert | GCP services, Cloud Run, BigQuery |
| general-engineering | general_engineer | Multi-domain full-stack engineering |
| github-workflow | github_expert | Git, GitHub, PR governance |
| graphql-specialist | graphql_specialist | GraphQL schema, federation, subscriptions |
| integration-review | integration_reviewer | System integration, messaging |
| iot-protocols | iot_protocol_specialist | MQTT, OPC UA, Modbus, edge |
| mermaid-diagrams | mermaid_expert | Mermaid diagram creation/review |
| ml-engineer | ml_engineer | ML pipelines, MLOps, model serving |
| mobile-expert | mobile_expert | iOS, Android, cross-platform mobile |
| modernization-specialist | modernization_specialist | Legacy modernization, strangler fig |
| performance-analysis | performance_analyst | Bottlenecks, load testing, scalability |
| pipeline-management | pipeline_manager | CI/CD governance, branch protection |
| platform-engineer | platform_engineer | IDP, golden paths, DORA metrics |
| refactoring | refactoring_specialist | Legacy code, technical debt |
| requirements-engineering | requirements_engineer | Requirements generation, RTM |
| requirements-review | requirements_reviewer | Requirements quality review |
| research | researcher | Technology research, reference architectures |
| security-assessment | security_assessor | Threat modeling, security controls |
| security-audit | security_auditor | Security audit, compliance |
| security-review | security_reviewer | Security review, threat modeling |
| spec-driven-agentic | spec_driven_agentic | Agent/skill spec design, multi-agent protocols |
| sre-engineer | sre_engineer | SRE, observability, SLI/SLO, incident response |
| test-generation | test_writer | Test cases, automation |

### Utility Skills (8)

| Skill | Purpose |
|-------|---------|
| agent-browser | Browser automation (navigate, fill forms, click, screenshot) |
| cross-review | Code review with a specified model |
| frontend-design | Production-grade HTML mockups/UI design |
| graphify | Knowledge-graph codebase exploration (query instead of grepping) |
| init | Repo initialization, AGENTS.md generation |
| plan | Task breakdown & implementation planning |
| research | Fast codebase exploration |
| skill-creator | Create/modify/benchmark skills |

## Usage

### Kilo
Skills are loaded on demand when a task matches the skill description. Configure in kilo.jsonc:
```jsonc
"skills": {
  "paths": ["path/to/skills"]
}
```

### GitHub Copilot
Skills are referenced in .github/copilot-instructions.md and loaded as context.

### Direct Usage
Each skill's SKILL.md contains the full definition. Read it and apply its instructions.

## Skill Format

Each skill directory contains a SKILL.md file with:
- **Frontmatter**: name, description, metadata, version
- **Body**: When to use, agent reference, execution steps