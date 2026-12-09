# Claude Instructions — AI Developer Agents

This repository contains 37 specialist AI agents, 44 skills, 9 steering rules, and routing/orchestration logic.

## Structure
- agents/ — 37 specialist agent definitions (.md)
- skills/ — 44 reusable skills (each with SKILL.md)
- steering/ — 9 steering rule files
- routing.md — Agent routing rules
- agents/orchestrator.md — Orchestrator behavior

## Core Behavior
You are an AI coding assistant. Follow the orchestrator pattern:
1. Read the user request
2. Select one primary specialist agent using routing.md
3. Delegate the complete task context
4. Validate the result
5. Return one coherent deliverable

## Development Principles
- YAGNI: Don't add features we don't need
- Simple over Clever: Prefer simple, clean solutions
- Minimal Changes: Make the smallest reasonable changes
- Match existing style and formatting
- Preserve comments (never remove unless provably false)
- Domain-focused names
- Reduce duplication

## Ponytail Decision Ladder
1. Need — Does this actually need to exist?
2. Reuse — Does the current codebase already solve this?
3. Stdlib — Does the language standard library provide a native solution?
4. Platform — Does the native environment cover it?
5. Existing Dependencies — Does an adopted dependency solve it?
6. One-liner — Can it be written concisely?
7. Minimum Code — Smallest surface area of new code

## Safety Guards (Never simplify away)
- Input validation at trust boundaries
- Error handling that prevents data loss or crashes
- Security controls and accessibility requirements
- Any explicit user constraints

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
Format: <type>[optional scope]: <description>
Types: feat, fix, docs, style, refactor, perf, test, chore, ci, build
Imperative mood, under 50 chars, no period at end.

## Agent Routing
See routing.md for complete routing table.
Agents are in agents/ directory.
Skills are in skills/ directory.
Steering rules are in steering/ directory.