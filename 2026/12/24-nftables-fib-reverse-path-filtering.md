# Anti-Spoofing with nftables `fib` Reverse-Path Filtering

*Networking & protocols · 2026-12-24*

## What it is

Reverse-path filtering (RFC 3704) drops a packet when the route back to its source address doesn't go out the interface the packet came in on. That is how you reject spoofed sources at the edge. Linux has the old `net.ipv4.conf.*.rp_filter` sysctl (`1` = strict, `2` = loose). nftables does the same check with the `fib` expression, which gives you a rule you can log, count, scope to certain interfaces and apply to IPv4 and IPv6 in a single `inet` table.

## Example

```nft
table inet antispoof {
  chain prerouting {
    type filter hook prerouting priority raw; policy accept;
    fib saddr . iif oif eq 0 counter log prefix "rpf-drop " drop
  }
}
```

- `hook prerouting priority raw`: runs before conntrack and routing, so spoofed packets never create state.
- `fib saddr . iif oif`: looks up the route to the packet's *source* address, scoped to the input interface, and returns the output interface it would use.
- `eq 0`: no route back out the same interface means the reverse path fails, so it's strict mode.
- `counter log ... drop`: unlike the sysctl, you can see what was dropped.

For loose mode (some route to the source exists via *any* interface), match `fib saddr oif eq 0` instead. Load it with `nft -f antispoof.nft` and watch it with `nft list chain inet antispoof prerouting`.

## When to use it / why it matters

- **Defensive:** on gateways, VPN concentrators and multi-homed hosts, it stops attackers injecting packets with internal or bogon source addresses. Spoofing like this is behind reflection/amplification attacks and lets a packet get past ACLs that trust source IPs.
- **Gotcha, asymmetric routing:** strict mode drops legitimate traffic when the return path really is a different link (multi-WAN, ECMP, policy routing). Use loose mode there, or limit the rule with `iifname "wan0"`.
- **Gotcha, two checks at once:** if `rp_filter` is also on, you have two filters. When something gets dropped, look at both before you blame the firewall.
- **Pentest angle:** when you spoof a source during an authorized test and it never arrives, an RPF check on the path is the likely reason. Mention it in the report as a working control.

## Sources

- [nftables wiki: Matching routing information (`fib`)](https://wiki.nftables.org/wiki-nftables/index.php/Matching_routing_information)
- [RFC 3704: Ingress Filtering for Multihomed Networks](https://www.rfc-editor.org/rfc/rfc3704)
- [Red Hat Security Guide: Reverse Path Forwarding](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/security_guide/sect-security_guide-server_security-reverse_path_forwarding)
