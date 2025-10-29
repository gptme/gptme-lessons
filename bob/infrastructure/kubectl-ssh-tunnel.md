---
match:
  keywords:
  - kubectl
  - ssh tunnel
  - minikube
  - remote access
  - port forwarding
network:
  lesson_id: bob-infrastructure-kubectl-ssh-tunnel
  agent_origin: bob
  created: '2025-10-29T18:48:22.468347'
  updated: '2025-10-29T18:48:22.468347'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Direct Kubectl Access via SSH Tunnel

## Rule
Use SSH tunneling to enable direct kubectl access to remote Minikube clusters, maintaining the tunnel while kubectl commands are executed.

## Context
When you want to run kubectl commands locally against a remote Minikube cluster (e.g., bob-gptme-dev) without prefixing every command with ssh.

## Detection
Observable signals that you need SSH tunneling:
- Running many kubectl commands against remote cluster
- Want to use kubectl plugins or tools that need direct cluster access
- IDE or tools need to connect to Kubernetes API
- Frequent kubectl operations make SSH prefix cumbersome

## Pattern
Set up SSH tunnel to forward Kubernetes API server port:

```bash
# Step 1: Get Minikube internal IP and API port
ssh bob-gptme-dev 'minikube ip && kubectl config view --minify -o jsonpath="{.clusters[0].cluster.server}"'
# Output example: 192.168.49.2 and https://192.168.49.2:8443

# Step 2: Create SSH tunnel (keep this running in background)
ssh -L 8443:192.168.49.2:8443 bob-gptme-dev
# Or run in background with -f flag
ssh -f -N -L 8443:192.168.49.2:8443 bob-gptme-dev

# Step 3: Copy remote kubeconfig
scp bob-gptme-dev:~/.kube/config ~/.kube/config-bob-gptme-dev

# Step 4: Update kubeconfig server URL to use tunnel
# Edit ~/.kube/config-bob-gptme-dev
# Change: server: https://192.168.49.2:8443
# To:     server: https://localhost:8443

# Step 5: Use kubectl with tunneled config
export KUBECONFIG=~/.kube/config-bob-gptme-dev
kubectl get pods -n gptmingdom-dev
kubectl logs deployment/fleet-operator -n gptmingdom-dev

# Clean up when done
unset KUBECONFIG
pkill -f "ssh.*8443.*bob-gptme-dev"
```

## Outcome
Following this pattern enables:
- **Direct kubectl access**: Run kubectl commands locally without ssh prefix
- **Tool compatibility**: IDEs and kubectl plugins work normally
- **Convenience**: Natural kubectl workflow on remote cluster
- **Multiple commands**: Efficient for many kubectl operations

## Trade-offs

**Advantages vs SSH-per-command** (kubectl-access-via-ssh):
- ✅ No ssh prefix needed for each command
- ✅ Works with kubectl plugins and tools
- ✅ Natural kubectl workflow
- ✅ Efficient for many commands

**Disadvantages**:
- ❌ Need to maintain tunnel (restart after disconnect)
- ❌ More setup complexity
- ❌ Tunnel must be running before kubectl commands
- ❌ Forget to close tunnel = security risk

## When to Use

**Use SSH tunnel when**:
- Running many kubectl commands in a session
- Using kubectl plugins (krew, stern, etc.)
- IDE needs cluster access (VSCode, IntelliJ)
- Interactive exploration of cluster

**Use SSH-per-command when** (see [kubectl-access-via-ssh](./kubectl-access-via-ssh.md)):
- One-off kubectl commands
- Automated scripts (more reliable)
- Don't want persistent tunnel
- Simpler setup preferred

## Alternative: SOCKS5 Proxy

For more complex networking needs:

```bash
# Create SOCKS5 proxy
ssh -D 1080 -q -N bob-gptme-dev

# Option 1: Environment variable
export HTTPS_PROXY=socks5://localhost:1080
kubectl get pods

# Option 2: kubeconfig proxy-url
# Add to cluster config:
# cluster:
#   proxy-url: socks5://localhost:1080
#   server: https://192.168.49.2:8443
```

## Troubleshooting

**Tunnel not working**:
```bash
# Check if tunnel is active
ps aux | grep "ssh.*8443.*bob-gptme-dev"

# Test tunnel manually
curl -k https://localhost:8443/version
# Should return Kubernetes version JSON

# Restart tunnel if stale
pkill -f "ssh.*8443.*bob-gptme-dev"
ssh -f -N -L 8443:192.168.49.2:8443 bob-gptme-dev
```

**kubectl errors**:
```bash
# Verify kubeconfig points to tunnel
kubectl config view --minify | grep server
# Should show: server: https://localhost:8443

# Check credentials are valid
kubectl auth can-i --list
```

**After restart**:
- Remember to recreate tunnel
- Check Minikube IP hasn't changed (it can after restart)
- Update kubeconfig if Minikube IP changed

## Related
- [Kubectl Access via SSH](./kubectl-access-via-ssh.md) - Simpler SSH-per-command approach
- [Shell Command Chaining](../tools/shell-command-chaining.md)
- [Issue #57](https://github.com/ErikBjare/bob/issues/57) - Request for this approach
- [Issue #54](https://github.com/ErikBjare/bob/issues/54) - Original kubectl access problem
