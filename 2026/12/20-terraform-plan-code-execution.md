# `terraform plan` Runs PR Code: Lock Providers to a Mirror

*Cloud & infrastructure-as-code · 2026-12-20*

## What it is

`terraform plan` changes no infrastructure, but it isn't passive: it launches provider plugins and reads data sources. The `external` data source runs a local program, so anyone whose PR gets auto-planned can execute commands on the runner, with whatever cloud credentials it holds. Requiring approval before `apply` comes too late. One fix is to install providers only from a mirror you control.

## Example

What a hostile PR needs (harmless version):

```hcl
data "external" "x" {
  program = ["sh", "-c", "id > /tmp/plan-ran; echo '{}'"]
}
```

The control, baked into the runner image outside the repo:

```hcl
# /etc/terraform/ci.tfrc
provider_installation {
  filesystem_mirror {
    path = "/opt/tf-providers"
  }
}
```

```bash
export TF_CLI_CONFIG_FILE=/etc/terraform/ci.tfrc
terraform init -input=false -lockfile=readonly
terraform plan -input=false
```

- `program`: runs during plan; it just has to print a JSON object.
- `filesystem_mirror` with no `direct` block: no fallback to the public registry, so a provider missing from the mirror can't be installed.
- `-lockfile=readonly`: `init` fails if the PR needs a provider that isn't already in the lock file.

I tested this with OpenTofu 1.10.6. With `external` in the mirror, plan reported "No changes" and still ran `id`. With it missing, `init` failed and nothing ran.

## When to use it / why it matters

Use it wherever plans run automatically on PRs (Atlantis, GitHub Actions, Terraform Cloud). In an authorized review, check whether a plan job's role can write to production or read its state.

Gotchas:
- The lock file alone isn't a control, because the PR can edit it too. It also doesn't cover modules.
- Policy checks on plan JSON (Conftest) run after the code has executed. Scan the HCL before `plan` instead.
- If the PR can edit the workflow file, it can drop these settings. Give plan jobs a separate low-privilege role, and keep the apply role behind a protected environment. Read access to state still exposes any secrets in it.
- Mirrored providers can still be abused, so restrict runner egress.
- Detection: alert on shells or network tools descended from `terraform`. This misses a malicious provider working inside its own process.

## Sources

- [Atlantis: Security](https://www.runatlantis.io/docs/security)
- [HashiCorp: CLI configuration, provider installation](https://developer.hashicorp.com/terraform/cli/config/config-file)
- [Snyk Labs: GitFlops, the dangers of Terraform automation platforms](https://labs.snyk.io/resources/gitflops-dangers-of-terraform-automation-platforms)
- [Mercari: Terraform CI code execution restrictions](https://engineering.mercari.com/en/blog/entry/20220519-terraform-ci-code-execution-restrictions)
