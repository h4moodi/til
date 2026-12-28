# Blocking Kernel Module Autoload with `install <mod> /bin/false`

*Linux internals & hardening · 2026-12-28*

## What it is

An unprivileged process can make the kernel load a module just by asking for something it implements: `socket(AF_INET, SOCK_DCCP, ...)` triggers `request_module()`, which runs `modprobe` for the matching alias. That is how bugs in rarely used code such as DCCP (CVE-2017-6074) became local root on stock distros. A `blacklist` line in `modprobe.d` only drops a module's aliases, so it does not reliably stop this; an `install` override replaces the load itself with a command that fails.

## Example

```bash
# /etc/modprobe.d/attack-surface.conf
install dccp  /bin/false   # every modprobe of dccp runs /bin/false instead and fails
install sctp  /bin/false
install rds   /bin/false
install tipc  /bin/false
blacklist dccp             # also hide the alias, so nothing even tries
```

```bash
modprobe -n -v dccp        # dry run: prints "install /bin/false" if the rule is active
lsmod | grep -w dccp       # a module already loaded stays loaded: rmmod it or reboot
update-initramfs -u        # Debian/Ubuntu: carry the rule into the initramfs (dracut -f on RHEL)
```

- `install <mod> <cmd>`: modprobe runs `<cmd>` instead of inserting the module; `/bin/false` makes the load (and anything depending on it) fail, and the error shows up in the journal.
- `/bin/false` vs `/bin/true`: `true` fakes success silently, `false` surfaces the failure, which is what you want when hunting for something that needed the module.

## When to use it / why it matters

Defensive: inventory what you actually use (`lsmod`), then block network protocols, filesystems (`cramfs`, `hfs`, `udf`) and drivers you never load. CIS benchmarks use exactly this pattern. It cuts the attack surface an unprivileged user can pull into the kernel, which is where most module CVEs get triggered.

Gotchas:
- It only governs `modprobe`. Root can still `insmod` the `.ko` file directly or run `modprobe -i` (ignore install rules). This is a measure against unprivileged autoload, not against root.
- For a fully locked set after boot, `sysctl kernel.modules_disabled=1` blocks all further loading and cannot be undone without a reboot; set it late, after everything you need has loaded.
- Pentest angle: on an engagement, `modprobe -n -v <mod>` and `grep -r install /etc/modprobe.d` quickly tell you which autoloadable surface is still reachable from a low-privileged shell.

## Sources

- [modprobe.d(5) man page](https://man7.org/linux/man-pages/man5/modprobe.d.5.html)
- [ArchWiki: Kernel module, Blacklisting](https://wiki.archlinux.org/title/Kernel_module)
- [Debian Wiki: KernelModuleBlacklisting](https://wiki.debian.org/KernelModuleBlacklisting)
- [Kernel docs: /proc/sys/kernel, `modules_disabled`](https://docs.kernel.org/admin-guide/sysctl/kernel.html)
