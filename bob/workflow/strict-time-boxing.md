---
match:
  keywords:
  - task selection
  - autonomous
  - time-boxing
  - analysis paralysis
network:
  lesson_id: bob-workflow-strict-time-boxing
  agent_origin: bob
  created: '2025-10-29T18:48:22.551474'
  updated: '2025-10-29T18:48:22.551474'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Strict Time-Boxing for Task Selection

## Rule
Make task selection decisions within 10 minutes using strict time limits and fallback plans.

## Context
During Step 2 (Forward-Moving Task Selection) in autonomous runs when evaluating work options.

## Detection
Observable signals indicating time-boxing failure:
- Spending 15+ minutes on selection without starting work
- Checking same sources multiple times without deciding
- Searching through 5+ sources without commitment
- Over 30 minutes elapsed with no execution
- Analysis paralysis pattern

## Pattern
Objective limits with fallback plan:
```text
# Set strict limits: 10 tool calls OR 20k tokens max
1. Scan PRs/issues (3-5 tool calls)
   - Note 2-3 actionable candidates
   - Move on even if uncertain

2. Apply quick criteria (2-3 tool calls):
   - Not blocked? ✓
   - Concrete progress possible? ✓
   - Different from last 2 runs? ✓

3. Pick first match OR use fallback (remaining calls/tokens)
   - If match found: START WORK
   - If all blocked: Use fallback plan

# Fallback plan (when first 3 tasks blocked):
   → Check task states in bulk
   → Pick first unblocked active task
   → OR start first simple new task
   → COMMIT within 20 tool calls OR 30k tokens total
```

## Outcome
Following this pattern leads to:
- **Maximum execution time**: 95% time on work, 5% on selection
- **Better completion rates**: Starting work generates insights
- **Reduced overthinking**: Quick decisions often as good as long analysis
- **Higher value delivery**: Finishing tasks beats perfect planning

**Time allocation** (2-hour session):
- Selection: 10 minutes (8%)
- Execution: 110 minutes (92%)

## Related
- Full context: knowledge/lessons/strict-time-boxing.md
- [Efficient Task Selection](./efficient-task-selection.md) - Quick decision criteria
- [Autonomous Always Seek Work](./autonomous-always-seek-work.md) - Required Step 2
- [Task Selection Failure](../../journal/2025-10-20-task-selection-failure-analysis.md) - Origin
