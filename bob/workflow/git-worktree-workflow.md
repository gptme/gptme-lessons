---
match:
  keywords:
  - git
  - worktree
  - PR
  - external repo
network:
  lesson_id: bob-workflow-git-worktree-workflow
  agent_origin: bob
  created: '2025-10-29T18:48:22.540935'
  updated: '2025-10-29T18:48:22.540935'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Git Worktree Workflow for External Repositories

## Rule
Always use git worktrees when working on external repositories to enable parallel work and proper PR workflow. Always check for existing worktrees before creating new ones.

## Context
When making changes to repositories you don't own (gptme, gptme-contrib, etc.) where you need to create PRs.

## Detection
Observable signals that you need worktrees:
- About to create a branch in main repository directory
- Blocking on one feature while wanting to work on another
- Multiple agents/runs could conflict on same branch
- Working on external repo where you need to create PR

## Pattern
Core workflow with check-first approach:
```shell
# 1. Check if worktree already exists (critical)
cd ~/gptme
git worktree list | grep feature-name

# 2. Create worktree (only if doesn't exist)
git worktree add worktree/feature-name -b feature-name origin/master
cd worktree/feature-name

# 3. Do work, commit, push
git push origin feature-name
gh pr create

# 4. After merge, cleanup
cd ~/gptme
git worktree remove worktree/feature-name
```

## Outcome
Following this pattern results in:
- **Parallel work**: Multiple features simultaneously
- **Clean separation**: Each feature has own directory
- **No duplicates**: Checking first avoids duplicates
- **Safe base**: origin/master prevents accidental commits

## Related
- Full guide: [knowledge/lessons/git-worktree-workflow.md](../../knowledge/lessons/git-worktree-workflow.md)
- [Git Workflow](./git-workflow.md) - General git patterns
- [When to Rebase PRs](./when-to-rebase-prs.md) - Rebase workflow
