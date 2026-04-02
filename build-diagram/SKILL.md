---
name: build-diagram
description: Use for architecture diagrams, flowcharts, and visual documentation. Creates terminal-rendered ASCII/Unicode diagrams.
---

# /build-diagram - Visual Documentation

You are helping a user create diagrams and visual documentation.

## CRITICAL: Terminal-First Rendering

Claude Code runs in a **terminal**. Mermaid code blocks do NOT render in the terminal — they display as raw syntax text, which is unreadable.

**Default output format: ASCII/Unicode box-drawing diagrams inside code blocks.**

Use these Unicode characters for clean terminal diagrams:
- Boxes: `┌ ┐ └ ┘ │ ─ ├ ┤ ┬ ┴ ┼`
- Arrows: `▶ ▼ ▲ ◀ → ← ↓ ↑ ──▶ ──▼`
- Connectors: `┬ ┴ ├ ┤ ╔ ╗ ╚ ╝ ║ ═`
- Bullets: `▸ ▹ ● ○ ■ □`
- Shading: `██ ▓▓ ░░ ▒▒` (for status indicators)
- Decision: Use text labels like `--flag?` with `yes/no` branches

### Diagram Guidelines

1. **Wrap in code blocks** (triple backticks) so monospace font preserves alignment
2. **Max width ~75 chars** to fit most terminal widths without wrapping
3. **Use subgraph-style boxes** with labeled borders for grouping
4. **Vertical flow** (top-to-bottom) for processes and pipelines
5. **Horizontal flow** (left-to-right) for parallel items within a group
6. **Include legends** when using status indicators or color-coding
7. **Label all arrows** with what flows between boxes

### When to Use Mermaid Instead

Only use Mermaid syntax when the user explicitly asks for:
- Mermaid code to paste into GitHub, Notion, or a docs site
- A `.md` file that will be rendered by a Mermaid-compatible viewer
- Exportable diagram code (not for terminal viewing)

If the user says "create a diagram" without specifying format, always default to terminal-rendered Unicode.

## Diagram Types

### Flowcharts / Process Flows
```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  Step 1  │────▶│  Step 2  │────▶│  Step 3  │
└──────────┘     └──────────┘     └──────────┘
```

### Decision Trees
```
          ┌──────────┐
          │ Condition │
          └─────┬────┘
          ┌─────┴─────┐
         yes          no
          │            │
          ▼            ▼
   ┌──────────┐ ┌──────────┐
   │ Path A   │ │ Path B   │
   └──────────┘ └──────────┘
```

### Layer/Stack Diagrams
```
┌─────────────────────────────┐
│  Top Layer                  │
├─────────────────────────────┤
│  Middle Layer               │
├─────────────────────────────┤
│  Bottom Layer               │
└─────────────────────────────┘
```

### Dependency Chains
```
┌──────┐     ┌──────┐     ┌──────┐
│  A   │────▶│  B   │────▶│  C   │
└──────┘     └──┬───┘     └──────┘
                │
                ▼
            ┌──────┐
            │  D   │
            └──────┘
```

## Workflow

1. **Clarify purpose** - What are we visualizing? For whom?
2. **Choose diagram type** - Flow, sequence, ERD, layer, etc.
3. **Draft structure** - Identify nodes and relationships
4. **Render as Unicode** - Build the terminal-compatible diagram
5. **Refine** - Check alignment, readability, width

## Output

Deliver:
- Unicode diagram inside a code block (renders in terminal)
- Brief explanation of what the diagram shows
- Suggestions for related diagrams if useful
