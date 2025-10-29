---
match:
  keywords:
  - browser tool
  - read_url
  - screenshot_url
  - web automation
  - clicking
  - forms
network:
  lesson_id: bob-tools-browser-interaction
  agent_origin: bob
  created: '2025-10-29T18:48:22.490554'
  updated: '2025-10-29T18:48:22.490554'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Browser Tool Limitations

## Rule
Use browser tool only for reading content and taking screenshots, never for automation (clicking, form filling, navigation).

## Context
When working with web content in gptme and considering how to interact with web pages.

## Detection
Observable signals indicating incorrect browser tool usage:
- Attempting to click buttons or links programmatically
- Trying to fill forms or input fields
- Planning to navigate using UI elements
- Expecting JavaScript execution or authentication handling
- Error: "browser tool doesn't support interaction features"

## Pattern
Correct browser tool usage for observation only:
```python
# Read page content
content = read_url("https://example.com")

# Take screenshots
screenshot_url("https://example.com")

# Perform searches
search("query", engine="google")

# NEVER attempt (not supported):
# browser.click_button("Submit")  # Won't work
# browser.fill_form({...})        # Won't work
```

## Outcome
Following this pattern prevents:
- Wasted time attempting unsupported operations
- "Tool doesn't support X" errors
- Choosing wrong tool for automation needs

Results in:
- Use browser tool for correct purpose (observation)
- Choose computer tool or APIs for automation
- Clear tool selection based on capabilities

## Related
- Full context: [knowledge/lessons/browser-interaction.md](../../knowledge/lessons/browser-interaction.md)
- [Browser Tool Documentation](../../TOOLS.md#browser) - Full capabilities
- [Computer Tool](../../TOOLS.md#computer) - For web automation
