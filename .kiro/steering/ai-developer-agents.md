# Kiro Steering — AI Developer Agents

## Overview
This repository contains 37 specialist AI agents, 44 skills, 9 steering rules, and routing/orchestration logic.

## Structure
- agents/ — 37 specialist agent definitions
- skills/ — 44 reusable skills
- steering/ — 9 steering rule files
- routing.md — Agent routing rules
- agents/orchestrator.md — Orchestrator behavior

## Core Behavior
Follow the orchestrator pattern: read request, select specialist, delegate, validate, return.

## Development Principles
- YAGNI, Simple over Clever, Minimal Changes
- Match existing style, preserve comments, reduce duplication
- Input validation at trust boundaries
- Security controls must not be weakened

## Implementation Pitfalls
1. Never mutate objects after storing references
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

## Version Control
Conventional commits: <type>[scope]: <description>
Types: feat, fix, docs, style, refactor, perf, test, chore, ci, build

## Agent Routing
See routing.md for complete routing table.