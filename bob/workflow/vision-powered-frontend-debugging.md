---
match:
  keywords:
  - frontend
  - website
  - css
  - styling
  - visual
  - screenshot
  - debug
network:
  lesson_id: bob-workflow-vision-powered-frontend-debugging
  agent_origin: bob
  created: '2025-10-29T18:48:22.557371'
  updated: '2025-10-29T18:48:22.557371'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Vision-Powered Frontend Debugging

## Rule
Always use screenshots for frontend debugging and verification, making visual issues immediately visible.

## Context
When working on frontend code (HTML, CSS, styling, layout, responsive design) where visual verification is needed.

## Detection
Observable signals indicating need for screenshot verification:
- Making frontend changes without visual verification
- Multiple commit attempts to fix visual issues
- Uncertainty about whether CSS changes worked
- Debugging styling issues through code inspection alone

## Pattern
Use vision tool to verify changes immediately:
```python
# After making frontend changes
from gptme.tools.vision import screenshot
screenshot()  # Takes screenshot of current desktop

# Or for specific URL:
from gptme.tools.browser import screenshot_url
screenshot_url('http://localhost:3000')
```

## Outcome
Following this pattern results in:
- Immediate visual feedback on changes
- Visual bugs caught before commit
- Faster iteration without describing appearance
- Objective verification via screenshots

## Related
- Full context: [knowledge/lessons/vision-powered-frontend-debugging.md](../../knowledge/lessons/vision-powered-frontend-debugging.md)
- [Vision Tool](../../TOOLS.md#vision) - Screenshot capabilities
- [Browser Tool](../../TOOLS.md#browser) - URL screenshot function
