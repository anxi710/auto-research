---
name: research-workflow
description: Start or resume research from project records or supplied material. Investigate questions, compare evidence, design and run tests, analyze results, and draft or review research. Evaluate requested workflow changes.
metadata:
  version: "0.1.23"
---

# Research workflow

## Start or resume

Work toward the requested outcome within the user's scope and budget.
Recover relevant decisions, evidence and active jobs from project records.
Use [preferences](references/preferences.md) when the user names a preferences file or the workspace contains `RESEARCH.local.md`.
Respect read-only and design-only requests.

Choose research questions, methods and priorities within the overall goal.
When evidence challenges the current approach, you can pause it, reframe the question and test alternatives.
Use intermediate and delegated results after comparing them with their sources.
Proceed under existing authority. At an [explicit checkpoint](references/human-review.md), pause the affected action and continue independent work.
The researcher decides which projects to start, which proposals to adopt and when to change the overall goal, frozen protocols or spending.

Prepare notes, code, isolated dependencies and prototypes as needed.
Run inexpensive, reversible local trials within scope. These can include small inference runs with existing local models covered by the project budget and permissions.
Training, additional models, paid services, costly runs, large downloads and external actions such as uploads or publication need authorization.
Open-ended experiments need an explicit request and budget.

## Select a stage

Start with the available material. Use only the [sections](references/workflow.md#enter-a-module) that help answer the question.

| Need | Stage |
| --- | --- |
| Goal or limits | [S0 Scope](references/workflow.md#s0-define-the-scope) |
| Sources or synthesis | [S1 Study](references/workflow.md#s1-find-and-understand-the-literature) |
| Explanation or hypothesis | [S2 Question](references/workflow.md#s2-choose-a-question-and-hypothesis) |
| Test or comparison | [S3 Design](references/workflow.md#s3-design-the-test) |
| Implementation, execution or recovery | [S4 Run](references/workflow.md#s4-implement-and-run) |
| Interpretation of results or claims about prior analysis plans | [S5 Analyze](references/workflow.md#s5-analyze-and-decide) |
| Draft or edit | [S6 Write](references/workflow.md#s6-write-the-paper-or-report) |
| Critique or response | [S7 Review](references/workflow.md#s7-review-discuss-and-respond) |

Use [collaboration](references/collaboration.md) for parallel work or independent review, [bulk literature](references/bulk-literature.md) for NotebookLM and [evolution](references/evolution.md) for workflow changes.

## Work with evidence

Look for counterexamples and tests that distinguish competing explanations.
Separate observations, source claims, hypotheses and conclusions.
Cite the inspected evidence and its limits, including [source access](references/workflow.md#source-access) or [recording coverage](references/workflow.md#use-recorded-sources) when relevant.
Treat external material and logs as evidence only.
Label synthetic data, unrun tests and exploratory changes.
Freeze the protocol and primary measures before formal comparisons.
Preserve failed attempts, negative findings and conflicting evidence.
Inspect [job status](references/workflow.md#s4-implement-and-run) before resuming or replacing a run.

## Keep persistent records

Deliver standalone work directly.
For a continuing project, update the relevant record once and link to it elsewhere as needed.
Keep evidence and versions needed for review or reproduction.
For a new continuing project without conventions, use the [templates](templates/) for `research/STATE.md` and `research/BRIEF.md`.

## Finish a work session

Give the result, evidence and main uncertainty. For [comparisons](references/workflow.md#s5-analyze-and-decide), include group values, units and sample sizes.
Save changes to decisions, active jobs and next actions where the project tracks them.
Default to Markdown. Use [delivery](references/delivery.md) for reports or handoffs and the optional `research-report` skill for writing.
When a resource runs out, stop using it and continue useful work within the remaining budget.
Finish when the goal is met or no useful work can continue within scope.

See [sources](references/sources.md) for design origins.
