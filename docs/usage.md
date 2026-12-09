# Agent Usage Guide

This guide shows how to load and use the AI Developer Agents in popular AI coding tools and extensions.

## Table of Contents

1. [General Concept](#general-concept)
2. [GitHub Copilot & GitHub Tools](#github-copilot--github-tools)
3. [Claude Code](#claude-code)
4. [Cursor](#cursor)
5. [Kiro](#kiro)
6. [Windsurf](#windsurf)
7. [Kilo](#kilo)
8. [Cline](#cline)
9. [Best Practices](#best-practices)
10. [Troubleshooting](#troubleshooting)
11. [Configuring Per-Agent AI Models](#configuring-per-agent-ai-models)

---

## General Concept

All agents in this repository are **markdown files** (`.md`) that contain:
- A **system prompt** that defines the AI's role, expertise, and behavior
- An **output format** that structures the AI's responses
- **Input guidance** that tells users what to provide

To use any agent, you need to:
1. **Copy the contents** of the `.md` file
2. **Paste it** into your AI tool's system prompt, instructions, or project rules area
3. **Provide your task input** as you normally would

The AI will then "become" that agent and respond according to its specialized instructions.

---

## GitHub Copilot & GitHub Tools

### GitHub Copilot (VS Code / JetBrains)

GitHub Copilot supports project-level instructions through a special file.

#### How to Load Agents

1. In your repository, create `.github/copilot-instructions.md`.
2. Paste the contents of your chosen agent file.
3. Commit the file.
4. Copilot will automatically use these instructions as project context.

**Note**: Only one set of instructions can be active at a time. For multi-agent workflows, use the Orchestrator agent.

#### Example
```bash
# Create Copilot instructions
mkdir -p .github
cp agents/orchestrator.md .github/copilot-instructions.md
git add .github/copilot-instructions.md
git commit -m "Add Copilot instructions for project"
```

### GitHub Actions (CI Validation)

The repository includes a GitHub Actions workflow that validates all agent files on every PR.

#### How It Works
- Triggered on: PRs that modify `agents/**/*.md`, `scripts/**`, or `.github/workflows/**`
- Runs: `python scripts/validate_agents.py`
- Fails the check if any agent file is malformed

#### Viewing Results
1. Go to your repository on GitHub.
2. Click **Actions** tab.
3. Click on the latest workflow run.
4. Check the validation results.

### GitHub Issues & PRs

- Use `.github/ISSUE_TEMPLATE/new-agent.md` to propose new agents.
- Use `.github/pull_request_template.md` when submitting agent changes.

---

## Claude Code

Claude Code is Anthropic's CLI for agentic coding with native subagent support.

### How to Load Agents

#### Option 1: Project-Level Subagents (Recommended)
1. Create a `.claude/agents/` directory in your project.
2. Copy agent `.md` files into `.claude/agents/`.
3. Add frontmatter with `model:` property for per-agent model selection.
4. Claude Code automatically discovers and loads these subagents.

```bash
mkdir -p .claude/agents
cp agents/orchestrator.md .claude/agents/
```

#### Option 2: Global Subagents
1. Create `~/.claude/agents/` directory.
2. Copy agent files there for cross-project availability.

#### Option 3: Conversation-Level Prompt
1. Start a new conversation in the project.
2. Paste the agent contents at the start of your message.
3. Follow with your task.

### Per-Agent Model Configuration (Claude Code)

Claude Code supports native per-subagent model selection via frontmatter.

**Example** (`.claude/agents/code-reviewer.md`):
```markdown
---
name: code-reviewer
description: Reviews code quality
model: sonnet
---

You are an expert code reviewer.
```

**Model Aliases**: `sonnet`, `opus`, `haiku` (resolve to configured versions in your environment)

**How to Invoke**: Use `/agent code-reviewer` in Claude Code

**Verify**: Run `claude agents list` to see configured models and their assigned models

**Default/Fallback**: If `model` omitted, uses environment default model

### Recommended Setup
- Create project subagents for all agents you use regularly
- Set the **Orchestrator** as a subagent for general tasks
- Reference other subagents in your prompts: *"Use the database_expert agent to design the schema..."*

### Pro Tip
Claude Code maintains **persistent context** across subagent invocations. Subagents can use tools and return structured results to the main agent.

---

## Cursor

Cursor is an AI-first code editor with built-in support for custom rules.

### How to Load Agents

#### Option 1: Project Rules (Recommended)
1. Open your project in Cursor.
2. Create a `.cursor/rules/` directory.
3. Copy agent `.md` files into `.cursor/rules/`.
4. Cursor automatically detects and loads these rules.

```bash
mkdir -p .cursor/rules
cp agents/orchestrator.md .cursor/rules/
```

#### Option 2: Global Rules
1. Open Cursor Settings.
2. Go to **Rules** or **AI Rules**.
3. Paste agent contents.
4. These apply to all projects.

#### Option 3: Chat Instructions
1. Open Cursor Chat (`Cmd+L` / `Ctrl+L`).
2. Click the **@** symbol or instructions icon.
3. Paste the agent contents.

### Using Multiple Agents
Cursor supports multiple rule files. You can:
- Keep `orchestrator.md` as a project rule for general tasks
- Load specialist agents in chat when needed for specific tasks

### Pro Tip
Use **@-mentions** in Cursor Chat to reference specific files or rules:
```
@orchestrator.md Build a REST API for a todo app
```

### Per-Agent Model Configuration (Cursor)

**Status**: ⚠️ Independent per-agent model configuration not verified from official documentation.

**Current Workflow**:
1. Load agent instructions (e.g., `@orchestrator.md`)
2. Open model selector in Cursor Chat
3. Choose model for current task
4. Execute task

**Workflow Example**:
- Load architecture agent instructions
- Select model for architecture analysis
- Load developer agent instructions
- Select model for implementation

**Note**: Do not present this as automatic per-agent model switching without confirming your installed Cursor version supports it. Check [Cursor Documentation](https://docs.cursor.com/) for latest capabilities.

---

## Kiro

Kiro is AWS's AI-powered development environment with native custom agent support.

### How to Load Agents

#### Option 1: Project Agents (Recommended)
1. Create a `.kiro/agents/` directory in your project.
2. Create one `.md` file per agent with frontmatter.
3. Kiro automatically discovers and loads these agents.

```bash
mkdir -p .kiro/agents
# Create agent files with frontmatter (see Per-Agent Model Configuration below)
```

#### Option 2: Steering Rules
1. Use the provided `.kiro/steering/ai-developer-agents.md` which references agent definitions.
2. This loads agent context without per-agent model config.

### Per-Agent Model Configuration (Kiro)

Kiro supports native per-agent model selection via agent frontmatter.

**Prerequisites**: Kiro extension installed

**Configuration Location**: `.kiro/agents/<agent-name>.md`

**Step-by-Step**:
1. Create `.kiro/agents/` directory
2. Create one `.md` file per agent
3. Add frontmatter with `model:` property
4. Include agent prompt content and tool declarations

**Example** (`.kiro/agents/backend-dev.md`):
```markdown
---
name: backend-dev
description: Backend development specialist
model: claude-sonnet-4.6
tools: ["read", "write", "shell"]
---

You are a backend development specialist.
```

**Model Provider Examples**: Supported Claude models per Kiro catalog

**How to Invoke**: Select agent in Kiro UI

**Verify**: Check agent details in Kiro agent panel

**Default/Fallback**: If `model` omitted, inherits workspace default

---

## Windsurf

Windsurf is an AI-powered IDE with support for custom rules and instructions.

### How to Load Agents

#### Option 1: Project Rules (Recommended)
1. Open your project in Windsurf.
2. Create a `.windsurf/rules/` directory.
3. Copy agent `.md` files into `.windsurf/rules/`.
4. Windsurf automatically loads these rules.

```bash
mkdir -p .windsurf/rules
cp agents/orchestrator.md .windsurf/rules/
```

#### Option 2: Global Rules
1. Open Windsurf Settings.
2. Navigate to **Rules** or **AI Rules**.
3. Paste agent contents.
4. These apply to all projects.

#### Option 3: Chat Instructions
1. Open Windsurf Chat.
2. Paste the agent contents in the chat input.
3. Windsurf will follow these instructions for the conversation.

### Using Multiple Agents
Windsurf supports multiple rule files. You can:
- Set `orchestrator.md` as a project rule
- Load specialist agents in chat when needed

### Per-Agent Model Configuration (Windsurf)

**Status**: ⚠️ Model switching verified; independent model pinning for each custom agent not established.

**Current Workflow** (Manual Model Selection):
1. Open Cascade panel
2. Click model selector
3. Choose model for current task
4. Load agent instructions in chat

**Workflow Example**:
- Select a Claude model for architecture review
- Switch to a GPT model for implementation
- Select another available model for documentation

**Note**: Document this as manual model selection unless native agent-specific model binding is verified in your Windsurf version. Check [Windsurf Models Documentation](https://docs.windsurf.com/windsurf/models) for latest capabilities.

---

## Kilo

Kilo is an AI coding agent with native per-agent model configuration and Agent Manager.

### How to Load Agents

#### Option 1: Workspace Rules
1. Create a `.kilo/rules/` directory in your project.
2. Copy agent `.md` files into `.kilo/rules/`.
3. Configure `kilo.jsonc` to load them.

```bash
mkdir -p .kilo/rules
cp agents/orchestrator.md .kilo/rules/
```

#### Option 2: User Config (Recommended for Agent Manager)
1. Edit `~/.config/kilo/kilo.jsonc` (or `global-kilo.json` for repo template).
2. Configure `instructions` array to include agent/steering paths.
3. Configure `agent` entries with per-agent models.

### Per-Agent Model Configuration (Kilo)

Kilo supports native per-agent model configuration in its config file.

**Prerequisites**: Kilo extension, configured provider (Kilo Gateway or direct)

**Configuration Location**: `~/.config/kilo/kilo.jsonc` (user) or `global-kilo.json` (repo template)

**Step-by-Step**:
1. Open Kilo config file
2. Add `agent.<name>.model` entries under `agent` object
3. Optionally add `variant` for reasoning effort
4. Restart Kilo

**Example** (`kilo.jsonc`):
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

**Model Provider Examples**: Any model available through configured provider (use `kilo models` to list)

**How to Invoke**: Use `/agent code-reviewer` or let Orchestrator dispatch

**Verify**: Check Agent Manager session shows model

**Default/Fallback**: Inherits top-level `model` field if per-agent omitted

---

## Cline

Cline is a VS Code extension that brings AI coding assistance with support for custom prompts and multi-model workflows.

### How to Load Agents

#### Option 1: Chat Prompt
1. Open Cline in VS Code.
2. Click the **prompt** or **instructions** button.
3. Paste the agent contents.
4. Start your task.

#### Option 2: Project-Level Instructions
1. Create a `.cline/` directory in your project.
2. Create `.cline/instructions.md` or similar.
3. Paste the agent contents.
4. Cline may automatically detect these (check Cline's documentation for exact behavior).

#### Option 3: VS Code Settings
1. Open VS Code Settings (`Ctrl+,` / `Cmd+,`).
2. Search for "Cline" or "Cline Instructions".
3. Paste the agent contents in the instructions field.

### Per-Agent Model Configuration (Cline)

**Status**: ⚠️ Multi-model workflow via separate CLI configurations; no automatic binding to markdown agent definitions.

Cline supports different models for different workflow phases using separate CLI configurations.

**Example Workflow**:
```bash
cline --config ~/.cline-opus "Review the architecture"
cline --config ~/.cline-sonnet "Implement the solution"
cline --config ~/.cline-haiku "Summarize the changes"
```

**Note**: This is a multi-model workflow example, not proof that Cline automatically binds models to your Markdown agent definitions. Each config file (`~/.cline-opus`, etc.) contains provider/model settings for that workflow phase.

**Model Provider Examples**: Per config file (Anthropic, OpenAI, Google)

**How to Invoke**: Run Cline with desired config, then load agent in chat

**Verify**: Check Cline status bar model indicator

**Default/Fallback**: Per config file

### Recommended Setup
```bash
# Create Cline project instructions
mkdir -p .cline
cp agents/orchestrator.md .cline/instructions.md
```

### Pro Tip
Cline works best when you provide **context** along with the agent prompt:
1. Load the agent instructions.
2. Open the relevant files in VS Code.
3. Cline will use both the agent instructions and your open files as context.

---

## Best Practices

### 1. Start with the Orchestrator
For any non-trivial task, start with `agents/orchestrator.md`. It will automatically delegate to the right specialists.

### 2. Provide Good Context
The better your input, the better the output. Include:
- Project structure and tech stack
- Existing code examples
- Specific requirements and constraints
- Any relevant documentation

### 3. Use the Right Tool for the Job
| Task | Recommended Agent |
|------|-------------------|
| Solo project / everything at once | `general_engineer.md` |
| Debugging a bug or crash | `debugger.md` |
| Refactoring legacy code | `refactoring_specialist.md` |
| Deep security assessment / pentesting | `cyber_security_expert.md` |
| Marketing, sales docs, PPTs, content scraping | `business_documentation_specialist.md` |
| Building something new (team mode) | `orchestrator.md` |
| Reviewing code | `code_reviewer.md` |
| Designing a system | `architecture_reviewer.md` |
| Writing tests | `test_writer.md` |
| Designing a database | `database_expert.md` |
| Security check | `security_auditor.md` |
| Performance issues | `performance_analyst.md` |
| API design | `api_specialist.md` |
| Frontend review | `frontend_reviewer.md` |
| IoT/edge systems | `iot_protocol_specialist.md` |
| Infrastructure review | `devops_reviewer.md` |
| Integration review | `integration_reviewer.md` |

### 4. Validate Agents Locally
Before committing or sharing:
```bash
python scripts/validate_agents.py
```

### 5. Customize for Your Stack
Feel free to modify agents to match your tech stack:
- Add your company's coding standards
- Include domain-specific requirements
- Adjust evaluation criteria for your use case

---

## Steering Files

The `steering/` directory contains generic, platform-agnostic handler files that encode reusable patterns for task execution, validation, security, and workflow orchestration.

### What Are Steering Files?

Steering files are **shared behavioral templates** that agents can reference to ensure consistent execution across different AI tools and runtimes. They cover:
- Task execution phases and decision guidance
- Validation principles for requirements, architecture, code, APIs, and deployments
- Secure coding guidelines
- Workflow orchestration patterns
- Technical writing standards
- Version control practices
- Implementation pitfalls to avoid

### How to Use Steering Files

#### Option 1: Include in Agent Prompts
Paste the relevant steering file content into an agent's system prompt when you want that agent to follow a specific protocol:

```text
# Agent: Coding Expert

## Execution Protocol
[Paste contents of steering/task-execution.md here]

## Role
...
```

#### Option 2: Load as Project Rules
Copy steering files into your AI tool's rules directory so they apply globally:

```bash
# Cursor
mkdir -p .cursor/rules
cp steering/*.md .cursor/rules/

# Kilo
mkdir -p .kilo/rules
cp steering/*.md .kilo/rules/
```

#### Option 3: Reference in Orchestrator
The Orchestrator can load steering files as context when dispatching tasks that require specific protocols:

```text
User: "Implement a secure payment feature with full validation."
Orchestrator: Loads steering/task-execution.md and steering/secure-coding.md as context, then dispatches to developer_agent and security_auditor.
```

### Available Steering Files

| File | Purpose |
|------|---------|
| `task-execution.md` | 6-phase execution protocol: Analyze, Design, Implement, Validate, Document, Deliver |
| `validation.md` | Validation principles for requirements, architecture, code, APIs, and deployments |
| `secure-coding.md` | Authentication, input validation, data protection, error handling, and dependency security |
| `workflow-orchestration.md` | Patterns for coordinating multi-agent workflows |
| `collaboration.md` | Guidelines for agent-to-agent communication and context sharing |
| `development-principles.md` | Core software engineering principles and best practices |
| `technical-writing.md` | Standards for documentation, API specs, and inline comments |
| `version-control.md` | Git workflow, commit conventions, and branch management |
| `implementation-pitfalls.md` | Common mistakes and anti-patterns to avoid |

### Pro Tip
Steering files are designed to be **tool-agnostic**. Use them to standardize how agents execute tasks regardless of whether you're using Cursor, Claude, Copilot, Kilo, Cline, or Windsurf.

---

## Configuring Per-Agent AI Models

This section provides detailed setup for each coding tool, working configuration examples, provider-specific examples, verification steps, troubleshooting, and official references.

### Concept Overview

This framework is **tool-agnostic** and **model-agnostic**. Agent definitions (the `.md` files in `agents/`) are independent of the underlying AI model. The AI coding tool you use determines whether per-agent model selection is supported and how it is configured.

| Concept | Description |
|---------|-------------|
| **AI Coding Tool** | The IDE/extension you run agents in (GitHub Copilot, Claude Code, Cursor, Kiro, Windsurf, Kilo, Cline) |
| **AI Model Provider** | The company providing models (Anthropic, OpenAI, Google, etc.) |
| **AI Model** | A specific model version (e.g., Claude Opus 4.1, GPT-5.4, Gemini 2.5 Pro) |
| **Agent Definition** | The markdown prompt that defines the agent's role, behavior, and output format |
| **Agent Orchestration** | How the Orchestrator coordinates multiple agents to complete complex tasks |
| **Per-Agent Model Configuration** | Optional capability to assign different models to different agents, where supported by the coding tool |

Agent definitions remain the same regardless of which model executes them. Model selection is a capability of the **host tool**, not the agent definition.

### Model Mapping Example

The following table shows illustrative examples of how different agents might pair with different models. These are **examples only** — not mandatory or universally supported configurations. Actual support depends on your coding tool and available model catalog.

| Agent | Example Model Provider | Example Model |
|-------|------------------------|---------------|
| Orchestrator | Anthropic | Claude Opus |
| Architecture Reviewer | Anthropic | Claude Opus |
| Developer Agent | OpenAI | GPT |
| Code Reviewer | Anthropic | Claude Sonnet |
| Test Writer | Google | Gemini Flash |
| Security Auditor | Anthropic | Claude Opus |
| Documentation Agent | Anthropic | Claude Haiku |
| General Engineer | OpenAI | GPT |

### Tool Comparison Summary

| AI Coding Tool | Native Per-Agent Model Support | Configuration Mechanism | Automatic vs Manual |
|----------------|-------------------------------|------------------------|---------------------|
| **GitHub Copilot** | ✅ Yes | Custom agent profile frontmatter in `.github/agents/*.agent.md` | Automatic per agent |
| **Claude Code** | ✅ Yes | Subagent frontmatter in `.claude/agents/*.md` | Automatic per subagent |
| **Cursor** | ⚠️ Not verified | Manual model selector | Manual |
| **Kiro** | ✅ Yes | Agent frontmatter in `.kiro/agents/*.md` | Automatic per agent |
| **Windsurf** | ⚠️ Limited | Manual model selector in Cascade | Manual |
| **Kilo** | ✅ Yes | `agent.<name>.model` in `kilo.jsonc` | Automatic per agent |
| **Cline** | ⚠️ Workflow-based | Separate CLI configs per workflow | Manual (separate invocations) |

### Detailed Configuration by Tool

#### GitHub Copilot

**Prerequisites**: GitHub Copilot subscription, VS Code or JetBrains IDE

**Configuration Location**: `.github/agents/<agent-name>.agent.md`

**Step-by-Step**:
1. Create `.github/agents/` directory in your repository
2. Create one `.agent.md` file per agent you want to configure
3. Add frontmatter with `model:` property
4. Reference the agent definition for prompt content

**Example** (`.github/agents/code-reviewer.agent.md`):
```markdown
---
name: code-reviewer
description: Reviews code quality and correctness
model: claude-sonnet-4.6
---

Review code for correctness, maintainability,
security, and test coverage.
```

**Model Provider Examples**: `claude-sonnet-4.6`, `claude-opus-4.1`, `gpt-5.4`, `gemini-2.5-pro` (must match Copilot catalog)

**How to Invoke**: Use `@code-reviewer` in Copilot Chat

**Verify**: Check Copilot Chat model indicator shows selected model

**Default/Fallback**: If `model` omitted, inherits workspace default

**Official Reference**: https://docs.github.com/en/copilot/reference/custom-agents-configuration

---

#### Claude Code

**Prerequisites**: Claude Code CLI installed, Anthropic API access

**Configuration Location**: `.claude/agents/<agent-name>.md`

**Step-by-Step**:
1. Create `.claude/agents/` directory
2. Create one `.md` file per subagent
3. Add frontmatter with `model:` property (aliases: `sonnet`, `opus`, `haiku`)
4. Include agent prompt content

**Example** (`.claude/agents/code-reviewer.md`):
```markdown
---
name: code-reviewer
description: Reviews code quality
model: sonnet
---

You are an expert code reviewer.
```

**Model Provider Examples**: `sonnet`, `opus`, `haiku` (aliases resolve to configured versions)

**How to Invoke**: Use `/agent code-reviewer` in Claude Code

**Verify**: Run `claude agents list` to see configured models

**Default/Fallback**: If `model` omitted, uses environment default model

**Official Reference**: https://code.claude.com/docs/en/sub-agents

---

#### Kiro

**Prerequisites**: Kiro extension installed

**Configuration Location**: `.kiro/agents/<agent-name>.md`

**Step-by-Step**:
1. Create `.kiro/agents/` directory
2. Create one `.md` file per agent
3. Add frontmatter with `model:` property
4. Include agent prompt content and tool declarations

**Example** (`.kiro/agents/backend-dev.md`):
```markdown
---
name: backend-dev
description: Backend development specialist
model: claude-sonnet-4.6
tools: ["read", "write", "shell"]
---

You are a backend development specialist.
```

**Model Provider Examples**: Supported Claude models per Kiro catalog

**How to Invoke**: Select agent in Kiro UI

**Verify**: Check agent details in Kiro agent panel

**Default/Fallback**: If `model` omitted, inherits workspace default

**Official Reference**: https://kiro.dev/docs/custom-agents/configuration-reference/

---

#### Kilo

**Prerequisites**: Kilo extension, configured provider (Kilo Gateway or direct)

**Configuration Location**: `~/.config/kilo/kilo.jsonc` (user) or `global-kilo.json` (repo template)

**Step-by-Step**:
1. Open Kilo config file
2. Add `agent.<name>.model` entries under `agent` object
3. Optionally add `variant` for reasoning effort
4. Restart Kilo

**Example** (`kilo.jsonc`):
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

**Model Provider Examples**: Any model available through configured provider (use `kilo models` to list)

**How to Invoke**: Use `/agent code-reviewer` or let Orchestrator dispatch

**Verify**: Check Agent Manager session shows model

**Default/Fallback**: Inherits top-level `model` field if per-agent omitted

**Official Reference**: https://kilo.ai/docs/customize/custom-subagents

---

#### Windsurf

**Prerequisites**: Windsurf IDE, Cascade access

**Configuration Location**: Manual selection in Cascade model selector

**Step-by-Step**:
1. Open Cascade panel
2. Click model selector
3. Choose model for current task
4. Load agent instructions in chat

**Workflow Example**:
- Select a Claude model for architecture review
- Switch to a GPT model for implementation
- Select another available model for documentation

**Note**: This is manual model selection. Native agent-specific binding not verified.

**Model Provider Examples**: Claude, GPT, SWE models in Cascade catalog

**Verify**: Model shown in Cascade header

**Default/Fallback**: Workspace default model

**Official Reference**: https://docs.windsurf.com/windsurf/models

---

#### Cursor

**Prerequisites**: Cursor IDE, available model catalog

**Configuration Location**: Manual selection in Cursor model picker

**Step-by-Step**:
1. Load agent instructions (e.g., `@orchestrator.md`)
2. Open model selector in Cursor Chat
3. Choose model for task
4. Execute task

**Workflow Example**:
- Load architecture agent instructions
- Select model for architecture analysis
- Load developer agent instructions
- Select model for implementation

**Note**: Not presented as automatic per-agent switching without official verification.

**Model Provider Examples**: Depends on Cursor catalog and subscription

**Verify**: Model shown in Cursor Chat header

**Default/Fallback**: Workspace default

**Official Reference**: https://docs.cursor.com/

---

#### Cline

**Prerequisites**: Cline VS Code extension, API keys for desired providers

**Configuration Location**: Separate CLI config files (e.g., `~/.cline-opus`, `~/.cline-sonnet`)

**Step-by-Step**:
1. Create config files for each model/workflow
2. Run Cline with specific config: `cline --config ~/.cline-opus "Review the architecture"`
3. Load agent instructions in chat

**Example Workflow**:
```bash
cline --config ~/.cline-opus "Review the architecture"
cline --config ~/.cline-sonnet "Implement the solution"
cline --config ~/.cline-haiku "Summarize the changes"
```

**Note**: Multi-model workflow via separate CLI invocations, not automatic per-agent binding.

**Model Provider Examples**: Per config file (Anthropic, OpenAI, Google)

**Verify**: Check Cline status bar model indicator

**Default/Fallback**: Per config file

**Official Reference**: https://docs.cline.bot/cli/samples/model-orchestration

---

### Orchestrator Integration

The conceptual workflow distinguishes between what this repository implements and what the host tool provides:

```mermaid
flowchart TD
    User[User Request] --> Orch[Orchestrator<br/><small>agent definition in this repo</small>]
    Orch --> Select[Agent Selection<br/><small>routing.md in this repo</small>]
    Select --> Model[Model Resolution<br/><small>HOST TOOL CAPABILITY</small>]
    Model --> Agent[Specialized Agent<br/><small>agent definition in this repo</small>]
    Agent --> Synth[Result Synthesis<br/><small>Orchestrator in this repo</small>]
    Synth --> Deliver[Final Deliverable]

    classDef repo fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef tool fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,stroke-dasharray: 5 5;
    class Orch,Select,Agent,Synth repo;
    class Model tool;
```

**Key Distinctions**:
- **Implemented in this repo** (green): Agent definitions, routing rules, orchestration logic, synthesis
- **Host tool capability** (orange, dashed): Model resolution, per-agent model binding, model switching
- **Not implemented**: Automatic model routing — this is a host tool feature where supported

The Orchestrator selects which agent definition to use. The host tool (where supported) determines which model executes that agent definition.

### Verification Steps

For each tool with native support:
1. Configure per-agent model as documented above
2. Invoke the agent
3. Check the tool's model indicator (status bar, chat header, agent panel)
4. Verify the correct model is shown for that agent

### Troubleshooting

| Issue | Possible Cause | Resolution |
|-------|----------------|------------|
| Model not changing | Config syntax error | Validate YAML/JSON syntax; check model name spelling |
| Agent not loading | Wrong directory | Verify file location matches tool's expected path |
| Model not in catalog | Provider/region mismatch | Check tool's available model catalog for your subscription |
| Fallback to default | `model` field omitted or invalid | Ensure frontmatter/config includes valid `model` property |
| Cline config ignored | Wrong config path | Use absolute path: `cline --config /full/path/to/config` |

### Official References Summary

| AI Coding Tool | Official Documentation | Per-Agent Model Verified |
|----------------|------------------------|--------------------------|
| GitHub Copilot | https://docs.github.com/en/copilot/reference/custom-agents-configuration | ✅ |
| Claude Code | https://code.claude.com/docs/en/sub-agents | ✅ |
| Cursor | https://docs.cursor.com/ | ❌ Not verified |
| Kiro | https://kiro.dev/docs/custom-agents/configuration-reference/ | ✅ |
| Windsurf | https://docs.windsurf.com/windsurf/models | ❌ Agent binding not verified |
| Kilo | https://kilo.ai/docs/customize/custom-subagents | ✅ |
| Cline | https://docs.cline.bot/cli/samples/model-orchestration | ⚠️ Workflow-based |

---

## FAQ

**Q: Which agent should I start with?**
- For complex projects, start with `orchestrator.md`. For solo work or simple tasks, use `general_engineer.md`.

**Q: Can I use multiple agents at once?**
- Yes. Use the Orchestrator to coordinate multiple agents. In chat-based tools, load one agent per conversation.

**Q: Are these agents free to use?**
- Yes. The agent definitions are open source. You only pay for the underlying AI tool usage.

**Q: Can I modify agents for my project?**
- Yes. Feel free to customize agents to match your tech stack, coding standards, and domain requirements.

**Q: How do I verify agents are formatted correctly?**
- Run `python scripts/validate_agents.py` locally. This checks required sections, headers, and file completeness.

**Q: Do agents work offline?**
- No. Agents are prompts for AI tools and require an active connection to the tool's model.

**Q: Can I use agents with multiple tools?**
- Yes. Agent `.md` files are tool-agnostic and can be loaded into Cursor, Claude, Copilot, Kilo, Cline, Windsurf, and others.

**Q: How do I add a new agent?**
- Create a new `.md` file in `agents/` following the existing format: system prompt header, Role, Task, Output Format, and Input sections.

---

## Troubleshooting

### Agent Not Loading
- **Check file format**: Ensure the `.md` file is valid markdown.
- **Check file location**: Verify the file is in the correct directory for your tool.
- **Restart the tool**: Some tools need a restart to pick up new rules.

### Agent Giving Generic Responses
- **Ensure strict mode**: All agents start with `# SYSTEM PROMPT` and strict execution rules.
- **Provide specific input**: Generic input leads to generic output.
- **Check file integrity**: Make sure the full file was copied, not just part of it.

### Multiple Agents Conflict
- **Use Orchestrator**: Let the Orchestrator coordinate multiple agents.
- **Load one at a time**: In chat-based tools, load one agent per conversation.
- **Clear instructions**: Explicitly state which agent to use when.

### CI Validation Failing
- **Check Python version**: Requires Python 3.11+
- **Install PyYAML**: `pip install pyyaml`
- **Run locally first**: `python scripts/validate_agents.py` to see exact errors

### Agent Output Is Too Long
- **Use structured output**: All agents define an output format; ask them to respect it.
- **Break into subtasks**: Let the Orchestrator split large tasks instead of one giant output.
- **Specify constraints**: Add length or section limits to your task input.

### Tool-Specific Issues

#### GitHub Copilot
- `.github/copilot-instructions.md` must be at the repo root.
- Copilot may not reload automatically; restart VS Code after changes.

#### Cursor
- Rules may not load if the `.cursor/rules/` directory is missing or misnamed.
- Ensure files have `.md` extension.

#### Claude Projects / Claude Code
- Large agent files may need to be split into multiple project knowledge files.
- Use the Instructions field for the primary agent; upload others as knowledge.

#### Kilo
- Use `.kilo/rules/*.md` for workspace rules.
- Kilo supports model selection per agent in `.kilo/config.json` or `.kilo.json`.

#### Windsurf
- Rules go in `.windsurf/rules/` at the project root.
- Global rules apply across all projects.

### Validation Errors

**"Unrecognized format"**
- The file does not start with `# SYSTEM PROMPT` and lacks YAML frontmatter.
- Ensure the agent header matches the standard format.

**"Missing required section"**
- Add the missing section: `Role`, `Task`, `Output Format`, `Input`.

**"Filename does not match agent name"**
- Rename the file to match the agent name in the frontmatter or header.

---

## Quick Reference Card

| Tool | Best Location | File Format | Auto-load? | Per-Agent Model |
|------|---------------|-------------|------------|-----------------|
| GitHub Copilot | `.github/copilot-instructions.md` / `.github/agents/*.agent.md` | Markdown | Yes | ✅ Native |
| Claude Code | `.claude/agents/*.md` | Markdown + frontmatter | Yes | ✅ Native |
| Cursor | `.cursor/rules/*.md` | Markdown | Yes | ⚠️ Not verified |
| Kiro | `.kiro/agents/*.md` / `.kiro/steering/*.md` | Markdown + frontmatter | Yes | ✅ Native |
| Windsurf | `.windsurf/rules/*.md` | Markdown | Yes | ⚠️ Manual |
| Kilo | `.kilo/rules/*.md` / `kilo.jsonc` | Markdown + JSON config | Yes | ✅ Native |
| Cline | `.cline/instructions.md` / CLI configs | Markdown | Maybe | ⚠️ Workflow-based |

---

## Need Help?

- **Getting started?** See [README.md](../README.md).
- **Agent details?** See [docs/agents.md](../docs/agents.md).
- **Adding agents?** See [CONTRIBUTING.md](../CONTRIBUTING.md).
- **Validation issues?** Run `python scripts/validate_agents.py`.
