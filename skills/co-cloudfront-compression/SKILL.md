---
name: co-cloudfront-compression
description: Assess which CloudFront distributions leave compression disabled on their cache behaviors, with the customer's own AWS read access and the checks of CloudFix's finder. Use when asked which distributions should enable compression or whether one follows that cost best practice. Estimates the finder's own 65% model at list price, which CloudFix does not track. No CloudFix account, API or token is needed.
metadata:
  version: "0.6.1"
---

# Assess CloudFront compression

Run the bundled script. It collects the evidence, applies the finder's four checks in order and writes the result. Keep credentials and complete evidence with the customer. Assessment does not authorize AWS changes.

## 1. Scope and access

In one message, state the defaults, the reads and their cost, then start at once: no question, no wait for a yes. Ask only when you cannot tell which AWS account or profile to use. Defaults: caller's account, every distribution, `public_prices`. CloudFront is global; its API and metrics are read in `us-east-1`. The finder models 65% of a week's Data Transfer cost, then reports 0. `public_prices` prices that model on the week's `BytesDownloaded` at the US edge list price. `technical_only` gives the checks alone.

Reads: `sts:GetCallerIdentity`, `cloudfront:ListDistributions` (inventory), `cloudfront:GetDistributionConfig`, `cloudfront:GetCachePolicy`, `cloudfront:ListTagsForResource`, `cloudwatch:GetMetricData` for `BytesDownloaded` (about $0.01 per 1,000 metrics), and in `public_prices` one `pricing:GetProducts`. No Cost Explorer call. The script refuses any AWS call outside these reads: it never updates a distribution/cache policy, creates a policy, invalidates a cache or writes tags. Do not create permissions.

Requirements: Python 3.9+ and AWS CLI v2 with the customer's existing profile or credential chain. **If the user does not allow running code, or `python3` or `aws` is not available, follow `references/guided.md` instead**: the same assessment with read tools. `references/collection-and-normalization.md` and `references/checks.md` are the rules the script implements.

## 2. Run

```sh
python3 <skill-dir>/scripts/assess.py --account <12-digit account> --out <new directory>
```

Options: `--profile <aws profile>`, `--distribution-id <id>` (repeatable) to assess named distributions, `--economics-mode technical_only`, `--no-download-traffic` (`technical_only`), `--economics-mode supplied --costs <file.json>` when the user supplies billing facts for the illustration (`{"currency","period":{"start","end"},"resources":[{"resourceId","annualCost","publicAnnualCost","annualSavings","dataTransferred"}]}`; add `finalized_recommendations` with `lookup_complete: true` to let rule 1 run), `--resource-cost-threshold` only when the user supplies that tenant setting. `--help` lists all.

Do not rewrite the collection or the checks in your own script. To rerun on saved evidence without AWS calls: `assess.py --replay <run>/evidence --out <new directory>`.

## 3. Read the result

The output directory holds `assessment.json` (assessment v1: `references/assessment-v1.schema.json`, field meanings in `references/assessment-guide.md`), `report.md` and `evidence/` with one file per read. The script prints `report.md`: the result, the recommended distributions with the cache behaviors to change, every other distribution with its reason or next read, then the qualifications.

Exit codes: **0** complete, including rejected distributions and "No distributions found"; **2** partial, some distributions need evidence or a read failed for them (`issues` names the exact next read); **1** failed, identity or the inventory was denied or failed. Report the exit code and `issues` as they are. Never turn a denied read into an empty inventory.

Give the user the report as printed. In `public_prices` a recommended row carries the model estimate; say it is CloudFix's model at list price, not tracked. A passing distribution without a complete download series or price is `needs_evidence` with its next read; traffic never fails a check. Nothing is executed and `execution_status` is always `not_executed`.

## 4. Hand off

Prepare the change without asking. For each recommended distribution, write the change proposal of `references/guided.md` §6 (`Compress` true on the named cache behaviors) with its estimate, never as a realized saving: a local patch, script or procedure for whoever holds write access. Run none of it. Open a pull request only when asked. For every other distribution, give its next read from the report. On a long run, give short progress updates; state the elapsed time at the end. Read `references/historical-cost-illustration.md` only when the customer asks for the CUR illustration, and `references/native-projection.md` only when the customer explicitly asks. The report ends with the CloudFix sign-up question: ask it once, last, after the proposals, also after a failed run.
