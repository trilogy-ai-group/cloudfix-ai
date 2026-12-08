# Preparing a change proposal

Read this for a recommended volume that the fixer refuses, or when the person wants the change made another way: prepare its proposal without asking, a local patch or an AWS procedure. Push a branch, open a draft pull request or upload evidence only when the user asks for it. The proposal never authorizes or performs an AWS change; the assessment files stay unchanged.

The skill's fixer, `scripts/fix.py`, makes the change after the person approves the plan it shows (`SKILL.md` §4, `references/fix-guide.md`): it snapshots, waits, changes the volume, verifies and tags it, and deletes the snapshot only when `cleanup` runs, after a separate approval or once the retention date set at approval has passed. It refuses a volume that infrastructure code manages, that carries `cloudfix:dontFixIt` or that no longer matches the finding; for such a volume, use the workflow below. Do not infer authorization to run `ModifyVolume`, snapshots or cleanup from a successful assessment.

## Prepare the appropriate change

Read the complete saved skill assessment, raw evidence and calculation records. Identify the workload owner and what manages the selected volume using tags, stack/launch configuration, provisioning code and owner-supplied facts. Missing tags or an unsuccessful repository search do not prove direct management.

| Management established by evidence | Change path |
| --- | --- |
| Code manages the existing volume | Prepare a scoped patch or draft PR; establish whether applying it modifies or replaces the volume. |
| Code controls only future launches | Explain that effect; prepare a separate direct-change procedure for the existing disk when requested. |
| Direct management is confirmed | Prepare a resource-specific AWS change procedure. A PR is not required. |
| Management or ownership is unknown | Prepare a conditional procedure and name the unresolved facts or authorization. Do not invent a repository or label the volume unmanaged. |

A recommended volume counts as the request. When code controls only future launches, always prepare the direct-change procedure for the existing disk as well: that disk triggered the finding.

Use the exact returned GP3 IOPS and throughput. Above 170 GiB the returned throughput keeps the 250 MiB/s that gp2 reaches. At 170 GiB or less, gp2 reaches up to 128 MiB/s with burst credits and the returned throughput can be lower (125 to 127 MiB/s): say there that the volume's peak throughput can drop. Preserve size, encryption/KMS, attachment, deletion policy and unrelated environments. Keep any separately requested alternative distinct from the assessed recommendation and its estimate.

**For a repository change:** resolve the repository, branch and environment from evidence; inspect its instructions, local changes and existing PRs. Trace how configuration reaches the workload and check equivalent writers and consumers. Validate with appropriate tests or an offline plan. Inspect commands, hooks and CI first: some builds publish images or deploy infrastructure. A provisioning-default change does not convert existing disks. Keep the patch local unless the user asked for a pull request. When asked, reuse a relevant draft when appropriate and verify the published URL, base/head, diff and draft status; if publication is blocked, return the local patch and blocker.

**For a direct change:** prepare the following using [AWS modification requirements](https://docs.aws.amazon.com/ebs/latest/userguide/modify-volume-requirements.html), [volume modification guidance](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-modify-volume.html), and [monitoring guidance](https://docs.aws.amazon.com/ebs/latest/userguide/monitoring-volume-modifications.html):

- Record the account, region, volume, attached instance and device; current and proposed settings; estimate and price basis.
- Check current resource and modification state, ownership, infrastructure management, instance support, workload performance requirements and recovery readiness. Identify an appropriate recoverable backup or an owner-approved recovery plan; do not infer readiness from the finder approval. Check applicable AWS modification limits and prerequisites.
- Compare the proposed target with the workload's requirements and [documented GP2 performance](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html). For example, GP2 volumes up to 170 GiB have a documented maximum of 128 MiB/s, while the finder may propose 125 MiB/s. Disclose and resolve performance acceptance without silently changing settings. A stopped instance does not prove a volume is unused.
- Provide the exact command with the selected profile/credential chain, region, volume and returned settings: `aws ec2 modify-volume --region <region> --volume-id <volume-id> --volume-type gp3 --iops <returned-iops> --throughput <returned-throughput>`. Add `--profile <profile>` if applicable; omit `--size` when retaining capacity. Outside `scripts/fix.py`, which runs only after the person approves its plan, this skill performs no change; the customer performs any other authorized change with their own AWS tools.
- State the authorization the change needs and its unmet conditions. Assessment, procedure or PR preparation does not authorize AWS writes, deployment or merging. Only `scripts/fix.py apply` and `scripts/fix.py cleanup` execute a change: `apply` only for the plan the person approved in the chat, and `cleanup`, which deletes that plan's recovery snapshot, only after the person approves the cleanup or once the retention date they set at approval has passed. For any other change, the customer's executor acts on their authorization.
- Provide monitoring, workload verification and recovery steps. A submitted modification cannot be cancelled. A later modification or recovery action has its own prerequisites and authorization; do not promise immediate rollback.

Include these steps for whoever executes the change. Before executing, reread the resource and modification state. If it already matches the target, verify without another write. If a matching modification is active, monitor it. After a timeout or ambiguous submission, inspect state and modification history before retrying. Report conflicting changes or unmet prerequisites explicitly.

## Return the proposal or verified result with evidence

Return the local patch (or the draft PR, when one was asked for), the direct AWS procedure, or both. Include management evidence, exact settings, existing-versus-future effect, estimated savings and price basis, actual validation results, and every unresolved execution/recovery condition. When the user asks for evidence to be shared, provide it through an authorized private location and verify reviewer access. Local file links alone are not GitHub attachments. Never publish account-wide evidence publicly.

Keep the assessment files unchanged. If the customer reports an execution, record it separately with its request, response, resource identity, actual settings, verification and outstanding conditions. A prepared procedure or PR is a proposal: execution remains `not_executed`. Distinguish submission attempted with outcome unknown, submitted, in progress, failed and completed; `optimizing` does not mean completed. After execution, verify actual volume settings and relevant workload checks. Savings remain estimates until billing evidence demonstrates realized savings.
