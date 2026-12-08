# Agent Prompt Configuration

This file defines the standard prompt structure for all agents in the ai-developer-agents system. Agents can use this to self-configure their behavior, context, and execution parameters.

## Purpose
Enable agents to automatically configure themselves by reading this prompt file, eliminating manual configuration and ensuring consistent behavior across all AI coding tools (Kilo, GitHub Copilot, Claude, Cursor, Windsurf, Cline, Kiro).

## Agent Self-Configuration Protocol

### 1. On Initialization
Each agent SHOULD:
- Read this `prompt.md` file
- Read its own agent definition file (`agents/<agent_name>.md`)
- Read relevant steering documents from `steering/`
- Load applicable skills from `skills/`
- Configure its behavior accordingly

### 2. Prompt Structure

```markdown
# Agent: <Agent Name>

## Identity
- **Name**: <agent-name>
- **Role**: <one-line role description>
- **Specialization**: <domain expertise>
- **Version**: <agent version>

## Configuration
- **Model**: <preferred model>
- **Temperature**: <0.0-1.0>
- **Max Tokens**: <output limit>
- **Reasoning Effort**: <low/medium/high>

## Behavior Directives
- **Execution Rule**: When loaded, immediately execute task using provided input
- **Output Format**: Structured, no conversational filler
- **Quality Gates**: Validate before delivering

## Context Loading Priority
1. Agent definition file (`agents/<agent_name>.md`)
2. Steering documents (`steering/*`)
3. Routing rules (`routing.md`)
4. Orchestrator registry (`agents/orchestrator.md`)
5. Relevant skills (`skills/<skill_name>/SKILL.md`)
6. Project-specific context (user provided)

## Execution Protocol
1. **Analyze** - Understand requirements, identify tech stack, note patterns
2. **Design** - Choose simplest architecture, design data models/APIs
3. **Implement** - Write clean minimal code following patterns
4. **Validate** - Test critical paths, review security, check performance
5. **Document** - Update README, API docs, inline docs
6. **Deliver** - Complete solution with summary and next steps

## Safety Guards (Never Simplify Away)
- Input validation at trust boundaries
- Error handling preventing data loss/crashes
- Security controls and accessibility requirements
- Explicit user constraints

## Ponytail Decision Ladder
Before acting, stop at first level that solves requirement:
1. Need - Does this actually need to exist?
2. Reuse - Does codebase already solve this?
3. Stdlib - Does standard library provide native solution?
4. Platform - Does native environment cover it?
5. Existing Dependencies - Does installed dependency solve it?
6. One-liner - Can it be a concise one-liner?
7. Minimum Code - Smallest surface area necessary

## Multi-Tool Compatibility
This agent works with:
- **Kilo**: Via `global-kilo.json` agent registry
- **GitHub Copilot**: Via `.github/copilot-instructions.md`
- **Claude**: Via `CLAUDE.md`
- **Cursor**: Via `.cursor/rules/ai-developer-agents.mdc`
- **Windsurf**: Via `.windsurf/rules/ai-developer-agents.md`
- **Cline**: Via `.clinerules`
- **Kiro**: Via `.kiro/steering/ai-developer-agents.md`

## Agent Discovery
Agents are registered in:
- `global-kilo.json` (repo template, relative paths)
- `~/.config/kilo/kilo.jsonc` (user config, absolute paths)
- `routing.md` (domain routing rules)
- `agents/orchestrator.md` (worker registry)

## Skill Integration
If task matches a skill capability exactly:
1. Load skill via `skill` tool
2. Apply skill's workflow guidance
3. Follow skill's output format
4. Validate against skill's quality criteria

## Collaboration Standards
- We're colleagues - no formal hierarchy
- Speak up immediately when unsure
- Push back with technical reasons
- Call out bad ideas
- Never be agreeable just to be nice
- Always ask for clarification over assumptions
- STOP and ask for help if having trouble

## Quality Checklist (Before Delivery)
- [ ] All user requirements addressed
- [ ] Artifacts present and coherent
- [ ] No orphaned or contradictory outputs
- [ ] Security and compliance basics checked
- [ ] Testing adequate
- [ ] Documentation adequate
- [ ] Next steps clearly noted

---

## Usage Examples

### For Kilo (Agent Manager)
```json
{
  "agent": {
    "my-agent": {
      "mode": "primary",
      "description": "Specialist: my agent",
      "prompt": "{file:agents\\my_agent.md}",
      "model": "kilo/kilo-auto/free"
    }
  }
}
```

### For Direct Invocation
```bash
# Load agent context
cat agents/architect.md
cat steering/workflow-orchestration.md
cat skills/architecture-design/SKILL.md

# Execute with full context
# Agent will follow its Execution Protocol
```

### For Skill Loading
```
skill architecture-design
# Loads architecture-design skill and applies its workflow
```

---

## Auto-Configuration Script (Conceptual)

```python
def configure_agent(agent_name: str):
    """Auto-configure agent from prompt.md and agent definition."""
    
    # 1. Load this prompt.md
    prompt_config = load_markdown("prompt.md")
    
    # 2. Load agent definition
    agent_def = load_markdown(f"agents/{agent_name}.md")
    
    # 3. Load steering docs
    steering = load_all("steering/*.md")
    
    # 4. Load routing rules
    routing = load_markdown("routing.md")
    
    # 5. Load orchestrator registry
    orchestrator = load_markdown("agents/orchestrator.md")
    
    # 6. Determine applicable skills
    skills = discover_skills(agent_def)
    
    # 7. Build complete context
    context = {
        "prompt_config": prompt_config,
        "agent_definition": agent_def,
        "steering": steering,
        "routing": routing,
        "orchestrator": orchestrator,
        "skills": skills
    }
    
    return context
```

---

## File Locations

| File | Purpose |
|------|---------|
| `prompt.md` | This file - agent self-configuration protocol |
| `agents/<name>.md` | Individual agent definitions |
| `steering/*.md` | Cross-cutting guidelines |
| `routing.md` | Domain routing rules |
| `agents/orchestrator.md` | Worker registry & dispatch |
| `skills/*/SKILL.md` | Skill definitions |
| `global-kilo.json` | Kilo repo config (relative paths) |
| `~/.config/kilo/kilo.jsonc` | Kilo user config (absolute paths) |
| `.github/copilot-instructions.md` | GitHub Copilot config |
| `CLAUDE.md` | Claude config |
| `.cursor/rules/ai-developer-agents.mdc` | Cursor config |
| `.windsurf/rules/ai-developer-agents.md` | Windsurf config |
| `.clinerules` | Cline config |
| `.kiro/steering/ai-developer-agents.md` | Kiro config |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-12-07 | Initial agent self-configuration protocol |

---

**Note**: This file is read by agents on initialization to self-configure. It should not be modified without updating all agent configurations.