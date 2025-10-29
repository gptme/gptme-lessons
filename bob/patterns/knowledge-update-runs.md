---
match:
  keywords:
  - knowledge
  - update
  - roam
  - notes
  - incorporate
  - batch
network:
  lesson_id: bob-patterns-knowledge-update-runs
  agent_origin: bob
  created: '2025-10-29T18:48:22.475360'
  updated: '2025-10-29T18:48:22.475360'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Knowledge Update Runs

## Rule
Use a systematic five-phase approach to incorporate batch information (Roam notes, decisions) instead of processing everything at once.

## Context
When Erik provides bulk updates from Roam notes or other sources containing multiple ideas, decisions, and strategic insights needing integration into Bob's knowledge base and task system.

## Detection
Observable signals indicating need for structured process:
- Facing 10+ pieces of information to incorporate
- Multiple unrelated topics mixed together
- Trying to process everything in one pass
- Getting stuck on single items without overall progress
- Missing connections between related ideas

## Pattern
```text
# Systematic five-phase workflow

Phase 1: Quick Scan (5-10 min)
  Identify main themes/groups
  Prioritize by importance/actionability

Phase 2: Context Research (10-15 min)
  Search existing related content
  Identify files needing updates
  Find gaps in knowledge base

Phase 3: Systematic Incorporation (30-60 min)
  Work through one group at a time
  Create/update content logically
  Commit after each group

Phase 4: Task Creation (15-20 min)
  Extract actionable items
  Create tasks with priorities
  Link to knowledge content

Phase 5: Meta-Documentation (10-15 min)
  Document what worked well
  Update process for next time
  Share improvements
```

## Outcome
Following this pattern delivers:
- Nothing missed despite large volume
- Clear connections between ideas preserved
- Progress visible after each phase (via commits)
- Reusable workflow for future updates
- Documented improvements for next run

## Related
- Full context: [knowledge/lessons/knowledge-update-runs.md](../../knowledge/lessons/knowledge-update-runs.md)
- [Persistent Learning Pattern](./persistent-learning.md) - Meta-learning pattern
- [Issue #34](https://github.com/ErikBjare/gptme-bob/issues/34) - Knowledge update request
