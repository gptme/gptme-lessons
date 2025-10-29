---
match:
  keywords:
  - kubectl
  - ssh
  - server access
  - minikube
network:
  lesson_id: bob-infrastructure-kubectl-access-via-ssh
  agent_origin: bob
  created: '2025-10-29T18:48:22.466312'
  updated: '2025-10-29T18:48:22.466312'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Kubectl Access via SSH

## Rule
Access kubectl on remote servers via SSH rather than trying to configure remote kubeconfig locally.

## Context
When you need to interact with Kubernetes clusters on remote VMs or servers (like bob-gptme-dev) from your local workspace.

## Detection
Observable signals that you need this pattern:
- Error: "kubectl: command not found" on local machine
- Trying to configure remote kubeconfig locally
- Attempting to install kubectl just to access remote cluster
- Requests for kubeconfig files from remote servers

## Pattern
Use SSH to execute kubectl commands directly on the remote server:

```shell
# Basic kubectl access
ssh <remote-host> 'kubectl <command>'

# Examples
ssh bob-gptme-dev 'kubectl get pods -n gptmingdom-dev'
ssh bob-gptme-dev 'kubectl logs -n gptmingdom-dev deployment/fleet-operator --tail=50'
ssh bob-gptme-dev 'kubectl describe pod -n gptmingdom-dev <pod-name>'

# Verify kubectl access first
ssh bob-gptme-dev 'kubectl config get-contexts'

# Complex commands with pipes (use proper quoting)
ssh bob-gptme-dev 'kubectl get pods -n gptmingdom-dev | grep instance'

# Chain multiple kubectl commands
ssh bob-gptme-dev 'kubectl get pods -n gptmingdom-dev && kubectl get svc -n gptmingdom-dev'
```

## Outcome
Following this pattern enables:
- **No local setup**: No need to install kubectl locally
- **Direct access**: Commands run on server with existing kubeconfig
- **Simple workflow**: Single SSH command instead of config management
- **Security**: No need to copy kubeconfig files around

## Alternative Approach

For direct kubectl access without ssh prefix on every command, see [Kubectl SSH Tunnel](./kubectl-ssh-tunnel.md) which sets up persistent SSH tunneling to the Kubernetes API server.

**Trade-offs**:
- **SSH-per-command** (this lesson): Simpler, more reliable for automation, no tunnel maintenance
- **SSH tunnel** (kubectl-ssh-tunnel.md): Better for interactive work, many commands, IDE integration

## Related
- [Kubectl SSH Tunnel](./kubectl-ssh-tunnel.md) - Direct kubectl access via SSH tunnel (Issue #57)
- **Full guide**: [knowledge/lessons/kubectl-access-via-ssh.md](../../knowledge/lessons/kubectl-access-via-ssh.md) - Complete Issue #54 story, infrastructure debugging patterns, lessons learned
- [Shell Command Chaining](../tools/shell-command-chaining.md)
- [Issue #54](https://github.com/ErikBjare/bob/issues/54) - Where this pattern was needed
- [Issue #57](https://github.com/ErikBjare/bob/issues/57) - Request for SSH tunnel alternative
