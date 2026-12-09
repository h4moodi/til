# Verifying Build Provenance with `gh attestation verify --signer-workflow`

*CI/CD & software supply-chain security · 2026-12-09*

## What it is

GitHub artifact attestations are Sigstore-signed SLSA provenance statements tied to the workflow run that built an artifact (repo, commit SHA, trigger, workflow path). Generating them does nothing on its own; the security value comes from the consumer running `gh attestation verify` with a policy tight enough to matter. The default check only binds the artifact to an owner or repo, not to *which workflow* signed it.

## Example

Producer side (build job):

```yaml
permissions:
  id-token: write      # OIDC token -> short-lived Sigstore signing cert
  attestations: write  # store the attestation on GitHub
  contents: read
steps:
  - run: make dist
  - uses: actions/attest-build-provenance@<pinned-sha>
    with:
      subject-path: dist/app.tar.gz
```

Consumer side (deploy gate):

```bash
gh attestation verify dist/app.tar.gz \
  --repo acme/app \
  --signer-workflow acme/build-templates/.github/workflows/release.yml \
  --source-ref refs/heads/main \
  --deny-self-hosted-runners
```

- `--repo`: the attestation must come from this source repo (the minimum required scope).
- `--signer-workflow`: the cert SAN must name this exact workflow file; required when a reusable workflow did the signing.
- `--source-ref`: rejects artifacts built from feature branches or PR refs.
- `--deny-self-hosted-runners`: fails if the build ran on a runner you don't trust as an isolated builder.

## When to use it / why it matters

Any write-access user can add a workflow to the repo and produce a perfectly valid attestation for a backdoored binary; `--repo` alone accepts it. Pinning the signer workflow (ideally a reusable workflow in a locked-down repo, which is how GitHub reaches SLSA Build L3) plus the ref closes that gap. Gotchas: only the certificate and verified timestamps are trustworthy in the JSON output; the predicate body is workflow-controlled and can say anything. With `--bundle` (offline), the CLI can't detect a repo that was renamed since signing. Private repos sign through GitHub's own Sigstore instance with no public transparency log. And provenance proves *where* something was built, not that it's safe.

## Sources

- [gh attestation verify manual](https://cli.github.com/manual/gh_attestation_verify)
- [Artifact attestations (concepts)](https://docs.github.com/en/actions/concepts/security/artifact-attestations)
- [Using artifact attestations and reusable workflows to achieve SLSA v1 Build Level 3](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/increase-security-rating)
