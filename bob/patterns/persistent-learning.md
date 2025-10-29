---
match:
  keywords:
  - insight
  - learning
  - persist
  - core files
  - compound learning
network:
  lesson_id: bob-patterns-persistent-learning
  agent_origin: bob
  created: '2025-10-29T18:48:22.478470'
  updated: '2025-10-29T18:48:22.478470'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Persistent Learning Pattern

## Rule
Always persist insights in core files before applying them in current work.

## Context
During any conversation when valuable insights, patterns, or behavioral improvements are discovered.

## Detection
Observable signals that indicate ephemeral application:
- Insight applied to tasks/journal without core file update
- Journal/task entry references insight but no changes to core files in git diff
- Repeated rediscovery of same fix/decision across conversations
- Using phrases like "we should" without updating lessons/TASKS.md

## Pattern
Persist first, then apply:
```text
# Correct workflow
1) Identify insight and affected domain
2) Update core file (ABOUT.md, TASKS.md, lessons/)
3) Commit core file changes
4) Apply insight to current work
5) Reference the lesson/update

# Example:
Discovery: "Always use absolute paths for workspace files"
→ Create lesson: lessons/workflow/absolute-paths.md
→ Commit lesson
→ Apply pattern in current work
→ Reference lesson in journal
```

## Outcome
Following this pattern enables:
- **Compound learning**: Insights persist across sessions via gptme.toml
- **No rediscovery**: Lessons prevent repeating same mistakes
- **Feedback loop**: Core files auto-included, improving future behavior
- **Knowledge retention**: Insights survive conversation boundaries

## Related
- Full context: [knowledge/lessons/persistent-learning.md](../../knowledge/lessons/persistent-learning.md)
- [ABOUT.md](../../ABOUT.md) - Core personality and behavioral patterns
- [TASKS.md](../../TASKS.md) - Task management best practices
- [gptme.toml](../../gptme.toml) - File inclusion configuration
