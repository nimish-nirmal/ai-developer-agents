# Workflow 4: Legacy Code Modernization

## Input
> **User:** "Our 5-year-old codebase is a mess. We need to modernize it without breaking anything."

## Multi-Agent Modernization Flow

### 1. Orchestrator Plans
- Analyze current state (`refactoring_specialist`)
- Review architecture (`architecture_reviewer`)
- Assess security (`security_auditor`)
- Plan testing strategy (`test_writer`)
- Design target architecture (`architecture_reviewer`)

### 2. Refactoring Specialist Executes
- Adds characterization tests for critical paths
- Creates incremental refactoring plan
- Applies safe refactoring patterns
- Reduces technical debt

### 3. Architecture Reviewer Validates
- Ensures modernization aligns with best practices
- Identifies remaining architectural gaps
- Recommends long-term improvements

### 4. Security Auditor Checks
- Identifies security debt
- Recommends security hardening
- Maps to compliance requirements

### 5. Test Writer Ensures Coverage
- Adds regression tests
- Creates integration test suite
- Validates behavior preservation

### 6. Orchestrator Synthesizes
- Creates modernization roadmap
- Prioritizes work by risk and value
- Delivers phased implementation plan

## Output
- Current state assessment
- Characterization test suite
- Incremental refactoring plan
- Modernized code with preserved behavior
- Updated documentation
- Long-term modernization roadmap