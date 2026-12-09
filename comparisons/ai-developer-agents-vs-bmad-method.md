# Comparison: ai-developer-agents vs BMAD Method

> **Date:** 2026-12-09
> **Context:** Internal evaluation of `ai-developer-agents` against BMad Method (`bmad-code-org/BMAD-METHOD`, 56.4k stars, MIT) — the most popular open-source agile AI-driven development framework in this category. BMad v6 (BA/PM-style roles, linear workflow) noted where it differs from current v7.

## TL;DR

Both are markdown/skill files loaded into your AI tool. The difference is the *philosophy*:

- **Ours** — a **specialist library**: 48 anonymous domain experts (aws-expert, security-auditor, test-writer…) dispatched by an orchestrator + `routing.md`. You bring the task; the right specialist is routed to it.
- **BMad** — a **facilitated agile method**: named personas (Mary, John, Sally, Winston, Sofia, Amelia) coordinated by one "Chief of Staff" agent (`bmad`) via a facilitation engine. The process *sizes itself* to the work — small change goes straight to build, big initiative gets full planning depth.

BMad wins on **community, polish, and process guidance**. Ours wins on **specialist breadth and zero-install simplicity**. BMad's facilitation style is worth borrowing cheaply; cloning its personas/installer/marketplace is not.

## Note on intent

This is an **internal comparison only** — written to help this project make honest engineering decisions (where to invest, what to borrow, what to leave alone). It is **not** intended to demotivate, copy, or make BMad Method or its community look lesser. BMad is an excellent, widely-loved framework (56k+ stars), and this project respects it. Where this document says BMad "wins" or "is weak", it describes fit-for-purpose trade-offs for *our* goals — not a judgment of BMad's quality. Any concept borrowed from BMad (e.g. Fast Lane process sizing) is credited to BMad wherever adopted.

## What BMad is (in simple terms)

Think of BMad as hiring a small **product team**, not a stack of freelancers:

1. You talk to **one front door** — the `bmad` agent ("Chief of Staff"). It sets up the project, suggests what to run next, and coordinates everything.
2. Behind it sit **named specialists with coaching styles**: Mary (analysis/clarification), John (product), Sally (UX), Winston (architecture), Sofia (story slicing), Amelia (build & verify).
3. **Two lanes, sized to the work:**
   - **Fast Lane** — small change → straight to Amelia to build and verify (one step).
   - **Full Depth** — big initiative → Mary clarifies → John/Sally/Winston plan & design → Sofia slices into tickets → Amelia builds.
4. **Decisions stay explicit** and are carried forward as context (shared specs, architecture, ticket tree) across sessions — in an `_bmad-output/` folder in your repo.
5. Teams can **customize without forking** via `_bmad/custom/` (Toolsmith builds/converts/packages custom skills and modules).

Analogy: ours is a **phone book of 48 experts** you call directly. BMad is a **project manager with a team** who interviews you, sizes the job, and runs it.

## Head-to-head

| Aspect | BMAD Method | Our system |
|---|---|---|
| **Focus** | Business modeling → architecture → development (agile product delivery) | Pure software engineering / agentic development |
| **Agents** | Named personas (v7): Mary, John, Sally, Winston, Sofia, Amelia + `bmad` coordinator. (v6 used ~6–8 BA/PM/Arch/Dev/QA-style roles.) | 48 specialized agents (ML, mobile, GraphQL, chaos, FinOps, SRE, IoT, etc.) |
| **Orchestration** | Facilitation engine; Fast Lane (small change → build) vs Full Depth (clarify → plan/design → slice → build) | Hub-and-spoke with intelligent routing (`routing.md` + orchestrator) |
| **Spec-driven** | Ticket-is-the-spec at each level; specs persist in `_bmad-output/` | Yes: `spec_driven_agentic` agent + `spec-driven-development` steering (Draft→Review→Approved, RTM, test contracts) |
| **Multi-tool** | Skills format installs into Claude Code, Codex, Cursor, Copilot CLI, etc. via `npx`/plugins | 7 tools (GitHub Copilot, Cursor, Windsurf, Claude Code, Kiro, Kilo, Cline) |
| **Skills** | Core concept in v7 (modules: Core Tools, Method, Toolsmith, Founder, Creative, TEA, BMad Loop) | 56 reusable skills with auto-loading (Kilo) |
| **Validation** | Manual / facilitation-driven | Automated (`scripts/validate_agents.py` — 48 agents pass) |
| **Security/compliance** | Basic (via process) | Deep: 5 security agents + compliance specialist + `SECURITY.md` policy |
| **Agent creation** | Fixed personas; customization via `_bmad/custom/` + Toolsmith | Template (`docs/agent-spec-template.md`) + spec-driven generation for new agents |
| **Setup** | `npx bmad-method` installer (Node 22+, `uv`); `bmad setup` in chat | Clone + copy files, or one `prompt.md` chat prompt; no install |

## Where BMad wins

1. **Business/product focus** — PM room for requirements gathering (John the PM persona; Founder module for business modeling, pricing, fundraising).
2. **Process sizing** — Fast Lane vs Full Depth scales ceremony with task size instead of one-size-fits-all. This is a genuine usability edge we lack.
3. **Guided experience** — the `bmad` Chief-of-Staff + facilitation coaching means users don't need to know the agent roster exists; BMad's agents elicit and teach, ours execute.
4. **Persistent, shareable workspace** — `_bmad-output/` spec/ticket tree carried across sessions and teammates beats our reliance on user-kept PRD/Architecture/Plan files.
5. **Ecosystem momentum** — 56.4k stars, marketplace, evals (`bmad-eval`), community modules, docs site. A static file set cannot match these network effects.
6. **Customization without forking** — `_bmad/custom/` overrides survive updates; ours edits copied files per tool.

## Where ours wins

1. **Spec-driven agentic development** — formal spec lifecycle for building agents themselves (`spec_driven_agentic` + steering): Draft→Review→Approved, RTM, test contracts.
2. **56 skills** — reusable workflow modules (`SKILL.md`) loaded by agents on demand.
3. **Steering documents** — 9 cross-cutting guidelines (pitfalls, validation, security, workflow, technical writing…).
4. **Routing rules** — explicit domain → agent mapping in `routing.md`; deterministic invocation ("use the security-auditor subagent") vs BMad's conversational facilitation.
5. **Agent self-configuration** — `prompt.md` protocol: agents boot with full context automatically, in any tool.
6. **7-tool compatibility, zero install** — same agents work everywhere (GitHub Copilot, Cursor, Windsurf, Claude Code, Kiro, Kilo, Cline); no `npx`/`uv`/Node requirements, works offline and air-gapped.
7. **Deep-domain specialists** BMad's core team lacks: IoT, mobile, ML, GraphQL, event architecture, FinOps, chaos engineering, modernization, compliance.

## Where ours is genuinely weak (no sugarcoating)

1. **No process sizing** — every task gets the same Analyze→Deliver protocol; a typo fix and a platform migration are treated alike. BMad's Fast Lane is a real advantage.
2. **Discovery burden on the user** — knowing 48 agents exist and which maps to a task is `routing.md`'s job, but users must load and trust it. BMad hides this behind one front-door agent.
3. **No persistent workspace** — we have no `_bmad-output/` equivalent; long projects re-derive context each session unless the user maintains PRD/Architecture/Plan files.
4. **No facilitation/coaching layer** — our agents execute; BMad's agents *elicit* decisions. For ambiguous product work, elicitation produces better outcomes.
5. **No enforcement** — routing/protocol are prose the model can skip (same weakness as vs AI-DLC); BMad's facilitation + skills structure stage flow more tightly.
6. **Ecosystem gap** — no marketplace, evals, or community modules; adding a skill means editing the repo.

## Where BMad is weak

1. **No deep-domain specialists** — product-delivery core team; deep work (MQTT gateway review, CQRS saga modeling, FinOps rightsizing) falls to generic build rather than a named expert we have.
2. **Installer friction** — `npx bmad-method`, Node 22+, `uv`, plugin trust prompts, `bmad setup`/`status`/`update` lifecycle management. Ours: copy files, done.
3. **Repo-layout opinions** — imposes `_bmad/` and `_bmad-output/` structure and ticket conventions on your repo; ours leaves repo structure entirely alone.
4. **Facilitation can meander** — conversational coaching is friendly but less deterministic than explicit invocation; power users may find it slow.
5. **v6→v7 migration cost** — upgrading legacy projects requires backup/migration flows (`npx bmad-method@6` to stay); our file format has no breaking-version history.

## Recommendation

**Can we achieve similar? Yes — and in engineering depth, more:**

| BMAD capability | How we achieve it |
|---|---|
| Business analysis | `requirements_engineer` + `business_documentation_specialist` |
| Product management | `spec_driven_agentic` to define product specs as formal specifications |
| Story mapping | `requirements_engineer` (INVEST user stories) + `test_writer` (acceptance criteria) |
| Architecture decisions | `architect` + `architecture_peer_reviewer` (evidence-tiered ADRs) |

**Do we need dedicated BA/PM agents?**

- If your team has BAs/PMs: no — they work with the framework; our engineering-side agents don't duplicate their role.
- If you're engineering-only: our agents cover the technical depth; add 1–2 lightweight BA/PM-style agents only if product-discovery pain is proven, not hypothetical.
- `spec_driven_agentic` can generate a BMad-style workflow spec if you want that structure.

**Borrow cheaply, don't clone:**

1. **Process sizing** in the orchestrator — a Fast-Lane rule ("trivial/single-file change → one specialist, skip decomposition sweep"): one paragraph in `orchestrator.md`/`prompt.md`.
2. **Front-door framing** — document "just talk to the orchestrator" as the default entry (already true) so prompt-only users hit value fast without reading `routing.md`.

**Bottom line:** We cover the engineering side far more deeply. The BA/PM layer BMad leads with is thin and can be added via 1–2 custom agents if a workflow needs it. Most engineering teams don't need full BMad — they need solid architecture, security, testing, and deployment agents, which we have 48 of.

## References

- BMad Method repo: https://github.com/bmad-code-org/BMAD-METHOD (56.4k stars, MIT)
- BMad docs: https://docs.bmad-method.org/
- Migration note: v7 replaces v6.12 (legacy install: `npx bmad-method@6 install`)
- This repo: `agents/orchestrator.md`, `routing.md`, `prompt.md`, `steering/workflow-orchestration.md`, `steering/spec-driven-development.md`
