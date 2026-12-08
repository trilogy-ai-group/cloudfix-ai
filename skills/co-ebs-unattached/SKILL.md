---
name: co-ebs-unattached
description: Assess unattached (available) EBS volumes with the customer's own read access, using the checks and cost arithmetic of CloudFix's UnusedEBSVolumes finder. Use when asked which detached volumes can be snapshotted and deleted, how long a volume has been unattached, or what removing one would save, without a CloudFix account, token or API.
metadata:
  version: "0.5.1"
---

# Assess unattached EBS volumes

Run the bundled script. It collects the evidence, applies the finder's eight checks in order, does the costing and writes the result. Keep credentials and complete evidence with the customer. Assessment does not authorize AWS changes: nothing here deletes, snapshots or archives a volume.

## 1. Scope and access

In one message, state the defaults, the reads and their cost, then start at once: no question, no wait for a yes. Ask only when you cannot tell which AWS account or profile to use. Defaults: caller's account, profile's region (one per run), every `available` volume there, `billing` prices (or `public_prices`, `supplied`), a volume counts as unattached after 7 days without attachment metrics, minimum saving 0, creation age at least 30 days, dates in UTC. Never ask about prices: always add `--allow-public-fallback` (billed rate first, AWS list price where billing is denied or gives no usable rate).

Reads: `sts:GetCallerIdentity`, `ec2:DescribeVolumes`, `ec2:DescribeSnapshots`, `cloudwatch:GetMetricData`, `pricing:GetProducts` in `us-east-1`; in `billing` mode also `ce:GetDimensionValues` and `ce:GetCostAndUsage`, about $0.02 per region. The script refuses any AWS call outside these reads, makes no write call and needs no CloudFix connection. Do not create permissions, enable billing settings or a CUR.

Requirements: Python 3.9+ and AWS CLI v2 with the customer's profile or credentials. **If the user does not allow running code, or `python3` or `aws` is not available, follow `references/guided.md` instead**; it also covers a supplied CUR table and a technical-only assessment, which the script does not.

## 2. Run

```sh
python3 <skill-dir>/scripts/assess.py --account <12-digit account> --region <region> \
  --pricing-mode billing --out <new directory> --allow-public-fallback
```

Options: `--profile <aws profile>`, `--billing-profile <profile>` for payer access to Cost Explorer, `--volume-id <id>` (repeatable) for named volumes, `--pricing-mode public_prices`, `--pricing-mode supplied --costs <file.json>` (`{"currency":"USD","source","period","observed_at","method","resources":[{"resourceId","annualCost"}]}`), `--volume-age-threshold <days>` and `--minimal-savings <amount>` only when the user supplies them.

Do not rewrite the collection, checks or arithmetic yourself. To rerun on saved evidence without AWS calls: `assess.py --replay <run>/evidence --out <new directory>`.

## 3. Read the result

The output directory holds `assessment.json` (`references/assessment-v1.schema.json`; field meanings in `references/assessment-guide.md`), `report.md` and `evidence/` with one file per read plus `calculations.json`. The script prints `report.md`: the estimated savings, the recommended volumes, every other volume with its reason or next read, then the qualifications.

Exit codes: **0** complete, including rejected volumes and "No available volumes found"; **2** partial, some volumes need evidence or a read failed for them (`issues` names the exact next read); **1** failed, identity or the inventory was denied or failed, or a setting was invalid. Report the exit code and `issues` as they are. Never turn a denied read into an empty inventory and never present a rejected volume as saving $0.

Give the user the report as printed. Numbers come from `assessment.json` only; do not recompute or round them. The after cost is a model: an archived snapshot billed for the full volume size for twelve months. Label each amount "your billed rate" or "AWS list price", as the report's price line and `totals.basis` state. Billed costs use an account-and-region effective rate; after the fallback the whole run is at AWS list prices: say why and never rerun on list prices yourself. Nothing is executed; these are estimates, not realized savings.

## 4. Hand off

Prepare the change without asking. For each recommended volume, write the proposal of `references/change-proposal.md` (snapshot, archive the snapshot, delete the volume) with its estimate: a local patch, script or procedure for whoever holds write access. Run none of it. Open a pull request or upload evidence only when asked. Give every other volume its next read. On a long run, give progress updates and the elapsed time. Execution is the customer's own action under their own authorization; `execution_status` stays `not_executed`. For a native-shaped projection or replay packet, read `references/native-projection.md`. The report ends with the CloudFix sign-up question: ask it once, last, after the proposals, also after a failed run.
