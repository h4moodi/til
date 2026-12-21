# Gating Service Sandboxing in CI with `systemd-analyze security --threshold`

*Linux internals & hardening · 2026-12-21*

## What it is

`systemd-analyze security <unit>` scores a service unit's systemd-level sandboxing on a 0.0–10.0 "exposure" scale. Higher means less confinement. It goes through each hardening directive (`ProtectSystem=`, `NoNewPrivileges=`, `CapabilityBoundingSet=`, `RestrictAddressFamilies=`, and so on) and shows which ones are missing. Since systemd 250 it can also check unit files offline (`--offline=yes`) and fail when the score is above a limit (`--threshold=`), so you can run it as a check in a pipeline.

## Example

A hardened unit for a small HTTP daemon:

```ini
# myapp.service
[Service]
ExecStart=/usr/local/bin/myapp
DynamicUser=yes                         # throwaway UID/GID allocated per start
ProtectSystem=strict                    # whole FS read-only except /dev, /proc, /sys
ReadWritePaths=/var/lib/myapp           # the one place it may write
ProtectHome=yes                         # /home, /root, /run/user empty + inaccessible
PrivateTmp=yes                          # private /tmp and /var/tmp
NoNewPrivileges=yes                     # setuid/file caps can't raise privs via execve()
CapabilityBoundingSet=                  # empty bounding set: no capabilities at all
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX
SystemCallFilter=@system-service        # allow-list of syscalls normal daemons need
```

Gate it before it ships:

```bash
systemd-analyze security --offline=yes --threshold=4 --no-pager ./myapp.service
echo $?   # non-zero if the exposure score is above 4
```

- `--offline=yes`: reads the unit file directly, so it doesn't need to be installed or loaded. This makes it usable in a CI container.
- `--threshold=4`: makes the command exit non-zero when the score is above 4. The default threshold is 100, so without this flag the command never fails.
- `--json=short` (optional): prints machine-readable output per directive for reports.

With no unit argument it lists every loaded long-running service, which is a quick way to triage a host.

## When to use it / why it matters

**Defensive:** Packaged services are often ≥ 9 ("UNSAFE"). Lowering a single network-facing daemon's score limits what an RCE in it can reach: no capabilities, no writes outside one directory, no raw or netlink sockets. `--security-policy=file.json` lets you set your own requirements per directive instead of using the built-in weights.

**Offensive:** On an authorized engagement, a high score for a root service you have code execution in means systemd isn't constraining you, so look for capability- or write-based escalation. A low score tells you where your foothold is boxed in.

**Gotchas:**
- The score measures only what systemd enforces. A high number doesn't prove the service is vulnerable, and a low number says nothing about the app's own bugs.
- Some directives silently do nothing on kernels that lack the feature they rely on.
- Tightening `SystemCallFilter=` or `ProtectSystem=` can break a service at runtime. Test the service's real workload, not just the score.

## Sources

- [systemd-analyze(1), man7.org](https://man7.org/linux/man-pages/man1/systemd-analyze.1.html)
- [systemd.exec(5), Debian manpages](https://manpages.debian.org/systemd.exec)
- [Securing systemd Services, SUSE documentation](https://documentation.suse.com/smart/security/html/systemd-securing/index.html)
