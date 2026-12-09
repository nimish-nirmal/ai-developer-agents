# Workflow 1: User Authentication Microservice

## Input
> **User:** "Build a user authentication microservice with JWT, rate limiting, and PostgreSQL."

## Orchestrator Execution

### 1. Decompose
- Design microservice architecture (`architecture_reviewer`)
- Validate API design (`api_specialist`)
- Implement auth service (`developer_agent`)
- Design database schema (`database_expert`)
- Generate comprehensive tests (`test_writer`)
- Create technical documentation (`document_creator`)
- Review code quality (`code_reviewer`)
- Audit security posture (`security_auditor`)
- Review DevOps setup (`devops_reviewer`)
- Analyze performance (`performance_analyst`)

### 2. Dispatch & Aggregate
- Architecture Reviewer designs the microservice boundaries and communication patterns
- API Specialist validates the REST endpoints and OpenAPI specification
- Developer Agent implements the auth service with JWT middleware and rate limiting
- Database Expert creates the `users`, `sessions`, and `refresh_tokens` tables with indexes
- Test Writer creates unit tests for auth logic and integration tests for the API
- Document Creator generates HLD/LLD docs and API specifications
- Code Reviewer evaluates code quality and suggests refactors
- Security Auditor identifies missing input validation and rate limit bypass risks
- DevOps Reviewer evaluates the Dockerfile and CI/CD pipeline
- Performance Analyst profiles the auth endpoint and recommends caching strategies

### 3. Synthesize
- Orchestrator merges all outputs into a cohesive project
- Resolves conflicting recommendations (e.g., database indexing vs. write performance)
- Validates completeness against original requirements

## Output
A complete, production-ready repository with:
- `src/` — Auth service implementation
- `migrations/` — Database schema and indexes
- `tests/` — Unit and integration tests
- `docs/` — HLD/LLD docs and API specifications
- `Dockerfile` — Containerized deployment
- `.github/workflows/` — CI/CD pipeline
- `SECURITY.md` — Security audit findings and remediations