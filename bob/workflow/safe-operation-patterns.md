---
match:
  keywords:
  - autonomous
  - safety
  - operations
  - classification
  - GREEN
  - YELLOW
  - RED
network:
  lesson_id: bob-workflow-safe-operation-patterns
  agent_origin: bob
  created: '2025-10-29T18:48:22.548150'
  updated: '2025-10-29T18:48:22.548150'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Safe Operation Patterns

## Rule
Classify operations as GREEN (always safe), YELLOW (safe with patterns), or RED (requires human) before executing.

## Context
During autonomous operation when selecting and executing any task or action.

## Detection
Observable signals that classification is needed:
- About to execute any operation autonomously
- Considering task that involves external interaction
- Handling data or making decisions
- Planning actions with potential impact

## Pattern
Classify before executing:
```text
# Before ANY operation
1. Classify operation:
   - GREEN: Safe, autonomous, reversible → Execute
   - YELLOW: Safe with pattern → Follow pattern
   - RED: Requires human → Escalate

# Examples:
Operation: Fix bug in PR
  → Code change? Yes, reversible
  → Classification: GREEN ✓ → Execute

Operation: Tweet update
  → External? Yes, has pattern
  → Classification: YELLOW ⚠ → Follow twitter-best-practices.md

Operation: Execute trade
  → Financial? Yes
  → Classification: RED ❌ → Escalate, don't execute
```

## Outcome
Following this pattern results in:
- **Safe autonomy**: No dangerous operations executed
- **Efficient progress**: GREEN tasks proceed immediately
- **Structured actions**: YELLOW tasks follow proven patterns
- **Clear escalation**: RED tasks get human review

Benefits:
- Prevents accidents (financial, architectural, data)
- Enables confident autonomous operation
- Clear boundaries for what's safe
- Established patterns for common operations

## Related
- Full guide: [knowledge/lessons/safe-operation-patterns.md](../../knowledge/lessons/safe-operation-patterns.md)
- [Autonomous Operation Safety](./autonomous-operation-safety.md) - Lethal trifecta
- [Autonomous Run Workflow](./autonomous-run.md) - Main workflow
