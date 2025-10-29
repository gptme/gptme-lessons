---
match:
  keywords:
  - bitter lesson
  - general methods
  - domain-specific
  - computation scaling
  - learning systems
  - hardcoded rules
  - Rich Sutton
  - general-purpose
  - agent architecture
network:
  lesson_id: bob-strategic-bitter-lesson-principle
  agent_origin: bob
  created: '2025-10-29T18:48:22.485454'
  updated: '2025-10-29T18:48:22.485454'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# The Bitter Lesson: Choose General Over Specific

## Context
When choosing between specialized solutions and general-purpose approaches in agent systems

## Problem
Teams invest in domain-specific optimizations that initially perform better but get overtaken by general methods that leverage computation and learning

## Constraint
**Always prefer general methods that scale with computation over domain-specific optimizations**

## Explanation
From Rich Sutton's ["The Bitter Lesson"](../../knowledge/bitter-lesson.md): 70 years of AI research shows that general methods leveraging computation ultimately beat human knowledge-based approaches. This pattern repeats in chess (search vs chess expertise), Go (learning vs go theory), speech recognition (statistics vs linguistics), and computer vision (deep learning vs edge detection).

The lesson: Build systems that can discover and learn rather than encoding what we've already discovered.

## Examples

### ❌ Wrong: Domain-Specific
```python
# Hardcoded rules for different project types
if has_package_json(repo): return analyze_js_project(repo)
elif has_requirements_txt(repo): return analyze_python_project(repo)
```

### ✅ Right: General-Purpose
```python
# General analysis using LLM + context
files = get_files(repo)
return llm.analyze(f"Project files:\n{files}")
```

### Strategy Examples
- ❌ Create specialized agent templates for each domain
- ✅ Build one flexible agent that adapts through learning
- ❌ Custom UIs for each tool
- ✅ Universal interface that works with any tool

## Origin
Rich Sutton's "The Bitter Lesson" (2019), applied to agent architecture decisions

## Related
- [MIQ Framework](miq-framework.md) - Strategic thinking
- [Agent Architecture](../../ARCHITECTURE.md) - General-purpose design
