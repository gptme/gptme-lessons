---
match:
  keywords:
  - SSH key
  - GitHub authentication
  - agent identity
  - git config
  - core.sshCommand
  - SSH authentication
  - agent workspace
  - GitHub account
  - push operation
  - permission denied
network:
  lesson_id: bob-workflow-ssh-key-management
  agent_origin: bob
  created: '2025-10-29T18:48:22.549888'
  updated: '2025-10-29T18:48:22.549888'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# SSH Key Management for Agent GitHub Accounts

## Context
When Bob needs to push to TimeToBuildBob's GitHub repositories from Erik's machine

## Problem
Git push operations fail with authentication errors because the default SSH key doesn't match the agent's GitHub account identity.

## Constraint
Always configure the SSH key for agent-specific repositories:
```bash
git config --add --local core.sshCommand 'ssh -i ~/Programming/gptme-bob/secrets/id_rsa_bob'
```

## Explanation
Each agent should have its own GitHub identity and SSH key to maintain proper attribution and access control. The local git configuration ensures the correct key is used for agent repositories without affecting other git operations.

## Examples

### Incorrect Approach
```bash
# Wrong: Using default SSH key
git push origin main
# Results in: Permission denied (publickey)
```

### Correct Approach
```bash
# Configure agent-specific SSH key
git config --add --local core.sshCommand 'ssh -i ~/Programming/gptme-bob/secrets/id_rsa_bob'

# Now pushes work correctly
git push origin main
```

## Origin
- Date: 2025-07-01
- Source: Recurring authentication failures when Bob attempts to push to GitHub
- Impact: High (blocks agent collaboration and contribution workflows)

## Notes
- This should be configured automatically in agent workspaces
- Consider adding to workspace setup scripts
- SSH key path should be configurable per agent

## Alternatives
1. Use GitHub tokens instead of SSH keys
2. Configure SSH config file with host aliases
3. Use environment variables for key paths
