# Finding SSH Servers Still Negotiating Non-Post-Quantum Key Exchange

*Cryptography, authentication & identity · 2026-12-19*

## What it is

SSH traffic captured today can be decrypted later if its key exchange (KEX) was purely classical. OpenSSH has offered a hybrid post-quantum KEX by default since 9.0 (`sntrup761x25519-sha512`), and 10.0 switched the default to `mlkem768x25519-sha256`. Since 10.1 the client warns when a connection uses neither. The usual culprits are old servers and hardening guides that pinned `KexAlgorithms` years ago.

## Example

```bash
# What did this connection negotiate?
ssh -v -o BatchMode=yes host.example.com true 2>&1 | grep 'kex: algorithm'

# What does the server offer? (no login needed)
nmap -Pn -p22 --script ssh2-enum-algos host.example.com

# On the server: effective config, after includes and defaults
sudo sshd -T | grep -i '^kexalgorithms'

# Fail closed: refuse anything without a PQ hybrid
ssh -o KexAlgorithms=mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com host.example.com
```

- `kex: algorithm: curve25519-sha256` means classical only. You want `mlkem768x25519-*` or `sntrup761x25519-*`.
- `sshd -T` shows what is really in force, so it catches a pinned list in a drop-in file.
- The last command needs a 9.9+ client. Against a classical-only server it dies with `no matching key exchange method found`.

To silence the warning for one legacy box, scope it in `ssh_config`:

```
Match host legacy.example.com
    WarnWeakCrypto no-pq-kex
```

## When to use it / why it matters

- **Defensive:** remove stale `KexAlgorithms` overrides, or use the `^`, `+` and `-` prefixes, which modify the default set instead of replacing it. A fully pinned list never picks up new defaults.
- **Testing:** the nmap script makes this a cheap fleet-wide check. Report it as a long-term confidentiality risk, not something exploitable today.
- **Gotcha, version names:** Ubuntu 24.04's OpenSSH 9.6 only knows `sntrup761x25519-sha512@openssh.com`. It rejects both the unsuffixed name and `mlkem768x25519-sha256` as a bad configuration line, so don't push one config to mixed versions.
- **Gotcha, silent clients:** a March 2026 mailing list report says setting `KexAlgorithms` on the client suppresses the warning, even with `WarnWeakCrypto yes`. No warning doesn't prove PQ; check with `ssh -v`.
- **Scope:** this covers key exchange only. Classical host and user keys aren't exposed to "store now, decrypt later", so they're less urgent.

## Sources

- [OpenSSH: Post-Quantum Cryptography](https://www.openssh.org/pq.html)
- [ssh_config(5)](https://man.archlinux.org/man/ssh_config.5.en)
- [openssh-unix-dev: WarnWeakCrypto=yes vs KexAlgorithms](https://lists.mindrot.org/pipermail/openssh-unix-dev/2026-March/042381.html)
