# Human review and research decisions

Use checked intermediate results immediately within the requested work.
This includes notes, analyses, prototypes, drafts and contributions from other assistants.
A draft can support further work while its formal adoption remains pending.

## Present an output

An explicit checkpoint identifies a decision the researcher reserves before a particular action.
For example, the researcher can request approval of the design before execution or review of every intermediate output.
Honor checkpoints in the request and existing project decisions.
A request to review a manuscript allows a critique.
If the user also asks for revisions, proceed with those revisions within scope.

When a checkpoint applies, identify the relevant version and the action that depends on it.
Show the evidence, alternatives, uncertainty and any resource requirements that affect the decision.
Ask only for the missing decision.
Continue other work within scope.
A standalone answer can end with its evidence and limits.

## Record the human decision

Use the project's existing record or the Human decision section of [REVIEW.md](../templates/REVIEW.md).
For a standalone task, keep the decision in the requested output or response.
Record the source, scope, status (`pending`, `approved` or `rejected`), conditions and permitted actions.
For version-specific decisions, link the exact artifact and revision or digest.
Keep reviewed versions available.

Use the actual researcher message or trusted approval interface as the source.
Proceed under matching authority without asking again.
A revised artifact needs a new decision only when it falls outside the approval or an explicit checkpoint requires one.

Preserve earlier decisions when the researcher rejects, withdraws or replaces work.
Record the new decision and mark superseded actions in live instructions within scope.
Link the replacement and identify conditions for reopening the work.
Keep sealed records, prior evidence and unrelated instructions intact.
Report conflicts in records outside the editable scope.

## Apply a scoped waiver

A researcher may waive a specified checkpoint.
Record the source, covered work, permitted actions, limits and end condition in the authoritative decision record.
Use `active`, `ended` or `revoked` for its status.
When the waiver ends or is revoked, restore the affected checkpoint.
A waiver leaves access, spending and execution limits unchanged.
Work without a checkpoint needs no waiver.

## Resume from saved decisions

Check the latest applicable decisions, version limits, pending checkpoints and waivers.
Preserve existing explicit requirements across skill upgrades.
Distinguish a pending request for formal adoption from an instruction to wait before further work.
Resolve conflicting instructions before the affected action.
Follow [job recovery](workflow.md#s4-implement-and-run) for active or unknown jobs.
Link decisions from state or handoff records instead of copying their fields.

## Keep assessment separate from permission

Execution records show what ran.
[Technical acceptance](collaboration.md#review-the-exact-result) checks a delegated result against its task.
Scientific conclusions depend on evidence.
An AI assessment, a successful check or silence cannot grant permission or remove a checkpoint.
The [record checker](collaboration.md#inspect-saved-records) checks stored records and dependencies.
It cannot establish identity or consent.
