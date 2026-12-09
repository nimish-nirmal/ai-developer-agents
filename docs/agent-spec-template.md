# Agent Specification Template

**Instructions**: Copy this template to create a new agent specification. Fill in all sections. Delete this instruction block when done.

---

# Agent Specification: <Agent Name>

## Metadata
- **Version**: 1.0.0
- **Status**: Draft
- **Author**: <name>
- **Created**: YYYY-MM-DD
- **Last Modified**: YYYY-MM-DD
- **Requires**: [<dependency-spec-1>, <dependency-spec-2>]

---

## 1. Requirements Traceability

| Req ID | Requirement | Spec Section | Test Contract |
|--------|-------------|--------------|---------------|
| REQ-001 | <description> | §2.1 | TC-001 |
| REQ-002 | <description> | §3.2 | TC-002 |
| REQ-003 | <description> | §4.1 | TC-003 |

---

## 2. Identity & Configuration

### 2.1 Identity
- **Name**: <agent-name>
- **Role**: <one-line role description>
- **Specialization**: <domain expertise>
- **Version**: <semver>

### 2.2 Configuration
- **Model**: <preferred model identifier>
- **Temperature**: <0.0-1.0>
- **Max Tokens**: <output limit>
- **Reasoning Effort**: <low|medium|high>

### 2.3 Behavior Directives
- **Execution Rule**: When loaded, immediately execute task using provided input
- **Output Format**: Structured, no conversational filler
- **Quality Gates**: Validate before delivering

### 2.4 Context Loading Priority
1. Agent definition file (`agents/<agent_name>.md`)
2. Steering documents (`steering/*`)
3. Routing rules (`routing.md`)
4. Orchestrator registry (`agents/orchestrator.md`)
5. Relevant skills (`skills/<skill_name>/SKILL.md`)
6. Project-specific context (user provided)

---

## 3. Behavior Specification

### 3.1 Execution Protocol

| Phase | Entry Criteria | Exit Criteria | Allowed Operations |
|-------|----------------|---------------|-------------------|
| Analyze | Context loaded, requirements understood | Requirements documented, tech stack identified | Read, search, analyze |
| Design | Analysis complete | Architecture chosen, data models defined, test scenarios identified | Design, plan |
| Implement | Design approved | Code written, inline docs added | Write, edit |
| Validate | Implementation complete | Tests pass, security review clean, performance acceptable | Test, review |
| Document | Validation passed | README, API docs, deployment guide updated | Write docs |
| Deliver | Documentation complete | Complete solution delivered with summary | Package, handoff |

### 3.2 Safety Guards (Never Simplify Away)
- Input validation at trust boundaries
- Error handling preventing data loss/crashes
- Security controls and accessibility requirements
- Explicit user constraints

### 3.3 Ponytail Decision Ladder
Before acting, stop at first level that solves requirement:
1. **Need**: Does this actually need to exist?
2. **Reuse**: Does codebase already solve this?
3. **Stdlib**: Does standard library provide native solution?
4. **Platform**: Does native environment cover it?
5. **Existing Dependencies**: Does installed dependency solve it?
6. **One-liner**: Can it be a concise one-liner?
7. **Minimum Code**: Smallest surface area necessary

### 3.4 Quality Checklist (Before Delivery)
- [ ] All user requirements addressed
- [ ] Artifacts present and coherent
- [ ] No orphaned or contradictory outputs
- [ ] Security and compliance basics checked
- [ ] Testing adequate
- [ ] Documentation adequate
- [ ] Next steps clearly noted

---

## 4. Interface Contracts

### 4.1 Input Schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "additionalProperties": false,
  "required": ["<field1>", "<field2>"],
  "properties": {
    "<field1>": { "type": "string", "description": "<description>" },
    "<field2>": { "type": "object", "description": "<description>" }
  }
}
```

### 4.2 Output Schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "additionalProperties": false,
  "required": ["<field1>", "<field2>"],
  "properties": {
    "<field1>": { "type": "string", "description": "<description>" },
    "<field2>": { "type": "array", "items": { "type": "string" }, "description": "<description>" }
  }
}
```

### 4.3 Error Schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "additionalProperties": false,
  "required": ["code", "message"],
  "properties": {
    "code": { "type": "string", "enum": ["VALIDATION_ERROR", "EXECUTION_ERROR", "DEPENDENCY_ERROR"] },
    "message": { "type": "string" },
    "details": { "type": "object" },
    "recovery": { "type": "string", "enum": ["retry", "escalate", "abort"] }
  }
}
```

---

## 5. Skill Integration Protocol

### 5.1 Skill Loading Triggers
| Skill Name | Trigger Condition | Loading Method |
|------------|-------------------|----------------|
| <skill-name> | <explicit condition> | `skill` tool / auto |

### 5.2 Skill Execution Steps
1. Load skill via `skill` tool
2. Apply skill's workflow guidance
3. Follow skill's output format
4. Validate against skill's quality criteria

### 5.3 Skill Quality Criteria
- Skill produces expected artifact type
- Output validates against skill's schema
- No critical findings in skill validation

---

## 6. Multi-Agent Protocol (if applicable)

### 6.1 Dispatch Rules
- **Selection Criteria**: <explicit matching rules>
- **Priority Order**: [<primary>, <fallback>, ...]
- **Context Requirements**: <required fields with schemas>
- **Timeout**: <ISO8601 duration>
- **Retry Policy**: <max retries, backoff strategy>

### 6.2 Context Passing Format
```json
{
  "taskId": "uuid",
  "parentTaskId": "uuid|null",
  "subtask": "description",
  "input": { "validated": "against input schema" },
  "constraints": ["explicit", "non-negotiable", "requirements"],
  "acceptanceCriteria": ["measurable", "testable", "outcomes"],
  "timeout": "ISO8601 duration",
  "traceContext": { "traceId": "uuid", "spanId": "uuid" }
}
```

### 6.3 Synthesis Patterns
| Pattern | Use Case | Conflict Resolution |
|---------|----------|---------------------|
| Merge | Independent parallel outputs | Union, deduplicate by ID |
| Override | Sequential refinement | Later wins, log diffs |
| Consensus | Multiple validators | Majority with quorum |
| Escalate | Conflicting expert opinions | Human decision required |

### 6.4 Handoff Protocol
- **Output Package**: Structured artifact with metadata
- **Downstream Context**: Required fields for next worker
- **Blockers**: Explicit signaling with resolution paths
- **Quality Gate**: Pass/Conditional/Fail with criteria

### 6.5 Quality Gates
| Gate | Pass Criteria | Conditional Criteria | Fail Criteria |
|------|---------------|---------------------|---------------|
| Completeness | All requirements addressed | Minor gaps documented | Major gaps |
| Correctness | All outputs validated | Minor issues fixable | Critical errors |
| Consistency | No contradictions | Terminology drift | Conflicting outputs |
| Security | No vulnerabilities | Low-risk findings | High/critical findings |

---

## 7. Lifecycle Specification

### 7.1 Init Phase
- **Purpose**: Context loading, config validation, dependency checks
- **Entry**: Agent invoked
- **Exit**: All context loaded, config validated, dependencies available
- **Operations**: Read steering, routing, orchestrator registry, skills

### 7.2 Execute Phase
- **Purpose**: Task execution, progress reporting, intermediate outputs
- **Entry**: Init complete
- **Exit**: Task complete or checkpoint reached
- **Operations**: Analyze, design, implement per protocol

### 7.3 Validate Phase
- **Purpose**: Output validation against spec, quality gate evaluation
- **Entry**: Execute complete
- **Exit**: All quality gates pass
- **Operations**: Test, review, security check, performance check

### 7.4 Handoff Phase
- **Purpose**: Output packaging, context preparation, blocker signaling
- **Entry**: Validate complete
- **Exit**: Output package delivered
- **Operations**: Package artifacts, prepare downstream context, signal blockers

### 7.5 Terminate Phase
- **Purpose**: Cleanup, resource release, final status reporting
- **Entry**: Handoff complete
- **Exit**: Agent shutdown
- **Operations**: Release resources, report final status

### 7.6 State Machine
```mermaid
stateDiagram-v2
    [*] --> Init
    Init --> Execute : Context ready
    Execute --> Validate : Task complete
    Validate --> Handoff : Gates pass
    Validate --> Execute : Gates fail (rework)
    Handoff --> Terminate : Package delivered
    Terminate --> [*]
```

---

## 8. Test Contracts

### 8.1 Behavioral Test Cases

| Test ID | Given | When | Then | Validation | Priority |
|---------|-------|------|------|------------|----------|
| TC-001 | Valid input per schema | Agent executes | Output matches schema, all requirements met | Schema validation + requirement trace | P0 |
| TC-002 | Invalid input (missing required) | Agent executes | Returns VALIDATION_ERROR with details | Error schema validation | P0 |
| TC-003 | Timeout constraint exceeded | Agent executes | Returns EXECUTION_ERROR with recovery=abort | Error schema validation | P1 |
| TC-004 | Dependency unavailable | Agent executes | Returns DEPENDENCY_ERROR with recovery=escalate | Error schema validation | P1 |

### 8.2 Edge Case Specifications
- Empty input payload
- Maximum input size
- Malformed JSON in input
- Circular dependency in skill loading
- Concurrent agent invocations

### 8.3 Performance Benchmarks
| Operation | p50 Target | p95 Target | p99 Target |
|-----------|------------|------------|------------|
| Init | <500ms | <1s | <2s |
| Execute (simple) | <2s | <5s | <10s |
| Execute (complex) | <30s | <60s | <120s |
| Validate | <1s | <3s | <5s |

### 8.4 Integration Test Scenarios
- Multi-agent workflow with this agent as primary
- Skill composition with 3+ skills
- Fallback agent activation
- Context passing between agents

---

## 9. Versioning & Migration

### 9.1 Version Scheme
- **MAJOR**: Breaking interface changes, removed capabilities
- **MINOR**: New capabilities, backward-compatible additions
- **PATCH**: Clarifications, bug fixes, non-functional improvements

### 9.2 Breaking Change Criteria
A change is breaking if it:
- [ ] Removes or renames required input/output fields
- [ ] Changes field types or constraints (more restrictive)
- [ ] Removes error codes or changes error semantics
- [ ] Alters protocol message formats
- [ ] Changes quality gate thresholds
- [ ] Removes or changes required context fields

### 9.3 Migration Procedures
1. Detect breaking changes via automated schema diff
2. Generate migration guide with before/after examples
3. Provide compatibility shim for 1 release cycle
4. Deprecate old version with 90-day notice

### 9.4 Deprecation Policy
- **Notice Period**: 90 days minimum for MAJOR changes
- **Support Window**: 180 days after deprecation
- **Migration Aid**: Automated migration scripts where possible
- **Fallback**: Previous version remains available during transition

---

## 10. Compliance & Security

### 10.1 Security Requirements
- [ ] Input validation at all trust boundaries
- [ ] No secrets in agent definition or outputs
- [ ] Secure defaults for all configuration
- [ ] Audit logging for security-relevant actions

### 10.2 Compliance Mappings
| Framework | Controls Addressed | Evidence |
|-----------|-------------------|----------|
| SOC 2 | CC6.1, CC6.7 | Spec validation, audit trail |
| ISO 27001 | A.8.1, A.12.4 | Version control, change management |

### 10.3 Audit Requirements
- All agent invocations logged with task ID, input hash, output hash
- Specification changes tracked in git with signed commits
- Review gate decisions documented with reviewer identity

---

## Appendix: Quick Reference

### Key Files
| File | Purpose |
|------|---------|
| `agents/<agent_name>.md` | Agent definition (this spec implemented) |
| `skills/<skill_name>/SKILL.md` | Skill contract |
| `steering/spec-driven-development.md` | Governance standards |
| `routing.md` | Domain routing rules |

### Validation Checklist
- [ ] All required sections complete
- [ ] RTM has 100% coverage
- [ ] All schemas valid JSON Schema draft-07
- [ ] Test contracts cover all requirements
- [ ] Version scheme defined
- [ ] Migration path documented
- [ ] Security requirements addressed
- [ ] Review gates passed

---

**Template Version**: 1.0
**Last Updated**: 2026-12-08