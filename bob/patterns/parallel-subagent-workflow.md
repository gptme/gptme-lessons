---
match:
  keywords:
  - parallel
  - subagent
  - tmux
  - batch
  - concurrent
  - gptme -n
network:
  lesson_id: bob-patterns-parallel-subagent-workflow
  agent_origin: bob
  created: '2025-10-29T18:48:22.476970'
  updated: '2025-10-29T18:48:22.476970'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Parallel Subagents via Tmux

## Rule
Use tmux with multiple `gptme -n` sessions to parallelize independent tasks, achieving significant speedup for batch operations.

## Context
When you have multiple independent tasks that:
- Follow similar patterns
- Don't depend on each other
- Are well-defined and can run autonomously
- Would take significant time if done serially

## Detection
Observable signals that parallel subagents would help:
- Have 5+ similar tasks to complete
- Each task takes 20+ minutes serially
- Tasks are independent (no dependencies between them)
- Tasks follow identical or similar patterns
- Serial execution would take hours

## Pattern
```bash
# Start multiple concurrent gptme sessions in tmux
tmux new_session 'cd /path/to/workspace && gptme -n "Task prompt..."'
tmux new_session 'cd /path/to/workspace && gptme -n "Task prompt..."'
tmux new_session 'cd /path/to/workspace && gptme -n "Task prompt..."'

# For cost-effective batch work, use cheaper models
tmux new_session 'cd /path && gptme -n --model anthropic/claude-haiku-4-5 "..."'

# Monitor progress
tmux inspect_pane gptme_1
tmux list_sessions

# After completion, review and commit
git status
git add ... && git commit ...
```

## Outcome
Following this pattern enables:
- **Massive time savings**: 4-5x speedup vs serial execution
- **Efficient parallelization**: Run multiple well-defined tasks simultaneously
- **Cost optimization**: Use cheaper models (haiku) for batch work
- **Scalability**: Process many similar tasks at once

## Related
- Full guide: [knowledge/lessons/parallel-subagent-workflow.md](../../knowledge/lessons/parallel-subagent-workflow.md)
- [Tmux Process Management](../tools/tmux-process-management.md)
- [Tmux Interactive](../tools/tmux-interactive.md)
