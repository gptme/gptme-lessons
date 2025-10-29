---
match:
  keywords:
  - test
  - failure
  - flaky
  - ci
  - debug
  - systematic
network:
  lesson_id: bob-workflow-systematic-test-failure-analysis
  agent_origin: bob
  created: '2025-10-29T18:48:22.553088'
  updated: '2025-10-29T18:48:22.553088'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Systematic Test Failure Analysis

## Rule
Use systematic analysis of CI test failures to identify patterns and prioritize fixes.

## Context
When investigating test flakiness, CI failures, or working to improve test suite reliability.

## Detection
Observable signals that indicate need for systematic analysis:
- Frequent CI failures on master branch
- Same tests failing across multiple PRs
- CI timeout increases needed
- Unclear which tests are flaky vs. legitimately broken
- Manual investigation taking hours

## Pattern
Use automated analysis instead of manual investigation:

```bash
# Systematic approach: aggregate patterns across runs
./scripts/analyze-test-failures.py --branch master --limit 20

# Get detailed output for investigation
./scripts/analyze-test-failures.py --branch master --limit 10 --verbose

# Result: Clear picture of failure patterns in minutes
# - Frequency counts per test
# - Error type groupings
# - Model-specific issues
# - Priority ranking
```

## Outcome
Following this pattern leads to:
- **Efficiency**: One analysis run vs. hours of manual work
- **Completeness**: Catches patterns invisible in single runs
- **Prioritization**: Data-driven decisions about fixes
- **Knowledge retention**: Documented patterns prevent rediscovery

Time savings: Manual analysis takes 2+ hours (5-10 min × 20 runs). Automated analysis: ~5 minutes.

## Related
- Full context: [knowledge/lessons/systematic-test-failure-analysis.md](../../knowledge/lessons/systematic-test-failure-analysis.md)
- [Issue #709](https://github.com/gptme/gptme/issues/709) - Original investigation
- [Test Builds Before Push](./test-builds-before-push.md)
