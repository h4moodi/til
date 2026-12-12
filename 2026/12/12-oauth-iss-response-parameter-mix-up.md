# Stopping OAuth Mix-Up Attacks with the `iss` Response Parameter (RFC 9207)

*Cryptography, authentication & identity · 2026-12-12*

## What it is

A mix-up attack hits clients that talk to more than one authorization server (AS). An attacker-controlled or compromised AS tricks the client into sending a code issued by the honest AS to the attacker's token endpoint, because the plain `?code=...&state=...` redirect never says who issued it. RFC 9207 adds an `iss` parameter to every authorization response, success and error, so the client can check that the response came from the AS it actually sent the user to.

## Example

AS metadata (RFC 8414) advertises support:

```json
{
  "issuer": "https://login.example.com",
  "authorization_response_iss_parameter_supported": true
}
```

Callback handler (Flask-style):

```python
@app.get("/callback")
def callback():
    pending = session.pop("oauth_pending")           # saved when the flow started
    as_meta = AS_CONFIG[pending["as_id"]]             # the AS we redirected to, not the one the response names
    iss = request.args.get("iss")                     # Flask has already percent-decoded it

    if iss is None:
        if as_meta["authorization_response_iss_parameter_supported"]:
            abort(400)                                # supported but missing: reject
    elif iss != as_meta["issuer"]:                    # exact string match, no URL normalisation
        abort(400)                                    # wrong issuer: do not redeem the code

    if request.args["state"] != pending["state"]:
        abort(400)
    return redeem(as_meta["token_endpoint"], request.args["code"])
```

- `pending["as_id"]`: which AS you're expecting has to come from session state, never from the response.
- `!=`: the RFC requires simple string comparison, so `https://login.example.com/` with a trailing slash fails.
- Check error responses too: don't assume an `error=` came from the intended AS.

## When to use it / why it matters

- **Defensive:** any multi-IdP client ("Sign in with A / B / C", SaaS that lets tenants bring their own IdP) should require `iss`. Single-AS clients are only safe until someone adds a second AS.
- **Testing:** in an authorized test, look for a multi-AS client where you can register or control one AS. Start a flow at your AS, swap the redirect to the honest one, and see whether the client redeems the code at your token endpoint. Check the callback for whether `iss` is validated at all, or only when it's present.
- **Gotchas:** OIDC flows that return an ID token from the authorization endpoint (`code id_token`) and JARM already carry an issuer, so the separate `iss` is optional there. You still have to validate it. Every configured AS needs a unique issuer identifier, or the check proves nothing. `state` and PKCE don't stop mix-up on their own.

## Sources

- [RFC 9207: OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207)
- [RFC 9700: Best Current Practice for OAuth 2.0 Security, §4.4 Mix-Up Attacks](https://www.rfc-editor.org/rfc/rfc9700#section-4.4)
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414)
