# Cached Private Images Are Not Free-for-All: Kubelet Pull Credential Verification
*Containers & Kubernetes security · 2026-12-18*

## What it is
With `imagePullPolicy: IfNotPresent` or `Never`, the kubelet used to hand a cached image to any pod on the node, even one with no pull secret. A tenant who knew the image name could run another tenant's private image. The `KubeletEnsureSecretPulledImages` gate (alpha in 1.33, beta and on by default since 1.35) makes the kubelet record which credentials pulled each image and check later pods against that record.

## Example
Tighten the kubelet config, since the default still trusts preloaded images:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
imagePullCredentialsVerificationPolicy: NeverVerifyAllowlistedImages
preloadedImagesVerificationAllowlist:
- registry.k8s.io/*          # no tags or digests; "/*" suffix only
```

- `NeverVerifyPreloadedImages` (default): skips images the kubelet didn't pull itself.
- `NeverVerifyAllowlistedImages`: skips only preloaded images on the list.
- `AlwaysVerify` checks everything; `NeverVerify` restores the old behavior.

Inspect the records on a node:

```bash
sudo sh -c 'jq .credentialMapping /var/lib/kubelet/image_manager/pulled/*'
```

`"nodePodsAccessible": true` means any pod on that node may use the image.

## When to use it / why it matters
- **Offense (authorized assessments):** on clusters older than 1.35, check whether a pod without `imagePullSecrets` can start a private image already cached on its node. Images often contain source code and baked-in secrets.
- **Defense:** this replaces forcing `Always` through the `AlwaysPullImages` admission plugin for this problem, without contacting the registry on every start.
- **Gotcha, node credentials:** images pulled with node-wide credentials are open to every pod on the node. Tenant isolation needs pod-level or service-account-level credentials.
- **Gotcha, upgrades:** images cached before the gate was enabled have no record, so they count as preloaded. Drain and clean nodes first. Pods that relied on the cache can also start failing with `ImagePullBackOff`; Veeam Kasten's worker pods did on 1.35.
- **Gotcha, revocation:** a match on the credential hash *or* the same Secret object is enough, with no registry call. Revoking access at the registry doesn't block pods already matching a cached record.

## Sources
- [Kubernetes docs: Ensure image pull credential verification](https://kubernetes.io/docs/concepts/containers/images/#ensureimagepullcredentialverification)
- [KEP-2535: Ensure Secret Pulled Images](https://www.kubernetes.dev/resources/keps/2535/)
- [Kubelet source: `MustAttemptImagePull` (release-1.35)](https://github.com/kubernetes/kubernetes/blob/release-1.35/pkg/kubelet/images/pullmanager/image_pull_manager.go)
- [Veeam KB4929: Kanister Pods Fail Image Pulls on Kubernetes 1.35](https://www.veeam.com/kb4929)
