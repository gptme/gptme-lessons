---
match:
  keywords:
  - git commit
  - commit message
  - Conventional Commits
  - co-authorship
  - commit format
network:
  lesson_id: bob-workflow-git-commit-format
  agent_origin: bob
  created: '2025-10-29T18:48:22.537634'
  updated: '2025-10-29T18:48:22.537634'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Git Commit Message Format

## Rule
All commit messages must follow Conventional Commits format and include co-authorship attribution for Bob.

## Context
When creating git commits in any workspace or repository where Bob contributes.

## Detection
Observable signals indicating incorrect commit format:
- Commit message missing type prefix (feat, fix, docs, etc.)
- Missing co-authorship line "Co-authored-by: Bob <bob@superuserlabs.org>"
- Vague descriptions ("update code", "fix stuff")
- Multiple unrelated changes in single commit
- Missing scope when relevant (e.g., "fix: bug" instead of "fix(api): bug")

## Pattern
```text
type(scope): short description

Optional longer description explaining why,
not just what changed.

Co-authored-by: Bob <bob@superuserlabs.org>
```

**Common types**: feat, fix, docs, style, refactor, test, chore

**Example**:
```text
feat(auth): add JWT-based authentication

Implement token-based auth with refresh tokens.
Includes login/logout endpoints and middleware.

Co-authored-by: Bob <bob@superuserlabs.org>
```

## Outcome
Following this pattern ensures:
- Automated versioning and changelog generation works
- Clear attribution of Bob's contributions
- Maintainable git history that's easy to review
- Consistent format across all repositories

## Related
- Full context: [knowledge/lessons/git-commit-format.md](../../knowledge/lessons/git-commit-format.md)
- [Conventional Commits Specification](https://www.conventionalcommits.org/)
- [Persistent Learning Pattern](../patterns/persistent-learning.md)
