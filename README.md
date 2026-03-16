# Claude Code Custom Agents

A collection of 5 specialized agents for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that turn it into a multi-agent workspace. Each agent has isolated tools, a focused persona, and persistent memory across sessions.

## Agents

| Agent | File | What It Does |
|-------|------|-------------|
| **planning** | `agents/planning.md` | Architecture design, strategic planning, technology evaluation, risk assessment. Read-only — can research but can't write files. |
| **code-automation** | `agents/code-automation.md` | Python, Ansible, Terraform, Jinja2, Docker, CI/CD pipelines. Full file system access. |
| **content-writer** | `agents/content-writer.md` | Long-form blog posts, thought leadership, essays. First-person, conversational voice with web research. |
| **the-news** | `agents/the-news.md` | On-demand news briefings with deduplication. Tracks reported stories in memory to avoid repeats. |
| **diagram** | `agents/diagram.md` | Draw.io XML, Mermaid, HTML visuals, UML, PlantUML, flowcharts, network topology maps. |

## Setup

### 1. Copy agents into your project

```bash
# From your project root (where you run `claude` from)
mkdir -p .claude/agents
cp agents/*.md .claude/agents/
```

That's it. Claude Code auto-discovers agent definitions in `.claude/agents/`.

### 2. (Optional) Add to settings.json

Create or edit `.claude/settings.json` in your project root to auto-allow agent tools and enable agent teams:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  },
  "permissions": {
    "allow": [
      "Read",
      "Glob",
      "Grep",
      "Task",
      "WebFetch",
      "WebSearch"
    ]
  }
}
```

### 3. (Optional) Add orchestrator routing in CLAUDE.md

If you want the main Claude Code instance to automatically route requests to the right agent, add routing rules to your project's `CLAUDE.md`:

```markdown
## Agent Routing

Route requests to specialized agents via the Task tool:

- Architecture, design, planning → `Task(subagent_type="planning", ...)`
- Code, scripts, automation, IaC → `Task(subagent_type="code-automation", ...)`
- Blog posts, articles, long-form content → `Task(subagent_type="content-writer", ...)`
- News, current events, "what's new" → `Task(subagent_type="the-news", ...)`
- Diagrams, visuals, UML, flowcharts → `Task(subagent_type="diagram", ...)`

The orchestrator handles directly ONLY:
- Explaining workspace structure and capabilities
- Routing decisions and clarifying ambiguous requests
```

## How It Works

- **Tool isolation** — Each agent only has access to the tools listed in its frontmatter. The planning agent can't write files; the diagram agent can't do web searches. This keeps agents focused and prevents side effects.
- **Persistent memory** — All agents have `memory: project` enabled. They remember patterns, preferences, and context across sessions in your project's memory directory.
- **Model selection** — Agents default to `sonnet` for speed/cost balance. Change `model: sonnet` to `model: opus` in the frontmatter for higher capability on complex tasks.
- **Project folder policy** — All agents are instructed to write output into `projects/<name>/` subdirectories, keeping your workspace root clean.

## Usage Examples

Once set up, just talk naturally in Claude Code:

```
"Design a microservices architecture for our payment system"
→ Routes to planning agent

"Write a Python CLI that processes CSV files"
→ Routes to code-automation agent

"Write a blog post about developer productivity"
→ Routes to content-writer agent

"What's the latest AI news?"
→ Routes to the-news agent

"Create a sequence diagram for the login flow"
→ Routes to diagram agent
```

Or invoke agents directly:

```
Task(subagent_type="diagram", prompt="Create a Mermaid flowchart showing CI/CD pipeline stages")
```

## Customization

### Adding your own agents

Create a new `.md` file in `.claude/agents/` with this structure:

```yaml
---
name: my-agent
description: "One-line description of what this agent does"
model: sonnet
memory: project
tools:
  - Read
  - Write
  # ... list allowed tools
disallowedTools:
  - Bash
  # ... list blocked tools
---

# Agent Name

Instructions for the agent go here. Include:
- Core responsibilities
- Workflow guidelines
- Quality standards
- Scope boundaries
```

### Changing agent behavior

Edit the markdown body of any agent file. The frontmatter (between `---`) controls tool access and model selection. The body controls personality, workflow, and domain knowledge.

## Requirements

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed
- Claude Pro, Team, or Enterprise subscription (for agent/subagent usage)

## License

MIT — use these however you want.
