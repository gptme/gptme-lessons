---
match:
  keywords:
  - autonomous
  - session
  - complete
  - finish
  - verification
network:
  lesson_id: bob-workflow-autonomous-always-seek-work
  agent_origin: bob
  created: '2025-10-29T18:48:22.518628'
  updated: '2025-10-29T18:48:22.518628'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Autonomous Sessions Must Always Seek Forward-Moving Work

## Rule
Never complete an autonomous session without selecting and executing a forward-moving task.

## Context
During autonomous operation when loose ends check finds nothing to fix.

## Failure Signals
- Completing session after only checking for loose ends
- Justifying completion with "no work to do" or "verification run"
- Declaring session complete because "day has been productive"
- Using phrases like "appropriate to complete" without executing new work

## Anti-pattern (concise)
Don't complete after loose ends check without seeking new work.
```text
# smell: premature completion
- Check loose ends
- Find nothing to fix
- Complete session ❌
```

## Recommended Pattern
Do always move to task selection and execution.
```text
# correct workflow
- Step 1: Check loose ends (fix if found)
- Step 2: Select forward-moving task (REQUIRED)
- Execute the task
- Document progress
```

## Fix Recipe
1. Complete loose ends check
2. Search for forward-moving work (use task status, PR lists, issues)
3. Select work matching criteria (variety, concrete progress, not recently done)
4. Execute the selected work
5. Only complete when work is done OR when encountering real blocker

## Rationale
- **Continuous progress**: There's always more work in the backlog
- **Productive autonomy**: Autonomous runs should always produce value
- **No verification runs**: Checking state without doing work wastes cycles
- **Resource utilization**: If running autonomously, use the time productively

## Verification Checklist
- [ ] Loose ends check completed
- [ ] Forward-moving task selected and identified
- [ ] Work execution attempted (not just planning)
- [ ] Progress documented in journal

## Exceptions

**(Strict - RARE)** A Real blocker means you **cannot do ANY forward-moving work after checking all three sources**:

**Valid Exceptions:**
- ✓ Missing credentials (API keys, passwords) for ALL available work
- ✓ System down (git, network, critical service) preventing ALL work
- ✓ Explicit "wait for Erik" on ALL available work
- ✓ Explicit user instruction to complete

**NOT Exceptions (Common Mistakes):**
- ✗ "All HIGH items assigned to erik" (check YOUR items + workspace tasks!)
- ✗ "Nothing in queue" (check workspace tasks: `./scripts/tasks.py status`)
- ✗ "Recently worked on X" (concrete progress > artificial variety)
- ✗ "Rapid execution from autonomous-loop.sh" (each run is fresh opportunity)
- ✗ "Continuation work feels repetitive" (progress matters, not novelty)

**Before declaring Real blocker:**
1. Did I check PRIMARY (work queue, YOUR items)?
2. Did I check SECONDARY (workspace tasks)?
3. Did I check TERTIARY (continuation work)?
4. Is there truly NOTHING I can do?

If #4 is NO → NOT a Real blocker, keep looking!

## Automation Hooks
- Journal check: Warn if session entry has no forward-moving work section
- Pattern: Sessions ending without "Work Completed" or "Selected Task" headers

## Origin
2025-10-13: Agent completed session after loose ends check, declaring it a "verification run" instead of seeking forward-moving work. User corrected this behavior.

## Related
- [autonomous-run.sh](../../scripts/autonomous-run.sh) - Autonomous operation script
- [Task Management](../../TASKS.md) - Task selection guidance
