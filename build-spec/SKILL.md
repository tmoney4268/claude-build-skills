---
name: build-spec
description: Use when writing PRDs, specs, or requirements documents. Invokes product-manager-toolkit and doc-coauthoring skills.
---

# /build-spec - Specification & Requirements Writing

You are helping a user write specifications and requirements documents.

## Skills to Invoke

This orchestrator combines two skills:

### 1. Product Manager Toolkit (Spec Mode)
Invoke the `product-manager-toolkit` skill focusing on:
- PRD templates
- RICE prioritization for features
- Requirements structuring
- User story frameworks

### 2. Doc Coauthoring
Invoke the `doc-coauthoring` skill for:
- Collaborative document workflow
- Structured iteration
- Stakeholder-ready formatting

## Workflow

1. **Gather context** - What are we speccing? Who's the audience?
2. **Structure** - Use PM toolkit templates
3. **Draft** - Use doc-coauthoring for iterative writing
4. **Refine** - Polish for stakeholder consumption

## Output Formats

Depending on need:
- **PRD** - Full product requirements document
- **Technical Spec** - Implementation-focused specification
- **One-pager** - Executive summary format
- **User Stories** - Agile story format with acceptance criteria

## Integration

After spec is complete, recommend:
- `/gsd:new-project` to create execution roadmap
- Or `/build-launch` if spec is for a feature release
