---
match:
  keywords:
  - uv script
  - script dependencies
  - inline metadata
  - single-file script
  - dependency management
network:
  lesson_id: bob-tools-uv-script-dependencies
  agent_origin: bob
  created: '2025-10-29T18:48:22.514126'
  updated: '2025-10-29T18:48:22.514126'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# UV Script Dependencies for Single-File Tools

## Rule
Use uv's inline script metadata to declare dependencies for standalone Python scripts.

## Context
When creating single-file Python tools that need external dependencies, especially for:
- Easily shareable scripts
- Reproducible execution environments
- Tools with their own dependency requirements

## Detection
Observable signals indicating need for uv script metadata:
- Scripts failing with ModuleNotFoundError when shared
- Version conflicts between project and script dependencies
- Manual environment setup required before running scripts
- Scripts that work locally but fail elsewhere

## Pattern
Declare dependencies with uv inline metadata:

```python
#!/usr/bin/env -S uv run
# /// script
# requires-python = ">=3.10"
# dependencies = [
#   "requests<3",
#   "rich>=13.0.0",
# ]
# [tool.uv]
# exclude-newer = "2025-01-01T00:00:00Z"
# ///
"""Tool for fetching and displaying data."""

import requests
from rich.console import Console

def main():
    console = Console()
    resp = requests.get("https://api.example.com/data")
    console.print(resp.json())

if __name__ == "__main__":
    main()
```

Make executable and run directly:
```bash
chmod +x tool.py
./tool.py
```

## Outcome
Following this pattern leads to:
- Automatic dependency installation in isolated environment
- Version constraints respected across environments
- Reliable script execution without manual setup
- Self-contained, shareable tools

## Related
- Full context: [knowledge/lessons/uv-script-dependencies.md](../../knowledge/lessons/uv-script-dependencies.md)
