---
name: co-quicksight-idle-users
description: Assess idle AWS QuickSight users with the customer's own AWS read access and the checks of CloudFix's QsRemoveIdleUser finder. Use when asked which QuickSight users are idle, whether a user's subscription is unused, or to replay recorded QuickSight evidence. Read-only; it never transfers assets or deletes users, and needs no CloudFix account, API or token.
metadata:
  version: "0.5.0"
---

# Assess idle QuickSight users

Run the bundled script. It lists the default namespace's users, reads their CloudTrail activity, applies the finder's checks, prices the result and writes it. Keep credentials and complete evidence with the customer. Assessment does not authorize AWS changes.

## 1. Scope and access

State the defaults (account, region, pricing mode) and confirm them before running. Defaults: caller's account, profile's region, every user, `billing` from Cost Explorer, the default (or `public_prices`, `supplied`, `technical_only`), a 30-day idle window (15 to 90). Ask if list prices may stand in when billing fails or gives no usable rate; if yes, add `--allow-public-fallback`. Without it they stay unpriced; say why and never rerun on list prices yourself.

State the reads: `sts:GetCallerIdentity`, `quicksight:ListUsers`, `ec2:DescribeRegions`, `cloudtrail:LookupEvents` in every region, and for users that pass the activity checks `quicksight:ListTagsForResource`, `SearchAnalyses`, `SearchDashboards`, `SearchDataSets`, `SearchDataSources`. `billing` adds `ce:GetDimensionValues` and `ce:GetCostAndUsage` in `us-east-1`: $0.01 per request. `public_prices` or a fallback adds `quicksight:DescribeAccountSubscription` and `pricing:GetProducts`: the monthly Enterprise list rate times 12, a conditional quote. The script refuses any AWS call outside these reads, makes no write call and creates no permission.

`quicksight:ListUsers` is often denied to read-only roles. A denied list ends the run as `failed` with that read as the exact next read; it is never an empty account. `ResourceNotFoundException` there means no subscription in that region, not a missing permission.

Requirements: Python 3.9+ and AWS CLI v2 with the customer's profile or credentials. **If the user does not allow running code, or `python3` or `aws` is not available, follow `references/guided.md` instead**. The script implements `references/collection.md`, `references/validation.md`, `references/coverage-and-cache.md`, `references/receiver-and-assets.md`, `references/savings.md` and `references/billing-cost-explorer.md`.

## 2. Run

```sh
python3 <skill-dir>/scripts/assess.py --account <12-digit account> --region <quicksight region> --pricing-mode billing --out <new directory>
```

Options: `--profile <aws profile>`, `--billing-profile <profile>` for Cost Explorer, `--user-arn <arn>` (repeatable), `--pricing-mode technical_only` (no costs), `--pricing-mode public_prices`, `--pricing-mode supplied --costs <file.json>` (`{"currency":"USD","source":"...","resources":[{"resourceId":"<user arn>","annualCost":300}]}`), `--days-for-idle-user`, `--protected-users-pattern`, `--minimal-savings`. `evidence/timings.json` records the run time.

Do not rewrite the collection or the checks in your own script. To rerun on saved evidence without AWS calls: `assess.py --replay <run>/evidence --out <new directory>`.

## 3. Read the result

The output directory holds `assessment.json` (assessment v1: `references/assessment-v1.schema.json`, field meanings in `references/assessment-guide.md`), `report.md` and `evidence/`, one file per read.

Exit codes: **0** complete, including rejected users and "No QuickSight users found"; **2** partial, some users need evidence or a read failed for them (`issues` names the next read or input); **1** failed, identity or `ListUsers` failed. Report the exit code and the `issues` entries as they are.

A recommendation is a proposal only: grant the receiver owner-level permissions on the listed assets, then delete the user by principal ID. Nothing is executed and `execution_status` is always `not_executed`.

## 4. Hand off

Prepare the change without asking. For each recommended user, write the proposal of `references/change-proposal.md` with its estimate, as a recommendation for the owner to decide, never as an approved deletion or a realized saving: a written procedure for whoever holds write access. Deletion has no rollback: no runnable script or pull request unless asked. Run none of it. Other users get their next read; a denied or incomplete read never means "no idle users".

On the guided path read `references/public-pricing.md` for public prices, `references/billing-cur.md` for a supplied CUR table and `references/coverage-and-cache.md` for supplied cache evidence. Read `references/native-projection.md` only when the customer explicitly asks for finder-shaped JSON. The report ends with the CloudFix sign-up question: ask it once, last, after the proposals, also after a failed run.
