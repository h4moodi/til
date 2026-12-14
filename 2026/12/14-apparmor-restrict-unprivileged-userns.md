# Gating Unprivileged User Namespaces with AppArmor on Ubuntu

*Linux internals & hardening · 2026-12-14*

## What it is

Unprivileged user namespaces hand any local user a "root" view with `CAP_SYS_ADMIN`, `CAP_NET_ADMIN` and so on inside the namespace. That exposes kernel code paths (netfilter, mount, overlayfs) that are normally root-only, and many local privilege escalation exploits start that way. Since 23.10, Ubuntu can restrict this with AppArmor: `kernel.apparmor_restrict_unprivileged_userns=1` (default-on from 24.04) lets an unprivileged process create a userns only if it runs under a profile that has the `userns,` rule. Unconfined callers still get a namespace, but with no extra capabilities in it.

## Example

```bash
# Check the state
sysctl kernel.apparmor_restrict_unprivileged_userns kernel.apparmor_restrict_unprivileged_unconfined

# Unconfined user: the namespace is created, but mapping uids fails
unshare -Ur id    # -> write failed /proc/self/uid_map: Operation not permitted

# Close the aa-exec bypass: unconfined processes can't switch into a permissive profile
echo 'kernel.apparmor_restrict_unprivileged_unconfined=1' | sudo tee /etc/sysctl.d/10-apparmor-hardening.conf
sudo sysctl --load /etc/sysctl.d/10-apparmor-hardening.conf

# Allow userns for one binary only: /etc/apparmor.d/opt.myapp
abi <abi/4.0>,
include <tunables/global>
/opt/myapp/myapp flags=(default_allow) {
  userns,
}
```

- `restrict_unprivileged_userns`: no `userns,` rule means no capabilities inside the new namespace.
- `restrict_unprivileged_unconfined`: blocks `aa-exec -p <profile>` from unconfined processes.
- `flags=(default_allow)` with `userns,`: the profile allows everything else and only grants userns to that path.

## When to use it / why it matters

Defensively, it's a cheaper middle ground than `user.max_user_namespaces=0`, which breaks rootless Podman, browsers' sandboxes and Flatpak. Offensively, during an authorized Ubuntu engagement, `unshare -Ur` failing tells you the namespace-based kernel LPE paths are gated. Then look for the bypasses Qualys published in 2025:

- `aa-exec` into a profile such as `chrome` or `flatpak` that has `userns,`
- `busybox sh`, whose shipped profile allows userns
- `LD_PRELOAD` into an allowed binary like `nautilus`

Gotchas:

- Every shipped profile with `userns,` widens the allowlist. Audit them with `grep -l 'userns,' /etc/apparmor.d/*`, and disable the ones you don't need (busybox, nautilus on servers).
- Ubuntu treats the bypasses as hardening gaps, not CVEs. Real enforcement needs both sysctls set to 1 and a trimmed profile set.
- LXD turns the restriction off on hosts where it runs.

## Sources

- [Ubuntu blog: Restricted unprivileged user namespaces in 23.10](https://ubuntu.com/blog/ubuntu-23-10-restricted-unprivileged-user-namespaces)
- [Ubuntu Discourse: Understanding AppArmor user namespace restriction](https://discourse.ubuntu.com/t/understanding-apparmor-user-namespace-restriction/58007)
- [Qualys: Three bypasses of Ubuntu unprivileged user namespace restrictions](https://www.qualys.com/2025/three-bypasses-of-Ubuntu-unprivileged-user-namespace-restrictions.txt)
- [Launchpad #2046477: Enable unprivileged userns restrictions by default](https://bugs.launchpad.net/bugs/2046477)
