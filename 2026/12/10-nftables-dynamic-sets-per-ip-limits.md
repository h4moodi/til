# Per-Source Rate and Connection Limits with nftables Dynamic Sets

*Networking & protocols · 2026-12-10*

## What it is

nftables has no `hashlimit`/`connlimit` match. Instead you declare a set with `flags dynamic` and let rules insert the packet's source address into it from the packet path, attaching a stateful expression (`limit rate` or `ct count`) to each element. Every source IP gets its own token bucket or connection counter, and entries age out on their own. The old `meter` keyword does the same job but is obsolete, and upstream moved the man page examples over to sets.

## Example

```nft
table inet guard {
  set ssh_rate4 { type ipv4_addr; flags dynamic; timeout 60s; size 65536; }
  set ssh_conn4 { type ipv4_addr; flags dynamic; size 65536; }

  chain input {
    type filter hook input priority filter; policy accept;
    tcp dport 22 ct state new add @ssh_conn4 { ip saddr ct count over 4 } counter reject with tcp reset
    tcp dport 22 ct state new update @ssh_rate4 { ip saddr limit rate over 5/minute burst 5 packets } counter drop
  }
}
```

- `flags dynamic`: lets the ruleset add elements at runtime. Without it the `add`/`update` statements are rejected.
- `timeout 60s` + `update`: every new SYN from that IP refreshes the entry, so an IP that keeps hammering never expires. `add` would only insert once and leave the timer alone.
- `size`: caps memory use. Once the set is full, new sources fail to insert, so size it for the worst case you expect.
- `limit rate over 5/minute`: the rule matches (and drops) only once that source goes over its own bucket.
- `ct count over 4`: counts live conntrack entries per source (kernel 4.18+). It has to use `add`, and the set can't have a timeout ("Operation is not supported").

Check it with `nft list set inet guard ssh_rate4`, which shows each tracked IP and its expiry.

## When to use it / why it matters

- **Defensive:** this blunts SSH/SMTP/API credential spraying and single-host SYN floods at the edge, before userspace sees anything. It's cheaper than fail2ban log scraping and it reacts instantly.
- **Gotchas:** these sets only hold IPv4. On a dual-stack host, add an `ipv6_addr` set with an `ip6 saddr` rule, or you've left v6 wide open. Distributed sources slip past per-IP buckets, so key on a prefix or pair it with a global limit. Behind a load balancer or NAT, `saddr` is the proxy, and you'll rate-limit everyone together.
- **Offensive (authorized testing):** if you see a sudden RST or silent drop after N attempts, that's a per-source limiter. Note the threshold in the report rather than rotating source IPs.

## Sources

- [nftables wiki: Meters (dynamic sets, `update`, `ct count`)](https://wiki.nftables.org/wiki-nftables/index.php/Meters)
- [Red Hat: Using nftables to limit the amount of connections](https://docs.redhat.com/en/documentation/Red_Hat_Enterprise_Linux/10/html/configuring_firewalls_and_packet_filters/using-nftables-to-limit-the-amount-of-connections)
- [netfilter patch: migrate man page `meter` examples to sets](https://lore.kernel.org/all/760d81b9-b722-8bce-baa5-a186d3b293d7@doubly.so/T/)
