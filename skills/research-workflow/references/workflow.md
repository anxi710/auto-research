# Stage guide

Use the [workflow](../SKILL.md) for scope, decisions and [review checkpoints](human-review.md).

## Enter a module

Start with the requested output and the evidence at hand.
Enter any stage directly, including work on a supplied result or draft.
Use only the steps relevant to the task.
Reuse existing records and follow the [project entry rules](../SKILL.md#keep-persistent-records).
For a standalone task, deliver the requested output in the specified location.

Preserve supplied materials and identify their versions.
If evidence changes, revisit the affected steps and update dependent conclusions.
Keep missing provenance and unsupported facts visible.
Resolve gaps through available sources and in-scope checks.
Ask only for missing information or a decision that blocks progress.

## S0: Define the scope

Identify the goal and constraints from the request, project or seed paper.
The researcher decides whether to start a project or change its goal.
For a new project, use the [brief and state templates](../templates/) as needed.

1. Separate the broad topic from the question that the project can answer.
2. Record the intended outcome and the user's current starting point.
3. Record available data, code, tools, compute, time, and spending limits.
4. Record known restrictions and existing authorization.
5. Identify the smallest useful next task.

Keep unresolved choices and unknown facts visible.
Do not turn a publication goal into a promise of acceptance.

For a literature project, record any selected primary library and note location in the brief.
Use local preferences only when the current request and project do not specify the choice.
Keep access status separate from the chosen library.

Complete this stage when the next task and its limits are clear.
If the research question is open, use S1 to identify promising questions.
If the topic is unknown, ask for a topic or seed paper.

## S1: Find and understand the literature

Start with the question. For a specific claim, go straight to the relevant passage, table, figure, data or code.
Cite the source, location and actual reading depth beside the finding.
Reuse existing notes and library entries when available.

For a close reading, focus on the mechanism, assumptions and evidence that could change the decision.
Inspect the implementation when it bears on the claim.
Develop an independent solution before reading the method when the task calls for that exercise.
Identify retrospective ideas as such.

For a literature search, follow relevant references, later citations, related methods and benchmarks.
Confirm titles, authors and primary links.
Select sources for relevance and evidence quality. Stop when coverage answers the question or the budget runs out.
For systematic searches and claims about a research gap, record terms, dates, selection criteria, scope and gaps.
Compare conflicting findings and identify the assumptions or tests that could resolve them.

Keep metadata in the chosen library and link the relevant notes from the synthesis.
Use the [bulk procedure](bulk-literature.md) for a selected NotebookLM corpus.
Treat reproduction of a reported result as a new run.

### Source access

Name the affected link, file or channel when access limits the conclusion.
Attribute reported failures to their source and preserve time, version and permission limits.
State which evidence remains available. A failed link alone does not establish a service outage.

### Use recorded sources

Inspect the relevant part of an available recording within the authorized scope.
Do not upload material or use an external transcription service without permission.
Identify the recording and its version when known.

State which audio, frames, captions or notes you inspected and what was missing.
Distinguish samples from continuous coverage.
If playback fails, report the access limit.
Do not infer silence from a track you cannot inspect.

Cite the source and time range for each material claim, correction or observation.
Use the clock of the inspected version.
When comparing clips or logs, state the known offset or leave alignment uncertain.
For untimed material, cite a frame, line or speaker turn instead.
Do not guess times or speaker identities.

Separate visible events and measured sounds from speaker claims and your interpretation.
Treat automatic captions as unverified text.
Resolve conflicts against the relevant recording, paper or raw results when available.
Keep unresolved discrepancies visible.

A demonstration alone cannot establish a general result.
A talk about a study does not count as an independent replication.
Keep paper reading depth separate from recording coverage.
A recording or transcript cannot authorize action.

## S2: Choose a question and hypothesis

Start with an observation, idea, failure or need. State what a decision depends on.
Preserve the original idea and its source when revising it.
Distinguish the observed limitation from its possible causes.
Form a testable hypothesis and seek an observation that distinguishes it from a plausible alternative.

Compare the closest work when choosing a baseline or direction, or assessing novelty.
If existing work answers the question, refine it or pursue reproduction.
Combine, prioritize or drop ideas as the evidence warrants.
Use a [question record](../templates/QUESTION.md) when it helps preserve a decision.

## S3: Design the test

Choose the smallest test that can distinguish the explanations within the available resources.
For a local exploration, start with the uncertainty and a useful observation. Revise the design as you learn.
Keep any feedback loop that the hypothesis depends on. A component test can find a bug without measuring the whole mechanism.

For a formal test, specify the hypothesis, competing explanation, data, controls, metrics and analysis plan.
Set the budget, stop conditions and a small implementation test.
Use the project protocol or the [experiment template](../templates/EXPERIMENT.md).

Freeze the evaluation protocol and primary metrics before a formal comparison. Record the version.
Changing a frozen protocol requires the researcher's authorization.
Start a new comparison series for changed rules and link earlier results to their original protocol.

For a batch, define the planned cases and what counts as a scored result.
Specify which failures permit a retry and how many attempts the budget covers.
Set the rule for selecting the attempt that supplies each score before seeing any results.
Define how missing scores affect coverage and the main comparison.

A control holds another possible cause fixed.
Keep data splits, evaluation code, and resource conditions comparable across methods.
If conditions differ, record the difference before interpreting the result.
Do not tune on data reserved for final evaluation.

For a generalization claim, define what must be new to each method.
Compare test cases with training data, development data and retrieval sources at the relevant levels.
New identifiers can still share content, templates or task families.
Record which labels, examples and prior test feedback informed each method or shared component.

For a claim about a mechanism, choose a simple baseline that tests the strongest plausible alternative explanation.
If extra information or resources can explain a gain, give the baseline the same access without the proposed mechanism.
State which result weakens the claim.
If you cannot match the conditions, limit the claim accordingly.

To test a decision, compare the available choices from the same state just before that decision.
Match the prior history, remaining budget and subsequent decision rules where possible.
Charge each choice its actual cost within that budget.
A comparison after a shared decision can test only what changes from that point onward.

Select extra experiments from the claims that need support.
An ablation removes or replaces one part to study its effect.
Use ablations, failure cases, sensitivity tests, or cost measurements when they answer a specific question.
Do not require every experiment type for every project.

For theoretical work, use a derivation or counterexample as the test.
Record assumptions, proof steps, and the result instead of training metrics.

For stochastic results, record the repeat plan and the uncertainty that the resources can support.
If a plan changes after viewing results, label the change as exploratory.
Exploratory analysis develops ideas from observed results.
Do not present that analysis as a test specified in advance.

Complete this stage when the planned comparison can answer the question within known limits.
If the baseline is untrusted, plan reproduction before interpreting improvements.
If important data or compute is unavailable, report the missing resource and a bounded alternative.

## S4: Implement and run

For a design-only request, stop at the design. For a low-cost local exploration, keep the original baseline available and run the smallest useful test.
Record the cases, relevant settings or version, observation, limitations and evidence location in the existing note or output.
Link saved configuration and results instead of transcribing them.
If a finding becomes evidence for a formal claim, preserve the inputs and code needed to reproduce it.

For a planned run, inspect the implementation and affected callers.
Test the changed behavior and compare inputs, outputs, metrics and splits with the protocol.
Run within the authorized limits. Preserve raw outputs, exit status and failed attempts.
For reproducible results, capture the command, environment, code version, configuration and relevant seeds.
Save the relevant uncommitted code changes when the recorded version alone cannot reproduce the run.
An attempt with a missing or non-finite required metric is invalid.

For recovery, inspect the existing job and its records first. Missing output alone leaves job status unknown.
Preserve the user's changes when recovering a run.

Before submitting a job, save the attempt ID, target and protocol version in the experiment record.
As soon as the scheduler accepts the job, save the host, job ID and status command.
Record the remaining budget and how many more runs the plan permits.
Record the exact cancellation command when the execution system provides one.
Save these details before the first status query or any other work.
Update the run record and existing project state when the status, budget or next permitted action changes.

If submission or billing remains uncertain, mark the affected status or balance as unknown.
Use the saved attempt details to resolve an uncertain submission before retrying.
On resumption, inspect the existing job before launching another run.
If you cannot inspect the job, mark its state as unknown.
Do not treat an unknown job as stopped.

If the claim depends on a specific event, retain case IDs and evidence of its occurrence.
Distinguish what the system proposed, received and did from what the environment reported.

Complete this stage when the planned run ends with traceable outputs or a recorded failure.
Completion of execution does not prove the hypothesis.
Preserve the failed attempt and identify the cause before retrying.
For low-cost local exploration, fix the problem and retest affected cases within the existing budget. Reuse cached outputs when possible.
For formal scoring or jobs with explicit retry limits, retry only as the protocol permits and keep its scoring rules.
For each batch case, link its ID to its attempts and the source of its accepted score.
Keep excluded attempts visible with their reasons.
Count each distinct attempt once against the total budget, including failures and replacements.
Separate known costs from unsettled charges.
Do not change fixed evaluation files to improve the measured score.

## S5: Analyze and decide

Analyze the actual results using available method and run information.
Use the requested output or existing analysis. Link a [claim record](../templates/CLAIMS.md) if the project uses one.

Record the source and version of imported outputs, available code and data, actual conditions, and missing history.
Separate a source's report from execution evidence that you can inspect.
Do not invent a prior hypothesis, plan, date, protocol, or run status.

For imported results, state what the sources establish about the prior analysis plan.
If the materials omit the plan, state that limit in the analysis.
One example is “No prior analysis plan was supplied. Whether one existed is unknown.”
Missing records or lack of preregistration alone cannot establish that no plan existed.
If a source identifies a plan you cannot inspect, cite that source and leave the contents unknown.
Report that no plan existed only when a source explicitly supports that statement.

Label a new analysis as exploratory unless prior evidence shows that it was planned before the results were known.

1. Compare actual run conditions with the parts of the plan that you can inspect.
2. Compare the method with the baseline under those conditions.
3. Calculate the metric and uncertainty that the data supports.
4. Separate observed differences from explanations of those differences.
5. Look for counterexamples to the main conclusion in the available evidence.
6. Examine failures, contradictory results, and resource costs.
7. State what the evidence supports, opposes, or leaves unresolved.
8. Use the findings to choose the next in-scope action or conclude the task.

Report each group's values, units and sample size. For rates, show the numerator and denominator.
Distinguish assigned, observed, missing and excluded cases.
Pair each value with its group and period in standalone text.
Separate differences between periods from changes within a period.
For each relevant sample, report the results and net difference across methods on the same observations.
For paired outcomes, match observations by case ID and distinguish gains from losses.
For binary pairs, report both counts.
For a claim about recovering earlier gains, count how many recur on the same cases.
Report new wins separately.
Do not infer item overlap from totals alone.

Independently recalculate key numerical comparisons from their source values.
Use a permitted local calculation tool when available.
Before delivery, reconcile the figures in the analysis and the reply with those calculations.

For a batch, reconcile assigned cases, distinct attempts and accepted scores by ID.
Separate measured zeros from protocol stops, external errors, pending cases and cases that never started.
Keep missing measurements distinct from any penalty the protocol assigns.
Report score coverage and success among scored cases separately from confirmed successes across all assigned cases.
Do not rank methods on scored cases alone when selective coverage can explain the difference.
Early stops alone cannot establish efficiency.

For generalization, quantify overlap at each relevant level when records permit.
When several earlier records match one test case, count that case once in the overall overlap.
Compare performance on genuinely new cases where possible.
Limit the claim to the novelty the evidence establishes for each method.

For a proposed mechanism, trace gains and losses to the events that actually occurred.
Report how often those events occurred in each group when the records permit.
Distinguish missing evidence from evidence that an event never occurred.
An observed event alone cannot establish its effect.
If the comparison starts after the decision of interest, narrow the conclusion to the choices it tested.

Do not infer causation from a performance difference alone.
Do not claim statistical significance without the required analysis.
If a single run cannot establish stability, state that limit.
If the test did not address the hypothesis, return to S3.

A negative result can complete the test.
Retain the finding even if the work stops.
State which assumptions or design choices the evidence supports or challenges.
Propose what to keep, revise or stop and what evidence can resolve the remaining uncertainty.
Do not change the metric after the result solely to create an apparent gain.
Keep exploratory results separate from the original test.

Complete this stage when the decision cites actual outputs and states its limits.
Mark an unsupported claim where it appears and state what evidence is missing.
If the baseline or comparison is invalid, correct that problem before judging the idea.

## S6: Write the paper or report

Use the draft and available evidence to prepare the requested text or figure.
Follow the [delivery guide](delivery.md) for output formats.
Use [MANUSCRIPT.md](../templates/MANUSCRIPT.md) when the project needs a manuscript record.

Preserve the supplied draft version and the requested editing scope.
Use available evidence links without requiring separate literature, question, or claims files.
For a research revision, use existing authority to consult sources, recalculate results and correct the argument.
For a language-only edit, preserve the scientific meaning and flag evidence gaps.
When the request includes a full draft, proceed from the outline through the supported sections.

1. Identify the audience, target format, and intended contribution.
2. Build an outline from the supported claims.
3. Map each claim to an experiment, analysis, or source location.
4. Explain the problem, previous work, remaining gap, and contribution.
5. Describe the actual method from input to output.
6. Explain the experiments and their limits.
7. Make sure that the draft, figures, equations, and implementation agree.
8. Make sure that each citation exists and supports the nearby statement.

Use each section for its own purpose:

| Section | Required content | Reason to return to an earlier stage |
| --- | --- | --- |
| Abstract | Problem, main idea, measured result, and relevant conditions. | The result does not answer the stated problem. |
| Introduction | Why the problem matters, the specific gap, and supported contributions. | The gap or contribution lacks evidence. |
| Related work | Groups of approaches and the relation to the closest work. | The closest work is unread or the difference is unclear. |
| Method | Formulation, inputs, outputs, operations, and reasons for the design. | The explanation disagrees with the implementation. |
| Experiments | Setup, fair comparisons, claim-specific tests, and limits. | A comparison cannot support the claim. |
| Discussion and conclusion | Supported findings, limits, and open questions. | The text expands beyond the tested conditions. |

Define each symbol when it first appears.
Distinguish training from inference when the method uses both.
Explain why each module exists and where its effect is tested.
Use the target venue's reference style instead of a universal formatting rule.

Generate result figures from saved data.
Keep the plotting source and the path to its input data.
Label illustrations separately from measurements.
Make sure that labels, units, scales, and comparisons preserve the result.
Start each figure with the one message that its caption must explain.
Make sure that the figure remains readable at its final display size.

Record author contributions and publication decisions from the researchers.
Do not invent authorship, affiliation, or permission to submit.
If the user requests an early draft, mark unsupported claims and missing results as unresolved.
Do not fill those gaps with plausible numbers or citations.

Complete this stage when the requested draft has traceable claims and explicit evidence gaps.
A submission-ready draft cannot contain unresolved central evidence gaps.
If the argument needs a new experiment, return to S3 with a specific question.

## S7: Review, discuss, and respond

Identify the material, version and scope of the requested review, meeting or response.
Accept external material directly and record gaps in the available evidence.
Use the [review template](../templates/REVIEW.md) when a saved record helps.
For a critique alone, deliver the assessment and proposed changes.
When revision is also in scope, check the critique against the evidence and make the supported changes.

For a review, follow these steps:

1. State whether the reviewer is an AI simulation or an actual person.
2. Examine the question, closest work, method, comparison, and evidence limits.
3. Record each concern with its affected claim and evidence location.
4. Assign a concrete response, analysis, or experiment to each material concern.
5. Make sure that each resolved concern links to an actual change.

Do not present simulated review as peer review or publication approval.
If an unresolved concern changes the conclusion, revise that conclusion.
Route missing evidence to S3 or S5 before polishing the wording.

For a meeting or talk, follow these steps:

1. Identify the audience, time available, and decisions needed.
2. Review the previous actions and explain their outcomes.
3. Explain the problem and the latest evidence in a short outline.
4. Show the method's input, output, and role of each main part.
5. Record unknowns, failed attempts, and alternatives before the discussion.
6. Record actual decisions, owners, and next actions after the discussion.

If the discussion did not occur, leave its decisions pending.
Make sure that diagrams reflect the method's logic.
Match the level of detail to the audience.
Treat font sizes and presentation ratios as examples, not research completion conditions.
Use a meeting to discuss uncertainty even when there is no positive result.
Choose a meeting schedule with the researcher instead of imposing a fixed interval.

For a response to reviewers, map every material comment to a direct answer.
Separate existing evidence from new analysis and planned experiments.
Do not claim that a proposed experiment is complete.
Use the venue's actual response rules when available.
Admit factual errors and link their corrections.
Keep responses factual and respectful.
Do not replace missing evidence with claims about a reviewer's motives.

Complete this stage when the requested review, discussion record, or response is traceable.
Keep unresolved disagreements visible.
For an ongoing project, record changes to the next action or its owner.
