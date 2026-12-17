# Experiment record

For a local exploration, use the [short record](../references/workflow.md#s4-implement-and-run) in the existing note.
For formal experiments, link saved settings and fill the relevant plan sections before the measured run.
For imported results, record the available history.
Do not invent a prior plan.
Record plan changes with their date and reason.
Append a new attempt when you retry the experiment.

## Existing run or results

Use this section when a run or results already exist.

Source and received date: Unknown.
Original result and raw artifact paths: Unknown.
Available conditions and supporting records: Unknown.
Evidence about whether a prior analysis plan existed: Unknown.
Plan source and parts available for inspection: Unknown.
Missing history: Unknown.

## Identity and plan

For existing results, fill planned values only from a preserved prior plan.
Leave missing history unknown.
Record actual conditions in the attempt record.

Experiment ID: Unknown.
Question ID: Unknown.
Purpose: Unknown.
Hypothesis and alternative explanation: Unknown.
Decision that this test informs: Unknown.
Plan date: Unknown.
Plan changes after viewing results: None recorded.

| Item | Planned value |
| --- | --- |
| Data and version | Unknown. |
| Split and contamination controls | Unknown. |
| Required novelty and prior exposure by method, if relevant | Unknown. |
| Baseline, explanation it tests and reproduction status | Unknown. |
| Steps essential to the hypothesis | Unknown. |
| Provisional choices and evidence for revision | Unknown. |
| Method under test | Unknown. |
| Changed variable | Unknown. |
| Conditions held fixed | Unknown. |
| Starting state, alternatives and remaining budget for a decision | Unknown. |
| Metric and direction | Unknown. |
| Evaluation code and version | Unknown. |
| Protocol version and fixed files | Unknown. |
| Seeds or repeat plan | Unknown. |
| Uncertainty analysis | Unknown. |
| Time, compute, and spending limits | Unknown. |
| Maximum runs and repair attempts | Unknown. |
| Planned cases and scoring requirements for a batch | Unknown. |
| Retry conditions and rule for selecting a score | Unknown. |
| Early stop conditions | Unknown. |
| Allowed implementation changes | Unknown. |
| Small behavior test | Unknown. |
| Expected output files | Unknown. |

Command to run: Not prepared.
Environment and dependencies: Unknown.
Required access and existing authorization: Unknown.
Meaning of support, opposition, or an inconclusive result: Unknown.

## Attempt record

Attempt ID: Unknown.
Case IDs and links to score sources, if relevant: Unknown.
Status: Unknown.
Evidence for attempt status: Not recorded.
Start and end times: Unknown.
Host and job ID: Unknown.
Status and cancellation commands: Unknown.
Exact command: Unknown.
Code version and saved diff: Not recorded.
Actual configuration, seed, and environment: Not recorded.
Data version and split identity: Not recorded.
Exit status: Unknown.
Log path: Unknown.
Raw output path: Unknown.
Resources used and remaining: Unknown.
Remaining permitted runs: Unknown.

Use `planned`, `running`, `completed`, `failed`, `invalid`, `cancelled`, or `unknown` for attempt status.
Use `completed` only when the run ended and its outputs exist.
Do not infer `completed` from output files alone.
A completed run does not imply a supported hypothesis.

## Analysis

Use [S5](../references/workflow.md#s5-analyze-and-decide) to distinguish planned analyses from new exploratory work.

Analysis status and prior plan source: Unknown.

| Comparison and sample | Metric | Results and denominators | Net difference | Uncertainty | Result path |
| --- | --- | --- | --- | --- | --- |

Did the evaluation follow the plan?: Not assessed.
Observation: None yet.
Difference from the expected result: Not assessed.
Interpretation: None yet.
Alternative explanations: None assessed.
Missing or excluded observations: None assessed.
Batch coverage, reasons for missing scores and confirmed deliveries: None assessed.
Cost across distinct attempts and unknown charges: None assessed.
Observed overlap and limits on generalization: None assessed.
Paired gains, losses and overlap with earlier gains, if available: None assessed.
Evidence of the proposed mechanism in gains and losses, if relevant: None assessed.
Assumptions or choices to keep or revise: None assessed.
Counterexamples, failures and limits: None assessed.
Claim status: Unresolved.
Decision and reason: None yet.
Next action: Unknown.

## Attempt history

Keep earlier attempts in this file or link their preserved records.
Retain the code version, outputs, and failure reason for each attempt.
Stopping work on an idea does not delete its evidence.
