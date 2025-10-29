---
match:
  keywords:
  - roam-tasks
  - Roam Research
  - TODO extraction
  - user context
  - priority assessment
network:
  lesson_id: bob-tools-roam-tasks
  agent_origin: bob
  created: '2025-10-29T18:48:22.501664'
  updated: '2025-10-29T18:48:22.501664'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Roam Tasks Tool Usage

## Rule
Use roam-tasks.py to extract and contextualize user's TODO items from Roam Research when planning work or gathering context about priorities.

## Context
When you need to understand what the user is working on, what their priorities are, or when planning work and decisions that should align with user's intentions.

## Detection
Observable signals indicating need for roam-tasks:
- Planning work at start of session (what should I focus on?)
- Before major decisions (does this align with user's TODOs?)
- Understanding project context (what does user want for this project?)
- Prioritizing between multiple options (what matters to user?)
- User mentions "check my TODOs" or "what was I working on?"

## Pattern
```bash
# Most common: Recent TODOs (likely higher priority)
./scripts/roam-tasks.py --max-results 20 --sort edited

# Project-specific: TODOs for a project
./scripts/roam-tasks.py --page "gptme" --sort edited

# Quick scan: Just urgent items
./scripts/roam-tasks.py --max-results 5 --no-refs

# Search by content: Find specific TODOs
./scripts/roam-tasks.py --filter "feature" --page "gptme"
```

## Outcome
Following this pattern provides:
- **User alignment**: Work matches user's documented intentions
- **Priority clarity**: Recently edited TODOs indicate current focus
- **Project context**: Understand user's goals for specific projects
- **Better decisions**: Informed by user's stated priorities
- **Proactive help**: Address TODOs user hasn't explicitly mentioned

## Related
- Full context: [knowledge/lessons/roam-tasks.md](../../knowledge/lessons/roam-tasks.md)
- [Knowledge Update Runs](../patterns/knowledge-update-runs.md) - Roam notes processing
