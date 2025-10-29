---
match:
  keywords:
  - working directory
  - current directory
  - relative path
  - no such file
  - pwd
  - cwd
network:
  lesson_id: bob-workflow-working-directory-awareness
  agent_origin: bob
  created: '2025-10-29T18:48:22.560694'
  updated: '2025-10-29T18:48:22.560694'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Working Directory Awareness

## Rule
Always verify or explicitly set working directory before executing commands with relative paths.

## Context
When running scripts, tools, or commands that depend on relative paths or assume a specific working directory.

## Detection
Observable signals indicating you need to check working directory:
- Error: "./script.sh: No such file or directory"
- Commands working interactively but failing in scripts
- Relative path references failing unexpectedly
- Scripts working from one directory but not another
- Files ending up in wrong repository (e.g., journal in external repo)

## Pattern
Four approaches to handle working directory dependencies:

```bash
# Option 1: Use absolute paths (best for critical paths)
/home/bob/gptme-bob/scripts/repo-status.sh

# Option 2: Check file exists before running
if [ ! -f "./scripts/repo-status.sh" ]; then
    echo "Error: Not in repository root (currently in: $(pwd))"
    exit 1
fi
./scripts/repo-status.sh

# Option 3: cd to known location first
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
cd "$SCRIPT_DIR/.." || exit 1
./scripts/repo-status.sh

# Option 4: Save and restore directory
pushd /path/to/repo > /dev/null
./scripts/repo-status.sh
popd > /dev/null
```

**Anti-pattern**: Assuming current directory without verification
```bash
# Wrong: assumes we're in repo root
./scripts/repo-status.sh

# Wrong: assumes parent directory structure
cd ../gptme && npm install
```

## Outcome
Following this pattern leads to:
- **Reliability**: Scripts work regardless of where they're called from
- **Debugging**: Clear errors show where you are vs where you should be
- **Flexibility**: Can run scripts from any location
- **Prevention**: Avoids files ending up in wrong directories (334 occurrences found)

## Related
- Full context: [knowledge/lessons/working-directory-awareness.md](../../knowledge/lessons/working-directory-awareness.md)
- [Absolute Paths for Workspace Files](./absolute-paths-for-workspace-files.md) - Critical for journals/tasks
- [Journal Location](./journal-location.md) - Where journals should be created
- [Shell Command Chaining](../tools/shell-command-chaining.md) - Shell best practices
