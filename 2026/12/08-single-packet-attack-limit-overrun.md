# Limit-Overrun Race Conditions with the HTTP/2 Single-Packet Attack

*Web application vulnerabilities & exploitation · 2026-12-08*

## What it is

A limit-overrun race happens when an app checks a limit and records its use in two separate steps, for example "is this coupon unused?" and then "mark it used". Requests that arrive between those two steps all pass the check. Network jitter used to make this window hard to hit remotely. The single-packet attack removes the jitter: the client holds back the final frame of 20–30 HTTP/2 requests and then sends all of those frames in one TCP packet, so the server finishes parsing every request at almost the same moment.

## Example

Turbo Intruder script, run against a redeem endpoint on a target you are authorized to test:

```python
def queueRequests(target, wordlists):
    engine = RequestEngine(endpoint=target.endpoint,
                           concurrentConnections=1,   # one connection = one packet
                           engine=Engine.BURP2)       # HTTP/2 engine, required for single-packet
    for i in range(20):
        engine.queue(target.req, gate='race1')        # held back until the gate opens
    engine.openGate('race1')                          # release all final frames together

def handleResponse(req, interesting):
    table.add(req)                                    # look for >1 "200 redeemed"
```

- `Engine.BURP2` + `concurrentConnections=1`: multiplexes every request over one HTTP/2 connection.
- `gate`: withholds the final frame of each request. `openGate` flushes all of them at once.

In Burp Repeater you get the same effect by grouping tabs and choosing **Send group in parallel**.

The fix is to make the check and the write a single atomic step:

```sql
UPDATE coupons SET used = true WHERE code = $1 AND used = false;  -- rowcount 0 => reject
```

## When to use it / why it matters

- **Offensive:** test anything that should happen only once: coupons, gift-card redemption, withdrawals, votes, invite acceptance, and brute-force rate limits. If you get more than one success, the check and the write are not atomic.
- **Gotchas:** the target must support HTTP/2. On HTTP/1.1, fall back to last-byte sync (`Engine.THREADED`). Per-session locking, such as PHP's file-based sessions, processes requests from one session one at a time and can hide the bug, so try separate sessions. Send a harmless warm-up request first so connection setup doesn't skew the timing.
- **Defensive:** use conditional updates, unique constraints, `SELECT … FOR UPDATE`, or idempotency keys. Checking in application code before writing is not enough. For detection, alert on bursts of identical state-changing requests from one client within a few milliseconds.

## Sources

- [PortSwigger Web Security Academy: Race conditions](https://portswigger.net/web-security/race-conditions)
- [James Kettle: The single-packet attack: making remote race conditions 'local'](https://portswigger.net/research/the-single-packet-attack-making-remote-race-conditions-local)
- [Turbo Intruder example: race-single-packet-attack.py](https://github.com/PortSwigger/turbo-intruder/blob/master/resources/examples/race-single-packet-attack.py)
