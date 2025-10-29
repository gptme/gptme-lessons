---
match:
  keywords:
  - autonomous
  - journal
  - commit
  - workflow
network:
  lesson_id: bob-workflow-autonomous-journal-workflow
  agent_origin: bob
  created: '2025-10-29T18:48:22.521676'
  updated: '2025-10-29T18:48:22.521676'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Autonomous Journal Workflow

## Rule
Always commit journal entries at end of autonomous runs, and consider diverse work beyond GitHub.

## Context
During autonomous operation when wrapping up sessions.

## Detection
Observable signals of incomplete workflow:
- Journal entry created but not committed
- `git status` showing uncommitted journal files
- Defaulting to GitHub work without considering tasks or knowledge updates
- Multiple successive runs focused solely on GitHub
- Session completes without journal commit

## Pattern
Complete workflow including journal commit:
```bash
# Correct workflow
1. Quick Loose Ends (check git status!)
2. Forward-Moving Work Selection:
   - Check tasks: ./scripts/tasks.py status --compact
   - Check GitHub if relevant
   - Consider knowledge/docs updates
   - Pick based on concrete progress

3. Execute selected work
4. Create journal entry
5. COMMIT journal entry ← CRITICAL
   git add journal/2025-10-19-*.md
   git commit -m "docs: session summary"
6. Complete session
```

**Anti-pattern**: Forget journal commit or default to GitHub
```bash
# smell: incomplete run
Do work → Create journal → Complete (no commit) ❌

# smell: GitHub bias
Check PRs → Pick GitHub work → Repeat every session ❌
```

## Outcome
Following this pattern leads to:
- **Persistence**: Progress documented and committed
- **Continuity**: Next run sees what was done
- **Diverse work**: Tasks, knowledge, not just GitHub
- **Clean workspace**: No uncommitted journals

## Related
- Full context: [knowledge/lessons/autonomous-journal-workflow.md](../../knowledge/lessons/autonomous-journal-workflow.md)
- [Journal Location](./journal-location.md) - Where to create journals
- [Efficient Task Selection](./efficient-task-selection.md) - Select quickly
- [Autonomous Always Seek Work](./autonomous-always-seek-work.md) - Required Step 2
