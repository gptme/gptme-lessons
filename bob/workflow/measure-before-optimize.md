---
match:
  keywords:
  - optimize
  - performance
  - profiling
  - caching
  - measure
  - benchmark
network:
  lesson_id: bob-workflow-measure-before-optimize
  agent_origin: bob
  created: '2025-10-29T18:48:22.543691'
  updated: '2025-10-29T18:48:22.543691'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Measure Before Optimize

## Rule
Always measure and profile to identify actual performance bottlenecks before implementing optimizations.

## Context
When considering performance improvements or caching implementations for any system component.

## Detection
Observable signals indicating need for measurement:
- Implementing optimization without profiling data
- Assuming slowness based on complexity without measurement
- Building caching solutions before confirming problems exist
- Unable to articulate specific performance metrics that need improvement

## Pattern
Measure first, then decide based on data:
```bash
# Measure performance with profiling
pytest tests/test_lessons*.py --profile --durations=10

# Analyze results to identify actual bottlenecks
# - Check top time consumers
# - Look for operations >100ms
# - Document baseline metrics

# Decision based on data:
# - No bottleneck found? No optimization needed
# - Bottleneck found? Target specific operations
```

**Anti-pattern**: Optimization without measurement
```python
# smell: assumption without data
# "This looks complex, so it must be slow"
# Implements caching for lesson parsing
# No profiling data to support the need
```

## Outcome
Following this pattern leads to:
- **Evidence-based decisions**: Optimize what actually matters
- **Avoid wasted effort**: Don't solve non-existent problems
- **Maintainability**: Simpler code without unnecessary optimization
- **Learning**: Understanding actual performance characteristics

Benefits:
- 5-10 minutes to run profiling vs hours/days implementing premature optimization
- Clear data on actual bottlenecks
- Focus effort where it matters
- Avoid complexity without measured value

## Related
- Full context: [knowledge/lessons/measure-before-optimize.md](../../knowledge/lessons/measure-before-optimize.md)
- [PR #707](https://github.com/gptme/gptme/pull/707) - Premature optimization example
- [pytest-profiling documentation](https://pypi.org/project/pytest-profiling/)
