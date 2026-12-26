# Passkeys: Enforce the UV Flag on the Server

*Cryptography, authentication & identity · 2026-12-26*

## What it is

When a passkey signs an assertion, it also signs one flags byte. Bit 0 (UP) says someone touched the device. Bit 2 (UV) says the authenticator checked who they are, using a PIN, fingerprint or face. The `userVerification` option you pass to `navigator.credentials.get()` is only a request to the browser, and the default, `"preferred"`, lets the user skip verification so UV comes back as 0. The flags byte is covered by the signature, so it is the only trustworthy record of what happened. If the server doesn't check it, a passkey login is single-factor: anyone holding the unlocked key or device gets in.

## Example

```python
from webauthn import verify_authentication_response

v = verify_authentication_response(
    credential=body,
    expected_challenge=session.pop("challenge"),
    expected_rp_id="example.com",
    expected_origin="https://example.com",
    credential_public_key=cred.public_key,
    credential_current_sign_count=cred.sign_count,
    require_user_verification=True,   # default is False
)
```

- `require_user_verification=True` makes py_webauthn reject the assertion when the UV bit is 0. The library default is `False`.
- `session.pop("challenge")` makes each challenge single-use.

If you hand-roll the check, it is `auth_data[32] & 0x04` (the flags byte comes right after the 32-byte `rpIdHash`). UP is `& 0x01`.

## When to use it / why it matters

- **Passwordless login and step-up:** require UV on the server. Asking the browser for `"required"` without checking UV is what people get wrong, because a modified client, a scripted test harness or a non-browser client can return an assertion with UV=0.
- **Second factor after a password:** UP alone is fine there, but decide that on purpose and write it down.
- **Pentest angle:** sign in with a security key that has no PIN set, or replay the ceremony from a client that asks for `userVerification: "discouraged"`. If you get a session, the RP isn't enforcing UV. Record it as an MFA bypass and recommend the fix above.
- **Gotcha:** SimpleWebAuthn and other libraries each have their own defaults. Grep every call site for the flag. Don't assume it's on.
- **Gotcha:** use the UV value from the signed `authenticatorData`. Don't trust a `userVerified` field the frontend sends separately.

## Sources

- [W3C Web Authentication Level 3: §6.1 Authenticator Data (flag bits)](https://www.w3.org/TR/webauthn-3/#sctn-authenticator-data)
- [web.dev: userVerification deep dive](https://web.dev/articles/webauthn-user-verification)
- [py_webauthn: Authentication docs](https://duo-labs.github.io/py_webauthn/authentication.html)
