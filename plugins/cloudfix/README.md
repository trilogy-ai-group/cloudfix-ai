# CloudFix plugin

AWS cost optimization skills for your agent. **Preview.**

`cloudfix` is a plugin served from the `cloudfix-ai` marketplace in this repository. It carries five skills.

## What it does

| Skill | Assessment | Preview qualification |
| --- | --- | --- |
| `co-rds-idle-clusters` | Find idle RDS DB instances and clusters that can be deleted | Costs come from your billing report; without a readable report the resource is not assessed. |
| `co-rds-log-exports` | Find RDS CloudWatch log exports that can be turned off | Costs come from your billing report; without a readable report the resource is not assessed. |
| `co-gp3-to-st1` | Find gp3 volumes that fit a throughput-optimized or cold HDD type | One volume with 30 days of metrics fills one call; many volumes need many calls. |
| `co-eks-eol-versions` | Find EKS clusters that pay or will pay for extended support | The saving is a list-price premium, not a billed amount. |
| `co-aurora-standard` | Find Aurora clusters that cost less on Standard storage | Costs come from your billing report; without a readable report the resource is not assessed. |

Keep the preview qualification visible with every result. All five are Agent API skills: instruction files with a `references/request.md` and no code. Your agent collects evidence with your own read-only AWS access, then sends it to the CloudFix Agent API (`https://app.cloudfix.com/api/v3/agent/`, anonymous, no token) to get the verdict and the savings.

- **No CloudFix account, token or connection is needed.**
- **Assessment is read-only.** Each skill states the AWS read actions it needs before collection. Cost Explorer or billing-report requests, where a skill uses them, incur AWS charges.
- **AWS resource data is sent to CloudFix's API** for these five skills (IDs, ARNs, settings, metric series, cost figures and the account ID; the Aurora skill also sends the account's Aurora global-database and member-cluster list). Tag values are never sent. The agent asks for a yes before the first call, unless your request already agrees. CloudFix keeps no request body; its access log keeps the metadata of each call.

## Install

In Claude Code:

```text
/plugin marketplace add trilogy-ai-group/cloudfix-ai
/plugin install cloudfix@cloudfix-ai
```

Then ask your agent, replacing the skill, account and region:

> Use the co-rds-idle-clusters skill to assess AWS account ACCOUNT_ID, region REGION, using my existing AWS access. Do not apply changes.

You need AWS credentials from your normal local setup. Never paste credentials into a conversation.

## Same skills, two places

Each skill folder here is an exact copy of the matching folder under [`skills/`](../../skills), which agents can also fetch directly without installing anything. `LICENSE` is an exact copy of the repository's. The plugin carries no code: the code-backed local skills (`co-cloudfront-compression`, `co-ebs-unattached`, `co-gp2-to-gp3`, `co-quicksight-idle-users`, `co-s3-intelligent-tiering`) stay in `skills/` only, until there's a separate call on shipping code in the public plugin. A check on every pull request fails if any copy differs, if an Agent API skill exists in one place and not the other, or if the plugin contains any file other than Markdown and JSON. Edit the original, then copy the whole folder here.

## Licence

See [LICENSE](LICENSE).
