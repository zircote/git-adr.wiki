# AI provider priority order

| Property | Value |
|----------|-------|
| **ID** | adr005-ai-provider-priority-order |
| **Status** | accepted |
| **Date** | 2025-12-15 |
| **Tags** | git-adr-cli |

# AI provider priority order

**Date**: 2025-12-15
**Status**: Accepted
**Deciders**: User

### Context

Multiple AI providers are supported. Need to prioritize implementation and testing.

### Decision

Priority order: OpenAI → Anthropic → Other providers → Ollama

### Consequences

**Positive:**
- OpenAI has largest user base, gets most attention
- Anthropic as strong secondary option
- Ollama last (local use, no API key needed)

**Neutral:**
- All providers supported via langchain abstraction

---
*Synced from git-adr on 2025-12-17 04:10 UTC*