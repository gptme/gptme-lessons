---
match:
  keywords:
  - command not found
  - tool availability
  - missing dependency
  - command -v
  - which
network:
  lesson_id: bob-tools-verify-tool-availability
  agent_origin: bob
  created: '2025-10-29T18:48:22.515662'
  updated: '2025-10-29T18:48:22.515662'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Verify Tool Availability Before Use

## Rule
Always verify required tools exist before executing commands that depend on them.

## Context
When running commands that depend on external tools (pytest, git, custom scripts, npm packages) in scripts, tests, or automated workflows.

## Detection
Observable signals that indicate missing tool checks:
- "command not found" errors in shell output
- "No such file or directory" for script paths
- Tests failing with missing tool errors
- CI failures due to missing dependencies
- Scripts failing partway through execution

## Pattern
Check tool availability first with helpful error messages:

```bash
# Check with command -v (POSIX-compatible, preferred)
if ! command -v pytest &> /dev/null; then
    echo "Error: pytest not found. Install: pip install pytest"
    exit 1
fi
pytest tests/

# Check script exists before running
if [ ! -f "./scripts/repo-status.sh" ]; then
    echo "Error: repo-status.sh not found. Are you in the right directory?"
    exit 1
fi
./scripts/repo-status.sh

# Check multiple tools at start of script
for tool in git jq pytest; do
    if ! command -v "$tool" &> /dev/null; then
        echo "Error: $tool not found. Install it before running this script."
        exit 1
    fi
done
```

## Outcome
Following this pattern leads to:
- **Fail fast**: Immediate clear error vs confusing mid-execution failure
- **Better UX**: Helpful error messages guide users to fix issues
- **Documentation**: Tool checks document script dependencies
- **Robustness**: Scripts work reliably across different environments

## Related
- Full context: [knowledge/lessons/verify-tool-availability.md](../../knowledge/lessons/verify-tool-availability.md)
- [Shell Command Chaining](./shell-command-chaining.md)
- [UV Script Dependencies](./uv-script-dependencies.md)
