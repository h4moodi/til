# Cross-Service Confused Deputy: Pin Service Principals with `aws:SourceArn`

*Cloud & infrastructure-as-code · 2026-12-27*

## What it is

When a resource policy or role trust policy grants access to a service principal such as `cloudtrail.amazonaws.com`, the grant applies to that service acting for *any* AWS account, not only yours. Someone in another account can point their own trail, topic or job at your bucket or role ARN, and the service (the "deputy") will use your grant for them. The global condition keys `aws:SourceArn` and `aws:SourceAccount` carry the resource and account the service is acting for, so you can limit the grant to your own.

## Example

Bucket policy for CloudTrail log delivery, limited to one trail:

```json
{
  "Sid": "CloudTrailWrite",
  "Effect": "Allow",
  "Principal": { "Service": "cloudtrail.amazonaws.com" },
  "Action": "s3:PutObject",
  "Resource": "arn:aws:s3:::acme-trail-logs/AWSLogs/111122223333/*",
  "Condition": {
    "StringEquals": {
      "s3:x-amz-acl": "bucket-owner-full-control",
      "aws:SourceAccount": "111122223333"
    },
    "ArnLike": {
      "aws:SourceArn": "arn:aws:cloudtrail:*:111122223333:trail/org-trail"
    }
  }
}
```

- `Principal.Service`: the deputy. Without conditions, any account's CloudTrail can write here.
- `aws:SourceAccount`: only requests made on behalf of your account.
- `aws:SourceArn` with `ArnLike`: narrows it to one trail. `ArnLike` permits wildcards, and the ARN does not need to exist yet.

Role trust policies for service principals (`lambda.amazonaws.com`, `scheduler.amazonaws.com` and so on) take the same `Condition` block.

## When to use it / why it matters

- **Defensive:** add these keys to every service-principal grant in your Terraform or CloudFormation modules. Prowler's `iam_role_cross_service_confused_deputy_prevention` check flags trust policies that lack them.
- **Org-wide:** a resource control policy can deny service-principal requests whose `aws:SourceAccount` falls outside your org. Wrap the deny in `"Null": {"aws:SourceAccount": "false"}` so it skips integrations that never send the key.
- **Gotcha:** not every service sends both keys, and some send them only on certain call paths. If a service doesn't send a key, a condition that requires it denies the request and the integration fails without a clear error. Check the service's "cross-service confused deputy prevention" page first.
- **Gotcha:** if you set both keys, the account in `aws:SourceArn` must match `aws:SourceAccount`.
- **Pentest angle:** list trust and bucket policies that grant `Service` principals with no `Source*` condition. Each one is a cross-account access path you should report.

## Sources

- [AWS IAM User Guide: The confused deputy problem](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html)
- [AWS global condition keys: `aws:SourceArn` / `aws:SourceAccount`](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-sourcearn)
- [Prowler check: IAM service role prevents cross-service confused deputy](https://hub.prowler.com/check/iam_role_cross_service_confused_deputy_prevention)
