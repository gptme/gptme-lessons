---
match:
  keywords:
  - project directory
  - project location
  - cd
  - projects
  - Programming
  - /home/bob
network:
  lesson_id: bob-workflow-directory-structure-awareness
  agent_origin: bob
  created: '2025-10-29T18:48:22.533415'
  updated: '2025-10-29T18:48:22.533415'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Directory Structure Awareness

## Rule
Projects are located at `/home/bob/PROJECT`, NOT `/home/bob/Programming/PROJECT`.

## Context
When navigating to project directories or constructing paths to projects.

## Detection
Observable signals that indicate you need this rule:
- Error: `cd: /home/bob/Programming/PROJECT: No such file or directory`
- Assuming projects in `~/Programming/` when they're in `~/`
- Path construction errors with incorrect directory assumptions
- Failed file operations due to wrong directory paths

**Common pattern** (15+ occurrences in autonomous run logs):
- `cd /home/bob/Programming/gptme` → No such file or directory
- `cd /home/bob/Programming/alice` → No such file or directory

## Pattern
Use correct paths and verify existence before navigation:

```shell
# ❌ Wrong: Assuming Programming directory
cd /home/bob/Programming/gptme  # WRONG PATH

# ✅ Correct: Projects at root of home directory
cd /home/bob/gptme

# ✅ Correct: Via workspace symlinks (always reliable)
cd /home/bob/gptme-bob/projects/gptme

# ✅ Correct: Check existence before cd
if [ -d "/home/bob/gptme" ]; then
    cd /home/bob/gptme
else
    echo "Error: Project directory not found"
    exit 1
fi
```

## Outcome
Following this pattern leads to:
- No "No such file or directory" errors
- Consistent path handling across sessions
- Reliable navigation using workspace symlinks
- Prevented 15+ types of common navigation errors

## Related
- Full context: [knowledge/lessons/directory-structure-awareness.md](../../knowledge/lessons/directory-structure-awareness.md)
- [Shell Path Quoting](../tools/shell-path-quoting.md)
- [Working Directory Awareness](./working-directory-awareness.md)
- [TOOLS.md - Directory Structure](../../TOOLS.md#directory-structure)
