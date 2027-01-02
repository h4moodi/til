# SAML Signature Wrapping: Only Read the Node the Signature Covered

*Cryptography, authentication & identity · 2027-01-02*

## What it is

An XML signature doesn't sign the document. It signs `<SignedInfo>`, which points at one element by `Reference URI="#id"` and carries that element's digest. XML Signature Wrapping (XSW) keeps the genuine signed assertion somewhere in the response and adds a forged one that the SP's business logic reads instead. The signature check passes because it validates one node, and the login code trusts a different one. In ruby-saml ≤ 1.17.0 (CVE-2025-25291/25292), REXML and Nokogiri each ran their own `//ds:Signature` query. A DOCTYPE or namespace trick made them return different nodes, so the digest check and the `SignatureValue` check no longer covered the same data. With one valid signed assertion, an attacker could sign in as anyone.

## Example

```python
from signxml import XMLVerifier, SignatureConfiguration

result = XMLVerifier().verify(
    saml_response_xml,
    x509_cert=idp_cert_from_metadata,               # pinned; ignore <KeyInfo>
    expect_config=SignatureConfiguration(expect_references=1),
)
assertion = result.signed_xml                        # the ONLY node you read
name_id = assertion.find(".//{urn:oasis:names:tc:SAML:2.0:assertion}NameID").text
```

- `x509_cert` pins the IdP key from metadata, so a certificate embedded in the message can't be swapped in.
- `expect_references=1` rejects signatures that cover extra or unexpected references.
- `result.signed_xml` is the subtree the verifier actually hashed. Read identity from it, not by running `//Assertion` against the original document again.

## When to use it / why it matters

- **Defensive rule:** parse once with one parser, verify, then work only on the verified node. If signature checking and attribute extraction use different parsers or different XPath queries, you have the same bug class as ruby-saml.
- **Patch:** ruby-saml 1.18.0 / 1.12.4, omniauth-saml 2.2.2 / 1.10.5, GitLab 17.9.2 / 17.8.5 / 17.7.7. Check `Gemfile.lock`, because omniauth-saml pulls ruby-saml in transitively.
- **Pentest angle (authorized):** capture one legitimate response for your own test user, then use Burp's SAML Raider to try the XSW1–XSW8 placements of a cloned assertion with your changes in it. If the SP logs you in as the changed `NameID`, record it as a critical auth bypass.
- **Gotcha:** you can't fix this with a smarter `getElementsByTagName`. Use absolute XPath plus schema validation, or better, the verifier's returned node.

## Sources

- [GitHub Blog: Sign in as anyone: Bypassing SAML SSO authentication with parser differentials](https://github.blog/security/sign-in-as-anyone-bypassing-saml-sso-authentication-with-parser-differentials)
- [GitHub Security Lab advisory GHSL-2024-329/330](https://securitylab.github.com/advisories/GHSL-2024-329_GHSL-2024-330_ruby-saml)
- [OWASP SAML Security Cheat Sheet: Validate Signatures](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html)
- [SignXML docs: verifying SAML assertions](https://xml-security.github.io/signxml/)
