# Allowlisting Dependency Install Scripts with pnpm `allowBuilds`

*CI/CD & software supply-chain security · 2026-12-30*

## What it is

`preinstall`/`install`/`postinstall` scripts are the easiest way for a compromised npm package to get code execution: they run on every `install`, on dev laptops and on CI runners holding publish tokens. pnpm doesn't run dependency build scripts unless the package is explicitly allowed. Since v11 the policy lives in one map, `allowBuilds`, which replaces `onlyBuiltDependencies`, `neverBuiltDependencies` and `ignoredBuiltDependencies`. Those old keys are removed in v11, not just deprecated. With `strictDepBuilds` (default `true` in v11), an unreviewed build script fails the install instead of printing a warning that nobody reads.

## Example

```yaml
# pnpm-workspace.yaml
strictDepBuilds: true          # unreviewed build script -> ERR_PNPM_IGNORED_BUILDS, non-zero exit
allowBuilds:
  esbuild: true                # trust esbuild's postinstall, any version
  core-js: false               # explicit deny: the script never runs, and install doesn't fail on it
  nx@21.6.4 || 21.6.5: true    # approve only reviewed versions; a new nx version with scripts fails CI
  'bar@git+https://github.com/org/bar.git#abc123': true  # git deps need the exact resolved key, a bare name won't match
```

```bash
pnpm approve-builds esbuild '!core-js'   # non-interactive approve/deny; writes allowBuilds for you
pnpx codemod run pnpm-v10-to-v11         # migrates the old onlyBuiltDependencies-style keys
```

## When to use it / why it matters

- **Defensive:** version-pinned entries turn "a dependency added an install script" into a failed PR check that someone has to review. The value comes from that review step.
- **Gotchas:** a bare-name approval only applies to the default registry. Named registries and git/tarball sources each need their own exact key, while a `false` deny also blocks the package from other sources. `dangerouslyAllowAllBuilds: true` approves every current and future transitive dependency, which turns the control off entirely. Don't use it to make CI green. `ignoreScripts` is the blunt alternative, but it also skips your own project's lifecycle scripts.
- **Defense in depth:** v11 also defaults `minimumReleaseAge` to 1440 minutes (a one-day cooldown, see the 2026-11-18 entry) and `blockExoticSubdeps` to `true`, which stops transitive dependencies from resolving to git or tarball URLs.
- **Pentest angle:** in a CI review, grep for `dangerouslyAllowAllBuilds`, `strictDepBuilds: false`, or npm/yarn pipelines running `install` without `--ignore-scripts`. Each one means any dependency in the tree can run code on the runner.

## Sources

- [pnpm docs: Build Settings](https://pnpm.io/settings/build)
- [pnpm 11.0 release notes](https://pnpm.io/blog/releases/11.0)
- [pnpm docs: `pnpm approve-builds`](https://pnpm.io/cli/approve-builds)
- [pnpm docs: Mitigating supply chain attacks](https://pnpm.io/supply-chain-security)
