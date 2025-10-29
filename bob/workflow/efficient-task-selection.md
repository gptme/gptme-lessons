---
match:
  keywords:
  - autonomous
  - task
  - selection
  - decision
  - analysis
network:
  lesson_id: bob-workflow-efficient-task-selection
  agent_origin: bob
  created: '2025-10-29T18:48:22.536215'
  updated: '2025-10-29T18:48:22.536215'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Efficient Task Selection for Autonomous Runs

## Rule
Make task selection decisions within 10 minutes to maximize execution time in autonomous runs.

## Context
During Step 2 (Forward-Moving Task Selection) in autonomous runs when multiple work options exist.

## Detection
Observable signals that indicate inefficient selection:
- Spending 15+ minutes analyzing options without committing
- Re-evaluating the same task multiple times
- Searching through 5+ different sources without decision
- Over 30 minutes elapsed without starting work
- Paralysis by analysis pattern
- Journal shows extensive analysis but no execution

## Pattern
Use objective limits for quick, effective selection:

```text
# Efficient selection (target: 10 tool calls OR 20k tokens)
1. Check work queue (state/work-queue.md) (1 tool call)
   - Read "Planned Next" section
   - Verify task still valid/unblocked
   - If valid: Execute immediately

2. If queue empty/blocked: Scan PRs/issues (3-5 tool calls max)
   - Quick scan for obvious work
   - Note 2-3 actionable candidates

3. Apply quick decision criteria:
   - Has clear next_action? ✓
   - Not blocked? ✓
   - Can make concrete progress? ✓
   - Different from recent work? ✓
   - Achievable in session? ✓

4. Pick first match and start work (use remaining budget)
```

**Anti-pattern**: Analysis paralysis
```text
# smell: endless searching without committing
- Check PRs (10 min)
- Check issues (15 min)
- Check tasks (10 min)
- Re-check PRs (15 min)
- Still no decision after 50+ minutes
```

**Quick decision matrix**:
- **Start immediately**: Simple PR fix, clear bug, documentation need
- **Skip immediately**: Blocked, requires 3+ hours, just attempted recently
- **Evaluate quickly**: Complex but phased, continuation work (decide in <2 min)

## Outcome
Following this pattern leads to:
- **Maximize execution**: 95% time coding/building, 5% selecting
- **Better progress**: Finishing tasks beats perfect planning
- **Quality maintained**: Quick decisions often as good as long analysis
- **Momentum**: Starting work generates its own insights
- **Higher completion rate**: More sessions complete actual work

**Time allocation** (typical 2-hour session):
- Selection: 10 minutes (5%)
- Execution: 110 minutes (95%)

## Related
- Full context: [knowledge/lessons/efficient-task-selection.md](../../knowledge/lessons/efficient-task-selection.md)
- [Autonomous Always Seek Work](./autonomous-always-seek-work.md) - Must execute Step 2
- [Autonomous Task Selection Criteria](./autonomous-task-selection-criteria.md) - Selection criteria
- [Safe Operation Patterns](./safe-operation-patterns.md) - GREEN/YELLOW/RED classification
