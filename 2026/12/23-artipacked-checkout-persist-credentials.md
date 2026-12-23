# ArtiPACKED: Tokens Leaking Through Artifacts via `persist-credentials`

*CI/CD & software supply-chain security · 2026-12-23*

## What it is

`actions/checkout` defaults to `persist-credentials: true`: it leaves the job's `GITHUB_TOKEN` configured for git so later steps can push. Before v6 that token sat in `.git/config` inside the workspace, so any step that uploaded the workspace (`path: .`) shipped the token in a downloadable artifact. Unit 42 called this ArtiPACKED (2024) and found it in public repos from major orgs. Since artifacts can be downloaded while the run is still going, an attacker can race the job and use the token before it expires.

## Example

```yaml
permissions:
  contents: read                        # least privilege: a leaked token can't push
steps:
  - uses: actions/checkout@<sha>        # v6+
    with:
      persist-credentials: false        # no token left behind for later steps
  - run: make dist
  - uses: actions/upload-artifact@<sha>
    with:
      path: dist/                       # upload build output, never `.` / the workspace
      include-hidden-files: false       # default since v4.4.0; keeps .git/.env out
```

Audit existing workflows:

```bash
zizmor .github/workflows/   # `artipacked` audit: checkout without persist-credentials: false,
                            # rated higher when a later upload-artifact uses path: . or github.workspace
```

## When to use it / why it matters

- **Defensive default:** set `persist-credentials: false` on every checkout that doesn't need to `git push`. Jobs that do push can set the remote URL with a token explicitly in that one step.
- **v6 helps but isn't a fix:** checkout v6 moves the credential to a file under `$RUNNER_TEMP` instead of `.git/config`, so workspace uploads no longer grab it. The token is still on disk for every later step, including third-party actions and anything a compromised dependency runs. zizmor still flags v6 (at lower severity).
- **It's not only `GITHUB_TOKEN`:** the same research showed `ACTIONS_RUNTIME_TOKEN` leaking through debug logs and env dumps. That token lasts about six hours and can overwrite artifacts, which turns into code execution in downstream jobs that consume them.
- **Pentest angle (authorized):** download public artifacts and grep for `ghs_` prefixes, `extraheader` in git config, and env dumps. Then check whether the job outlives the upload step, because that gap is the race window.
- **Gotcha:** `include-hidden-files: true` brings the leak right back, so treat it as a red flag in review.

## Sources

- [Unit 42: ArtiPACKED, hacking giants through a race condition in GitHub Actions artifacts](https://unit42.paloaltonetworks.com/github-repo-artifacts-leak-tokens)
- [actions/checkout README (v6 credential storage, `persist-credentials`)](https://raw.githubusercontent.com/actions/checkout/v6/README.md)
- [zizmor `artipacked` audit source](https://docs.rs/crate/zizmor/1.23.0/source/src/audit/artipacked.rs)
- [actions/upload-artifact v4.3.6...v4.4.0 (hidden files excluded by default)](https://redirect.github.com/actions/upload-artifact/compare/v4.3.6...v4.4.0)
