# `nodes/proxy` GET Is Not Read-Only: Swap It for Fine-Grained Kubelet Permissions
*Containers & Kubernetes security · 2026-12-11*

## What it is
The kubelet API on `:10250` authorizes requests by HTTP method: GET maps to the RBAC verb `get`, and POST maps to `create`. Paths without their own subresource, including `/exec`, `/run`, `/attach` and `/portforward`, are checked as `nodes/proxy`. A WebSocket handshake is an HTTP GET, so a principal with only `get` on `nodes/proxy` can open `/exec` over WebSocket and run commands in any pod on the node. Kubernetes closed the report as working as intended. Exec calls made directly against the kubelet also skip API-server audit: only the kubelet's SubjectAccessReview is logged.

## Example
Find who holds the permission, then give monitoring agents only what they need:

```bash
# ClusterRoles granting nodes/proxy (or wildcards)
kubectl get clusterroles -o json | jq -r '.items[] | select(.rules[]?.resources[]? | test("^nodes/(proxy|\\*)$|^\\*$")) | .metadata.name' | sort -u
kubectl auth can-i get nodes/proxy --as=system:serviceaccount:monitoring:prometheus
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata: { name: node-metrics-reader }
rules:
- apiGroups: [""]
  resources: ["nodes/metrics", "nodes/stats"]   # fine-grained, no exec path
  verbs: ["get"]
```

- `nodes/metrics` and `nodes/stats` cover `/metrics/*` and `/stats/*`. Other fine-grained subresources are `nodes/log`, `nodes/pods`, `nodes/healthz` and `nodes/configz`.
- Fine-grained authorization (`KubeletFineGrainedAuthz`) was alpha in 1.32, became beta and on by default in 1.33, and is GA in 1.36. On older kubelets, these paths fall back to a `nodes/proxy` check.

## When to use it / why it matters
- **Offense (authorized assessments):** monitoring stacks, log shippers and some vendor agents often get `nodes/proxy` with `get`. A token stolen from one of those pods means root code execution on every node, and API-server audit logs won't show it. When reviewing RBAC, treat `nodes/proxy` with `get` the same as `pods/exec`.
- **Defense:** move those roles to the fine-grained subresources and remove `nodes/proxy`. Check vendor Helm charts too, since many still ship the old rule. Lock down network access to `:10250` from pods. Alert on SubjectAccessReviews where `resource=nodes` and `subresource=proxy`. These reviews are the only audit trace a direct kubelet exec leaves.
- **Gotcha:** fine-grained authz does **not** close the hole. `/exec` has no dedicated subresource, so anyone who keeps `nodes/proxy` keeps exec. The fix is removing that permission.

## Sources
- [Graham Helton: nodes/proxy GET → RCE](https://grahamhelton.com/blog/nodes-proxy-rce)
- [Kubernetes v1.36: Fine-Grained Kubelet API Authorization Graduates to GA](https://kubernetes.io/blog/2026/04/24/kubernetes-v1-36-fine-grained-kubelet-authorization-ga)
- [Kubernetes docs: Kubelet authentication/authorization](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz)
