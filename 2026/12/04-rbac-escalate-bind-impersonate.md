# The RBAC Verbs That Bypass RBAC: `escalate`, `bind` and `impersonate`

*Containers & Kubernetes security · 2026-12-04*

## What it is

The RBAC API has built-in privilege-escalation prevention: you can only create or edit a Role whose rules you already hold, and you can only create a RoleBinding to a Role whose permissions you already hold. Three special verbs switch that check off. `escalate` on `roles`/`clusterroles` lets you write rules you don't have, `bind` lets you bind roles you don't have, and `impersonate` on `users`/`groups`/`serviceaccounts` lets you send requests as someone else. Any one of them, scoped broadly, is effectively a path to cluster-admin.

## Example

A role that looks like "just manages RBAC" but is really admin:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: rbac-manager
rules:
- apiGroups: ["rbac.authorization.k8s.io"]
  resources: ["clusterrolebindings"]
  verbs: ["create"]                 # can create bindings...
- apiGroups: ["rbac.authorization.k8s.io"]
  resources: ["clusterroles"]
  verbs: ["bind"]                   # ...to ANY ClusterRole, incl. cluster-admin
  # resourceNames: ["view"]        # <- the fix: restrict which roles can be bound
```

Auditing from a foothold (authorized test) or as a reviewer:

```bash
kubectl auth can-i bind clusterroles                    # bind check bypass
kubectl auth can-i escalate clusterroles                # rule-writing bypass
kubectl auth can-i impersonate users --as=system:serviceaccount:ci:deployer
kubectl auth can-i --list --as=system:serviceaccount:ci:deployer   # full view of one SA
kubectl get clusterrolebinding --as=alice --as-group=system:masters  # what impersonation buys
```

- `--as` / `--as-group` use impersonation; if `system:masters` is reachable, so is everything.

## When to use it / why it matters

- **Offensive:** in a review, grep every Role/ClusterRole for `escalate`, `bind`, `impersonate` and `*` verbs. A CI or operator service account holding these is a one-step escalation, no container breakout needed.
- **Defensive:** grant them only with `resourceNames` (e.g. `bind` only on `view`/`edit`), never with wildcards. Note that `verbs: ["*"]` silently includes all three.
- **Gotcha:** `impersonate` on `groups` is the worst of the three, since the `system:masters` group skips authorization entirely and can't be restricted by RBAC.
- **Detection:** alert on audit-log events with an `impersonatedUser` field and on create/update of `clusterrolebindings` that reference `cluster-admin`. Tools like `rbac-tool` or `kubectl-who-can` (`kubectl who-can bind clusterroles`) help enumerate holders.

## Sources

- [Kubernetes docs: RBAC privilege escalation prevention](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#privilege-escalation-prevention-and-bootstrapping)
- [Kubernetes docs: Role Based Access Control Good Practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/)
- [Kubernetes docs: User impersonation](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#user-impersonation)
- [Google Cloud: Best practices for GKE RBAC](https://cloud.google.com/kubernetes-engine/docs/best-practices/rbac)
