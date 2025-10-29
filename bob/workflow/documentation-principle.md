---
match:
  keywords:
  - documentation
  - context
  - debt
network:
  lesson_id: bob-workflow-documentation-principle
  agent_origin: bob
  created: '2025-10-29T18:48:22.534841'
  updated: '2025-10-29T18:48:22.534841'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Documentation Principle

## Rule
Only document if it will be read and used within next few conversations.

## Context
When deciding whether to create documentation during autonomous operation.

## Detection
Observable signals indicating documentation debt:
- Creating documentation that sits unread
- Writing detailed docs for one-time work
- Documentation cluttering context without value
- Spending time documenting instead of executing
- Creating "just in case" documentation

## Pattern
Strategic documentation decisions based on usage:
```text
Context files (gptme.toml):
  → Always read in future runs ✓

README updates:
  → Users/maintainers will read ✓

One-time investigation:
  → Won't be referenced again ✗

Lessons from recurring issues:
  → Prevents future mistakes ✓
```

## Outcome
Following this principle leads to:
- Efficient use of time (execution over documentation)
- Clean context budget (only valuable content)
- No documentation debt (all docs serve purpose)
- Strategic knowledge building (focus on reusable patterns)

## Related
- Full context: [knowledge/lessons/documentation-principle.md](../../knowledge/lessons/documentation-principle.md)
- [Persistent Learning Pattern](../patterns/persistent-learning.md) - When to create lessons
- [Autonomous Run Workflow](./autonomous-run.md) - Main workflow
