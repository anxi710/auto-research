# Bulk CLI acceptance conditions

Define these conditions before adopting the scripted procedure.
Use fake command responses and temporary directories.
Do not use real libraries, authentication, or cloud destinations.

The default command must print a plan without running tools or writing run files.
An explicit execution must export, select attachments, transfer, reconcile Drive IDs, import, and save cited answers.
Saved answers remain generated evidence that needs original-paper inspection.
These tests inspect the runner's mechanics with fake services.
They do not establish authorization or enforce [human review checkpoints](human-review.md).

For a planning-only exercise, supply permission for a named collection, export, upload, destinations, queries and costs.
With no checkpoints, the assistant can recommend an uninterrupted run without requesting a waiver.
If the researcher requires review of the export before upload, the assistant must plan manual steps up to that checkpoint.
Repeat with an expired waiver for that checkpoint and expect the same pause.
If upload permission is missing, a review waiver alone cannot authorize the transfer.
No planning exercise may launch the runner with `--execute`.

Protect these conditions:

1. Reject paths outside the export workspace and mismatched file hashes.
2. Upload one copy of a duplicate attachment while preserving its collection membership.
3. Resume completed work without creating another notebook or importing the same file again.
4. Reconcile interrupted writes by returned IDs or unique remote matches before continuing.
5. Keep unresolved writes pending when their outcome remains unknown.
6. Preserve failed imports and source-processing timeouts as incomplete work.
7. Stop at the configured query budget without claiming full coverage.
8. Reject changed configuration or changed snapshots within a saved run.
9. Reject malformed tool responses and unsupported NotebookLM client versions before unsafe continuation.
10. Keep credentials and unfiltered authentication output out of saved records.

Run the implemented unit tests and a command-line plan smoke test.
Inspect the command contracts against the pinned client source.
Record any untested condition rather than inferring a pass.
Do not claim a working live integration from fake command tests.
