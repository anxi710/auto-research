# Stage guide

Choose the stages needed to answer the research question.
Use checked intermediate results to continue within the authorized task and budget.
Pause affected work at [explicit review checkpoints and authority limits](human-review.md).
Continue independent work while a decision is pending.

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

Start with a topic, question or supplied source.
Link relevant notes in the existing project records, such as `LITERATURE.md`.
For a standalone reading, deliver the requested answer.
A baseline is a reference method for comparison.
A benchmark is a shared task and evaluation procedure.

Inspect available library entries and existing notes before creating another record.
If access is unavailable, use supplied evidence and record the lookup limit.
Do not require library setup for a narrow reading task.

If the task selects NotebookLM for a large collection, use [the bulk literature procedure](bulk-literature.md).
Keep its corpus record linked from the project's literature record when one exists.

1. Start from sources that directly address the topic.
2. Expand through references, later citations, related methods, and benchmark results.
3. Record search terms, search date, inclusion reasons, and access limits.
4. Make sure that each paper's title, authors, and source link are real.
5. Group papers by the problem or mechanism that they address.
6. Select close readings that can change the current research decision.

Do not use venue rank or citation count as the sole inclusion rule.
Do not invent a fixed paper quota.
Stop the search when the decision has enough relevant coverage within the task budget.
Record what the search did not cover.

Reuse stable library identities and links to existing notes.
Add only the analysis that the current task needs.
Create or update local research notes as needed within the task.
Keep a selection reason with each selected note.
Store comparisons and research judgments across papers in a topic summary.
An existing `LITERATURE.md` comparison can serve as that summary.

Keep metadata maintenance in the chosen primary library.
Use links or a dated export for metadata in project records.
Record actual reading depth and source locations independently of library tags.

For a close reading of a paper, follow these steps.

1. Read the abstract and inspect the figures to identify the work's scope.
2. State the research question in plain language.
3. Describe previous solutions and the claimed remaining problem.
4. Record an independent possible solution before studying the method in detail.
5. Explain the proposed method from input to output.
6. Examine the data, baseline choices, metrics, and experimental conditions.
7. Record questions, failure cases, and links to related work.

If the user already knows the method, label the independent solution as retrospective.
For a central paper, inspect its implementation when available.
If reproduction can change a decision, create an experiment record in S3.
Reproduction is a new run that attempts to recover a reported result.

Complete this stage when the requested source is understood or the research question has a usable evidence map.
Record source locations for important claims.
If only an abstract is available, retain the limited reading status.
If papers disagree, record their differing assumptions and propose a test in S2.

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

Develop a testable question from an idea, observation, failed run or practical need.
Link it to its sources in the requested output or [question record](../templates/QUESTION.md).
Prioritize, combine or drop candidate approaches as the evidence warrants.

Preserve the original idea and its source before proposing a revision.
Distinguish the researcher's proposed method from an observed limitation or established explanation.
Compare the closest available work.
If a novelty claim matters, seek targeted evidence within scope and label any remaining gap.

1. State the observed limitation without assuming its cause.
2. Explain who needs an answer and what the answer can change.
3. Compare the question with the closest existing work.
4. State a hypothesis and at least one plausible alternative explanation.
5. Define evidence that can support or oppose the hypothesis.
6. Choose the smallest test that preserves the proposed mechanism and can distinguish the explanations.

Look for failures, unexplained successes, conflicting findings, or unmet practical needs.
Use an existing method only when it fits the question.
Do not treat a combination of methods as a contribution by itself.
Keep the problem narrow enough for the available resources.

Complete this stage when the question is specific, useful, testable, and feasible.
Label any unresolved claim of novelty.
If existing work already answers the question, revise it or treat the task as reproduction.
If the question lacks observable consequences, revise it before implementing a method.

## S3: Design the test

Start from the question or supplied plan and known resource limits.
Use the existing [experiment record](../templates/EXPERIMENT.md) or a standalone design.
Choose provisional methods and controls during exploration.
Revise them in response to findings and record consequential changes.

1. State the decision that the test will inform.
2. Link the hypothesis and the alternative explanation.
3. Specify data, comparison methods, metrics, and relevant controls.
4. Define the evaluation conditions before viewing the test results.
5. Define a minimum run that can reveal implementation errors.
6. Record the run budget, stop conditions, and analysis plan.
7. Record the expected files, commands, and environment information.

For a prototype, identify the steps needed to test the working hypothesis.
If the effect depends on a feedback loop, keep the loop intact.
A small implementation test can expose errors before the mechanism operates.
Do not require each component to show a gain before testing the complete mechanism.
Mark any provisional choices that the prototype can test.
State which observations support keeping or revising each key choice.

Before a formal comparison, freeze its evaluation protocol and primary metrics.
Record the protocol version.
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
Mark fields that do not apply and give the reason.

For stochastic results, record the repeat plan and the uncertainty that the resources can support.
If a plan changes after viewing results, label the change as exploratory.
Exploratory analysis develops ideas from observed results.
Do not present that analysis as a test specified in advance.

Complete this stage when the planned comparison can answer the question within known limits.
If the baseline is untrusted, plan reproduction before interpreting improvements.
If important data or compute is unavailable, report the missing resource and a bounded alternative.

## S4: Implement and run

Start from the proposed check, the agreed test or an existing run.
Build local prototypes, install small dependencies in a temporary environment and run low-cost reversible checks.
Keep original baselines available when testing alternatives.
For training, additional model resources, paid calls or external changes, use explicit authorization within its limits.
A design-only request ends at S3.
Record what ran and what it produced in the same experiment record.

For recovery, start from the existing job and output records.
Do not reconstruct a new run plan or launch a replacement merely to resume the module.

1. Inspect the project's implementation and all affected callers.
2. Make the smallest change that implements the test.
3. Run a small test for the changed behavior.
4. Make sure that inputs, outputs, metrics, and data splits match the plan.
5. Run the planned experiment within the recorded limits.
6. Record the command, environment, code version, configuration, and seed when relevant.
7. Save raw outputs and record the actual exit status.

If the code contains uncommitted changes, save the diff with the run record.
Do not reset the user's work to recover an experiment.
Preserve the failed run before changing the implementation.
If a required metric is missing or non-finite after execution, mark the attempt as invalid.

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
If the run fails, classify the cause before choosing a retry.
Retry only when the protocol permits it and a bounded retry can resolve that cause.
Keep all launches and repairs within their approved limits.
For each batch case, link its ID to its attempts and the source of its accepted score.
Keep excluded attempts visible with their reasons.
Count each distinct attempt once against the total budget, including failures and replacements.
Separate known costs from unsettled charges.
Do not change fixed evaluation files to improve the measured score.

## S5: Analyze and decide

Analyze the actual results using available method and run information.
Use the requested standalone report or the project's analysis and [claim records](../templates/CLAIMS.md).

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

For each key comparison, identify the sample, missing or excluded observations and the denominator of each rate.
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
If a contribution lacks evidence, keep it unproven in `CLAIMS.md`.
If the baseline or comparison is invalid, correct that problem before judging the idea.

## S6: Write the paper or report

Use the draft and available evidence to prepare the requested text or figure.
Follow the [delivery guide](delivery.md) for output formats.
Use [MANUSCRIPT.md](../templates/MANUSCRIPT.md) when the project needs a manuscript record.

Preserve the supplied draft version and the requested editing scope.
Use available evidence links without requiring separate literature, question, or claims files.
A language edit can finish with evidence gaps marked.
Do not expand that edit into evidence collection, new experiments, or submission without the corresponding authority.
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
