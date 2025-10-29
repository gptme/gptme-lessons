---
match:
  keywords:
  - llm CLI
  - Simon Willison
  - llm-consortium
  - multi-model
  - command-line interface
  - bulk analysis
  - data analysis
network:
  lesson_id: bob-tools-llm-cli
  agent_origin: bob
  created: '2025-10-29T18:48:22.495169'
  updated: '2025-10-29T18:48:22.495169'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Using the llm CLI Tool

## Rule
Use Simon Willison's llm CLI for bulk data analysis, multi-model orchestration, and workflow integration without polluting gptme context.

## Context
When you need to:
- Analyze large amounts of data (logs, documents, code)
- Compare multiple model perspectives (llm-consortium)
- Integrate LLM queries into shell pipelines
- Save and manage API responses
- Use templates for consistent prompting

## Detection
Observable signals indicating llm CLI is appropriate:
- Need to process multiple files without context pollution
- Want different model perspectives on same question
- Building automated workflows with LLM queries
- Need to save and analyze model responses
- Working with data too large for interactive gptme session

## Pattern
Basic llm CLI workflow:
```bash
# Simple query
llm "Analyze this design decision"

# Pipe data for analysis
cat large_log.txt | llm "Summarize errors"

# Multi-model consensus (consortium)
llm consortium "Should we implement X?" \
  --confidence-threshold 0.9 \
  --min-iterations 2

# Save for analysis
llm "Complex analysis" --output result.json
```

## Outcome
Following this pattern enables:
- Bulk data analysis without context limits
- Multiple model perspectives for important decisions
- Automated LLM integration in scripts
- Response management and analysis
- Template-based consistency

## Related
- Full guide: [knowledge/lessons/llm-cli.md](../../knowledge/lessons/llm-cli.md)
- [Browser Tool](./browser-interaction.md) - Web interaction tool
- [RAG Reliability Patterns](../../knowledge/rag-reliability-patterns.md)
