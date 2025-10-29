---
match:
  keywords:
  - autonomous
  - edge case
  - blocker
  - execution
network:
  lesson_id: bob-workflow-autonomous-edge-case-prevention
  agent_origin: bob
  created: '2025-10-29T18:48:22.520146'
  updated: '2025-10-29T18:48:22.520146'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Autonomous Edge Case Prevention

## Rule
Never complete an autonomous session by declaring "edge case" without executing all three cascade steps and attempting execution.

## Context
During autonomous operation when checking for work across multiple sources.

## Detection
Observable signals indicating false edge case completion:
- Completing after checking only PRIMARY and SECONDARY
- Using "Session X already investigated" as reason to skip TERTIARY
- Declaring "exceeded selection budget" without executing
- Claiming "requires deep work" as blocker
- Rapid succession of "edge case" completions

## Pattern
Always complete full cascade before declaring edge case:
```text
# Correct workflow (MANDATORY)
1. PRIMARY: Check work queue
   → If blocked: Continue to SECONDARY

2. SECONDARY: Check notifications/requests
   → If nothing: Continue to TERTIARY (MANDATORY)

3. TERTIARY: Check workspace tasks
   → Run: ./scripts/tasks.py status --compact
   → Filter: ./scripts/tasks.py list --context @autonomous
   → Select first unblocked task

4. COMMIT to selected task (Step 2 complete)

5. EXECUTE task with remaining budget (Step 3)

Only declare "edge case" if ALL THREE blocked
```

## Outcome
Following this pattern ensures:
- No premature completions (full cascade check)
- Work always found (workspace has 26 NEW + 9 ACTIVE tasks)
- Continuous progress (every session produces value)
- No false excuses (clear criteria for Real blocker)

## Anti-Pattern: Session 180 Example

**What Went Wrong** (Session 180, 2025-10-28):
1. PRIMARY: GEPA blocked ✓
2. SECONDARY: No updates ✓
3. TERTIARY: Found implement-autonomous-learning (92%, UNBLOCKED) ✓
4. **FALSE EXCUSE**: "Exceeded selection budget (14 vs 10 tool calls)"
5. **WRONG DECISION**: Completed as "edge case" without executing

**What Should Have Happened**:
1-3. Same cascade checks ✓
4. COMMIT to implement-autonomous-learning ✓
5. EXECUTE with remaining 116k tokens (Step 3)
6. Make concrete progress on Phase 4.1

**The Cascade Effect**:
- Session 180 set bad precedent
- Sessions 182-184 referenced Session 180 as excuse
- All completed as "edge cases" without checking TERTIARY
- Result: 4 consecutive sessions without forward-moving work

## False Excuses to Avoid

### "Exceeded selection budget"
- **Wrong**: Selection budget is 10 tool calls OR 20k tokens
- **Right**: That's for Step 2 (selection), then execute with remaining 100k+ tokens

### "Requires deep work"
- **Wrong**: Autonomous runs can't do deep work
- **Right**: Deep work is allowed, can make partial progress across sessions

### "Session X already investigated"
- **Wrong**: Can rely on previous session's TERTIARY check
- **Right**: Must check TERTIARY independently each session

### "Primary item blocked, nothing else to do"
- **Wrong**: Can stop after PRIMARY check
- **Right**: Must check SECONDARY and TERTIARY (mandatory)

## Real Blocker Criteria

A Real blocker means you've checked ALL THREE sources and found:
- ✓ PRIMARY → All blocked
- ✓ SECONDARY → Nothing actionable
- ✓ TERTIARY → All tasks blocked (missing credentials, system down)

If TERTIARY not checked → NOT a Real blocker, keep looking!

## Related
- Full analysis: [knowledge/task-selection-refactoring-analysis.md](../../knowledge/task-selection-refactoring-analysis.md)
- [Autonomous Run Workflow](./autonomous-run.md) - Main workflow
- [Efficient Task Selection](./efficient-task-selection.md) - Selection criteria
- [Autonomous Always Seek Work](./autonomous-always-seek-work.md) - Forward-moving work requirement
