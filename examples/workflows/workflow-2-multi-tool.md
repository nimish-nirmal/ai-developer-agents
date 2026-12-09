# Workflow 2: Multi-Tool SaaS Product Development

## Scenario
Building a new SaaS product leveraging multiple AI coding tools for maximum productivity.

## Tool Assignments

| Step | Tool | Agent | Purpose |
|------|------|-------|---------|
| 1 | GitHub Copilot | `developer_agent` | Inline implementation with bloat prevention |
| 2 | Cursor | `general_engineer` | Initial project scaffolding |
| 3 | Claude Projects | `business_documentation_specialist` | Pitch deck & technical whitepaper |
| 4 | ChatGPT Custom GPT | `api_specialist` | REST API design with pagination, filtering, auth |
| 5 | Kilo | `architecture_reviewer` | Deep architecture review (scalability, reliability, cost) |
| 6 | Windsurf | `frontend_reviewer` | UI/UX & accessibility review |
| 7 | Any | `orchestrator` | Final integration & unified project plan |

## Example Prompts

### Cursor Scaffolding
```
Scaffold a new SaaS project for a project management tool.
Use TypeScript, Node.js, PostgreSQL, and React.
Include Docker setup and CI/CD.
```

### Claude Business Docs
```
Create a pitch deck and technical whitepaper for this SaaS product.
Target audience: investors and enterprise customers.
```

### ChatGPT API Design
```
Design a REST API for task management with pagination, filtering, and authentication.
```

### Kilo Architecture Review
```
Review the architecture of the project in /path/to/project.
Focus on scalability, reliability, and cost efficiency.
```

### Windsurf Frontend Review
```
Review the frontend implementation for accessibility, performance, and responsiveness.
```

## Result
Each tool played to its strengths:
- **GitHub Copilot**: Inline suggestions and bloat prevention
- **Cursor**: Fast code generation and editing
- **Claude Projects**: Long-form business content
- **ChatGPT Custom GPTs**: API design and specification
- **Kilo**: Deep analysis and review
- **Windsurf**: Frontend review and UX validation
- **Orchestrator**: Synthesis and coordination