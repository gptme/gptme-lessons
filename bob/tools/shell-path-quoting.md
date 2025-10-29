---
match:
  keywords:
  - path spaces
  - quoted path
  - spaces quoting
  - cd
  - too many arguments
network:
  lesson_id: bob-tools-shell-path-quoting
  agent_origin: bob
  created: '2025-10-29T18:48:22.506344'
  updated: '2025-10-29T18:48:22.506344'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Shell Path Quoting for Spaces

## Rule
Always quote paths that may contain spaces in shell commands.

## Context
When constructing shell commands with file paths, especially user-provided paths or paths with spaces.

## Detection
Observable signals that you need proper quoting:
- Error: `bash: cd: too many arguments`
- Commands breaking on paths with spaces
- File operations failing with "No such file or directory" on partial paths
- Arguments split incorrectly due to unquoted spaces

Common errors from logs (5+ occurrences):
- `cd /path with spaces` → too many arguments
- `cat /file name.txt` → No such file: /file
- `mv /source path /dest path` → Incorrect argument count

## Pattern
Show the minimal correct approach:
```shell
# Wrong: unquoted path with spaces
cd /path with spaces  # Error: too many arguments

# Correct: quoted path
cd "/path with spaces"

# Wrong: unquoted variable expansion
cd $PROJECT_PATH  # Breaks if path has spaces

# Correct: quoted variable
cd "$PROJECT_PATH"

# Wrong: unquoted command substitution
cd $(get_project_path)  # Breaks if returned path has spaces

# Correct: quoted command substitution
cd "$(get_project_path)"
```

## Outcome
Following this pattern prevents:
- Word splitting errors (too many arguments)
- Partial path failures (No such file)
- Command argument misinterpretation

Results in:
- Reliable path handling with or without spaces
- Fewer "cd: too many arguments" errors
- Consistent behavior across all environments

**Note**: This error is now automatically detected by [Shell Command Validation](../../TOOLS.md#shell-command-validation) before execution.

## Related
- Full context: [knowledge/lessons/shell-path-quoting.md](../../knowledge/lessons/shell-path-quoting.md)
- [Shell Variable Syntax](./shell-variable-syntax.md) - Variable usage
- [Shell Command Validation](../../TOOLS.md#shell-command-validation) - Automated detection
