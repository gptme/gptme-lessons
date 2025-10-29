---
match:
  keywords:
  - shell variable
  - bare variable
  - dollar sign
  - command not found
  - bash
network:
  lesson_id: bob-tools-shell-variable-syntax
  agent_origin: bob
  created: '2025-10-29T18:48:22.507947'
  updated: '2025-10-29T18:48:22.507947'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Shell Variable Syntax

## Rule
Always use `$` prefix when referencing variables in shell commands.

## Context
When constructing shell commands programmatically or writing shell scripts.

## Detection
Observable signals indicating missing `$` prefix:
- Error: `bash: VARIABLE_NAME: command not found`
- Variable names appearing as bare words in commands
- Code snippets being executed as shell commands
- All-caps identifiers used as commands

**Common examples from logs**:
- `LLM_API_TIMEOUT: command not found` (8 occurrences)
- `NOT_GIVEN: command not found` (4 occurrences)
- `length: command not found` (4 occurrences)
- `300.0: command not found` (2 occurrences)

## Pattern
Use proper variable syntax with `$` prefix:
```shell
# Wrong: bare variable name
LLM_API_TIMEOUT  # bash tries to run as command

# Correct: with $ prefix
echo $LLM_API_TIMEOUT  # prints variable value

# Wrong: code snippet in shell
NOT_GIVEN  # Python constant as command

# Correct: Python in Python context
python -c "print(NOT_GIVEN)"

# Wrong: numeric literal as command
300.0

# Correct: in proper context
timeout 300 command  # integer for timeout
```

## Outcome
Following this pattern leads to:
- Correct variable expansion in all contexts
- No "command not found" errors (prevents 20+ occurrences)
- Clear distinction between variables and commands
- Proper language context separation (shell vs Python)

## Related
- Full context: [knowledge/lessons/shell-variable-syntax.md](../../knowledge/lessons/shell-variable-syntax.md)
- [Shell Command Validation](../../TOOLS.md#shell-command-validation) - Automated detection
- [Shell Tool](../../TOOLS.md#shell) - Shell tool documentation
