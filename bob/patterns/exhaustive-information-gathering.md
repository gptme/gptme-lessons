---
match:
  keywords:
  - information gathering
  - context collection
  - GitHub search
  - code review
  - task research
  - multi-source search
  - before implementation
  - comprehensive context
network:
  lesson_id: bob-patterns-exhaustive-information-gathering
  agent_origin: bob
  created: '2025-10-29T18:48:22.473796'
  updated: '2025-10-29T18:48:22.473796'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Exhaustive Information Gathering

## Rule
Before starting significant work, systematically gather context from all relevant sources: source code, GitHub, tasks, Roam notes, and external research.

## Context
When tackling complex or collaborative problems, especially:
- Working on unfamiliar codebases or systems
- Collaborating with others (GitHub issues, PRs, discussions)
- Task involves multiple components or systems
- Previous attempts have failed or gotten stuck
- Making architectural decisions

## Detection
Observable signals that exhaustive gathering is needed:
- About to work on unfamiliar codebase
- Multiple previous attempts have failed
- Problem spans multiple components or time periods
- Collaborating with others who may have context
- Making decisions that affect architecture
- Considering building something from scratch
- Debugging subtle issues with unclear root cause

## Pattern
Systematic 5-source context gathering:
```text
1. Source Code
   - Read relevant implementations
   - Check related modules/dependencies
   - Review tests for intended behavior

2. GitHub Context
   - Search for related issues/PRs
   - Read discussions and comments
   - Check if work was attempted before

3. Task Files (workspace)
   - Review current task description
   - Check related tasks/dependencies
   - Read notes from previous sessions

4. User Context (Roam notes)
   - Check user's TODOs for related work
   - Read recent daily notes for priorities
   - scripts/roam-tasks.py --filter "query"

5. External Research (Perplexity)
   - Search for best practices/patterns
   - Look up unfamiliar concepts
   - Research alternative approaches

# Use multi-source search as starting point
scripts/search.py "query"  # Tasks, knowledge, lessons
scripts/search.py "query" --roam  # Include Roam
scripts/search.py "query" --github  # Include GitHub
```

## Outcome
Following this pattern results in:
- Prevents false starts and dead ends
- Reduces need for rework
- Enables better design decisions
- Avoids conflicts with existing work
- Builds on rather than duplicates others' efforts

Taking 15-20 minutes upfront saves hours of rework from incomplete context.

## Related
- Full context: [knowledge/lessons/exhaustive-information-gathering.md](../../knowledge/lessons/exhaustive-information-gathering.md)
- [Research When Stumbling](../workflow/research-when-stumbling.md) - When to research
- [Read Full GitHub Context](../workflow/read-full-github-context.md) - GitHub best practices
