# Comparison: ai-developer-agents vs awslabs/aidlc-workflows (AI-DLC)

> **Date:** 2026-12-09
> **Context:** Internal evaluation of `ai-developer-agents` against AWS Labs' AI-DLC (`awslabs/aidlc-workflows`) to decide where each approach wins and whether any AI-DLC concepts should be borrowed.

## TL;DR

They are **different categories of tool**, not direct replacements:

- **`ai-developer-agents` (ours)** — a *library of prompts*: 48 markdown agent files + routing + skills that you load into your AI tool's native config.
- **AI-DLC (theirs)** — a *software product with an engine*: an installed `aidlc` binary + deterministic TypeScript engine + per-harness runtimes that enforce workflow state.

Pick by need, not by brand:

- Need **enforced, auditable process** → AI-DLC wins, and it is not close.
- Need a **broad, editable, portable specialist library** → ours wins; their 14-agent set cannot compete on coverage.

## Note on intent

This is an **internal comparison only** — written to help this project make honest engineering decisions (where to invest, what to borrow, what to leave alone). It is **not** intended to demotivate, copy, or make AI-DLC or AWS Labs look lesser. AI-DLC is an excellent, professionally-built framework, and this project respects it. Where this document says AI-DLC "wins" or "is weak", it describes fit-for-purpose trade-offs for *our* goals — not a judgment of AI-DLC's quality. Any concept borrowed from AI-DLC (e.g. approval gates, audit trail) is credited to AI-DLC wherever adopted.

## What AI-DLC is (in simple terms)

AI-DLC (AI-Driven Development Life Cycle) is a rulebook + manager that sits on top of your AI coding tool (Claude Code, Kiro, Cursor, Copilot, Codex, opencode) and forces it to work in a structured way:

1. You run `/aidlc Build a login page` in your tool.
2. AI-DLC asks questions first (assumptions, decisions).
3. It **pauses for human approval** before coding.
4. A reviewer agent checks the plan/work.
5. It writes the code in stages and records **everything** in an audit log (145 events).
6. State persists across sessions — closing the chat does not lose context.

Analogy: without AI-DLC you ask a stranger to build your house and they start hammering. With AI-DLC you hire an architect + builder + inspector who show you the plan first.

## Head-to-head

| Dimension | Ours — `ai-developer-agents` | Theirs — AI-DLC |
|---|---|---|
| **Form factor** | Markdown files in a git repo; load into tool's native config (`.github/copilot-instructions.md`, `.cursor/rules/`, `CLAUDE.md`, `.kiro/steering/`, `.windsurf/rules/`, `.clinerules`, `kilo.jsonc`) | Installed `aidlc` CLI binary + TypeScript/Bun engine + per-harness runtime directories copied into the project |
| **Agents** | **48 specialists**: planning/research, API & data, implementation, quality/testing, security/compliance, cloud/devops, docs/visualization, plus cores like orchestrator and spec-driven-agentic | **14 agents**: 11 domain experts + 2 reviewers + 1 adaptive composer |
| **Skills** | 56 `SKILL.md` files loaded on demand by the agent | Workflow knowledge embedded in the engine; skills are part of stage definitions |
| **Workflows** | Example workflows in `examples/workflows/` (6 docs); orchestrator decomposes ad-hoc per request | **11 workflow profiles**, **33 stages across 5 phases** (initialization → operation) |
| **Enforcement** | **None.** `routing.md` / `prompt.md` are advice to the model — a lazy or confused model can skip steps and nothing stops it | **Real.** The engine enforces stage transitions, required artifacts, and approval gates in code |
| **Approval gates** | Described in prompts ("validate before delivering"); depends on model compliance | Engine halts the workflow until a human approves; evidence is source-bound |
| **Memory / state** | Stateless. Each session starts fresh; relies on user-provided `PRD.md`, `Architecture.md`, `Plan.md`, `Flowdiagram.md` | Persistent state, team knowledge base, learned rules across sessions |
| **Audit trail** | None by default (tool transcripts only) | **145-event audit trail** persisted per project |
| **Setup cost** | Copy files / paste prompt. No install, works offline, works in git | Install binary (`install.sh` / `install.ps1`), run `aidlc config --harness <name>`, handle trust prompts, keep project runtime and binary versions in sync (`aidlc doctor`) |
| **Transparency** | Everything is readable, editable markdown — behavior is inspectable and tweakable by anyone | Opaque engine; behavior is defined in TypeScript tooling, harder to inspect or customize per-project |
| **Portability** | Copy the folder to any machine/tool; no runtime dependencies | Requires matching binary + copied runtime per project; version skew is a known failure mode |
| **License / origin** | MIT, personal/community project | MIT-0, AWS Labs |

## Where AI-DLC wins

1. **Guaranteed process.** Gates and transitions are enforced by code, not by asking the model nicely. For compliance-heavy or regulated delivery, this is decisive.
2. **Persistence.** State, knowledge, and audit trail survive across sessions and team members — no re-explaining context every chat.
3. **Determinism across a team.** Everyone runs the same engine version logic; ad-hoc prompt drift is eliminated.
4. **Review evidence.** Source-bound review artifacts make "who approved what, when" answerable.

## Where ours wins

1. **Breadth of coverage.** 48 agents vs 14. Domains AI-DLC does not cover (or covers thinly): IoT protocols, mobile, ML engineering, GraphQL, event architecture, modernization, FinOps, chaos engineering, platform engineering, business documentation. Ours is a full-SDLC specialist library.
2. **Zero-install, git-native.** Files live in the repo, diff in PRs, work offline and air-gapped. No binary supply-chain or version-skew risk.
3. **Transparency and customizability.** An agent is a markdown file a developer can read in two minutes and edit. AI-DLC behavior changes require understanding their engine.
4. **Cost of process.** For solo/small-team work, enforced gates on every task are overhead. Ours scales process to the task via the orchestrator.

## Where ours is genuinely weak (no sugarcoating)

1. **No enforcement.** `routing.md` and `prompt.md` are *requests*. The model can ignore the startup protocol, skip the reviewer, or fabricate specialist dispatch — and the system cannot detect it. AI-DLC's gates are code, not prose.
2. **No persistence.** Close the chat and context is gone. There is no equivalent of their state store or learned-rules memory.
3. **No runtime verification.** `scripts/validate_agents.py` checks that agent files parse and are internally consistent. It cannot check that an agent *followed* the protocol during a live session.
4. **Prompt-drift risk.** Because behavior lives in prose loaded by many different tools, small edits can silently change dispatch behavior; there is no test suite executing the workflows end-to-end.

## Where AI-DLC is weak

1. **Narrow agent set** (14) and AWS/enterprise-flavored methodology — less suited to IoT/edge, mobile, ML, and other domains ours covers.
2. **Operational overhead.** Binary installation, PATH management, trust prompts, runtime copying, and `aidlc doctor` remediation are real friction theirs' users report (see their Troubleshooting table).
3. **Black-box engine.** Customizing stage behavior means learning their TypeScript tooling and packaging pipeline (`bun scripts/package.ts`), not editing a markdown file.
4. **Lock-in gravity.** Projects accumulate AI-DLC state and knowledge formats; leaving later means migrating that history.

## Recommendation

1. **Do not try to out-engineer AI-DLC.** Building an enforcing engine with persistent state and audit trails is a product-sized effort; a half-built version would be worse than either.
2. **If enforcement becomes a proven pain point** (not a hypothetical one), borrow the *concepts* cheaply into ours:
   - An **approval-gate convention** in `prompt.md`: orchestrator must emit a plan and wait for explicit user approval before dispatch when the task touches security, data, or deployment.
   - A **session state file** (e.g. `.ai-agents/state.md` in the workspace) that the orchestrator updates per phase — a poor-man's audit trail that stays git-native and tool-agnostic.
   - A **reviewer-required rule** in `routing.md` for security/compliance changes (already partially present via security-reviewer agents).
3. **Keep the categories separate.** Ours remains the specialist *content* library (agents, skills, steering). If a team later needs an enforcing *runtime*, AI-DLC or a similar engine can consume equivalent content — the markdown assets are not wasted.

## References

- AI-DLC repo: https://github.com/awslabs/aidlc-workflows (6.5k stars, MIT-0)
- AI-DLC docs: https://awslabs.github.io/aidlc-workflows/
- AI-DLC blog: https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/
- This repo: `routing.md`, `prompt.md`, `agents/orchestrator.md`, `steering/task-execution.md`
