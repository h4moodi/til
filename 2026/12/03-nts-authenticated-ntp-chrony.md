# Authenticating NTP with Network Time Security (NTS) in chrony

*Networking & protocols · 2026-12-03*

## What it is

Plain NTP runs over unauthenticated UDP/123, so anyone on-path can spoof replies and drag a host's clock, which breaks TLS validity checks, Kerberos tickets, TOTP and log correlation. NTS (RFC 8915) fixes the authentication part. The client first does an NTS Key Establishment handshake over TLS 1.3 on TCP/4460 and gets AEAD keys plus a batch of opaque cookies. After that, every NTP packet carries extension fields (a unique ID, one cookie and an authenticator), so responses are integrity-protected and tied to the request, while the server stays stateless.

## Example

Client side, `/etc/chrony.conf`:

```conf
server time.cloudflare.com iburst nts   # nts = run NTS-KE on 4460, then authenticated NTP
server nts.netnod.se       iburst nts   # second independent NTS source
minsources 2                             # don't adjust the clock off a single source
ntsdumpdir /var/lib/chrony              # keep cookies across restarts, skipping a new KE
```

Verify it's actually authenticated:

```console
$ chronyc -N authdata
Name/IP address             Mode KeyID Type KLen Last Atmp  NAK Cook CLen
=========================================================================
time.cloudflare.com          NTS     1   15  256  33m    0    0    8  100
```

`Mode NTS` with a non-zero `Cook` count means it worked. `Mode -` or a climbing `Atmp`/`NAK` means it fell back or keeps failing the key exchange. To serve NTS yourself, add `ntsserverkey` and `ntsservercert` pointing at a normal TLS key and certificate.

## When to use it / why it matters

- **Defensive:** this is the cheap fix for on-path time-shifting on hostile or shared networks (cloud, Wi-Fi, branch offices). Moving a clock backward can make revoked or expired certs look valid again and can replay short-lived tokens.
- **Chicken and egg:** NTS-KE validates the server's X.509 certificate, so a host whose RTC is badly off (dead CMOS battery, fresh VM image) can't verify any certificate and never syncs. chrony's `nocerttimecheck 1` skips the cert time check only until the first update.
- **Firewalls:** outbound TCP/4460 has to be allowed in addition to UDP/123. A silently dropped 4460 just looks like "no sources."
- **Limits:** NTS authenticates packets, but it can't stop an on-path attacker from *delaying* them. Use several independent NTS sources and `minsources`/`maxdistance` so one skewed path can't win.
- **Pentest note:** in an assessment, plain NTP (`Mode -` everywhere, or ntpd with no keys) on hosts that rely on Kerberos or certificate expiry is worth reporting as a finding.

## Sources

- [RFC 8915: Network Time Security for NTP](https://www.rfc-editor.org/rfc/rfc8915.html)
- [chrony.conf(5): `nts`, `ntsdumpdir`, `nocerttimecheck`](https://chrony-project.org/doc/4.5/chrony.conf.html)
- [Red Hat: Overview of NTS in chrony](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_time_synchronization/overview-of-network-time-security-nts-in-chrony)
- [Cloudflare: NTS is now an RFC](https://blog.cloudflare.com/nts-is-now-rfc/)
