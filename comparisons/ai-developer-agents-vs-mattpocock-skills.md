# Comparison: ai-developer-agents vs mattpocock/skills

> **Date:** 2026-12-09
> **Context:** Internal evaluation of `ai-developer-agents` against Matt Pocock's `skills` repo (343k stars, MIT) — the largest "agent skills" collection in this category, and an explicit critique of process-heavy frameworks like BMAD/GSD/Spec-Kit.

## TL;DR

- **Matt Pocock's skills** are *small, editable, composable workflows* (27 skills) that keep the engineer in control — deliberately **not owning your process**. Built around fixing 4 agent failure modes: misalignment (grilling), verbosity (shared glossary language), broken code (TDD/feedback loops), and ball-of-mud design (deep modules).
- **Ours** is a *48-specialist agent framework* with orchestrator routing, steering governance, and a spec-driven lifecycle — i.e., much of what Matt's repo positions itself *against*.

Same family (open `SKILL.md` format, multi-tool, copy-into-project), opposite center of gravity: **ours = "hire the team"; his = "sharpen your own tools, stay in charge."** They compose well — his alignment primitives (grilling, ubiquitous-language glossary, two-axis review, handoff) are exactly the gaps our framework has, and they're cheap to borrow with credit.

## Note on intent

This is an **internal comparison only** — written to help this project make honest engineering decisions (where to invest, what to borrow, what to leave alone). It is **not** intended to demotivate, copy, or make Matt Pocock's skills or community look lesser. His repo is excellent and battle-tested daily by its author (343k stars), and this project respects it — including its critique of frameworks like ours. Where this document says his skills "win" or "are weak", it describes fit-for-purpose trade-offs for *our* goals — not a judgment of their quality. Any concept borrowed from his skills (grilling, glossary convention, invocation taxonomy) is credited to Matt Pocock wherever adopted; his skill text was not copied here.

## What mattpocock/skills is (in simple terms)

Matt Pocock — famous TypeScript teacher — published his personal `.agents` directory online: the ~27 skills he uses every day for real engineering, not vibe coding. His pitch: approaches like GSD, BMAD, and Spec-Kit help by *owning the process*, but that takes away your control and makes process bugs hard to fix. His skills stay small, editable, and composable — hack them, make them yours.

He organizes them by **who can invoke them**:
- **User-invoked** (you type `/grill-me`; they orchestrate — may call model-invoked skills, never another user-invoked one): `ask-matt` (router), `grill-with-docs`, `triage`, `to-spec`, `to-tickets`, `implement`, `implement-spec`, `wayfinder`, `improve-codebase-architecture`, `retro`, `setup-matt-pocock-skills`, `grill-me`, `handoff`, `teach`, `to-questionnaire`, `wait-what`
- **Model-invoked** (agent reaches automatically; they hold reusable discipline): `tdd`, `diagnosing-bugs`, `code-review`, `domain-modeling`, `codebase-design`, `prototype`, `research`, `pr`, `wizard`, `grilling`, `writing-for-agents`

The four failure modes he fixes:
1. **Agent didn't do what you want** → relentless grilling interview until the design tree is resolved; `grill-with-docs` also builds the domain model inline
2. **Agent is too verbose** → shared ubiquitous language: a `GLOSSARY.md` both sides use, which also makes code naming consistent, navigation easier, and thinking cheaper in tokens
3. **Code doesn't work** → feedback loops: types, browser, tests; `/tdd` red-green-refactor; `/diagnosing-bugs` gated loop
4. **Ball of mud** → deep-module design (Ousterhout): lots of behavior behind a small interface, at clean seams, tested through the interface

Install via skills.sh (copies editable files into your project; manual updates) or auto-updating plugins (Claude Code/Codex/Copilot); run `/setup-matt-pocock-skills` once per repo (issue tracker, triage labels, doc locations).

## Head-to-head

| Aspect | mattpocock/skills | Our system |
|---|---|---|
| **Focus** | Engineer-in-control workflows: alignment, feedback loops, deep-module design | Full SDLC multi-agent delivery: decompose → route → execute → synthesize → verify |
| **Core artifact** | **27 workflow skills**, no agent roster; skills are the product | **48 specialist agents** + orchestrator + `routing.md`; 48 of 56 skills mirror agents |
| **Orchestration** | Human-driven; `ask-matt` routes among user-invoked skills only | Orchestrator decomposes and auto-routes to specialists (parallel dispatch + synthesis) |
| **Invocation model** | Explicit taxonomy: **user-invoked** (human types, orchestrates) vs **model-invoked** (agent auto-reaches, holds discipline); user-invoked → model-invoked allowed, never user→user | Agent = role+expertise persona; skill = capability module; invocation mostly automatic via routing — no user/model invocation label |
| **Process ownership** | Deliberately **not owned** — small/editable/composable; critiques BMAD/GSD/Spec-Kit for owning process | **Owned by design**: execution protocol, steering docs, `prompt.md` startup sequence, spec lifecycle — the pattern his repo warns against |
| **Alignment** | Core primitive: `grilling` relentless interview until design tree resolved; builds domain model + ADRs inline | `requirements_engineer` + clarification questions — present, but no single relentless-interview workflow |
| **Shared language** | `GLOSSARY.md` ubiquitous language, built/maintained inline; feeds naming, navigation, token economy | Project context files (PRD/Architecture/Plan/Flowdiagram); no glossary convention |
| **Quality loop** | TDD-first, `diagnosing-bugs` gated loop, two-axis `code-review` (Standards ‖ Spec as parallel non-polluting sub-agents) | `test_writer` / `code_reviewer` / `debugger` specialists — broader, less prescriptive loop; spec-fidelity axis weaker |
| **Architecture** | Deep-module discipline (`codebase-design`); `improve-codebase-architecture` survey with visual report (repeat every few days) | Architect agents, ADRs, evidence-tiered review, spec-driven governance |
| **Cross-session work** | `wayfinder` (decision tickets until path clear) + `handoff` (compact continuation doc) | Stateless; relies on user-kept project files (known gap) |
| **Multi-tool** | Claude Code/Codex/Copilot plugins + skills.sh/`npx skills` for Cursor/Windsurf/etc. | 7 tool configs generated from one repo source (Copilot, Cursor, Windsurf, Claude Code, Kiro, Kilo, Cline) |
| **Setup / updates** | Plugin auto-update **or** skills.sh editable copies (manual update; don't install both — duplicates); per-repo setup skill | Clone repo; copy files or one `prompt.md` chat prompt; no updater, no per-skill à-la-carte install |
| **Governance** | Lightweight by design; `SCOPE.md` discipline | Spec lifecycle (Draft→Review→Approved, RTM, test contracts), validation script, `SECURITY.md` |
| **Proof / community** | **343k stars**, 29k forks, author's daily-use dogfood, ~60k newsletter | Small repo; validation script checks files, not outcomes |

## Where mattpocock/skills wins

1. **Control philosophy.** Small, editable, composable — each skill can be adopted, hacked, or dropped independently. No wholesale framework commitment, no ceremony tax on trivial tasks.
2. **Alignment primitive.** `grilling` is focused and opinionated: interview until every branch resolves, build the domain model and ADRs *during* the conversation. Our alignment is spread across requirements agents + notes; his is a single sharp workflow.
3. **Ubiquitous language.** The `GLOSSARY.md` habit compounds across sessions: consistent naming, easier navigation, fewer tokens spent thinking. We have no equivalent enforced artifact.
4. **Invocation taxonomy.** User-invoked vs model-invoked makes control explicit — humans keep orchestration moves, agents keep discipline. Cleaner than our agent/skill split for describing *who decides*.
5. **Feedback-loop discipline.** TDD and gated bug diagnosis as defaults; two-axis review (Standards ‖ Spec, parallel sub-agents so neither pollutes the other) is a sharper review design than a single reviewer pass, and it plugs directly into spec-driven work.
6. **Cross-session primitives.** `wayfinder` + `handoff` attack session amnesia (our known structural weakness) with lightweight, file-based mechanisms that fit our git-native model.
7. **Distribution and trust.** 343k stars, skills.sh pick-and-choose install, auto-updating plugins — per-skill adoption with near-zero commitment.

## Where ours wins

1. **Specialist breadth and depth.** 48 named domain experts (3 cloud providers, 5 security/compliance, ML, mobile, IoT, GraphQL, event architecture, FinOps, chaos, SRE, platform…) vs 27 general engineering/productivity workflows. Deep-domain tasks (threat modeling, CQRS sagas, MQTT gateways, SOC 2 controls) have a named owner; his set is intentionally generalist.
2. **Automatic orchestration.** Decomposition + parallel dispatch + synthesis for cross-cutting tasks without the user playing router. `ask-matt` helps choose among *his* user-invoked skills; our orchestrator executes the choice across specialists.
3. **Governance and spec rigor.** Formal spec lifecycle, RTM traceability, steering constraints, validation gate, security policy — for teams that need auditable delivery artifacts, not just good habits.
4. **Whole-SDLC coverage.** Deployment/CI governance, compliance mapping, business documentation, diagrams, research-to-architecture pipelines. His scope centers on engineering fundamentals + productivity (deliberately — with a `SCOPE.md` to hold the line).
5. **Tool-config generation.** `prompt.md` creates each tool's native config from project docs in one step; skill installation alone leaves tool wiring to the user.
6. **Parallelism as default.** Specialist fan-out/fan-in is the framework's normal mode (his `implement-spec` parallelizes too, but only within spec implementation).

## Where ours is genuinely weak (no sugarcoating)

1. **Process-ownership trap.** Matt's critique lands on us: steering load + `prompt.md` startup + fixed execution protocol can become ceremony, and bugs *in the process* (bad routing, stale steering) are hard to see/fix. His small/editable model is the antidote users feel immediately.
2. **No grilling primitive.** Misalignment — his #1 failure mode — is our soft spot: requirements agents produce documents, but nothing relentlessly interviews until the design tree is resolved *before* building.
3. **No shared-language artifact.** We load PRD/Architecture/Plan but never build or enforce a glossary; verbosity and naming drift compound session over session.
4. **Stateless across sessions.** No `wayfinder`/`handoff` equivalent — long initiatives re-derive context (flagged in every comparison in this folder; it remains our biggest structural gap).
5. **Wholesale adoption.** Copy the framework or nothing: no à-la-carte per-skill install/auto-update story à la skills.sh; updates mean re-syncing copies per tool.
6. **Review design.** Single-axis `code_reviewer` vs his parallel Standards ‖ Spec split — ironic, since our spec-driven steering should make the Spec axis *our* strength; today it isn't operationalized in review.

## Where mattpocock/skills is weak

1. **No specialist depth.** Generalist fundamentals by design; regulated and platform-specific domains (compliance frameworks, cloud architecture across AWS/GCP/Azure, IoT protocols, ML pipelines) are out of scope.
2. **No governance.** No spec lifecycle gates, traceability, security policy, or validation harness — "small and hackable" also means quality drifts with local edits and there's no framework-level gate.
3. **User-driven burden.** User-invoked orchestration requires the human to know the flows (`ask-matt` mitigates); teams without discipline get inconsistent usage — the trade-off for staying in control.
4. **Setup fragmentation.** Plugin vs skills.sh duplication warning, manual updates for copied files, Copilot marketplace settings step, per-repo setup ritual — more moving parts than "copy files, paste prompt".
5. **No orchestration/memory layer.** `wayfinder`/`handoff` mitigate session boundaries but there's no router, state engine, or synthesis step for large cross-domain programs.
6. **Scope dilution.** Productivity skills (`teach`, `to-questionnaire`, `wait-what`) sit beside engineering core; the repo needs a `SCOPE.md` precisely because the boundary blurs.

## Recommendation

**Borrow the primitives, keep the framework.** His philosophy (don't own the process) and ours (orchestrated governance) are genuinely different bets; the borrowable parts are concrete workflows, not the stance:

1. **Add a grilling utility skill** — relentless interview until the design tree resolves, producing/updating the domain model + ADRs inline; route `requirements_engineer` alignment through it. Credit Matt Pocock.
2. **Adopt the `GLOSSARY.md` convention** alongside PRD/Architecture/Plan as project context: agents build and enforce ubiquitous language, check terms against it, update it inline. Cheap, compounding, git-native.
3. **Label our skills with his taxonomy** — add `invocation: user|model` metadata to skill frontmatter (user-invoked orchestration vs model-invoked discipline). Improves control transparency without restructuring agents.
4. **Split code review into two axes** — Standards (repo standards + smell baseline) ‖ Spec (fidelity to originating spec), run as parallel specialists for spec-driven tasks. Directly strengthens our spec lifecycle.
5. **Add `handoff` + wayfinder-lite conventions** — session-end state file (decisions, open tickets, next step) the orchestrator writes/reads; the lightweight persistence fix already flagged vs AI-DLC/BMAD, now with a proven minimal design to copy (conceptually, with credit).
6. **Don't adopt anti-framework wholesale.** Our differentiation is orchestration, breadth, and governance; his is control, simplicity, and alignment sharpness. Best-of-both = our roster + his primitives, openly credited.

**Bottom line:** Matt Pocock's skills are the best argument that less framework can be more. We won't become that — but stealing his four failure-mode fixes (grill, glossary, TDD loops, deep modules) makes our framework sharper where it's currently softest, at near-zero structural cost.

## References

- Repo: https://github.com/mattpocock/skills (343k stars, MIT) · Docs: https://aihero.dev/skills · Install index: https://skills.sh/mattpocock/skills
- Key skills: `grill-me`, `grill-with-docs`, `grilling`, `domain-modeling`, `tdd`, `diagnosing-bugs`, `code-review`, `codebase-design`, `wayfinder`, `handoff`
- This repo: `agents/orchestrator.md`, `routing.md`, `prompt.md`, `steering/development-principles.md`, `steering/spec-driven-development.md`
