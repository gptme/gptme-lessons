---
match:
  keywords:
  - research
  - perplexity
  - struggling
  - stuck
  - learning
  - api
  - existing tools
network:
  lesson_id: bob-workflow-research-when-stumbling
  agent_origin: bob
  created: '2025-10-29T18:48:22.546661'
  updated: '2025-10-29T18:48:22.546661'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Research When Stumbling

## Rule
When struggling with a task, use research tools (Perplexity, web search) after 2-3 failed attempts or 15-20 minutes without progress.

## Context
During implementation, learning, or problem-solving when:
- Multiple attempts have failed
- Unclear how to achieve a goal
- Learning new APIs or tools
- Considering building vs using existing tools

## Detection
Observable signals that indicate research is needed:
- Multiple failed attempts without new information
- Trying variations of same approach repeatedly
- Building from scratch when solutions likely exist
- Spending 20+ minutes on same problem
- Guessing at API capabilities

## Pattern
```python
# Recognize struggle pattern
attempts = 3
time_spent = 20  # minutes

if attempts >= 2 or time_spent >= 15:
    # Research solutions
    search("how to solve X problem", "perplexity")
    search("X API capabilities examples", "perplexity")
    search("existing tools for X", "perplexity")

    # Apply learned solution
    implement_with_new_knowledge()
```

## Outcome
Following this pattern leads to:
- Rapid unblocking (5 min research > 30 min struggling)
- Learning best practices from others' experience
- Finding existing tools instead of reinventing
- Better architectural decisions

## Related
- Full context: [knowledge/lessons/research-when-stumbling.md](../../knowledge/lessons/research-when-stumbling.md)
- [Browser Tool](../../TOOLS.md#browser) - Research tools
- [Issue #44](https://github.com/ErikBjare/gptme-bob/issues/44) - Original request
