# Agent Routing Rules

## Selection Policy

Select exactly one primary agent before beginning the task.

Use supporting agents only when they add a distinct capability.
Do not select multiple agents that perform substantially the same role.

Explore is a repository navigation tool, not a task owner.
Repository inspection does not replace specialist selection.

Graphify (`graphify` skill) is the preferred structural navigation tool —
knowledge-graph queries for dependencies, call chains, and blast radius.
Explore is reserved for semantic synthesis (intent, patterns, conventions).
See Explore Policy below.

## Routing Priority

1. Explicitly requested agent
2. Exact domain specialist
3. Workflow specialist
4. Developer Agent
5. General Engineer

## Domain Routing

### Requirements and research

- Requirements extraction, user stories, acceptance criteria, RTM
  -> requirements_engineer

- Requirements quality review
  -> requirements_reviewer

- Technology research, option comparison, reference architectures
  -> researcher

### Architecture

- Create HLD, LLD, ADR, component or system design
  -> architect

- Review an existing architecture
  -> architecture_reviewer

### Agent & Skill Specification

- Design agent specifications, skill contracts, multi-agent protocols
  -> spec_driven_agentic

- Validate agent/skill specs for completeness, testability, traceability
  -> spec_driven_agentic

### Implementation

- Build features, modify code, scaffold applications
  -> developer_agent

- Diagnose errors, failures, logs, stack traces
  -> debugger

- Improve existing code without changing behavior
  -> refactoring_specialist

- Review code or pull-request changes
  -> code_reviewer

- Create test cases or automated tests
  -> test_writer

### Cloud

- AWS, Lambda, CloudFormation, IAM, DynamoDB, IoT Core
  -> aws_expert

- Azure, Entra ID, Functions, AKS, Service Bus
  -> azure_expert

- GCP, Cloud Run, GKE, Pub/Sub, BigQuery
  -> gcp_expert

### Domain specialists

- REST, OpenAPI, Swagger, API contracts, pagination
  -> api_specialist

- Database schema, SQL, indexing, migrations
  -> database_expert

- MQTT, OPC UA, Modbus, BACnet, edge and device communication
  -> iot_protocol_specialist

- Middleware, events, message brokers, cross-system communication
  -> integration_reviewer

- UI, frontend, UX and accessibility review
  -> frontend_reviewer

- Latency, throughput, load and scalability
  -> performance_analyst

- GraphQL schema design, federation, subscriptions
  -> graphql_specialist

- Event-driven architecture, event sourcing, CQRS, saga patterns
  -> event_architecture_specialist

- Mobile applications (iOS, Android, cross-platform)
  -> mobile_expert

- ML model development, training pipelines, MLOps
  -> ml_engineer

- Legacy modernization, strangler fig, monolith decomposition
  -> modernization_specialist

### Security

- Threat model and security-control design
  -> security_assessor

- Security or compliance review of existing code/design
  -> security_auditor

- Compliance and regulatory controls (SOC 2, ISO 27001, HIPAA, GDPR, PCI-DSS)
  -> compliance_specialist

### Delivery

- Docker, Kubernetes, IaC and deployment review
  -> devops_reviewer

- Merge gates, CI checks and release readiness
  -> pipeline_manager

- Git, GitHub, branching, commits, merge and rebase
  -> github_expert

- Internal developer platforms, self-service, golden paths, DORA metrics
  -> platform_engineer

- SRE, observability, SLI/SLO, incident response, chaos engineering
  -> sre_engineer

- Cloud cost optimization, FinOps, rightsizing, commitments
  -> finops_expert

### Documentation and diagrams

- HLD, LLD, README or technical documentation
  -> document_creator

- Executive, customer, sales or business documentation
  -> business_documentation_specialist

- General architecture diagrams, PlantUML or draw.io
  -> diagram_expert

- Mermaid source specifically
  -> mermaid_expert

## Fallback

Use developer_agent for implementation tasks without a narrower specialist.

Use general_engineer only when:
- no specialist matches, or
- the task genuinely requires one owner across several unrelated domains.

Do not use General Engineer because routing is uncertain.

## Explore Policy

Graphify-first rule: before invoking Explore, check for `graphify-out/graph.json`
in the workspace root.
- Fresh graph present → answer structural questions with the `graphify` skill
  (`query` / `path` / `explain`) instead of Explore.
- No graph, or graph stale → build/refresh it (`/graphify .` / `--update`) only
  when exploration is substantial (multi-subsystem, dependency tracing, impact
  analysis); for small targeted lookups, use targeted reads directly.
- Graphify unavailable → fall back to targeted reads / Explore as below.
- Explore is for semantic synthesis (intent, conventions, architecture narrative).
  Graphify provides structure; it does not replace reading the relevant code.

Explore may inspect the repository only when:
- the user explicitly requests repository exploration;
- required files cannot be located using targeted reads or a fresh graphify graph; or
- no repository summary, README, AGENTS.md, project manifest, or explicit path provides sufficient context.

Do not invoke Explore:
- merely to understand a task;
- before selecting the primary specialist;
- when the user supplied the target file;
- when README, AGENTS.md, project summaries, or manifests identify the relevant files;
- when a fresh graphify graph answers the structural question;
- for general questions that do not require repository access.

When exploration is required:
1. Select the primary specialist first.
2. Graphify pass first for structure (dependencies, callers, blast radius).
3. Use Explore only for semantic synthesis on the files the graph identifies.
4. Return control to the selected specialist.
5. Do not let Explore produce the final deliverable.

## Temporary Diagnostics

Until routing is verified, append:

Routing:
- Primary: <agent>
- Supporting: <agents or none>
- Explore: <yes/no, reason, and graphify-first if structural>