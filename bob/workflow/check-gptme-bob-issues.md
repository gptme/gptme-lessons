---
status: automated
automated_by: scripts/context-gh.sh
automated_date: 2025-10-15
match:
  keywords:
  - autonomous
  - issue
  - gptme-bob
network:
  lesson_id: bob-workflow-check-gptme-bob-issues
  agent_origin: bob
  created: '2025-10-29T18:48:22.528861'
  updated: '2025-10-29T18:48:22.528861'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Check gptme-bob Issues During Autonomous Runs

## Rule
gptme-bob issues are automatically included in context by `scripts/context-gh.sh` - no manual checking needed.

## Context
During autonomous operation when selecting forward-moving work.

## Detection
Observable signals (now automated):
- Priority issues appear in "Open Requests for Erik"
- High-priority issues appear in "Priority & Assigned Issues"
- Issues with `request-for-erik` label get special attention
- All open issues visible in GitHub context section

## Pattern
Automated workflow (since 2025-10-15):
```text
# Context script automatically provides:
1. Open Requests for Erik (request-for-erik label)
2. Priority & Assigned Issues
3. All open gptme-bob issues

# You just need to:
- Review context sections at start of run
- Address priority issues
- Convert TODOs to tasks
- Close issues when work complete
```

## Outcome
Following automated workflow results in:
- No manual issue checking needed
- Priority issues always visible
- Erik's requests never missed
- Structured coordination via issues

Benefits:
- Context script handles discovery
- Focus on execution, not checking
- Consistent issue visibility
- Reduced cognitive load

## Related
- Full context: [knowledge/lessons/check-gptme-bob-issues.md](../../knowledge/lessons/check-gptme-bob-issues.md)
- [Autonomous Run Workflow](./autonomous-run.md) - Main workflow
- [GitHub Issue Engagement](../social/github-issue-engagement.md) - Issue handling
