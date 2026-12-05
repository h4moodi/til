# Tuning Argon2id and Rehashing on Login

*Cryptography, authentication & identity · 2026-12-05*

## What it is

Argon2id (RFC 9106) is the default choice for password storage: memory-hard, so GPU/ASIC cracking rigs pay for RAM, not just cores. The security comes almost entirely from its three cost knobs: memory `m`, iterations `t` and lanes `p`. Those parameters live inside the encoded hash, so you can raise them later and upgrade each user's hash the next time they log in successfully.

## Example

Python with `argon2-cffi`:

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

# OWASP minimum: 19 MiB, 2 passes, 1 lane
ph = PasswordHasher(memory_cost=19456, time_cost=2, parallelism=1)

def login(user, password):
    try:
        ph.verify(user.pw_hash, password)      # params read from the stored string
    except VerifyMismatchError:
        return False
    if ph.check_needs_rehash(user.pw_hash):    # stored params weaker than current ones?
        user.pw_hash = ph.hash(password)       # transparent upgrade, plaintext only in memory here
        user.save()
    return True
```

A stored hash looks like `$argon2id$v=19$m=19456,t=2,p=1$<salt>$<tag>`:
- `argon2id`: the hybrid variant. Plain `argon2i`/`argon2d` are not what you want for passwords.
- `m=19456`: memory in KiB. This is the parameter that hurts attackers most.
- `t`, `p`: passes over memory and parallel lanes.

## When to use it / why it matters

- **Defensive:** pick the largest `m` your login latency and RAM allow. OWASP lists equivalent combos (e.g. 46 MiB/t=1, 19 MiB/t=2). RFC 9106's "second recommended" profile is 64 MiB/t=3/p=4. `argon2-cffi`'s defaults match that profile, and `argon2.profiles.RFC_9106_LOW_MEMORY` exposes it by name.
- **Migration:** `check_needs_rehash` is how you move off old bcrypt/PBKDF2 or weak Argon2 settings without a forced reset. Users who never log in keep old hashes. Wrapping them (`argon2(bcrypt_hash)`) closes that gap.
- **DoS gotcha:** every login attempt allocates `m` of RAM. Rate-limit before hashing and cap concurrent verifies, or a credential-stuffing burst becomes an OOM.
- **Pentest angle:** in a dump, the `m=`/`t=` fields tell you right away whether offline cracking is realistic. `m=4096,t=3` from an old library default is much weaker than it looks.
- Benchmark on production hardware. Aim for about 0.2–0.5 s per hash, and keep a pepper (HMAC secret) separate from the DB if you need one.

## Sources

- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [argon2-cffi API reference](https://argon2-cffi.readthedocs.io/en/stable/api.html)
