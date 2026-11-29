# Pinning AWS OIDC Trust to GitHub's Immutable Subject Claims

*Cloud & infrastructure-as-code · 2026-11-29*

## What it is

An IAM role that trusts GitHub Actions via OIDC usually matches the token's `sub` claim, e.g. `repo:acme/deploy:ref:refs/heads/main`. That claim was built only from names, so if `acme` or `deploy` was deleted and re-registered by someone else, their workflows minted the same `sub` and assumed your role. Since July 15, 2026, github.com puts the numeric owner and repo IDs in the default claim for new repos, renames and transfers (`repo:acme@123456/deploy@789012:...`), and existing repos can opt in. A name can be reused; those IDs can't.

## Example

```hcl
data "aws_iam_policy_document" "gha_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"   # exact match, no wildcards
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:acme@123456/deploy@789012:environment:production"]
    }
  }
}
```

- `aud` = `sts.amazonaws.com`: the audience `configure-aws-credentials` requests by default.
- `@123456` / `@789012`: the org and repo IDs. If the account behind that org name is deleted and someone re-registers it, they get new IDs, so they can't match this.
- `environment:production`: only jobs that use that GitHub environment can assume the role, so you can put reviewers and branch rules in front of it.
- `StringEquals` instead of `StringLike`: no `*` that a fork, branch or sibling repo can fall into.

## When to use it / why it matters

Defensive: this is the fix for "repo-jacking" against your cloud trust, and for the common mistake of trust policies that check only `aud` or use `repo:acme/*`. Gotchas: a wildcard like `repo:acme/*` silently stops matching new repos (their claim starts `repo:acme@<id>/`), so deploys fail with `Not authorized to perform sts:AssumeRoleWithWebIdentity`. Look for failed `AssumeRoleWithWebIdentity` events in CloudTrail to find which roles break. During a migration, list both the classic and immutable `sub` values. GHES isn't affected. Offensive angle, for authorized reviews only: list every role that trusts `token.actions.githubusercontent.com` and flag any whose `sub` is missing, wildcarded, or names an org or repo that no longer exists.

## Sources

- [Immutable subject claims for GitHub Actions OIDC tokens (GitHub Changelog)](https://github.blog/changelog/2026-04-23-immutable-subject-claims-for-github-actions-oidc-tokens/)
- [Configuring OpenID Connect in Amazon Web Services (GitHub Docs)](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [GitHub OIDC Changes That Can Break AWS Deployments (AWS Builder Center)](https://builder.aws.com/content/3Gkby3FG8juxMqEXkwPzk5hsPz3/github-oidc-changes-that-can-break-aws-deployments/)
- [No keys attached: Exploring GitHub-to-AWS keyless authentication flaws (Datadog Security Labs)](https://securitylabs.datadoghq.com/articles/exploring-github-to-aws-keyless-authentication-flaws/)
