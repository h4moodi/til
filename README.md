# til

Today I Learned: one short, practical note a day on DevSecOps, pentesting, Linux and infrastructure.

Each entry covers what the thing is, a minimal working example, when you'd reach for it, and sources.

## Index

<!-- entries are added below, newest first -->

- 2027-01-02 · [SAML Signature Wrapping: Only Read the Node the Signature Covered](2027/01/02-saml-signature-wrapping-read-signed-node.md) · Cryptography, authentication & identity
- 2027-01-01 · [Limiting Anonymous API Server Access to Health Endpoints](2027/01/01-anonymous-auth-configurable-endpoints.md) · Containers & Kubernetes security
- 2026-12-31 · [DNS Cookies: Cheap Anti-Spoofing for UDP DNS](2026/12/31-dns-cookies-anti-spoofing.md) · Networking & protocols
- 2026-12-30 · [Allowlisting Dependency Install Scripts with pnpm `allowBuilds`](2026/12/30-pnpm-allowbuilds-dependency-scripts.md) · CI/CD & software supply-chain security
- 2026-12-29 · [Blocking Cross-Site Requests Server-Side with a Fetch Metadata Resource Isolation Policy](2026/12/29-fetch-metadata-resource-isolation-policy.md) · Web application vulnerabilities & exploitation
- 2026-12-28 · [Blocking Kernel Module Autoload with `install <mod> /bin/false`](2026/12/28-modprobe-install-false-block-autoload.md) · Linux internals & hardening
- 2026-12-27 · [Cross-Service Confused Deputy: Pin Service Principals with `aws:SourceArn`](2026/12/27-aws-cross-service-confused-deputy-source-arn.md) · Cloud & infrastructure-as-code
- 2026-12-26 · [Passkeys: Enforce the UV Flag on the Server](2026/12/26-webauthn-enforce-uv-flag-server-side.md) · Cryptography, authentication & identity
- 2026-12-25 · [Closing the `Unconfined` Gap with Kubelet `seccompDefault`](2026/12/25-kubelet-seccomp-default.md) · Containers & Kubernetes security
- 2026-12-24 · [Anti-Spoofing with nftables `fib` Reverse-Path Filtering](2026/12/24-nftables-fib-reverse-path-filtering.md) · Networking & protocols
- 2026-12-23 · [ArtiPACKED: Tokens Leaking Through Artifacts via `persist-credentials`](2026/12/23-artipacked-checkout-persist-credentials.md) · CI/CD & software supply-chain security
- 2026-12-22 · [Broken `postMessage` Origin Checks: Compare `event.origin` Exactly](2026/12/22-postmessage-origin-check-bypasses.md) · Web application vulnerabilities & exploitation
- 2026-12-21 · [Gating Service Sandboxing in CI with `systemd-analyze security --threshold`](2026/12/21-systemd-analyze-security-threshold.md) · Linux internals & hardening
- 2026-12-20 · [`terraform plan` Runs PR Code: Lock Providers to a Mirror](2026/12/20-terraform-plan-code-execution.md) · Cloud & infrastructure-as-code
- 2026-12-19 · [Finding SSH Servers Still Negotiating Non-Post-Quantum Key Exchange](2026/12/19-openssh-post-quantum-kex-audit.md) · Cryptography, authentication & identity
- 2026-12-18 · [Cached Private Images Are Not Free-for-All: Kubelet Pull Credential Verification](2026/12/18-kubelet-image-pull-credential-verification.md) · Containers & Kubernetes security
- 2026-12-17 · [TunnelVision: DHCP Option 121 Routes That Bypass Your VPN](2026/12/17-tunnelvision-dhcp-option-121-vpn-leak.md) · Networking & protocols
- 2026-12-16 · [Keeping Poisoned Caches Out of Release Jobs with `cache-mode`](2026/12/16-github-actions-cache-mode.md) · CI/CD & software supply-chain security
- 2026-12-15 · [ORM Leaks: When Users Control Django `filter()` Keys](2026/12/15-django-orm-leak-filter-kwargs.md) · Web application vulnerabilities & exploitation
- 2026-12-14 · [Gating Unprivileged User Namespaces with AppArmor on Ubuntu](2026/12/14-apparmor-restrict-unprivileged-userns.md) · Linux internals & hardening
- 2026-12-13 · [Org-Wide Identity Perimeter with Resource Control Policies (RCPs)](2026/12/13-rcp-enforce-org-identities.md) · Cloud & infrastructure-as-code
- 2026-12-12 · [Stopping OAuth Mix-Up Attacks with the `iss` Response Parameter (RFC 9207)](2026/12/12-oauth-iss-response-parameter-mix-up.md) · Cryptography, authentication & identity
- 2026-12-11 · [`nodes/proxy` GET Is Not Read-Only: Swap It for Fine-Grained Kubelet Permissions](2026/12/11-nodes-proxy-get-is-not-read-only.md) · Containers & Kubernetes security
- 2026-12-10 · [Per-Source Rate and Connection Limits with nftables Dynamic Sets](2026/12/10-nftables-dynamic-sets-per-ip-limits.md) · Networking & protocols
- 2026-12-09 · [Verifying Build Provenance with `gh attestation verify --signer-workflow`](2026/12/09-gh-attestation-verify-signer-workflow.md) · CI/CD & software supply-chain security
- 2026-12-08 · [Limit-Overrun Race Conditions with the HTTP/2 Single-Packet Attack](2026/12/08-single-packet-attack-limit-overrun.md) · Web application vulnerabilities & exploitation
- 2026-12-05 · [Tuning Argon2id and Rehashing on Login](2026/12/05-argon2id-parameters-and-rehash.md) · Cryptography, authentication & identity
- 2026-12-04 · [The RBAC Verbs That Bypass RBAC: `escalate`, `bind` and `impersonate`](2026/12/04-rbac-escalate-bind-impersonate.md) · Containers & Kubernetes security
- 2026-12-03 · [Authenticating NTP with Network Time Security (NTS) in chrony](2026/12/03-nts-authenticated-ntp-chrony.md) · Networking & protocols
- 2026-12-02 · [GitHub Actions Expression Injection: Move `${{ }}` Out of `run:`](2026/12/02-github-actions-expression-injection.md) · CI/CD & software supply-chain security
- 2026-12-01 · [Password Reset Poisoning via the Host Header](2026/12/01-password-reset-poisoning-host-header.md) · Web application vulnerabilities & exploitation
- 2026-11-30 · [Stopping /tmp File Squatting with `fs.protected_regular` and `fs.protected_fifos`](2026/11/30-fs-protected-regular-fifos.md) · Linux internals & hardening
- 2026-11-29 · [Pinning AWS OIDC Trust to GitHub's Immutable Subject Claims](2026/11/29-github-oidc-immutable-subject-claims.md) · Cloud & infrastructure-as-code
- 2026-11-28 · [JWT Algorithm Confusion: Pin the Algorithm to the Key](2026/11/28-jwt-algorithm-confusion.md) · Cryptography, authentication & identity
- 2026-11-27 · [Blocking `hostPath` Volumes with a ValidatingAdmissionPolicy](2026/11/27-validating-admission-policy-block-hostpath.md) · Containers & Kubernetes security
- 2026-11-26 · [Blocking DNS Rebinding at the Resolver](2026/11/26-dns-rebinding-resolver-filtering.md) · Networking & protocols
- 2026-11-25 · [Pwn Requests and the New `pull_request_target` Guardrails](2026/11/25-pull-request-target-guardrails.md) · CI/CD & software supply-chain security
- 2026-11-24 · [Client-Side Path Traversal (CSPT) as a CSRF Primitive](2026/11/24-client-side-path-traversal-cspt2csrf.md) · Web application vulnerabilities & exploitation
- 2026-11-23 · [Shrinking Kernel Attack Surface with `kernel.io_uring_disabled`](2026/11/23-io-uring-disabled-sysctl.md) · Linux internals & hardening
- 2026-11-22 · [Enforcing IMDSv2 by Default at the Account Level](2026/11/22-enforce-imdsv2-account-defaults.md) · Cloud & infrastructure-as-code
- 2026-11-21 · [Sender-Constraining OAuth Tokens with DPoP](2026/11/21-oauth-dpop-sender-constrained-tokens.md) · Cryptography, authentication & identity
- 2026-11-20 · [Rolling Out Pod Security Admission with Server-Side Dry-Run](2026/11/20-pod-security-admission-dry-run.md) · Containers & Kubernetes security
- 2026-11-19 · [LLMNR and NBT-NS Poisoning: Spotting and Killing the Fallback](2026/11/19-llmnr-nbtns-poisoning.md) · Networking & protocols
- 2026-11-18 · [Dependency Cooldowns with `minimumReleaseAge`](2026/11/18-dependency-cooldowns-minimum-release-age.md) · CI/CD & software supply-chain security
- 2026-11-17 · [Detecting Server-Side Prototype Pollution with a Status Code Override](2026/11/17-server-side-prototype-pollution-status-override.md) · Web application vulnerabilities & exploitation
- 2026-11-16 · [Locking Down Same-UID Memory Access with Yama `ptrace_scope`](2026/11/16-yama-ptrace-scope.md) · Linux internals & hardening
- 2026-11-15 · [Keeping Secrets Out of Terraform State with Write-Only Arguments](2026/11/15-terraform-write-only-arguments.md) · Cloud & infrastructure-as-code
- 2026-11-14 · [Short-Lived OpenSSH User Certificates](2026/11/14-openssh-user-certificates.md) · Cryptography, authentication & identity
- 2026-11-13 · [Pod User Namespaces with `hostUsers: false`](2026/11/13-kubernetes-user-namespaces-hostusers-false.md) · Containers & Kubernetes security
- 2026-11-12 · [Rogue IPv6 Router Advertisements and RA-Guard](2026/11/12-ipv6-ra-guard-rogue-router-advertisements.md) · Networking & protocols
- 2026-11-11 · [Enforcing SHA-Pinned GitHub Actions](2026/11/11-enforce-sha-pinned-github-actions.md) · CI/CD & software supply-chain security
- 2026-11-10 · [Web Cache Deception via Path Delimiter Discrepancies](2026/11/10-web-cache-deception-path-delimiters.md) · Web application vulnerabilities & exploitation
