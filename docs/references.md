# Official Documentation References

## Per-Agent Model Configuration

| AI Coding Tool | Official Documentation | Per-Agent Model Verified |
|----------------|------------------------|--------------------------|
| **GitHub Copilot** | https://docs.github.com/en/copilot/reference/custom-agents-configuration | ✅ Native |
| **Claude Code** | https://code.claude.com/docs/en/sub-agents | ✅ Native |
| **Cursor** | https://docs.cursor.com/ | ❌ Not verified |
| **Kiro** | https://kiro.dev/docs/custom-agents/configuration-reference/ | ✅ Native |
| **Windsurf** | https://docs.windsurf.com/windsurf/models | ❌ Agent binding not verified |
| **Kilo** | https://kilo.ai/docs/customize/custom-subagents | ✅ Native |
| **Cline** | https://docs.cline.bot/cli/samples/model-orchestration | ⚠️ Workflow-based |

---

## Agent Loading & Configuration

| Tool | Setup Guide |
|------|-------------|
| GitHub Copilot | `.github/copilot-instructions.md` |
| Cursor | `.cursor/rules/*.mdc` |
| Windsurf | `.windsurf/rules/*.md` |
| Claude Projects | Project UI (upload/paste) |
| Cline | `.clinerules` |
| Kilo | `~/.config/kilo/kilo.jsonc` |
| Kiro | `.kiro/steering/*.md` |

---

## MCP (Model Context Protocol)

| Tool | Config Location |
|------|-----------------|
| Cursor | `.cursor/mcp.json` |
| Windsurf | `.windsurf/mcp_config.json` |
| Kilo | `~/.config/kilo/kilo.jsonc` |

Popular servers:
- GitHub: `@modelcontextprotocol/server-github`
- Filesystem: `@modelcontextprotocol/server-filesystem`
- PostgreSQL: `@modelcontextprotocol/server-postgres`
- SQLite: `@modelcontextprotocol/server-sqlite`
- Brave Search: `@modelcontextprotocol/server-brave-search`

---

## Model Providers & Catalogs

| Provider | Models | Access |
|----------|--------|--------|
| Anthropic | Claude Opus, Sonnet, Haiku | API, AWS Bedrock, Vertex AI |
| OpenAI | GPT-4/5 series, o1, o3 | API, Azure OpenAI |
| Google | Gemini 1.5/2.5 Flash/Pro | Vertex AI, AI Studio |

---

## Validation & CI

- **Agent validation**: `python scripts/validate_agents.py`
- **CI workflow**: `.github/workflows/lint-agents.yml`
- **Requires**: Python 3.11+, PyYAML

---

## Contributing

- **New agents**: See [CONTRIBUTING.md](../CONTRIBUTING.md)
- **Agent format**: System prompt header, Role, Task, Output Format, Input sections
- **Validation**: Run locally before PR

---

## License

MIT License — see [LICENSE](../LICENSE)