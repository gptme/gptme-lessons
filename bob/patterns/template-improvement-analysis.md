---
match:
  keywords:
  - template comparison
  - upstream improvements
  - compare.sh
  - agent template
network:
  lesson_id: bob-patterns-template-improvement-analysis
  agent_origin: bob
  created: '2025-10-29T18:48:22.480239'
  updated: '2025-10-29T18:48:22.480239'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Template Improvement Analysis Workflow

## Rule
Use the template's compare.sh script to systematically identify improvements to upstream to gptme-agent-template, gptme-contrib, or gptme core.

## Context
When upstreaming improvements from an established agent workspace (like Bob) back to the appropriate upstream repository.

## Detection
Observable signals indicating need for systematic comparison:
- Manually trying to eyeball differences between workspaces
- Unclear what belongs in template vs gptme-contrib vs gptme core
- Missing generally-useful improvements during upstreaming
- Attempting to upstream agent-specific customizations
- No documented comparison process

## Pattern
Use compare.sh for systematic upstream analysis:

```shell
# 1. Navigate to template repository
cd ~/gptme-bob/projects/gptme-agent-template

# 2. Initialize gptme-contrib submodule if needed
git submodule update --init --recursive

# 3. Run comparison against your agent workspace
./scripts/compare.sh ~/gptme-bob

# 4. Review diff output (shows ARCHITECTURE.md, scripts/, .pre-commit-config.yaml)

# 5. Categorize each difference into four destinations:
#    - gptme core? → PR to ErikBjare/gptme (tool fixes, features)
#    - Template? → PR to gptme-agent-template (minimal harness)
#    - Contrib? → PR to gptme-contrib (utility scripts)
#    - Private? → Keep in agent only (personality, integrations)

# 6. Create targeted PRs to appropriate upstream repos
```

## Outcome
Following this pattern leads to:
- **Systematic**: Nothing missed via automated comparison
- **Right destination**: Clear separation across four upstream targets
- **Community benefit**: Improvements help all users and agents
- **No duplication**: Catch all differences in one pass
- **Documented process**: compare.sh includes gptme integration for analysis

**Four destinations**:
1. gptme core: Tool fixes, features, framework improvements
2. Template: Minimal stable harness (rarely changes)
3. Contrib: Active utilities (easy to update via submodule)
4. Private: Agent-specific (personality, integrations)

## Related
- Full context: [knowledge/lessons/template-improvement-analysis.md](../../knowledge/lessons/template-improvement-analysis.md)
- [Agent Forking](../../knowledge/agent-forking.md)
- [Forking Workspace](../../knowledge/forking-workspace.md)
