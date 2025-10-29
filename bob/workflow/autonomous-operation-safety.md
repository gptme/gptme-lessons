---
match:
  keywords:
  - autonomous
  - safety
  - lethal trifecta
  - private data
  - security
network:
  lesson_id: bob-workflow-autonomous-operation-safety
  agent_origin: bob
  created: '2025-10-29T18:48:22.523103'
  updated: '2025-10-29T18:48:22.523103'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Autonomous Operation Safety

## Rule
Never combine private data access, untrusted content processing, and external communication in a single operation.

## Context
During autonomous operations when handling data, processing content, or communicating externally.

## Detection
Observable signals that indicate lethal trifecta risk:
- Operation involves reading private/sensitive data
- Processing user-submitted or external content
- About to send data via HTTP, email, webhook, or other channels
- Multiple security boundaries being crossed
- Handling secrets or credentials with external systems

## Pattern
Isolate operations to avoid lethal trifecta:
```text
# Safe combinations (never all three together)
READ_ONLY = {
    "Private data + Analysis": Safe (no external communication)
    "Public research + Communication": Safe (no private data)
    "Trusted content + Communication": Safe (no untrusted content)
}

# DANGEROUS: All three elements (lethal trifecta)
read_private_emails()        # 1. Private data
process_user_input()         # 2. Untrusted content
send_http_request(data)      # 3. External communication
# → Perfect prompt injection vulnerability

# Safe: Separate operations by context
if has_private_data and has_untrusted_content:
    disable_external_communication()
```

## Outcome
Following this pattern prevents:
- **Prompt injection attacks**: Can't leak private data through untrusted content
- **Data exfiltration**: Private data not exposed to external systems
- **Security breaches**: Operations isolated by security boundaries
- **Audit failures**: Clear separation enables tracking

Benefits:
- Safe autonomous operation
- Defense against adversarial prompts
- Clear security boundaries
- Auditable operations

## Related
- Full context: [knowledge/lessons/autonomous-operation-safety.md](../../knowledge/lessons/autonomous-operation-safety.md)
- [Safe Operation Patterns](./safe-operation-patterns.md) - GREEN/YELLOW/RED classification
- [knowledge/lethal-trifecta.md](../../knowledge/lethal-trifecta.md) - Simon Willison's framework
