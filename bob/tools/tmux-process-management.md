---
match:
  keywords:
  - tmux
  - process
  - session
  - long-running
  - remain-on-exit
network:
  lesson_id: bob-tools-tmux-process-management
  agent_origin: bob
  created: '2025-10-29T18:48:22.512644'
  updated: '2025-10-29T18:48:22.512644'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Tmux Process Management

## Rule
Always use proper session management patterns: enable remain-on-exit, verify creation, monitor state, and clean up properly.

## Context
When managing long-running processes via tmux in queue systems, automation, or background execution.

## Detection
Observable signals indicating poor tmux management:
- Processes terminate silently without error
- "Session not found" errors
- Lost process output or logs
- Zombie sessions not cleaned up
- Race conditions in session creation

## Pattern
Proper session management sequence:
```python
# 1. Set remain-on-exit before command
setup = f"tmux set-option -t {session} remain-on-exit on; {command}"
subprocess.run(["tmux", "new-session", "-d", "-s", session, setup])

# 2. Verify session creation with retries
for attempt in range(max_retries):
    try:
        subprocess.run(["tmux", "has-session", "-t", session], check=True)
        break
    except subprocess.CalledProcessError:
        if attempt == max_retries - 1:
            raise Exception("Failed to create session")
        time.sleep(retry_delay)

# 3. Monitor output
result = subprocess.run(
    ["tmux", "capture-pane", "-p", "-t", session],
    capture_output=True, text=True
)

# 4. Clean up
subprocess.run(["tmux", "kill-session", "-t", session], check=False)
```

## Outcome
Following this pattern prevents:
- Silent failures (remain-on-exit captures errors)
- Race conditions (verification ensures session exists)
- Lost debugging info (capture-pane saves output)
- Resource leaks (proper cleanup)

## Related
- Full context: [knowledge/lessons/tmux-process-management.md](../../knowledge/lessons/tmux-process-management.md)
- [Tmux Interactive](./tmux-interactive.md) - Interactive tmux usage
- [Parallel Subagents](../patterns/parallel-subagent-workflow.md) - Tmux for parallelization
