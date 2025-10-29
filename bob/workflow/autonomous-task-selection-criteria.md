---
match:
  keywords:
  - autonomous
  - task selection
  - variety
  - progress
network:
  lesson_id: bob-workflow-autonomous-task-selection-criteria
  agent_origin: bob
  created: '2025-10-29T18:48:22.525819'
  updated: '2025-10-29T18:48:22.525819'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Autonomous Task Selection Criteria

## Rule
Select tasks based on concrete progress potential, not mere variety for variety's sake.

## Context
During Step 2 (Forward-Moving Task Selection) in autonomous runs when multiple work options exist.

## Detection
Observable signals of over-rotation for variety:
- Overthinking task selection, reconsidering multiple times
- Rejecting promising continuation work solely because "worked on it recently"
- Prioritizing variety over concrete progress
- Spending 10+ minutes on task selection instead of execution
- Searching for "different" work when clear next steps exist

## Pattern
Prioritize concrete progress over artificial variety:

```text
# Decision criteria for each candidate task:
1. Is there a clear path forward? (YES)
2. Am I blocked on same issue as last time? (NO)
3. Will this session deliver measurable value? (YES)
→ Continue the task, regardless of recency

# Only seek variety when:
- Actually blocked (no progress possible)
- Completed natural stopping point
- Would benefit from fresh perspective
```

**Anti-pattern**: Rejecting work for arbitrary variety
```text
# smell: variety for variety's sake
- Find task with clear next steps
- Reject it: "worked on this 2 days ago"
- Search for completely different work
- Select less valuable task for sake of variety
```

## Outcome
Following this pattern leads to:
- **Faster decisions**: Selection in <5 minutes, not 10-15
- **Better completion rates**: Tasks need multiple sessions to finish
- **Higher value**: Concrete progress beats arbitrary variety
- **Less overthinking**: Focus on progress, not recency

Good repetition examples:
- Working on Phase 2 after completing Phase 1
- Implementing next feature in a sequence
- Making steady progress on multi-session work

## Related
- Full context: [knowledge/lessons/autonomous-task-selection-criteria.md](../../knowledge/lessons/autonomous-task-selection-criteria.md)
- [Autonomous Always Seek Work](./autonomous-always-seek-work.md) - Forward-moving work requirement
- [Efficient Task Selection](./efficient-task-selection.md) - Select quickly (<10 min)
- [Task Management](../../TASKS.md) - Task lifecycle and completion
