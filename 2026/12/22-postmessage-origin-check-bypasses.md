# Broken `postMessage` Origin Checks: Compare `event.origin` Exactly

*Web application vulnerabilities & exploitation · 2026-12-22*

## What it is

A `message` listener runs for messages from *any* window that holds a reference to yours (an attacker page that iframes you or `window.open`s you). The only thing standing between that page and your handler is the `event.origin` check, and it's routinely written as a substring or prefix test. Those checks are bypassable with attacker-registered domains, so whatever the handler does (navigate, write to the DOM, hand back a token) becomes cross-origin reachable.

## Example

```js
// BAD: each of these accepts an attacker-controlled origin
if (e.origin.indexOf("example.com") > -1)       // https://example.com.evil.io
if (e.origin.startsWith("https://example.com")) // https://example.com.evil.io
if (/^https:\/\/.*example.com$/.test(e.origin)) // https://evilexample.com (and "." is a wildcard)
if (e.origin.endsWith("example.com"))           // https://notexample.com

// GOOD: exact match against a fixed allowlist, then validate the data
const ALLOWED = new Set(["https://app.example.com", "https://auth.example.com"]);
window.addEventListener("message", (e) => {
  if (!ALLOWED.has(e.origin)) return;              // full scheme://host[:port] match
  if (e.source !== expectedFrame.contentWindow) return; // optional: pin the sender window
  const msg = typeof e.data === "object" ? e.data : null;
  if (msg?.type !== "resize" || !Number.isInteger(msg.height)) return; // schema, not eval/innerHTML
  frame.style.height = msg.height + "px";
});

// Sending side: never "*" when the payload is sensitive
popup.postMessage({ token }, "https://app.example.com");
```

- `event.origin` is a serialized origin with no path, so an exact string compare is both correct and sufficient.
- Checking `e.source` blocks other windows on an allowed origin from talking to you.
- The `targetOrigin` argument is the sending-side equivalent; `"*"` hands the payload to whatever document is in that window now.

## When to use it / why it matters

Testing: in DevTools, *Sources → Event Listener Breakpoints → Control → message*, or `getEventListeners(window).message` in the Chrome console, to find handlers, then look at the origin check and the sink (`innerHTML`, `location`, `eval`, token replies). Proof of concept is an attacker page that frames or opens the target and calls `postMessage`. MSRC's 2025 write-up found token theft and XSS across Microsoft services, coming from wildcard `targetOrigin` and from trusting whole parent domains like `*.example.com`. A wildcard there turns any XSS or subdomain takeover on that domain into access to your handler.

Gotchas: `null` origins (sandboxed iframes, `data:` URLs) must never be on the allowlist, and an exact origin check is no defense if the allowed origin itself has XSS.

## Sources

- [MDN: Window.postMessage() security concerns](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage#security_concerns)
- [PortSwigger: Controlling the web message source](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source)
- [MSRC: postMessaged and Compromised (Aug 2025)](https://www.microsoft.com/en-us/msrc/blog/2025/08/postmessaged-and-compromised)
