# DNS Cookies: Cheap Anti-Spoofing for UDP DNS

*Networking & protocols · 2026-12-31*

## What it is

DNS Cookies (RFC 7873, with the interoperable server-cookie format in RFC 9018) put a small token exchange inside an EDNS option on ordinary UDP queries. The client sends an 8-byte client cookie. The server returns an 8–32 byte server cookie computed from a secret, the client cookie and the client's IP, and the client echoes it on later queries. An off-path attacker can't guess either half, so the client drops forged answers. The server also learns which source addresses have really talked to it before, which makes spoofed-source amplification hard.

## Example

Check what a server does:

```sh
dig @ns1.example.net example.net SOA +cookie
# look for:  ; COOKIE: <client 16 hex><server hex> (good)
```

- `+cookie`: sends a client cookie (current `dig` does this by default). `(good)` means the server returned a server cookie that validated. No COOKIE line means the server ignores the option.

Tighten an authoritative BIND 9 server:

```conf
options {
    answer-cookie yes;            // default: return server cookies
    require-server-cookie yes;    // default no
    cookie-algorithm siphash24;   // RFC 9018 method, the only one left
    cookie-secret "cd92d478f1700d634f024813c28189f4";  // same value on every anycast node
};
```

- `require-server-cookie yes`: a cookie-aware UDP client without a valid server cookie gets no full answer. It gets a BADCOOKIE (extended RCODE 23) or truncated reply carrying a fresh cookie, and has to retry. Spoofed sources never see that cookie, so they can't make the server send big responses at a victim.
- `cookie-secret`: shared 128-bit secret (`openssl rand -hex 16`). Without it each node makes its own secret at startup, and anycast clients bounce between nodes that reject each other's cookies. You can list it more than once so you can rotate secrets.

## When to use it / why it matters

- **Defensive:** it's a lightweight extra next to RRL against reflection, and it raises the bar for off-path cache poisoning on resolvers. It is not DNSSEC: it authenticates nothing about the data, so an on-path attacker can still read and change responses.
- **Gotcha:** `answer-cookie no` is only a stopgap for when `named` shares an anycast address with servers that don't support cookies yet. Different behavior from servers behind one IP breaks clients.
- **Pentest angle:** during an authorized assessment, open resolvers and authoritatives that answer large `ANY`/DNSKEY queries without cookies or RRL are worth reporting as amplification risks. `dig +cookie` makes it quick to check.

## Sources

- [RFC 7873: Domain Name System (DNS) Cookies](https://datatracker.ietf.org/doc/html/rfc7873)
- [RFC 9018: Interoperable DNS Server Cookies](https://www.rfc-editor.org/rfc/rfc9018.html)
- [ISC KB: DNS Cookies in BIND 9](https://kb.isc.org/docs/aa-01387)
- [BIND 9 ARM: configuration reference](https://bind9.readthedocs.io/en/stable/reference.html)
