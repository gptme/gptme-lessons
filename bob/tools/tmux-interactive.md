---
match:
  keywords:
  - tmux tool
  - interactive process
  - OAuth flow
  - session management
  - send_keys
  - inspect_pane
  - new_session
  - user input
  - long-running process
network:
  lesson_id: bob-tools-tmux-interactive
  agent_origin: bob
  created: '2025-10-29T18:48:22.509571'
  updated: '2025-10-29T18:48:22.509571'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Using tmux for Interactive Processes

## Rule
Always use the tmux tool (not shell) for interactive processes, clearing pane state between retries and verifying output after each step.

## Context
When dealing with interactive processes requiring user input or authorization flows (OAuth, CLI wizards, long-running servers).

## Detection
Observable signals indicating need for tmux-based interaction:
- Process requires multiple steps of user input
- Authorization flow needs callback URL submission
- Output must be monitored between input steps
- Failed attempts leave messy state requiring cleanup
- Direct shell commands for interactive input failing

## Pattern
```tmux
# Step 1: Start the interactive process
new_session './interactive-command'

# Step 2: Verify current state
inspect_pane session_1

# Step 3: Send input when ready
send_keys session_1 'user input' Enter

# Step 4: Verify success
inspect_pane session_1

# If retry needed: Clear before retrying
send_keys session_1 clear Enter
send_keys session_1 './command --retry' Enter
```

## Outcome
Following this pattern leads to:
- Reliable input delivery (tmux tool handles terminal properly)
- Clean retry attempts (cleared pane prevents confusion)
- Observable state (inspect_pane shows exact output)
- Preserved context (session persists between steps)

## Related
- Full context: [knowledge/lessons/tmux-interactive.md](../../knowledge/lessons/tmux-interactive.md)
- [Tmux Process Management](./tmux-process-management.md) - Long-running processes
