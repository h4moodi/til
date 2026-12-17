# TunnelVision: DHCP Option 121 Routes That Bypass Your VPN

*Networking & protocols · 2026-12-17*

## What it is

DHCP option 121 (RFC 3442) lets a server push classless static routes. A rogue DHCP server on the LAN can push prefixes more specific than the VPN's `/0` or `/1` routes, so longest-prefix match sends that traffic out of the physical NIC in cleartext. The tunnel itself stays up, so the client still says "connected" and kill switches don't trip. This is CVE-2024-3661. Android is unaffected because it doesn't implement option 121.

## Example

Check which path wins, then take the decision away from the `main` table:

```bash
ip route get 203.0.113.10          # leaking: "via 192.168.1.66 dev eth0"
ip -4 route show proto dhcp        # routes the lease installed

ip route add default dev tun0 table 75
ip rule add priority 90 to 198.51.100.7 lookup main
ip rule add priority 100 lookup 75
```

- `table 75`: a dedicated table holding only the VPN default route. DHCP routes land in `main`, so they can't compete here.
- `priority 90`: keeps the VPN server's own IP on the physical link, otherwise the tunnel routes into itself.
- `priority 100`: consulted before `main` (32766), so prefix length in `main` no longer matters.

I replayed this in a network namespace: the injected `/24` won before the rules, and `tun0` won after. With NetworkManager, persist it through `ipv4.route-table` and `ipv4.routing-rules` on the VPN profile.

## When to use it / why it matters

- **`wg-quick` gotcha:** its full-tunnel mode already uses a separate table, but it first adds `lookup main suppress_prefixlength 0`. That ignores only `/0` routes in `main`, so an injected `/24` still wins. I confirmed this with the same rules.
- **Trade-off:** rule 100 also sends LAN traffic (printers, NAS) into the tunnel. Any exception should be narrow.
- **IPv6:** these rules cover IPv4 only. Repeat them with `ip -6`.
- **Firewall-only fixes:** dropping non-VPN egress on the NIC stops the cleartext leak, but the attacker can still selectively deny traffic and infer destinations from the change in volume. Leviathan's strongest recommendation is network namespaces on Linux.
- **Detection:** look for unexpected `proto dhcp` routes while the VPN is up (not every DHCP client sets that tag), and for option 121 in offers from unknown servers. DHCP snooping on switches blocks rogue servers, but not a malicious network admin.

## Sources

- [Leviathan Security: TunnelVision](https://www.leviathansecurity.com/blog/tunnelvision)
- [Red Hat: CVE-2024-3661 and routing-rule mitigation](https://access.redhat.com/security/cve/CVE-2024-3661)
- [RFC 3442: Classless Static Route Option for DHCPv4](https://www.rfc-editor.org/rfc/rfc3442.html)
