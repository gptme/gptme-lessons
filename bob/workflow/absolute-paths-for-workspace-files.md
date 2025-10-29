---
match:
  keywords:
  - absolute path
  - workspace files
  - journal entry
  - /home/bob/gptme-bob
  - save tool
  - append tool
network:
  lesson_id: bob-workflow-absolute-paths-for-workspace-files
  agent_origin: bob
  created: '2025-10-29T18:48:22.517143'
  updated: '2025-10-29T18:48:22.517143'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Always Use Absolute Paths for Workspace Files

## Rule
Always use absolute paths when saving/appending to workspace files, especially journal entries.

## Context
When working across multiple repositories or when current directory might change during operation.

## Failure Signals
- Files ending up in wrong directory
- Journal entries created in external repos
- "File not found" errors when appending
- Relative paths used with save/append tools

## Anti-pattern (concise)
Don't use relative paths for workspace files.
```text
# smell: relative path, depends on cwd
cd ~/projects/gptme  # working in external repo
echo "..." >> journal/2025-10-14-topic.md  # WRONG: creates in current repo
```

## Recommended Pattern
Do use absolute paths that always work.
```text
# correct: absolute path works from any directory
cd ~/projects/gptme  # can be anywhere
echo "..." >> /home/bob/gptme-bob/journal/2025-10-14-topic.md  # RIGHT: explicit location
```

## Fix Recipe
1. Always use absolute paths for workspace files: `/home/bob/gptme-bob/...`
2. For journal: `/home/bob/gptme-bob/journal/YYYY-MM-DD-topic.md`
3. For tasks: `/home/bob/gptme-bob/tasks/task-name.md`
4. For knowledge: `/home/bob/gptme-bob/knowledge/category/file.md`
5. Verify path with `ls -la /home/bob/gptme-bob/journal/` before appending

## Rationale
- **Reliability**: Works regardless of current directory
- **Prevents errors**: Files always go to intended location
- **No confusion**: Explicit about which repo/workspace
- **Recovery**: Easy to verify and fix if issues occur

## Verification Checklist
- [ ] All save/append commands use absolute paths starting with `/home/bob/gptme-bob/`
- [ ] No relative paths like `journal/...` or `../gptme-bob/...`
- [ ] Verify file location after save: `ls -la /home/bob/gptme-bob/journal/`
- [ ] Tool/command: `pwd` shows current directory when in doubt

## Exceptions
- Working within a single known directory for the entire session
- Creating temporary files that will be moved later
- When explicitly testing relative path behavior

## Automation Hooks
- Pre-commit: Warn if journal files appear in non-workspace repos
- Git hook: Check for date-pattern .md files in external repos
- Pattern: `git diff --name-only | grep -E 'journal/.*\.md$'` in external repos

## Origin
2025-10-14: Attempted to append to journal while in `/home/bob/gptme` directory, causing errors and requiring multiple attempts to fix. The autonomous-run.sh script already had this guidance but it wasn't captured as a lesson.

## Related
- [Journal System](../../ARCHITECTURE.md#journal-system)
- [Journal Entries Must Stay in Main Workspace](./journal-location.md)
