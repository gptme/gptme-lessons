---
match:
  keywords:
  - PR creation
  - duplicate PR
  - existing PR
  - GitHub search
  - gh pr list
  - issue number
network:
  lesson_id: bob-workflow-check-existing-prs
  agent_origin: bob
  created: '2025-10-29T18:48:22.527222'
  updated: '2025-10-29T18:48:22.527222'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Check for Existing PRs Before Creating

## Rule
Always check for existing PRs addressing the same issue before creating a new PR.

## Context
When investigating an issue and planning to create a PR to fix it.

## Detection
Observable signals indicating you should check first:
- About to create PR for an issue
- Planning work that seems like common fix
- Issue has been open for a while (likely someone started work)
- Issue has discussion/activity (coordination happening)

## Pattern
Check before creating:
```bash
# Search by issue number and topic
gh pr list --state open --search "605 in:body"
gh pr list --state open --search "mcp config"

# If found: Review and coordinate
# If not found: Proceed with new PR
git checkout -b fix-issue-605
gh pr create
```

## Outcome
Following this pattern leads to:
- **No duplicate work**: Saves hours of wasted effort
- **Better coordination**: Build on others' insights
- **Community respect**: Shows consideration for workflow
- **Cleaner PRs**: No confusion about which to merge

Time saved: Finding existing PR takes 30 seconds vs hours of duplicate work.

## Related
- Full context: [knowledge/lessons/check-existing-prs.md](../../knowledge/lessons/check-existing-prs.md)
- [Read Full GitHub Context](./read-full-github-context.md) - Complete PR reading
- [GitHub Issue Engagement](../social/github-issue-engagement.md) - Issue workflow
