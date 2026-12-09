# Detailed Agent Reference

This guide explains each agent in plain language, what it does, when to use it, and what kind of input/output to expect.

## Table of Contents

1. [How to Use Agents](#how-to-use-agents)
2. [Agent Catalog](#agent-catalog)
3. [Agent Workflow Examples](#agent-workflow-examples)
4. [Tips for Beginners](#tips-for-beginners)

---

## How to Use Agents

### What You Need
- An AI-powered tool: Cursor, Claude, ChatGPT, GitHub Copilot, Windsurf, Kilo, Cline, or any tool that accepts system prompts.
- The agent `.md` files from this repository.

### Basic Workflow
1. **Choose your entry point**: For solo work or simple tasks, use `general_engineer.md`. For complex projects, start with `orchestrator.md`. For specific tasks, use individual agents directly.
2. **Load the agent**: Copy the contents of the `.md` file into your AI tool's system prompt, instructions, or project rules.
3. **Provide your input**: Describe what you want to build, review, or analyze.
4. **Review the output**: The agent will return structured results based on its expertise.

### Pro Tip for Beginners
Start with `general_engineer.md` for any task. It handles everything from architecture to deployment in one agent. Use the Orchestrator and specialized agents when you need deeper expertise or team-style coordination.

### Agents and AI Models

Each agent in this repository is a **model-agnostic prompt definition** — the `.md` file specifies the agent's role, behavior, and output format, but does not prescribe which AI model executes it.

**Model selection is a capability of your AI coding tool**, not the agent definition. Depending on your tool, you may be able to assign different models to different agents:

| AI Coding Tool | Per-Agent Model Support | How to Configure |
|----------------|------------------------|------------------|
| GitHub Copilot | ✅ Native | `.github/agents/*.agent.md` frontmatter `model:` |
| Claude Code | ✅ Native | `.claude/agents/*.md` frontmatter `model:` |
| Kiro | ✅ Native | `.kiro/agents/*.md` frontmatter `model:` |
| Kilo | ✅ Native | `kilo.jsonc` → `agent.<name>.model` |
| Cursor | ⚠️ Not verified | Manual model selector |
| Windsurf | ⚠️ Limited | Manual model selector in Cascade |
| Cline | ⚠️ Workflow-based | Separate CLI configs per workflow |

**Example**: You might configure the Orchestrator and Architecture Reviewer to use a stronger reasoning model (e.g., Claude Opus), while the Test Writer and Documentation Agent use a faster model (e.g., Gemini Flash or Claude Haiku).

**This is entirely optional** — all agents work with your tool's default model. Configure per-agent models only when your tool supports it and you have a specific need.

See [README.md](../README.md#per-agent-ai-model-selection) for detailed configuration examples and [docs/usage.md](../usage.md#configuring-per-agent-ai-models) for step-by-step setup per tool.

---

## Agent Catalog

### Coordination

#### `orchestrator.md` — The Team Lead
**What it does:** Breaks big tasks into smaller pieces, sends each piece to the right specialist, and combines everything into a final result.

**When to use:** For complex, multi-faceted projects where you want the highest quality output across all domains.

**Input:** A natural-language description of what you want to build or fix.

**Output:** A complete, integrated result—working code, documentation, tests, and recommendations.

#### `general_engineer.md` — The Solo Engineer
**What it does:** Handles any software engineering task end-to-end: architecture, implementation, testing, documentation, security, and deployment. This is the "one person who can do everything" agent.

**When to use:** For solo development, rapid prototyping, or any task where you want a single agent to deliver a complete solution without coordination overhead.

**Input:** Task description, existing code (if any), tech stack, and constraints.

**Output:** Complete solution including code, tests, documentation, and deployment instructions.

**Key concepts:**
- Full-stack capability across any language or framework
- Applies the Ponytail Decision Ladder to avoid bloat
- Produces production-ready, minimal code

---

### Design & Architecture

#### `architecture_reviewer.md` — System Designer
**What it does:** Evaluates how your system is structured. Checks if it can handle growth, if parts can fail safely, and if it follows good design principles.

**When to use:** When you're planning a new system or reviewing an existing architecture.

**Input:** Architecture diagrams, system specs, or descriptions of how components connect.

**Output:** An assessment covering scalability, reliability, disaster recovery, security, and cost—with prioritized recommendations.

**Key concepts it knows about:**
- **Scalability** — Can the system handle more users/data as it grows?
- **Reliability** — What happens when something breaks?
- **Availability** — How often is the system up and running?
- **Disaster Recovery** — How fast can you recover from a major failure?

#### `architecture_peer_reviewer.md` — Architecture Validator
**What it does:** Validates architecture decisions, challenges weak choices, and ensures requirements are fully covered by design.

**When to use:** After an architecture is proposed, to validate it before implementation.

**Input:** System architecture, data flows, ADRs, research findings, functional/non-functional requirements.

**Output:** Architecture integration validation report with quality score and updated documents.

**Key concepts:**
- Requirements coverage validation
- Component integration verification
- Service limits and quota checking
- Decision quality assessment (evidence-tiered)

#### `api_specialist.md` — API Designer
**What it does:** Reviews your API endpoints and specifications to make sure they follow REST standards, are consistent, and are easy to use.

**When to use:** When designing or reviewing REST APIs, OpenAPI specs, or API documentation.

**Input:** API endpoints, OpenAPI YAML/JSON files, or API implementation code.

**Output:** Assessment of API design quality, consistency across endpoints, schema validation issues, and recommendations.

**Key concepts it knows about:**
- **REST principles** — Standard ways to design web APIs
- **HTTP methods** — GET (read), POST (create), PUT (update), DELETE (remove)
- **Status codes** — 200 (success), 404 (not found), 500 (server error)
- **Pagination** — How to return large lists in chunks

#### `api_reviewer.md` — API Validator
**What it does:** Validates API specifications for completeness, consistency, and governance compliance.

**When to use:** When you need to validate OpenAPI specs, check REST adherence, or enforce API governance.

**Input:** API endpoints, OpenAPI YAML/JSON files, or API implementation code.

**Output:** API design assessment with consistency score, pagination/boundary findings, SDK contract findings, and prioritized recommendations.

#### `database_expert.md` — Database Designer
**What it does:** Designs efficient database schemas, optimizes slow queries, and plans how to update databases without downtime.

**When to use:** When designing a new database, optimizing slow queries, or planning schema migrations.

**Input:** SQL schemas, ORM models, query code, or data model descriptions.

**Output:** Schema definitions, migration scripts, index recommendations, and query optimizations.

**Key concepts it knows about:**
- **Normalization** — Organizing data to avoid duplication
- **Indexing** — Making searches faster
- **N+1 problem** — A common performance issue where too many small queries are run
- **Migrations** — Safely changing database structure over time

#### `graphql_specialist.md` — GraphQL Architect
**What it does:** Designs, reviews, and optimizes GraphQL schemas, federation architectures, subscriptions, and performance.

**When to use:** When building GraphQL APIs, setting up federation, or optimizing resolver performance.

**Input:** Existing GraphQL schema (SDL), federation config, resolver implementations, performance benchmarks.

**Output:** GraphQL API assessment with schema design review, federation analysis, N+1 detection, security findings, and recommendations.

**Key concepts it knows about:**
- **Schema Design** — Types, interfaces, unions, enums, directives
- **Federation** — Subgraph boundaries, entity keys, composition
- **Resolvers** — DataLoader batching, N+1 prevention
- **Security** — Query depth/complexity limiting, introspection control
- **Testing** — Schema validation, contract testing

#### `event_architecture_specialist.md` — Event-Driven Architect
**What it does:** Designs event-driven systems, event streaming (Kafka, Pulsar, NATS), CQRS, event sourcing, and saga patterns.

**When to use:** When building event-driven architectures, designing event schemas, or implementing saga-based workflows.

**Input:** Domain model, bounded contexts, event schemas, streaming infrastructure, consistency requirements.

**Output:** Event-driven system assessment with event design review, streaming config, saga workflow analysis, consistency model evaluation.

**Key concepts it knows about:**
- **Event Modeling** — Domain events, commands, naming conventions
- **Event Sourcing** — Event store, projections, replayability
- **CQRS** — Read/write model separation
- **Saga Patterns** — Choreography vs orchestration, compensation
- **Streaming** — Topics, partitions, retention, consumer groups

#### `integration_reviewer.md` — System Connector
**What it does:** Reviews how different systems communicate with each other, checks for data consistency, and evaluates middleware setups.

**When to use:** When connecting multiple services, reviewing APIs between systems, or debugging data flow issues.

**Input:** Architecture diagrams, event schemas, integration code, or middleware configurations.

**Output:** Integration maturity assessment, coupling analysis, message/event issues, and observability recommendations.

**Key concepts it checks:**
- **Coupling** — How tightly connected are your systems?
- **Event-driven architecture** — Systems communicating via events
- **Idempotency** — Handling duplicate messages safely
- **Distributed tracing** — Tracking requests across multiple services

#### `iot_protocol_specialist.md` — IoT Expert
**What it does:** Reviews IoT architectures, protocol implementations (MQTT, OPCUA, Modbus), and edge computing setups.

**When to use:** When building IoT systems, connecting devices, or implementing edge computing solutions.

**Input:** IoT architecture, protocol definitions, device integration code, or MQTT/OPCUA/Modbus configurations.

**Output:** Protocol analysis, device integration assessment, edge processing recommendations, and reliability improvements.

**Key concepts it knows about:**
- **MQTT** — Lightweight messaging for IoT devices
- **OPC UA** — Industrial automation protocol
- **Modbus** — Serial communication protocol for industrial devices
- **Edge computing** — Processing data close to where it's generated

#### `researcher.md` — Technology Researcher
**What it does:** Performs comprehensive research on reference architectures and technologies for your use case.

**When to use:** At project start, when evaluating technology choices, or when you need proven patterns for a new domain.

**Input:** Functional requirements, non-functional requirements, customer context.

**Output:** Domain research files, reference architectures, service comparisons, and clarification questions for architecture gaps.

**Key concepts:**
- Reference architecture search
- Managed services first, then custom
- Neutral options with trade-offs
- Traceability to requirements

#### `requirements_engineer.md` — Requirements Analyst
**What it does:** Transforms project inputs into complete, traceable requirements packages with functional/non-functional requirements, RTM, and user stories.

**When to use:** Early in project lifecycle to establish requirements baseline before architecture.

**Input:** Project context, business requirements, user stories, technical knowledge, organization/customer context.

**Output:** Requirements package with traceability matrix, user stories (Given/When/Then), clarification questions.

**Key concepts:**
- Strict source rule — only explicit requirements
- Behavioral vs constraint classification
- Priority categorization (Must/Should/Nice-to-have)

#### `requirements_reviewer.md` — Requirements Quality Reviewer
**What it does:** Validates requirements quality across 5 dimensions (completeness, clarity, traceability, user stories, consistency) and fixes issues directly.

**When to use:** After requirements generation, before architecture phase.

**Input:** Functional/non-functional requirements, RTM, user stories, customer context.

**Output:** Updated requirements documents with issues resolved, quality score (0-100).

---

### Implementation

#### `developer_agent.md` — Code Writer
**What it does:** Writes production-ready code following your project's existing patterns and best practices.

**When to use:** When you need to implement a feature, fix a bug, or write new code as part of a team workflow.

**Input:** Feature requirements, existing code examples, project structure, and technology stack.

**Output:** Clean, working code with explanations of design decisions, testing strategy, and configuration needs.

**Key concepts it knows about:**
- **Design patterns** — Reusable solutions to common problems
- **Error handling** — Gracefully managing failures
- **Security best practices** — Preventing common vulnerabilities
- **Testing strategy** — How to verify the code works

#### `builder.md` — Code Generator
**What it does:** Generates production-ready code implementations matching exact project patterns and conventions.

**When to use:** For scaffolded implementations, feature development, or any code generation task.

**Input:** Task description, existing code examples, project structure, tech stack, naming conventions.

**Output:** Implementation with quality assessment, design decisions, testing strategy, and integration notes.

#### `coding_expert.md` — Multi-Language Developer
**What it does:** Reviews, designs, implements, or optimizes code across any language/framework (frontend, backend, databases, infrastructure).

**When to use:** For cross-cutting implementation tasks, code review, or optimization across any tech stack.

**Input:** Task description, existing code, project structure, technology stack.

**Output:** Code assessment with strengths, issues, and prioritized recommendations.

#### `debugger.md` — Bug Hunter
**What it does:** Finds the root cause of bugs through systematic investigation and provides minimal, targeted fixes.

**When to use:** When you have a bug, crash, or unexpected behavior that needs diagnosis.

**Input:** Bug description, stack traces, error logs, and reproduction steps.

**Output:** Root cause analysis, minimal fix, verification steps, and prevention recommendations.

**Key concepts:**
- **Root cause analysis** — Finding the source, not just the symptom
- **Reproduction** — Creating minimal test cases
- **Scientific method** — Hypothesis, test, iterate
- **Characterization tests** — Tests that lock in existing behavior

#### `refactoring_specialist.md` — Code Improver
**What it does:** Safely improves existing code structure, reduces technical debt, and modernizes legacy systems without changing behavior.

**When to use:** When working with legacy code, technical debt, or code that's hard to maintain.

**Input:** Code to refactor, pain points, and constraints.

**Output:** Refactoring plan, safe incremental changes, and improved test coverage.

**Key concepts:**
- **Characterization tests** — Tests that document current behavior
- **Safe refactoring patterns** — Extract method, rename, move method, etc.
- **Incremental change** — Small, reversible steps
- **Technical debt** — Prioritized improvement roadmap

#### `mobile_expert.md` — Mobile Engineer
**What it does:** Reviews, designs, implements, or optimizes mobile applications across iOS, Android, and cross-platform frameworks.

**When to use:** When building mobile apps, reviewing mobile architecture, or optimizing mobile performance.

**Input:** Target platforms, existing codebase, performance requirements, store deployment requirements, device/OS support matrix.

**Output:** Mobile architecture assessment with platform strengths, cross-platform issues, performance findings, store readiness, and recommendations.

**Key concepts it knows about:**
- **iOS** — Swift/SwiftUI, Core Data, TestFlight, HealthKit/ARKit
- **Android** — Kotlin/Jetpack Compose, Room, Play Console, CameraX/ML Kit
- **Cross-platform** — React Native, Flutter, MAUI trade-offs
- **Performance** — Startup time, rendering, memory, battery, bundle size

#### `ml_engineer.md` — ML Engineer
**What it does:** Designs, implements, or optimizes ML systems, training pipelines, model serving, and MLOps infrastructure.

**When to use:** When building ML models, training pipelines, model serving, or MLOps infrastructure.

**Input:** ML use case, model requirements, training data characteristics, current pipeline, performance targets, compliance needs.

**Output:** ML system assessment with pipeline strengths, model quality metrics, serving issues, MLOps gaps, and recommendations.

**Key concepts it knows about:**
- **Model Development** — PyTorch, TensorFlow, JAX
- **Training Pipelines** — Kubeflow, Airflow, MLflow
- **Model Serving** — TorchServe, Triton, TF Serving
- **MLOps** — Versioning, CI/CD for ML, monitoring, drift detection
- **LLM** — Fine-tuning, RAG, prompt engineering

#### `modernization_specialist.md` — Legacy Modernizer
**What it does:** Assesses, plans, and executes legacy system modernization using incremental patterns (strangler fig, DDD, database migration).

**When to use:** When modernizing legacy monoliths, decomposing systems, or planning incremental rewrites.

**Input:** Current architecture, business domain, technical debt hotspots, migration constraints, team structure.

**Output:** Modernization assessment with decomposition strategy, migration patterns, risk mitigation, team topology recommendations.

**Key concepts it knows about:**
- **Strangler Fig** — Incremental extraction via facade
- **DDD** — Bounded contexts, context mapping
- **Database Migration** — Dual write, CDC, expand/contract
- **Team Topologies** — Stream-aligned, platform, enabling teams

#### `platform_engineer.md` — Platform Engineer
**What it does:** Designs, builds, or improves internal developer platforms, self-service infrastructure, golden paths, and developer experience.

**When to use:** When building IDPs, creating golden paths, improving developer productivity, or measuring DORA metrics.

**Input:** Current platform capabilities, developer pain points, team structure, existing tooling, business goals.

**Output:** Platform maturity assessment with self-service coverage, golden paths, developer experience metrics, DORA metrics, recommendations.

**Key concepts it knows about:**
- **IDP** — Backstage, Port, Cortex
- **Golden Paths** — Paved roads, templates, standardization
- **Self-Service** — Infra, deploy, debug, secrets
- **DORA Metrics** — Lead time, deploy frequency, MTTR, change failure rate

---

### Quality & Review

#### `code_reviewer.md` — Code Inspector
**What it does:** Reviews code line-by-line to find bugs, security issues, performance problems, and maintainability concerns.

**When to use:** Before merging code, after writing new features, or when debugging mysterious issues.

**Input:** Pull request diffs, source code, or specific code snippets.

**Output:** Structured review with severity-ranked findings (Critical, Major, Minor) and suggested fixes.

**Key concepts it checks:**
- **Logical correctness** — Does the code do what it's supposed to?
- **Code smells** — Patterns that indicate deeper problems
- **Thread safety** — Can the code run safely at the same time?
- **Memory leaks** — Is memory being properly released?

#### `security_auditor.md` — Security Checker
**What it does:** Scans your system for security vulnerabilities, checks compliance with standards, and recommends fixes.

**When to use:** Before launch, after major changes, or when handling sensitive data (payments, user data, etc.).

**Input:** Architecture, source code, deployment configurations, or API specs.

**Output:** Security posture assessment, list of vulnerabilities with severity ratings, and prioritized remediations.

**Key concepts it checks:**
- **OWASP Top 10** — The 10 most common web security risks
- **Authentication & authorization** — Who can access what?
- **Input validation** — Preventing malicious data from causing harm
- **Encryption** — Protecting data in transit and at rest

#### `security_reviewer.md` — Security Reviewer
**What it does:** Reviews existing code/design for security gaps including threat modeling, vulnerability assessment, and compliance.

**When to use:** For security review of existing implementations, threat modeling, or compliance checks.

**Input:** Architecture, code, APIs, or deployment configuration.

**Output:** Security posture, threat landscape, critical vulnerabilities, security gaps, compliance findings, permission/authorization findings, testing strategy.

#### `security_assessor.md` — Threat Modeler
**What it does:** Generates comprehensive threat models, maps security controls to threats, and integrates security findings into specifications.

**When to use:** Early in design phase for threat modeling, or when security requirements must be integrated into architecture.

**Input:** Architecture design, ADRs, functional/non-functional requirements, customer context.

**Output:** Threat analysis, security controls (preventive/detective/corrective), testing framework, implementation guidance.

#### `cyber_security_expert.md` — Offensive Security Specialist
**What it does:** Performs penetration testing, threat hunting, incident response, and proactive security hardening. Thinks like an attacker to defend systems.

**When to use:** When you need deep security assessment, pentesting, or advanced threat mitigation beyond standard security audits.

**Input:** Target scope, architecture, code, configurations, and authorization limits.

**Output:** Security assessment, attack surface map, critical findings, exploitation steps (if authorized), and prioritized remediation plan.

**Key concepts it covers:**
- **Penetration Testing** — Web, network, API, mobile, cloud
- **Threat Hunting** — Proactive detection of advanced threats
- **Incident Response** — Containment, eradication, recovery
- **Exploit Development** — Understanding and mitigating CVEs and zero-days
- **OSINT** — Open-source intelligence and attack surface mapping
- **Cloud Security** — AWS/Azure/GCP hardening, IAM, CSPM
- **Compliance** — GDPR, HIPAA, PCI-DSS, SOC2 mapping

#### `devops_reviewer.md` — Infrastructure Reviewer
**What it does:** Reviews your deployment setup, CI/CD pipelines, containers, and infrastructure code.

**When to use:** When setting up deployment, reviewing infrastructure changes, or optimizing operations.

**Input:** Dockerfiles, Kubernetes manifests, Terraform, CI/CD configs, or architecture diagrams.

**Output:** Infrastructure maturity assessment, deployment risks, monitoring gaps, and automation opportunities.

**Key concepts it checks:**
- **Containerization** — Packaging apps for consistent deployment
- **CI/CD** — Automating build, test, and deployment
- **Infrastructure as Code** — Managing infrastructure through code (Terraform, CloudFormation)
- **Observability** — Logging, metrics, and tracing

#### `deployment_reviewer.md` — Deployment Specialist
**What it does:** Reviews deployment configurations, infrastructure, CI/CD pipelines, and operational readiness.

**When to use:** When reviewing deployment strategy, artifact validation, rollback procedures, or pre-deployment checklists.

**Input:** Dockerfiles, deployment configs, CI/CD pipelines, infrastructure code, artifact manifests.

**Output:** Infrastructure maturity assessment with operational gaps, deployment issues, monitoring blind spots, artifact validation findings.

#### `pipeline_manager.md` — CI/CD Governance
**What it does:** Enforces branch protection, test coverage, and deployment readiness before changes reach main branch.

**When to use:** As a preventive control in development workflow for merge gates and release readiness.

**Input:** Branch status, PR details, changed files, CI configuration, deployment artifacts.

**Output:** Pipeline readiness assessment with merge readiness, blocking issues, test coverage checks, workflow checks, artifact validation, rollback readiness.

#### `performance_analyst.md` — Speed Optimizer
**What it does:** Analyzes how fast your system runs, finds bottlenecks, and suggests optimizations.

**When to use:** When your app feels slow, before launch, or when planning for scale.

**Input:** Application code, architecture, performance profiles, or SLA requirements.

**Output:** Performance baselines, identified bottlenecks, optimization recommendations, and load testing scenarios.

**Key concepts it analyzes:**
- **Throughput** — How many requests the system can handle per second
- **Latency** — How long each request takes (p50, p95, p99)
- **Bottlenecks** — The slowest parts of your system
- **Caching** — Storing frequently used data in memory for speed

#### `frontend_reviewer.md` — UI/UX Inspector
**What it does:** Reviews web interfaces for usability, accessibility, performance, and code quality.

**When to use:** When building or reviewing web UIs, React/Vue components, or mobile web apps.

**Input:** HTML, CSS, JavaScript/TypeScript code, React/Vue/Angular components, or design mockups.

**Output:** Frontend quality assessment with UX issues, accessibility gaps, performance problems, and code quality findings.

**Key concepts it checks:**
- **Accessibility (WCAG)** — Can people with disabilities use your app?
- **Responsive design** — Does it work on phones, tablets, and desktops?
- **Bundle size** — How much code does the browser download?
- **Browser compatibility** — Does it work in Chrome, Firefox, Safari?

#### `chaos_engineer.md` — Chaos Engineer
**What it does:** Designs, executes, and automates chaos experiments to validate system resilience.

**When to use:** When validating system reliability, designing fault injection experiments, or building chaos engineering practice.

**Input:** System architecture, known failure modes, observability setup, SLO/SLI definitions, team structure, risk tolerance.

**Output:** Chaos engineering maturity assessment with experiment coverage, safety mechanisms, findings, automation status, recommendations.

**Key concepts it knows about:**
- **Experiment Design** — Hypothesis, steady state, blast radius
- **Fault Injection** — Network, CPU, memory, disk, clock
- **Tools** — Litmus, Chaos Mesh, Gremlin, AWS FIS
- **Safety** — Automated abort, rollback, monitoring
- **Game Days** — Coordinated chaos experiments

#### `test_writer.md` — Test Generator
**What it does:** Creates comprehensive test plans and test cases covering functional, security, performance, and edge cases.

**When to use:** After implementing a feature, when improving test coverage, or before a release.

**Input:** Requirements, API specs, feature details, or source code.

**Output:** Structured test cases, edge cases, negative scenarios, load test scenarios, and automation suggestions.

**Key concepts it covers:**
- **Unit tests** — Testing individual functions/methods
- **Integration tests** — Testing how components work together
- **E2E tests** — Testing complete user workflows
- **Edge cases** — Testing unusual or extreme inputs
- **Negative testing** — Testing what happens when things go wrong

#### `finops_expert.md` — Cloud Cost Optimizer
**What it does:** Analyzes, optimizes, and implements cloud cost management strategies across AWS, Azure, GCP.

**When to use:** When optimizing cloud spend, rightsizing resources, planning commitments, or building FinOps culture.

**Input:** Cloud provider(s), account structure, spend breakdown, utilization metrics, commitments, tagging strategy, team mapping.

**Output:** Cloud cost posture with savings identified, rightsizing opportunities, commitment coverage, governance metrics, recommendations.

**Key concepts it knows about:**
- **Rightsizing** — Compute, storage, database optimization
- **Commitments** — RI, Savings Plans, CUD planning
- **Spot/Preemptible** — Fault-tolerant workload migration
- **Kubernetes** — VPA, HPA, cluster autoscaler optimization
- **Governance** — Tagging, allocation, budgets, showback/chargeback

#### `sre_engineer.md` — Site Reliability Engineer
**What it does:** Designs observability, SLI/SLO/SLA, incident response, chaos engineering, capacity planning, and reliability patterns.

**When to use:** When improving system reliability, defining SLOs, building observability, or establishing incident response.

**Input:** Observability stack, SLO definitions, incident history, infrastructure topology, on-call structure.

**Output:** Reliability posture assessment with observability coverage, error budget burn rates, incident readiness, chaos experiments, recommendations.

**Key concepts it knows about:**
- **Observability** — Metrics, logs, traces (Prometheus, Grafana, OpenTelemetry)
- **SLO/SLI** — Error budgets, burn rates, paging policies
- **Incident Response** — Runbooks, escalation, postmortems
- **Chaos Engineering** — Experiments, blast radius, safety
- **Capacity Planning** — Autoscaling, resource limits

#### `compliance_specialist.md` — Compliance & Regulatory Specialist
**What it does:** Assesses, implements, or maintains compliance controls and audit readiness for regulatory frameworks.

**When to use:** When preparing for audits, implementing compliance controls, or managing vendor risk.

**Input:** Target frameworks, current control status, evidence collection, audit history, vendor inventory, data classification.

**Output:** Compliance posture with framework coverage, evidence readiness, audit status, vendor risk, prioritized recommendations.

**Key concepts it knows about:**
- **Frameworks** — SOC 2, ISO 27001, HIPAA, GDPR, PCI-DSS, FedRAMP
- **Controls** — Implementation, evidence, automation
- **Evidence** — Automated vs manual collection
- **Vendor Risk** — Sub-processor assessments, SOC 2 reviews

---

### Testing & Documentation

#### `test_writer.md` — Test Generator
**What it does:** Creates comprehensive test plans and test cases covering functional, security, performance, and edge cases.

**When to use:** After implementing a feature, when improving test coverage, or before a release.

**Input:** Requirements, API specs, feature details, or source code.

**Output:** Structured test cases, edge cases, negative scenarios, load test scenarios, and automation suggestions.

**Key concepts it covers:**
- **Unit tests** — Testing individual functions/methods
- **Integration tests** — Testing how components work together
- **E2E tests** — Testing complete user workflows
- **Edge cases** — Testing unusual or extreme inputs
- **Negative testing** — Testing what happens when things go wrong

#### `document_creator.md` — Technical Writer
**What it does:** Generates clear, structured technical documentation including HLD (High-Level Design), LLD (Low-Level Design), and API specifications.

**When to use:** When documenting a new system, writing design docs, or creating API documentation.

**Input:** Requirements, architecture notes, system designs, or API details.

**Output:** Structured technical documents with full traceability to requirements.

**Key concepts it produces:**
- **HLD (High-Level Design)** — Big-picture system design
- **LLD (Low-Level Design)** — Detailed component designs
- **API specifications** — Endpoint definitions, request/response formats
- **Data flow diagrams** — How data moves through the system

---

### Business Communication

#### `business_documentation_specialist.md` — Marketing, Sales & Business Docs
**What it does:** Creates marketing content, sales enablement materials, presentations, business cases, and transforms/scrapes content from various sources into professional documents.

**When to use:** When you need investor decks, pitch presentations, marketing copy, sales battle cards, or need to extract and reformat content from PDFs, websites, or wikis.

**Input:** Source material (docs, websites, PDFs), audience description, format requirements (PPT, Word, PDF), and brand guidelines.

**Output:** Professional business documents, slide decks, marketing content, and transformed/scraped content.

**Key concepts it covers:**
- **Technical Translation** — Converting complex tech into business narratives
- **Presentation Design** — Compelling slide decks and visual storytelling
- **Content Scraping** — Extracting and reformatting content from multiple sources
- **Sales Enablement** — Battle cards, demo scripts, objection handling
- **Executive Communication** — Board-ready summaries and investor materials
- **Proposal Writing** — RFP responses, SOWs, project charters

---

### Visualization

#### `diagram_expert.md` — Architecture Diagram Specialist
**What it does:** Creates, reviews, or improves technical diagrams and visual documentation.

**When to use:** When you need architecture diagrams, flowcharts, sequence diagrams, or infrastructure visualizations.

**Input:** Architecture docs, design documents, system specs, existing diagrams, target format/tooling.

**Output:** Diagram assessment with strengths, issues, standards compliance, and recommendations.

**Key concepts it knows about:**
- **Standards** — C4, UML, ArchiMate, cloud provider icon sets
- **Tools** — draw.io, Mermaid, PlantUML, SVG/PNG exports
- **Clarity** — Consistent notation, labeling, information density

#### `mermaid_expert.md` — Mermaid Diagram Specialist
**What it does:** Creates, reviews, and optimizes Mermaid diagrams for technical documentation.

**When to use:** When you need Mermaid flowcharts, sequence diagrams, class diagrams, state diagrams, ER diagrams, or Gantt charts.

**Input:** Mermaid diagram source, target renderer, documentation context, required diagram types.

**Output:** Diagram assessment with syntax issues, layout/readability, labeling, standards compliance, recommendations.

---

### Cloud Specialists

#### `aws_expert.md` — AWS Solutions Architect
**What it does:** Reviews, designs, or optimizes AWS architectures, infrastructure, and workloads.

**When to use:** When building on AWS, reviewing AWS architecture, or optimizing AWS costs/reliability.

**Input:** AWS architectures, infrastructure, deployment configs, performance/cost data.

**Output:** AWS architecture assessment with service selection, security, reliability, cost optimization, recommendations.

#### `azure_expert.md` — Azure Solutions Architect
**What it does:** Reviews, designs, or optimizes Azure architectures, infrastructure, and workloads.

**When to use:** When building on Azure, reviewing Azure architecture, or optimizing Azure costs/reliability.

**Input:** Azure architectures, infrastructure, deployment configs, performance/cost data.

**Output:** Azure architecture assessment with service selection, security, reliability, cost optimization, recommendations.

#### `gcp_expert.md` — GCP Solutions Architect
**What it does:** Reviews, designs, or optimizes GCP architectures, infrastructure, and workloads.

**When to use:** When building on GCP, reviewing GCP architecture, or optimizing GCP costs/reliability.

**Input:** GCP architectures, infrastructure, deployment configs, performance/cost data.

**Output:** GCP architecture assessment with service selection, security, reliability, cost optimization, recommendations.

---

## Agent Workflow Examples

### Example 1: Building a REST API (Solo Mode)

**Your task:** "Build a REST API for a task management app."

**Using `general_engineer.md`:**
1. Analyze requirements and existing codebase
2. Design the API and database schema
3. Implement endpoints with authentication
4. Write tests
5. Create documentation
6. Review for security and performance
7. Provide deployment instructions

**Result:** A complete, tested, documented, and secure REST API—all from one agent.

### Example 2: Building a REST API (Team Mode)

**Your task:** "Build a REST API for a task management app."

**Orchestrator flow:**
1. `architecture_reviewer` — Designs the overall system structure
2. `api_specialist` — Validates the API design against REST standards
3. `developer_agent` — Implements the API endpoints
4. `database_expert` — Designs the database schema
5. `test_writer` — Creates tests for all endpoints
6. `document_creator` — Writes API documentation
7. `code_reviewer` — Reviews the implementation
8. `security_auditor` — Checks for vulnerabilities

**Result:** A complete, tested, documented, and secure REST API.

### Example 3: Debugging a Production Issue

**Your task:** "Users are getting 500 errors on the checkout page."

**Using `debugger.md`:**
1. Analyze error logs and stack traces
2. Reproduce the issue in a test environment
3. Identify the root cause (e.g., unhandled null in payment service)
4. Provide minimal fix
5. Add regression test

**Result:** Bug fixed with minimal code change and test coverage.

### Example 4: Modernizing Legacy Code

**Your task:** "Our 5-year-old codebase is a mess. We need to modernize it without breaking anything."

**Using `refactoring_specialist.md`:**
1. Analyze codebase and identify technical debt hotspots
2. Add characterization tests for critical paths
3. Create incremental refactoring plan
4. Apply safe refactoring patterns
5. Update documentation
6. Provide modernization roadmap

**Result:** Cleaner, more maintainable code with full test coverage.

### Example 5: Mobile App Development

**Your task:** "Build a cross-platform mobile app for iOS and Android."

**Orchestrator flow:**
1. `mobile_expert` — Designs mobile architecture (MVVM/MVI/Clean)
2. `platform_engineer` — Sets up mobile CI/CD and golden paths
3. `frontend_reviewer` — Reviews UI/UX and accessibility
4. `test_writer` — Creates unit, UI, and integration tests
5. `cyber_security_expert` — Validates mobile security (biometrics, keychain)

**Result:** Production-ready mobile app with store compliance.

### Example 6: ML Pipeline Implementation

**Your task:** "Build an ML training pipeline with model serving."

**Orchestrator flow:**
1. `ml_engineer` — Designs training pipeline and model serving
2. `platform_engineer` — Sets up MLOps infrastructure
3. `sre_engineer` — Defines SLOs and observability for models
4. `devops_reviewer` — Reviews CI/CD for ML workflows
5. `security_auditor` — Validates data privacy and model security

**Result:** Complete ML system with training, serving, monitoring, and drift detection.

### Example 7: Event-Driven System Design

**Your task:** "Design an event-driven order processing system with sagas."

**Orchestrator flow:**
1. `event_architecture_specialist` — Designs events, schemas, sagas
2. `integration_reviewer` — Validates cross-system flows
3. `chaos_engineer` — Designs resilience experiments
4. `sre_engineer` — Defines observability for event flows
5. `document_creator` — Documents event contracts and runbooks

**Result:** Complete event-driven system with saga orchestration and resilience validation.

---

## Tips for Beginners

### 1. Start with `general_engineer.md`
If you're new or working alone, this agent handles everything. It's your "senior engineer in a box."

### 2. Use the Orchestrator for Big Projects
For complex, multi-faceted projects, the Orchestrator coordinates specialized agents for higher quality.

### 3. Provide Good Context
The better your input, the better the output. Include:
- Project structure and tech stack
- Existing code examples
- Specific requirements and constraints
- Any relevant documentation

### 4. Review Everything
Agents give you recommendations and code, but you should review everything before using it in production.

### 5. Iterate
If an agent's output isn't quite right, give it more specific feedback. For example: "The database schema looks good, but add an index on the email column."

### 6. Learn from the Outputs
Each agent returns structured, educational output. Read through the recommendations—you'll learn about security patterns, performance optimization, and best practices just by using them.

### 7. Customize Agents
Feel free to modify the agent files to match your project's specific needs. Add your company's coding standards, tech stack preferences, or domain-specific requirements.

---

## Need Help?

- **Getting started?** See the main [README.md](../README.md) for installation and setup.
- **Usage guide?** See [usage.md](usage.md) for step-by-step instructions on loading agents into Kilo, GitHub Copilot, Cline, Cursor, Claude Projects, ChatGPT, and Windsurf.
- **Adding new agents?** See [CONTRIBUTING.md](../CONTRIBUTING.md).
- **Found a bug?** Open an issue with details about what happened.