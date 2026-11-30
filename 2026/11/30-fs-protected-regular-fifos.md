# Stopping /tmp File Squatting with `fs.protected_regular` and `fs.protected_fifos`
*Linux internals & hardening · 2026-11-30*

## What it is
Two sysctls (kernel 4.19+) that close a classic race in sticky, world-writable directories like `/tmp`: an attacker pre-creates a regular file or FIFO at a predictable path, and a privileged program later calls `open(path, O_CREAT|...)` expecting to create it fresh, but instead writes into the attacker's object. With the knobs set to `1`, the kernel refuses that `O_CREAT` open (`EACCES`) when the existing file is owned by neither the opener nor the directory owner. Setting `2` extends the rule to group-writable sticky directories. They complement the older `protected_symlinks` and `protected_hardlinks`.

## Example
```bash
sysctl fs.protected_regular fs.protected_fifos      # check current values

# as user alice: plant a file
touch /tmp/report.txt

# as root: shell redirection = open(O_CREAT|O_TRUNC|O_WRONLY)
echo data > /tmp/report.txt
# bash: /tmp/report.txt: Permission denied   <- blocked, even for root

# persist (2 = also cover group-writable sticky dirs)
printf 'fs.protected_regular = 2\nfs.protected_fifos = 2\n' \
  > /etc/sysctl.d/60-protected-create.conf && sysctl --system
```
- The check only fires on `O_CREAT` opens of an *existing* file in a sticky dir. A plain `open(O_RDONLY)` isn't affected.
- Root is not exempt. That's the whole point: root is usually the victim.

## When to use it / why it matters
- **Defensive:** systemd's `50-default.conf` ships `1` for both, but minimal images, containers on custom kernels, and distros that override sysctls can leave them at `0`. Add a check to your hardening baseline (CIS, Lynis, your Ansible role). Use `2` where shared group-writable sticky dirs exist.
- **Offensive (authorized testing):** if a box has these at `0` and a root cron job or setuid binary writes to a fixed `/tmp` name, that's a file-clobber or info-leak primitive. A FIFO is also handy for stalling the victim process to win a race.
- **Gotcha:** enabling it can break sloppy software that reuses a shared `/tmp` path across users. That breakage is a bug report worth filing, not a reason to turn the protection off. The real fix in code is `mkstemp()`/`O_EXCL` or a private `$XDG_RUNTIME_DIR`/`PrivateTmp=`.

## Sources
- [Linux kernel docs: /proc/sys/fs (protected_fifos, protected_regular)](https://docs.kernel.org/admin-guide/sysctl/fs.html)
- [Original patch: "namei: allow restricted O_CREAT of FIFOs and regular files"](https://lkml.iu.edu/hypermail/linux/kernel/1804.2/00781.html)
- [systemd sysctl.d/50-default.conf](https://github.com/systemd/systemd/blob/main/sysctl.d/50-default.conf)
