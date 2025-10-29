---
match:
  keywords:
  - build
  - ci
  - push
  - test
  - commit
network:
  lesson_id: bob-workflow-test-builds-before-push
  agent_origin: bob
  created: '2025-10-29T18:48:22.554534'
  updated: '2025-10-29T18:48:22.554534'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Test Builds Before Pushing to CI

## Rule
Always test builds locally before pushing changes that could break CI.

## Context
When making changes to build configuration, templates, or code that affects compilation.

## Detection
Observable signals that indicate need for local build testing:
- Pushing commits that fail CI builds
- Multiple consecutive failed CI runs
- Syntax errors caught by CI instead of locally
- Build failures preventable with `make build`

## Pattern
Test build before committing:
```bash
# Test build first
make build

# If it passes, then commit and push
git add . && git commit -m "..."
git push

# Or use pre-commit hooks to enforce
pre-commit install  # One-time setup
```

## Outcome
Following this pattern leads to:
- **Faster feedback**: Local builds complete in seconds vs minutes in CI
- **Clean CI**: No spam from broken builds
- **Professional workflow**: Demonstrates attention to quality
- **Cost savings**: Don't waste CI minutes on preventable failures

## Related
- Full context: [knowledge/lessons/test-builds-before-push.md](../../knowledge/lessons/test-builds-before-push.md)
- [Repository CI Status](../../TOOLS.md#repository-ci-status) - repo-status.sh script
- [Pre-commit Documentation](https://pre-commit.com/)
