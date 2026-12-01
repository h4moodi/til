# Password Reset Poisoning via the Host Header

*Web application vulnerabilities & exploitation · 2026-12-01*

## What it is

Many apps build the link in a "forgot password" email from the incoming request's `Host` (or a proxy header like `X-Forwarded-Host`) instead of from a fixed config value. If an attacker can trigger a reset for a victim while controlling that header, the email the victim gets points to the attacker's domain with a valid token in the URL. One click (or a link-scanning mail gateway that prefetches URLs) leaks the token, and the attacker resets the password on the real site.

## Example

Probe on an authorized target, using a collaborator domain you control:

```http
POST /forgot-password HTTP/1.1
Host: app.example.com
X-Forwarded-Host: abc123.oastify.com
Content-Type: application/x-www-form-urlencoded

username=test-victim
```

- `Host` stays correct so the request still routes to the app.
- `X-Forwarded-Host` is what a misconfigured framework or middleware trusts when generating absolute URLs.
- Check the test account's inbox: a link like `https://abc123.oastify.com/reset?token=...` confirms the bug; a DNS/HTTP hit on the collaborator shows the token leaking.

Fix in Django: never trust the header, pin the domain.

```python
ALLOWED_HOSTS = ["app.example.com"]   # get_host() rejects anything else
USE_X_FORWARDED_HOST = False          # default; enable only behind a proxy that overwrites it
# and in the reset view:
form.save(domain_override="app.example.com", use_https=True, request=request)
```

## When to use it / why it matters

- **Offensive:** test every flow that emails an absolute URL (reset, invite, magic-link login, email verification). Try `Host` overrides, duplicate `Host` headers, absolute-URI request lines, and `X-Forwarded-Host` / `X-Host` / `Forwarded: host=`. If only the port or a subdomain is reflected, dangling-markup variants can still leak the token.
- **Defensive:** build outbound links from a configured base URL, not the request. Have the edge proxy strip or overwrite `X-Forwarded-*` from clients. Make reset tokens single-use, short-lived, and invalidated when a new one is issued.
- **Gotcha:** a catch-all default vhost that forwards any `Host` to the app silently turns this on. Validate the header at both the proxy and the app.

## Sources

- [PortSwigger: Password reset poisoning](https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning)
- [PortSwigger: HTTP Host header attacks](https://portswigger.net/web-security/host-header)
- [Django docs: Host header validation](https://docs.djangoproject.com/en/stable/topics/security/#host-header-validation)
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
