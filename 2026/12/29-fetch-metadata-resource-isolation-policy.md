# Blocking Cross-Site Requests Server-Side with a Fetch Metadata Resource Isolation Policy
*Web application vulnerabilities & exploitation · 2026-12-29*

## What it is
Modern browsers attach `Sec-Fetch-Site` (`same-origin`, `same-site`, `cross-site`, `none`), `Sec-Fetch-Mode` and `Sec-Fetch-Dest` to every request. Page JS can't set or forge them, because they use the `Sec-` prefix. Using them, the server can reject any cross-site request that isn't a plain top-level navigation. That one check kills CSRF, most XS-Leaks, cross-site script inclusion (XSSI) and timing attacks against authenticated endpoints, with no tokens.

## Example
```python
def allow(req) -> bool:
    site = req.headers.get("Sec-Fetch-Site")
    if site is None:                                   # old browser / non-browser client
        return True
    if site in ("same-origin", "same-site", "none"):   # drop same-site if subdomains are untrusted
        return True
    if (req.headers.get("Sec-Fetch-Mode") == "navigate"
            and req.method == "GET"
            and req.headers.get("Sec-Fetch-Dest") not in ("object", "embed")):
        return True                                    # links and top-level navigations still work
    return req.path in CROSS_SITE_ALLOWLIST            # public/CORS endpoints only
# reject everything else with 403, *before* auth or DB work
```
- `none` is a user-initiated request (typed URL, bookmark). Treat it as trusted.
- The navigation branch is what lets inbound links and OAuth redirects keep working.
- Add `Vary: Sec-Fetch-Dest, Sec-Fetch-Mode, Sec-Fetch-Site` so caches don't serve one context's response to another.

Go 1.25 ships this as `http.CrossOriginProtection`. It always allows GET/HEAD/OPTIONS and rejects any `Sec-Fetch-Site` other than `same-origin` or `none`. When the header is missing, it falls back to comparing `Origin` with `Host`. `AddTrustedOrigin` and `AddInsecureBypassPattern` are the escape hatches.

## When to use it / why it matters
- **Defense:** it's cheap defense in depth next to `SameSite` cookies. Roll it out in report-only mode first (log violations at a middleware or the reverse proxy), allowlist the legitimate ones, then enforce. Google reported that few apps needed exemptions.
- **Gotchas:** browsers only send the header to secure origins (HTTPS or localhost), so plain-HTTP sites get nothing. Older browsers fall through the `None` branch, so keep CSRF tokens or `SameSite` for them. Go's `Origin`/`Host` fallback ignores the scheme and fails open from http to https, so set HSTS. Never change state on GET, because the navigation exception lets those requests through.
- **Offense (authorized testing):** when CSRF or XS-Leak PoCs fail against a target, check for a 403 on `Sec-Fetch-Site: cross-site`. Then look for allowlisted paths, state-changing GETs, or a compromised sibling subdomain that counts as `same-site`.

## Sources
- [web.dev: Protect your resources from web attacks with Fetch Metadata](https://web.dev/articles/fetch-metadata)
- [Go source: net/http/csrf.go](https://go.dev/src/net/http/csrf.go)
- [Alex Edwards: A modern approach to preventing CSRF in Go](https://alexedwards.net/blog/preventing-csrf-in-go)
- [MDN: Sec-Fetch-Site](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-Fetch-Site)
