# Org-Wide Identity Perimeter with Resource Control Policies (RCPs)

*Cloud & infrastructure-as-code · 2026-12-13*

## What it is

RCPs are an AWS Organizations policy type that caps what can be done *to* resources in member accounts, the mirror image of SCPs, which cap what your own principals can do. They never grant access; they set a ceiling that is evaluated even when a bucket policy or KMS key policy says `"Principal": "*"`. That makes them the central guardrail for the "only trusted identities can touch our data" part of a data perimeter, without auditing every resource policy.

## Example

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "EnforceOrgIdentities",
    "Effect": "Deny",
    "Principal": "*",
    "Action": ["s3:*", "sqs:*", "kms:*", "secretsmanager:*", "sts:AssumeRole"],
    "Resource": "*",
    "Condition": {
      "StringNotEqualsIfExists": { "aws:PrincipalOrgID": "o-abc123xyz" },
      "BoolIfExists": { "aws:PrincipalIsAWSService": "false" }
    }
  }]
}
```

```bash
aws organizations create-policy --type RESOURCE_CONTROL_POLICY \
  --name enforce-org-identities --content file://rcp.json --description "identity perimeter"
aws organizations attach-policy --policy-id p-xxxx --target-id ou-xxxx-workloads
```

- `StringNotEqualsIfExists` on `aws:PrincipalOrgID`: deny any caller outside your org (anonymous requests have no key, so they're denied too).
- `BoolIfExists` on `aws:PrincipalIsAWSService`: carve out AWS service principals (CloudTrail writing to S3, etc.), otherwise you break service integrations.
- Both conditions must match for the Deny to fire.

## When to use it / why it matters

Defensively, this kills a whole class of findings: a dev's `"Principal": "*"` bucket policy or a cross-account role trust to a vendor's account simply stops working. For a pentester, it's why a leaked public bucket ARN in an RCP'd org returns `AccessDenied` despite a permissive policy; check `organizations list-policies --filter RESOURCE_CONTROL_POLICY` during cloud reviews.

Gotchas:
- RCPs don't apply to the management account, service-linked roles, or AWS managed KMS keys.
- Legit third parties (SaaS backup, log shippers) need explicit exceptions, e.g. a second `StringNotEqualsIfExists` on `aws:PrincipalAccount` listing their account IDs. Roll out to a sandbox OU first and watch CloudTrail for new denies.
- Support is per service and per action; check the supported-services list before relying on it.

## Sources

- [AWS Organizations: Resource control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)
- [AWS News Blog: Introducing resource control policies](https://aws.amazon.com/blogs/aws/introducing-resource-control-policies-rcps-a-new-authorization-policy)
- [AWS Security Blog: Data perimeter, allow only trusted identities](https://aws.amazon.com/blogs/security/establishing-a-data-perimeter-on-aws-allow-only-trusted-identities-to-access-company-data)
- [aws-samples/resource-control-policy-examples](https://github.com/aws-samples/resource-control-policy-examples)
