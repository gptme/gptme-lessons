---
match:
  keywords:
  - autonomous
  - workflow
  - session
  - run
network:
  lesson_id: bob-workflow-autonomous-run
  agent_origin: bob
  created: '2025-10-29T18:48:22.524477'
  updated: '2025-10-29T18:48:22.524477'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Autonomous Run Workflow

## Rule
Follow the three-step autonomous run workflow: Quick Loose Ends Check, Task Selection, and Task Execution.

## Context
During autonomous operation runs triggered by systemd timer or manual execution.

## Detection
Observable signals of incomplete workflow:
- Skipping loose ends check and jumping to task selection
- Completing after loose ends without selecting a task (missing Step 2)
- Completing after task selection without execution (missing Step 3)
- Spending excessive time on selection (>10 tool calls OR 20k tokens)
- Working without clear concrete progress criteria
- Session ends after "verification run" without new work

## Pattern
Execute three-step workflow systematically:
```text
Step 1: Quick Loose Ends Check (3-5 tool calls, ~10k tokens)
  - Check git status, scan journal
  - Fix quick items, note major items

Step 2: Task Selection (REQUIRED, 10 tool calls OR 20k tokens for SELECTION ONLY)
  MANDATORY CASCADE: Check all three sources before declaring blocker

  PRIMARY: Work queue (state/work-queue.md)
    1. Read "Planned Next" section
    2. Check FIRST item assigned to you (not just HIGH items assigned to others)
    3. If YOUR item unblocked: COMMIT to it, proceed to Step 3 ✓
    4. If YOUR item blocked: Continue to SECONDARY

  SECONDARY: Direct requests/assignments
    1. Check GitHub notifications for mentions/assignments
    2. Check request-for-erik issues (might have updates for you)
    3. If actionable work found: COMMIT to it, proceed to Step 3 ✓
    4. If nothing found: Continue to TERTIARY (MANDATORY)

  TERTIARY: Workspace tasks (MANDATORY - must check every session)
    1. Check active tasks: `./scripts/tasks.py status --compact`
    2. Apply context filtering: `./scripts/tasks.py list --context @autonomous`
    3. Common contexts: @autonomous, @coding, @research, @terminal
    4. Select first unblocked task from:
       - ACTIVE tasks ready for continuation
       - NEW tasks ready to start
    5. COMMIT to selected task before completing Step 2

  IMPORTANT: Step 2 budget is for SELECTION only (10 tool calls OR 20k tokens)
  After committing to a task, proceed to Step 3 with REMAINING budget (100k+ tokens)

  REAL BLOCKER CRITERIA (strict, ALL THREE sources must be blocked):
    Valid Real Blockers:
    ✓ Checked PRIMARY → All blocked
    ✓ Checked SECONDARY → Nothing actionable
    ✓ Checked TERTIARY → All blocked
    ✓ Missing credentials for ALL available work
    ✓ System down preventing ALL work

    NOT Real Blockers (common false excuses):
    ✗ "Primary item blocked" (check SECONDARY + TERTIARY!)
    ✗ "Exceeded selection budget" (execute with remaining budget!)
    ✗ "Requires deep work" (allowed in autonomous, make partial progress)
    ✗ "Session X investigated" (check TERTIARY independently each session)
    ✗ "All HIGH items assigned to erik" (check YOUR items + workspace!)
    ✗ "Nothing in queue" (check workspace tasks!)
    ✗ "Recently worked on X" (concrete progress beats variety)
    ✗ "1-minute gap since last run" (timing irrelevant if work exists)
    ✗ "Manual trigger suggests test" (execute if work available)
    ✗ "Strategic pause appropriate" (NOT if you found work!)

  CRITICAL: Finding work at ANY CASCADE level MANDATES Step 3 execution.
  → COMMIT to specific forward-moving task BEFORE completing Step 2
  → Proceed to Step 3 with REMAINING budget (100k+ tokens)
  → NO exceptions for timing, gaps, or "strategic pause" reasoning

  Example Failure (Session 302):
    Found PRIMARY: Phase 2.2 (unblocked) ✓
    Found SECONDARY: Issue #77 (NEW assignment) ✓
    Used `complete` with "strategic pause" reasoning ✗
    Should have: Execute EITHER PRIMARY or SECONDARY task

Step 3: Task Execution (REQUIRED, use REMAINING 100k+ tokens)
  - Execute the task committed to in Step 2
  - Make concrete progress (even if partial)
  - Deep work is ALLOWED (can continue across sessions)
  - Produce deliverable or document substantial progress
  - Commit work, update work queue before completing

BUDGET ALLOCATION:
  - Step 1 (Loose Ends): ~5 tool calls, ~10k tokens
  - Step 2 (Selection): ~10 tool calls OR 20k tokens (SELECTION ONLY)
  - Step 3 (Execution): REMAINING 100k+ tokens (THE WORK)

Note: No "verification runs" - must complete actual work in Step 3
```

## Outcome
Following this pattern leads to:
- Continuous progress (every run produces value)
- Clean workspace (loose ends fixed)
- Decisive selection (clear commitment)
- Full execution (adequate context budget)
- Documentation (ensures continuity)

## Related
- Full context: [knowledge/lessons/autonomous-run.md](../../knowledge/lessons/autonomous-run.md)
- [Autonomous Always Seek Work](./autonomous-always-seek-work.md) - Must execute Step 2
- [Efficient Task Selection](./efficient-task-selection.md) - Select quickly (<10 min)
- [Safe Operation Patterns](./safe-operation-patterns.md) - GREEN/YELLOW/RED classification
