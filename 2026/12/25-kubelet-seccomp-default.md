# Closing the `Unconfined` Gap with Kubelet `seccompDefault`
*Containers & Kubernetes security · 2026-12-25*

## What it is
A pod that doesn't set `securityContext.seccompProfile` runs with seccomp **disabled** (`Unconfined`), so every syscall the kernel exposes is reachable from the container. Setting `seccompDefault: true` in the kubelet config (stable since v1.27) makes the kubelet fall back to the runtime's `RuntimeDefault` profile instead. It's a per-node switch and it doesn't touch the Pod API, so you can roll it out and back without editing a single manifest.

## Example
```yaml
# /var/lib/kubelet/config.yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
seccompDefault: true        # same as --seccomp-default; unset pods get RuntimeDefault
```
```bash
# Verify from inside a pod with no seccompProfile set
kubectl run sc --rm -it --restart=Never --image=alpine -- grep Seccomp /proc/1/status
# Seccomp: 2   -> filter mode (RuntimeDefault applied); 0 means Unconfined

# Or on the node, read the OCI spec the runtime actually got
crictl inspect <container-id> | jq .info.runtimeSpec.linux.seccomp.defaultAction
# "SCMP_ACT_ERRNO"
```
- `seccompDefault: true`: changes only the kubelet's fallback, not what the API server stores.
- `/proc/1/status` `Seccomp:` field: quick ground truth, no node access needed.
- `crictl inspect`: shows the exact filter handed to runc/crun, useful when containerd and CRI-O defaults differ.

## When to use it / why it matters
Defensively, it's a cheap cluster-wide floor: `RuntimeDefault` blocks syscalls behind a lot of container-escape and kernel-LPE chains (`unshare`/`clone` with new namespaces, `keyctl`, `bpf`, `add_key`, module loading) for every workload that forgot to opt in. Offensively, during an authorized assessment, `Seccomp: 0` in a compromised pod tells you the full syscall surface is open, which changes which kernel bugs are worth trying.

Gotchas:
- **It doesn't satisfy Pod Security Admission.** PSA `restricted` checks the spec field, and the kubelet default never writes it. Keep setting `seccompProfile: {type: RuntimeDefault}` in manifests; treat the kubelet flag as the safety net.
- `privileged: true` containers always run `Unconfined`, flag or not.
- Profiles differ between containerd and CRI-O and across versions, so canary a node pool first. Workloads that break can get an explicit `Unconfined` or a `Localhost` profile.

## Sources
- [Kubernetes: Restrict a Container's Syscalls with seccomp](https://kubernetes.io/docs/tutorials/security/seccomp/)
- [Kubelet Configuration (v1beta1) reference](https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/)
- [KEP-2413: Enable seccomp by default](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/2413-seccomp-by-default)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
