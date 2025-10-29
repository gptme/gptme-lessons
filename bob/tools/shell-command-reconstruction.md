---
match:
  keywords:
  - command reconstruction
  - shlex.join
  - pipe operator
  - shell operators
  - tilde expansion
network:
  lesson_id: bob-tools-shell-command-reconstruction
  agent_origin: bob
  created: '2025-10-29T18:48:22.504685'
  updated: '2025-10-29T18:48:22.504685'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Shell Command Reconstruction with shlex.join()

## Rule
Don't use `shlex.join()` to reconstruct shell commands containing operators or special characters requiring shell expansion.

## Context
When reconstructing shell commands from tokenized lists in Python, particularly for commands with pipe operators, logical operators, or tilde expansion.

## Detection
Observable signals that indicate this issue:
- Error: `bash: cd: too many arguments`
- Tilde paths not expanding (`~/file` stays literal)
- Shell operators treated as strings instead of operators
- Commands working manually but failing programmatically
- Operators appearing quoted in error messages

## Pattern
Detect operators and use appropriate joining:

```python
# Check for operators or special characters
cmd_list = ['cd', '/tmp', '&&', 'echo', 'test']
has_operators = any(op in cmd_list for op in ['&&', '||', ';', '|'])
has_tilde = any('~' in arg for arg in cmd_list)

# Use appropriate joining method
if has_operators or has_tilde:
    cmd = " ".join(cmd_list)  # Preserve shell semantics
else:
    cmd = shlex.join(cmd_list)  # Safe argument quoting

# Result: "cd /tmp && echo test" - operators work correctly
```

## Outcome
Following this pattern leads to:
- **Correct execution**: Shell interprets operators properly
- **Expansion working**: Tilde and other expansions function
- **No quoting issues**: Operators remain functional
- **Maintained security**: Still use shlex.join() when appropriate

## Related
- Full context: [knowledge/lessons/shell-command-reconstruction.md](../../knowledge/lessons/shell-command-reconstruction.md)
- [Shell Tool](../../TOOLS.md#shell)
- [Shell Command Chaining](./shell-command-chaining.md)
