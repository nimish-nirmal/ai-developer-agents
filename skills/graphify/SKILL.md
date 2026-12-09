---
name: graphify
description: "Knowledge-graph codebase exploration using Graphify-Labs/graphify. Use when exploring an unfamiliar codebase, tracing how components connect, finding callers/dependencies before a change, assessing blast radius, or explaining architecture — instead of grepping file-by-file. Builds a queryable graph (graphify-out/graph.json) from code, docs, SQL schemas, configs, and PDFs using deterministic local AST parsing; every edge tagged EXTRACTED (explicit in source) or INFERRED (resolved). Triggers: 'explore this repo/codebase', 'how does X connect to Y', 'what breaks if I change Z', 'trace callers/dependencies', 'map this codebase', 'understand this project structure'."
metadata:
  version: 1.0.0
disable-model-invocation: false
---

# graphify — Knowledge-Graph Codebase Exploration

Turn any codebase (code, docs, SQL schemas, configs, PDFs) into a **queryable
knowledge graph**, then explore it by asking questions instead of grepping files.
Available to **all agents** in this framework (researcher, architect, debugger,
code reviewer, refactoring, modernization, general engineer, plan, and any
orchestrator-dispatched specialist during its Analyze/explore phase).

Upstream: https://github.com/Graphify-Labs/graphify (Apache-2.0/MIT).
Local-first: code is parsed with tree-sitter AST on your machine — deterministic,
no LLM credits, nothing leaves the machine. Only the optional semantic pass over
docs/PDFs/images uses your assistant's model or a configured API key.

## When to use

- Joining / first exploring an unfamiliar codebase ("how do the main components connect?")
- Tracing a path: endpoint → service → storage, caller chains, dependency flow
- Blast-radius check before changing a shared component ("who uses this, what breaks?")
- Finding the hubs ("god nodes" — most-connected components everything flows through)
- Locating subsystems/communities and surprising cross-file connections
- Revisiting past decisions: `# NOTE:` / `# WHY:` comments and ADR/RFC citations
  become first-class graph nodes linked to the code

Prefer graph queries over grep/read sweeps **when a fresh graph exists**.
If graphify is not installed or no graph exists, fall back to grep/read — never
block the task on tool absence.

## Setup (one time, per machine)

Prerequisites: Python 3.11.5–3.14 and `uv` (recommended) or `pipx`.

```bash
uv tool install graphifyy        # official PyPI package is graphifyy (double-y)
graphify install                 # registers the /graphify skill (default: Claude Code)
```

Per-assistant installs (run once): `graphify cursor install`,
`graphify install --platform codex` (invoke with `$graphify`, not `/graphify`),
`graphify install --platform kilo`, `graphify vscode install`,
`graphify kiro install`, `graphify install --platform copilot`, etc.
Project-scoped install: add `--project`.

## Execution steps

1. **Check for an existing graph first.** If `graphify-out/graph.json` exists in
   the project root, reuse it — building is the expensive step.
2. **Build or refresh if missing/stale:**
   - Build: `/graphify .` in the assistant, or `graphify extract .`
   - Incremental: `/graphify . --update` or `graphify update .` (re-extracts changed files only)
   - Code-only (skip docs/PDF semantic pass): `graphify extract . --code-only`
3. **Query the graph instead of reading files:**
   - `graphify query "<plain-language question>"` — scoped subgraph for a question
   - `graphify path "A" "B"` — shortest connection path between two things, hop by hop
   - `graphify explain "X"` — one concept: source file/line, community, all connections
   - Most-connected components / god nodes and Leiden communities (subsystems)
     come from `GRAPH_REPORT.md` and `graphify query`
4. **Impact analysis before editing shared code:** trace callers/dependents of the
   node you are about to change (explain + reverse traversal; MCP exposes an
   `affected` tool). Report blast radius in your plan before modifying.
5. **Respect edge confidence.** Every edge is tagged `EXTRACTED` (explicit in the
   source) or `INFERRED` (resolved by graphify). A path's confidence equals its
   weakest hop. **Verify INFERRED edges against source before relying on them** —
   cite the file/line, don't present inference as fact.
6. **Outputs:** `graphify-out/graph.html` (interactive map in browser),
   `graphify-out/GRAPH_REPORT.md` (highlights), `graphify-out/graph.json` (full graph).
   Honours `.gitignore` and `.graphifyignore`. Generated output — don't hand-edit;
   commit `graphify-out/` only if the project team chooses to share the graph.

## MCP option

Hosted or local MCP server over a graph (`graphifyy[mcp]` extra →
`graphify-mcp` stdio, no account needed locally). Tools: `query_graph`,
`affected`, `shortest_path`, `get_node`, `get_neighbors`, `get_community`,
`god_nodes`, `get_section`, `graph_stats`. Use MCP instructions/tools when
connected via MCP; use CLI commands (`graphify query/path/explain`) with the
local installed skill. Don't mix both instruction sets blindly — pick the path
matching the tools actually available.

## Quality criteria

- [ ] Graph freshness checked before querying (missing → build; stale → `--update`)
- [ ] Answers cite graph evidence: node name, source file + line, edge type
- [ ] INFERRED edges verified in source before being presented as fact
- [ ] Blast radius reported before modifying shared components
- [ ] Fallback to grep/read used (not blocked) when graphify is unavailable

## Safety guards

- Local-first by design: code parsing never leaves the machine; the docs/media
  semantic pass uses only a user-configured backend/key — never send sources to
  an unconfigured external service
- `graphify-out/` is generated state: don't edit by hand, don't assume it's committed
- Graphify complements — does not replace — reading the actual code for edits:
  always open the source file before modifying it
