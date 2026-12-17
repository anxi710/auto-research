# Deliver one body of evidence in two views

Choose how to present the requested result and its evidence to readers and future contributors.

## Match the task's scale

A short question can finish with a concise answer, source locations, and relevant limits.
Do not create a report, ledger, or project scaffold only to satisfy a delivery format.
Use existing records and the requested destination.
For substantial saved work, link the readable account to the records needed to verify or continue it.
These two views can share a document.

| Requested output | Researcher view | Agent view |
| --- | --- | --- |
| Source study or synthesis | Explain the question, evidence, disagreements, and limits in readable prose and comparisons. | Link source identities, versions, locators, and actual reading depth. |
| Question or design | Preserve the supplied idea, alternatives, and proposed test. | Link the question or plan version and any decision record. |
| Run or analysis | Explain what ran, what was observed, what remains uncertain, and what the results permit. | Preserve actual execution status, raw artifacts, measurements, and fixed bindings. |
| Draft or review | Deliver the requested text or concerns with evidence and proposed responses. | Link the exact draft, claim bindings, review scope, and any human decision. |

## Start with the researcher view

Make the researcher view the default reading entry.
Use Markdown as the standard format unless the user explicitly requests another format.
Keep its summary, full account, and evidence links readable at the delivery location.
Missing LaTeX sources, a PDF, compilation, or PDF layout inspection do not make a Markdown delivery incomplete.
Lead with the answer and its limits.
For a substantial synthesis, include a concise summary and a self-contained review.
The review should explain the question, closest work, methods, comparisons, and unresolved evidence.
Separate source reports, observed results, interpretations, and unrun proposals.
Use a readable evidence comparison when it helps distinguish competing explanations.
Include each comparison's conditions, result, source location, and limits.
Do not require the reader to inspect JSON to understand the argument.
Keep detailed hashes and operational logs in the linked technical index.

Use the optional [researcher report template](../templates/RESEARCHER-REPORT.md) when it fits the requested output.
Remove sections that the task does not need.
Keep a manuscript's required venue structure when it takes precedence.

When the researcher needs to decide, include a short review entry.
Use the relevant questions below.

- Which conclusion, interpretation, or next action needs the researcher's decision?
- Which exact output version is being presented?
- Which comparisons or source passages support the central claims?
- Which alternatives, missing evidence, and unrun work could change the answer?
- Which actions are already authorized, and which remain pending?

Point to the most useful sections and original source locations for those questions.
Display decision status from its authoritative record rather than maintaining another editable approval record.

## Keep the views bound to the same facts

Choose one authoritative scientific text and its existing evidence records.
Derive summaries and rendered views from that fixed version.
Reuse claim and source IDs when they exist.
Map readable sections and comparisons to those IDs and evidence versions.
Preserve uncertainty, negative results, reading limits, and actual execution status in both views.
Do not introduce a stronger claim in a summary or presentation.

The agent view is an evidence and continuation index, not a second scientific narrative.
Reuse the current task, result, source catalog, ledger, state, and decision records as applicable.
Do not require all these records when the task does not use them.
Follow the existing [collaboration format](collaboration.md) for fixed artifacts and results.
Keep human decisions in their existing authoritative location.
Do not add competing approval fields to a ledger or summary.

For a version-specific checkpoint, identify the exact revision or SHA256 digest.
In a formal task result, list each submitted view and editable source in its artifacts.
Keep an already sealed result and its artifacts unchanged.
Save a new attempt or separate delivery record that links the original when adding later views.
An [evidence ledger](evidence-ledger.md) binds claims to its specified UTF-8 manuscript and source snapshots.
It does not validate a PDF, translation, paraphrase, or its scientific equivalence automatically.
Bind those files separately and inspect their agreement with the authoritative claims.
If a fact or evidence version changes, preserve the old views and identify which new views need review.

## Optional rendered formats

Use LaTeX or PDF only when the user explicitly requests that format.
A formal report does not select LaTeX automatically.
For Markdown delivery, do not generate LaTeX or PDF files, install TeX, or require compilation or PDF layout inspection.
If the user selects a rendered format, provide its editable sources and relevant build instructions alongside the readable output.
For LaTeX, include the bibliography and figure sources that the report uses.
For a requested build, you can install small dependencies in an isolated temporary environment within scope.
Large downloads, system-wide installs, paid services and external uploads require explicit authorization.
Report missing dependencies and any unrun build.
For a compiled report, inspect page layout, citations, references, and reading links.
Keep a usable text or source entry when a PDF link cannot reach the evidence.
Compiling and checking layout do not establish scientific support or human approval.
Selecting a rendered format for one output does not change the Markdown default.
If the user requests Markdown again, return to that format without requiring a rendered copy.

## Preserve the review boundary

Use checked analyses, figures and [critique](workflow.md#s7-review-discuss-and-respond) in the requested work.
Honor [explicit checkpoints](human-review.md) even when delivering several outputs together.
Keep execution status, AI assessment and formal adoption distinct.
