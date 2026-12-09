# Per-Agent AI Model Configuration Examples

## Concept Overview

This framework is **tool-agnostic** and **model-agnostic**. Agent definitions (`.md` files in `agents/`) are independent of the underlying AI model. Model selection is a capability of the **host tool**, not the agent definition.

| Concept | Description |
|---------|-------------|
| **AI Coding Tool** | IDE/extension (GitHub Copilot, Claude Code, Cursor, Kiro, Windsurf, Kilo, Cline) |
| **AI Model Provider** | Company providing models (Anthropic, OpenAI, Google, etc.) |
| **AI Model** | Specific version (Claude Opus 4.1, GPT-5.4, Gemini 2.5 Pro) |
| **Agent Definition** | Markdown prompt defining role, behavior, output format |
| **Per-Agent Model Config** | Optional capability to assign different models per agent |

---

## Tool Comparison Summary

| Tool | Per-Agent Model Support | Config Mechanism | Auto/Manual |
|------|------------------------|------------------|-------------|
| **GitHub Copilot** | ✅ Native | `.github/agents/*.agent.md` frontmatter `model:` | Auto |
| **Claude Code** | ✅ Native | `.claude/agents/*.md` frontmatter `model:` | Auto |
| **Kiro** | ✅ Native | `.kiro/agents/*.md` frontmatter `model:` | Auto |
| **Kilo** | ✅ Native | `kilo.jsonc` → `agent.<name>.model` | Auto |
| **Cursor** | ⚠️ Not verified | Manual model selector | Manual |
| **Windsurf** | ⚠️ Limited | Manual in Cascade | Manual |
| **Cline** | ⚠️ Workflow-based | Separate CLI configs | Manual |

---

## Model Mapping Examples (Illustrative)

| Agent | Example Provider | Example Model | Rationale |
|-------|------------------|---------------|-----------|
| Orchestrator | Anthropic | Claude Opus | Complex reasoning, synthesis |
| Architecture Reviewer | Anthropic | Claude Opus | Deep architectural analysis |
| Security Auditor | Anthropic | Claude Opus | Security reasoning |
| Code Reviewer | Anthropic | Claude Sonnet | Balanced code analysis |
| Developer Agent | OpenAI | GPT-5.4 | Implementation speed |
| Test Writer | Google | Gemini Flash | Fast test generation |
| Documentation Agent | Anthropic | Claude Haiku | Fast, concise docs |
| General Engineer | OpenAI | GPT-5.4 | General purpose |

---

## GitHub Copilot

**Prerequisites**: Copilot subscription, VS Code/JetBrains  
**Config Location**: `.github/agents/<name>.agent.md`

```markdown
---
name: code-reviewer
description: Reviews code quality and correctness
model: claude-sonnet-4.6
---

Review code for correctness, maintainability, security, and test coverage.
```

**Models**: `claude-sonnet-4.6`, `claude-opus-4.1`, `gpt-5.4`, `gemini-2.5-pro` (must match Copilot catalog)  
**Invoke**: `@code-reviewer` in Copilot Chat  
**Verify**: Model indicator in Copilot Chat  
**Fallback**: Workspace default if `model` omitted  
**Reference**: https://docs.github.com/en/copilot/reference/custom-agents-configuration

---

## Claude Code

**Prerequisites**: Claude Code CLI, Anthropic API access  
**Config Location**: `.claude/agents/<name>.md`

```markdown
---
name: code-reviewer
description: Reviews code quality
model: sonnet
---

You are an expert code reviewer.
```

**Models**: `sonnet`, `opus`, `haiku` (aliases resolve per environment)  
**Invoke**: `/agent code-reviewer`  
**Verify**: `claude agents list`  
**Fallback**: Environment default  
**Reference**: https://code.claude.com/docs/en/sub-agents

---

## Kiro

**Prerequisites**: Kiro extension  
**Config Location**: `.kiro/agents/<name>.md`

```markdown
---
name: backend-dev
description: Backend development specialist
model: claude-sonnet-4.6
tools: ["read", "write", "shell"]
---

You are a backend development specialist.
```

**Models**: Supported Claude models per Kiro catalog  
**Invoke**: Select in Kiro UI  
**Verify**: Agent panel details  
**Fallback**: Workspace default  
**Reference**: https://kiro.dev/docs/custom-agents/configuration-reference/

---

## Kilo

**Prerequisites**: Kilo extension, configured provider  
**Config Location**: `~/.config/kilo/kilo.jsonc` (user) or `global-kilo.json` (repo)

```jsonc
{
  "agent": {
    "code-reviewer": {
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-20250514",
      "prompt": "You are a specialized code reviewer."
    },
    "architect": {
      "mode": "primary",
      "model": "anthropic/claude-opus-4-1",
      "variant": "high"
    }
  }
}
```

**Models**: Any via configured provider (`kilo models` to list)  
**Invoke**: `/agent code-reviewer` or Orchestrator dispatch  
**Verify**: Agent Manager session shows model  
**Fallback**: Top-level `model` field  
**Reference**: https://kilo.ai/docs/customize/custom-subagents

---

## Windsurf

**Prerequisites**: Windsurf IDE, Cascade access  
**Config**: Manual in Cascade model selector

**Workflow**:
1. Open Cascade panel
2. Click model selector
3. Choose model for task
4. Load agent instructions in chat

**Note**: Manual selection only. Native agent binding not verified.  
**Reference**: https://docs.windsurf.com/windsurf/models

---

## Cursor

**Prerequisites**: Cursor IDE  
**Config**: Manual in model picker

**Workflow**:
1. Load agent instructions (`@orchestrator.md`)
2. Open model selector in Cursor Chat
3. Choose model for task
4. Execute

**Note**: Not automatic per-agent without official verification.  
**Reference**: https://docs.cursor.com/

---

## Cline

**Prerequisites**: Cline VS Code extension, API keys  
**Config**: Separate CLI configs (`~/.cline-opus`, `~/.cline-sonnet`, etc.)

```bash
cline --config ~/.cline-opus "Review the architecture"
cline --config ~/.cline-sonnet "Implement the solution"
cline --config ~/.cline-haiku "Summarize the changes"
```

**Note**: Multi-model via separate invocations, not automatic per-agent binding.  
**Reference**: https://docs.cline.bot/cli/samples/model-orchestration

---

## Orchestrator Integration

```mermaid
flowchart LR
    User[User Request] --> Orch[Orchestrator<br/><small>agent definition in repo</small>]
    Orch --> Select[Agent Selection<br/><small>routing.md in repo</small>]
    Select --> Model[Model Resolution<br/><small>HOST TOOL CAPABILITY</small>]
    Model --> Agent[Specialized Agent<br/><small>agent definition in repo</small>]
    Agent --> Synth[Result Synthesis<br/><small>Orchestrator in repo</small>]
    Synth --> Deliver[Final Deliverable]

    classDef repo fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef tool fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,stroke-dasharray: 5 5;
    class Orch,Select,Agent,Synth repo;
    class Model tool;
```

- **Green (repo)**: Agent definitions, routing, orchestration, synthesis
- **Orange dashed (tool)**: Model resolution, per-agent binding, switching
- **Not implemented**: Automatic model routing (host tool feature)

---

## Benefits
- **Task-optimized**: Stronger models for architecture/security, faster for implementation/tests
- **Cost optimization**: Match model capability to task complexity
- **Quality**: Specialized models excel at their domains
- **Flexibility**: Change models without changing agent definitions

## Optional Configuration
Per-agent model selection is **entirely optional**. All agents work with your tool's default model.