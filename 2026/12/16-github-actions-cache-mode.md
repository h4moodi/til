# Keeping Poisoned Caches Out of Release Jobs with `cache-mode`

*CI/CD & software supply-chain security · 2026-12-16*

## What it is

`cache-mode` is a GitHub Actions workflow key, added in September 2026, that sets how much cache access a job gets. It matters because every branch can restore caches saved on the default branch, and nothing verifies what is inside them. If an attacker gets code running in a default-branch context, they can save a tampered `node_modules` or build directory under the key your release job restores. The limit is enforced through scoped cache tokens, so code inside the job can't exceed it.

## Example

```yaml
on:
  push:
    tags: ["v*"]

cache-mode: read          # workflow-wide baseline

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<full-sha>
      - run: npm ci && npm test

  publish:
    needs: test
    runs-on: ubuntu-latest
    cache-mode: none      # job level overrides the workflow
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@<full-sha>
      - run: npm ci && npm publish
```

- `read`: restore only.
- `write`: restore and save.
- `write-only`: save only, useful for a job that warms the cache.
- `none`: no cache access, so the publish job always installs cold.

## When to use it / why it matters

- **Defensive:** put `none` on any job that signs, publishes or deploys. One slower install is cheap next to leaking a publish credential.
- **`read` is not a poisoning defense for that job.** It stops the job from *saving* a bad entry, but it will still restore one.
- **Defaults:** since June 2026, low-trust triggers such as `pull_request_target` and `issue_comment` get a read-only token for the default-branch cache. Explicitly setting `write` or `write-only` on them can undo that protection, so treat it as a finding in review.
- **Gotcha:** denied operations don't fail the job. A blocked restore looks like a cache miss and a blocked save is skipped, so check the logs if builds suddenly slow down.
- **Pentest angle:** find low-trust workflows that run attacker-controlled code, check their effective cache mode, then look for privileged jobs restoring from the default branch. Matching keys on both sides is enough to report; don't poison a live cache.

## Sources

- [GitHub Docs: Workflow syntax, `cache-mode`](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub Changelog: Read-only Actions cache for untrusted triggers](https://github.blog/changelog/2026-06-26-read-only-actions-cache-for-untrusted-triggers/)
- [Socket: GitHub Actions adds cache-mode](https://socket.dev/blog/github-actions-cache-mode)
- [How a poisoned cache entry reaches your release job](https://dev.to/kalemi/how-a-poisoned-github-actions-cache-entry-reaches-your-release-job-n30)
