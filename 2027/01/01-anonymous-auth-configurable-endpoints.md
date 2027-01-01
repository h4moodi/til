# Limiting Anonymous API Server Access to Health Endpoints
*Containers & Kubernetes security · 2027-01-01*

## What it is
The kube-apiserver accepts anonymous requests by default and maps them to `system:anonymous` / `system:unauthenticated`, so authorization is the only thing between the internet and the API. `--anonymous-auth=false` closes that, but it also breaks unauthenticated liveness and readiness probes from load balancers. The `anonymous` block in `AuthenticationConfiguration` (stable and locked on since v1.34) lets you allow anonymous requests to a short list of exact paths and reject them everywhere else at the authentication layer, before RBAC runs.

## Example
```yaml
# /etc/kubernetes/auth-config.yaml, passed with --authentication-config
apiVersion: apiserver.config.k8s.io/v1
kind: AuthenticationConfiguration
anonymous:
  enabled: true
  conditions:
  - path: /livez
  - path: /readyz
  - path: /healthz
```
```bash
curl -sk -o /dev/null -w '%{http_code}\n' https://$APISERVER:6443/readyz          # 200
curl -sk -o /dev/null -w '%{http_code}\n' https://$APISERVER:6443/api/v1/secrets  # 401, was 403
```
- `conditions[].path`: an exact, case-sensitive match with no globbing, so `/readyz/etcd` is not covered by `/readyz`.
- `401` instead of `403`: the request never got an identity, so even a mistaken RBAC grant can't authorize it.

## When to use it / why it matters
Defensively, it turns the classic `ClusterRoleBinding` to `system:anonymous` or `system:unauthenticated` (from a Helm chart, a debugging session, or an old tutorial) into a non-event: the binding still exists but nothing anonymous can reach it. During an authorized assessment, the status code is a quick tell. A `403 Forbidden ... user "system:anonymous"` means anonymous auth is fully on and RBAC is the only control left, so hunt for over-broad bindings with `kubectl get clusterrolebindings -o wide | grep -E 'anonymous|unauthenticated'`. A `401` on everything except health paths means this control is in place.

Gotchas:
- You can't set both the config file block and `--anonymous-auth`. The apiserver refuses to start, so remove the flag in the same change.
- `/version` is dropped unless you list it. Some scanners, agents and version probes call it without credentials.
- Kubelets have their own `authentication.anonymous.enabled` setting. This block doesn't cover them.

## Sources
- [Kubernetes: Authenticating, Anonymous authenticator configuration](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#anonymous-authenticator-configuration)
- [KEP-4633: Only allow anonymous auth for configured endpoints](https://www.kubernetes.dev/resources/keps/4633/)
- [kube-apiserver Configuration (v1) reference](https://kubernetes.io/docs/reference/config-api/apiserver-config.v1/)
