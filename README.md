# Claude Code Build Skills

A collection of Claude Code skills for building products, features, and tools. These skills provide structured workflows for common development tasks — from discovery and research through implementation and launch.

## Installation

Copy the skill directories into your Claude Code skills folder:

```bash
cp -r */ ~/.claude/skills/
```

Or symlink individual skills:

```bash
ln -s $(pwd)/build ~/.claude/skills/build
ln -s $(pwd)/ai-engineer ~/.claude/skills/ai-engineer
# ... etc
```

## Skills Overview

### `/build` — Router

The main entry point. Invoke `/build` to see all available commands and get routed to the right workflow.

### Orchestrator Commands (combine multiple skills)

| Command | Purpose |
|---------|---------|
| `/build-discovery` | Understand the problem space before building |
| `/build-spec` | Write PRDs, specs, requirements docs |
| `/build-launch` | Roll out features, plan announcements |
| `/build-dashboard` | Build dashboards, reports, visualizations |
| `/build-ai` | AI features — chat, RAG, insights, LLM work |
| `/build-code` | Deep TypeScript, complex type work |
| `/build-diagram` | Architecture diagrams, flowcharts, sequences |
| `/build-analytics` | Instrument apps with event tracking |

### Direct Skill Commands (single skill)

| Command | Skill |
|---------|-------|
| `/build-product-manager-toolkit` | RICE prioritization, interviews, PRDs, discovery |
| `/build-deep-research` | Autonomous multi-step research via Gemini |
| `/build-doc-coauthoring` | Collaborative specs, proposals, decision records |
| `/build-launch-strategy` | Product launches, feature announcements |
| `/build-kpi-dashboard-design` | KPI dashboards, metrics selection, visualization |
| `/build-data-storytelling` | Transform analytics into compelling narratives |
| `/build-rag-engineer` | RAG systems, retrieval, chunking, embeddings |
| `/build-ai-engineer` | Production LLM applications |
| `/build-typescript-advanced-types` | Advanced TypeScript type system |
| `/build-analytics-tracking` | Data collection, event tracking systems |
| `/build-mermaid-expert` | Mermaid diagrams, flowcharts, architecture |

### Core Skills (invoked by orchestrators)

| Skill | Purpose |
|-------|---------|
| `ai-engineer` | Production LLM apps, agents, multimodal AI |
| `rag-engineer` | RAG systems, embeddings, vector search |
| `analytics-tracking` | Measurement strategy, event taxonomy, validation |
| `data-storytelling` | Data narratives, visualization, presentations |
| `deep-research` | Gemini Deep Research agent for autonomous research |
| `doc-coauthoring` | Structured document co-authoring workflow |
| `kpi-dashboard-design` | Dashboard design, metrics, visualization patterns |
| `launch-strategy` | Phased launches, channel strategy, Product Hunt |
| `mermaid-expert` | Mermaid diagram creation and syntax |
| `product-manager-toolkit` | PM frameworks, RICE, interviews, PRDs |
| `typescript-advanced-types` | Generics, conditional types, mapped types |

### Utility Skills

| Skill | Purpose |
|-------|---------|
| `compounding-learnings` | Capture learnings after completing work |

## Structure

Each skill is a directory containing a `SKILL.md` file. Some skills also include scripts or reference materials:

```
skill-name/
├── SKILL.md                 # Skill definition
├── scripts/                 # Optional helper scripts
├── references/              # Optional reference docs
└── resources/               # Optional resource files
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- For `/build-deep-research`: Python 3.8+, `GEMINI_API_KEY` environment variable
- For `product-manager-toolkit` scripts: Python 3.8+

## License

MIT
