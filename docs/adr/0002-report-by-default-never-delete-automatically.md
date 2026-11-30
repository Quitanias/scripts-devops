# 0002. Report by default, never delete automatically

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

Two scripts address cost: `artifact_clean.py` finds ECR images beyond a retention count and `garbage_collector.py` finds EBS volumes in `available` state. Both build a candidate list and print it. In both, the destructive call is present but commented out: `ecr.batch_delete_image(...)` at line 29 of `artifact_clean.py` and `ec2.delete_volume(...)` at line 33 of `garbage_collector.py`.

The selection logic is not strong enough to justify unattended deletion. `artifact_clean.py` sorts by `imagePushedAt`, keeps the newest `keep_count` images regardless of what they are, and protects only images whose tags include `latest`; untagged images have no `imageTags` key at all. `garbage_collector.py` treats every `available` volume as orphaned without checking tags, snapshots, or age.

## Decision

The committed behaviour of both scripts is to report. Deletion requires a human to read the output and explicitly enable the destructive call. No script deletes on a schedule.

## Consequences

### Positive

- Running either script cannot destroy data; the failure mode is a long report, not an empty registry or a detached volume.
- The output is a reviewable list: image digests in one script, and volume ID, size, type, and creation time in the other.
- The safety gate sits in version control: enabling deletion is a visible diff in review, not a flag passed at runtime.

### Negative

- Storage costs are not reclaimed automatically; the scripts identify savings but do not realise them.
- The commented calls are untested and will drift from the boto3 API; the first real deletion will be the first execution of that line.
- There is no `--apply` flag, no confirmation prompt, and no record of who approved a deletion.
- The README claims production-critical tags are preserved, but the code protects only `latest`.
- The selection windows are arbitrary defaults (`keep_count=5`, all `available` volumes), not policy derived from a backup or rollback requirement.

### Neutral

- A human running the script is the approval mechanism; the repository enforces nothing beyond that.

## Alternatives considered

- **An `--apply` flag with a typed confirmation.** Keeps the default safe while making automation possible, but the confirmation can be scripted away and the flag must be threaded through every script.
- **ECR lifecycle policies.** Native, scheduled, and tag-aware, and a better fit for image retention than a Python loop; they do not cover EBS volumes.
- **Two-step approval with a change ticket or a second reviewer.** Stronger for production, but heavier than a lab repository needs.

## References

- `artifact_clean.py`
- `garbage_collector.py`
- `README.md`
