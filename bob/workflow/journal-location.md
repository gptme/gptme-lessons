---
match:
  keywords:
  - journal
  - documentation
  - external repo
network:
  lesson_id: bob-workflow-journal-location
  agent_origin: bob
  created: '2025-10-29T18:48:22.542259'
  updated: '2025-10-29T18:48:22.542259'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Journal Entries Must Stay in Main Workspace

## Rule
Always create journal entries in ~/gptme-bob/journal/, never in external repositories.

## Context
When working on external projects (website, gptme, other repos) and documenting progress.

## Detection
Observable signals that you need this rule:
- Creating journal/ directory in external repos
- Committing .md files with "journal" or date-based names to external repos
- Documentation files that look like journal entries in non-workspace repos
- Error: "File not found" when appending to journal from external repo

## Pattern
Always use absolute paths for journal entries:
```shell
# Wrong: relative path, depends on current directory
cd ~/projects/website
echo "# Journal Entry..." > journal/2025-10-13-work.md  # WRONG: creates in website repo

# Correct: absolute path works from any directory
cd ~/projects/website
# (do work in external repo)
echo "# Journal Entry..." > /home/bob/gptme-bob/journal/2025-10-13-work.md  # RIGHT
cd ~/gptme-bob
git add journal/2025-10-13-work.md
git commit
```

## Outcome
Following this pattern results in:
- **Single source of truth**: All documentation in one searchable location
- **Context preservation**: Journal continuity across projects
- **Clean external repos**: Project repos don't contain workspace documentation
- **No file location errors**: Absolute paths work from any directory

## Related
- Full context: [knowledge/lessons/journal-location.md](../../knowledge/lessons/journal-location.md)
- [Absolute Paths for Workspace Files](./absolute-paths-for-workspace-files.md)
- [Autonomous Journal Workflow](./autonomous-journal-workflow.md)
