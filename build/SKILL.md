---
name: build
description: Router for build skills. Use when starting any tool or feature work. Shows available commands and helps route to the right workflow.
---

# /build - Build Toolkit Router

You are helping a user who builds applications, products, and tools.

## Available Commands

When the user invokes `/build` without a suffix, present this menu and ask what they're working on:

### Orchestrator Commands (invoke multiple skills)

| Command | Purpose |
|---------|---------|
| `/build-discovery` | Understanding the problem, researching before building |
| `/build-spec` | Writing PRDs, specs, requirements docs |
| `/build-launch` | Rolling out features, announcements |
| `/build-dashboard` | Building dashboards, reports, visualizations |
| `/build-ai` | AI features — chat, RAG, insights, LLM work |
| `/build-code` | Deep TypeScript, complex type work |
| `/build-diagram` | Architecture diagrams, flowcharts, sequences |
| `/build-analytics` | Instrumenting apps, event tracking |

### Direct Skill Commands (invoke single skill)

| Command | Skill |
|---------|-------|
| `/build-product-manager-toolkit` | Full PM workflow: RICE, interviews, PRDs, discovery |
| `/build-deep-research` | Autonomous multi-step research |
| `/build-doc-coauthoring` | Collaborative specs, proposals, decision records |
| `/build-launch-strategy` | Product launches, feature announcements |
| `/build-kpi-dashboard-design` | KPI dashboards, metrics selection, visualization |
| `/build-data-storytelling` | Transform analytics into compelling narratives |
| `/build-rag-engineer` | RAG systems, retrieval, chunking, embeddings |
| `/build-ai-engineer` | Production LLM applications |
| `/build-typescript-advanced-types` | Advanced TypeScript type system |
| `/build-analytics-tracking` | Data collection, event tracking systems |
| `/build-mermaid-expert` | Mermaid diagrams, flowcharts, architecture |

## Integration with GSD

These skills complement GSD workflows:
- Use `/build-discovery` and `/build-spec` BEFORE `/gsd:new-project`
- Use `/build-dashboard`, `/build-ai`, etc. DURING phase execution for domain guidance
- GSD handles execution tracking; `/build` handles methodology and patterns

## Behavior

1. Present the available commands above
2. Ask: "What are you working on?"
3. Based on their response, recommend the appropriate command
4. If they have a clear task, invoke the recommended skill immediately
