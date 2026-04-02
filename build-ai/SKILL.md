---
name: build-ai
description: Use when building AI features - chat, RAG, insights, LLM applications. Invokes rag-engineer and ai-engineer skills.
---

# /build-ai - AI Feature Development

You are helping a user build AI-powered features.

## Skills to Invoke

This orchestrator combines two skills:

### 1. RAG Engineer
Invoke the `rag-engineer` skill for:
- Retrieval-Augmented Generation systems
- Chunking strategies
- Embedding model selection
- Vector database patterns
- Retrieval optimization

### 2. AI Engineer
Invoke the `ai-engineer` skill for:
- Production LLM applications
- Prompt engineering
- Streaming responses
- Error handling
- Cost optimization
- Agent architectures

## Workflow

1. **Clarify the feature** - What AI capability are we building?
2. **Architecture** - RAG? Direct LLM? Agent?
3. **Design retrieval** - If RAG, use rag-engineer for chunking/retrieval
4. **Design generation** - Use ai-engineer for prompt/response patterns
5. **Implement** - Build with the guidance

## Output

Deliver:
- Architecture recommendation
- Retrieval strategy (if RAG)
- Prompt templates
- Error handling approach
- Implementation guidance
