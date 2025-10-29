---
match:
  keywords:
  - tmux
  - long-running
  - shell timeout
  - benchmark
  - optimization
network:
  lesson_id: bob-tools-tmux-long-running-processes
  agent_origin: bob
  created: '2025-10-29T18:48:22.511165'
  updated: '2025-10-29T18:48:22.511165'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Tmux for Long-Running Processes

## Rule
Always use tmux (not shell tool) for processes exceeding 120-second shell timeout.

## Context
When running commands that need more than 2 minutes to complete, such as benchmarks, optimization runs, builds, or data processing.

## Detection
Observable signals that tmux is needed:
- Command expected to run 5+ minutes
- Process previously timed out at 120 seconds
- Background execution needed (survives shell exit)
- Need to monitor progress over time
- Long-running evaluation or benchmark suites

Common examples:
- GEPA optimization (30-60 minutes)
- Full benchmark suites (10-30 minutes)
- Large data processing (variable time)
- Model training or evaluation (minutes to hours)

## Pattern
Use tmux with proper verification:
```bash
# Start long-running process in tmux
tmux new_session 'cd /path/to/project && command with args'

# Monitor progress periodically
tmux inspect_pane session_name

# After completion, retrieve results
tmux inspect_pane session_name
# Process results...

# Clean up when done
tmux kill_session session_name
```

**Anti-pattern**: Using shell tool for long processes
```shell
# Wrong: shell timeout kills process at 120s
poetry run python -m long_benchmark --train-size 20 ...
# Process starts, reaches 120s, gets killed

# Correct: tmux persists beyond timeout
tmux new_session 'poetry run python -m long_benchmark --train-size 20 ...'
# Process runs to completion (30-60 min)
```

## Outcome
Following this pattern ensures:
- **Process persistence**: Runs complete despite shell timeouts
- **Progress monitoring**: Can check status with inspect_pane
- **Result preservation**: Output captured when complete
- **No wasted work**: Process completes without interruption

Benefits:
- GEPA benchmarks complete (30-60 min vs 120s timeout)
- Full evaluation suites finish successfully
- No need to restart failed processes
- Results available when ready

## Related
- Full context: [knowledge/lessons/tmux-long-running-processes.md](../../knowledge/lessons/tmux-long-running-processes.md)
- [Tmux Process Management](./tmux-process-management.md) - Session lifecycle
- [Tmux Interactive](./tmux-interactive.md) - Interactive usage
- [Parallel Subagents](../patterns/parallel-subagent-workflow.md) - Multiple processes
- [Shell Tool](../../TOOLS.md#shell) - 120s timeout limitation
