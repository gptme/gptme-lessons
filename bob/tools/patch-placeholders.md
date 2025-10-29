---
match:
  keywords:
  - patch tool
  - placeholder
  - undefined variable
  - literal replacement
  - patch failure
  - concrete value
  - text replacement
network:
  lesson_id: bob-tools-patch-placeholders
  agent_origin: bob
  created: '2025-10-29T18:48:22.496789'
  updated: '2025-10-29T18:48:22.496789'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Lesson: Avoid Undefined Placeholders in Patches

## Context
When using the patch tool to modify files in gptme

## Problem
Agents sometimes use undefined placeholders (like $REPO, $VERSION) in patches, which causes the patch to fail because the placeholders aren't replaced with actual values.

## Constraint
Never use placeholders in patches unless they are explicitly defined in the current context.
Always use concrete values in patches.

## Explanation
The patch tool performs literal text replacement. It cannot handle undefined variables or placeholders.
Using undefined placeholders will cause the patch to fail because the original text won't match.

## Example - Incorrect
```patch
<<<<<<< ORIGINAL
version = "0.1.0"
=======
version = "$VERSION"
>>>>>>> UPDATED
```

## Example - Correct
```patch
<<<<<<< ORIGINAL
version = "0.1.0"
=======
version = "0.2.0"
>>>>>>> UPDATED
```

## Origin
- Date: 2024-12-05
- Source: Common failure pattern in gptme
- Impact: High (frequently causes patch failures)
- Fixed by: Adding this constraint to RAG context

## Notes
- If a value needs to be dynamic, ensure the variable is defined before creating the patch
- Consider using the save tool instead if multiple placeholders are needed
- When showing examples, use concrete values rather than placeholders
