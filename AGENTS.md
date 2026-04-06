# AGENTS.md

## Mission

Finish a solo CS4452 final project and report today with the highest defensible grade and the lowest implementation risk.

This repo is for:

- a reproducible chess-piece recognition project under domain shift
- a short IEEE-style final report
- code and outputs that a TA can run or inspect

Do not optimize for ambition. Optimize for a credible, honest submission.

## Read First

Before making major decisions, use these files from the parent folder:

- `../4452___251163014-2.pdf` - project proposal
- `../Final Project Report Instructions.txt` - final submission rules
- `../marking scheme - Final Project Reports.pdf` - grading rubric
- `../Proposal Feedback.txt` - proposal feedback

Stable facts from those documents:

- Deadline: April 6, 2026 at 23:59
- Report sections required: abstract, introduction, related work, methods, experimental results, conclusions/discussion
- Use the IEEE conference template
- Minimum length: 5 pages plus references
- Submit code so results are reproducible
- Proposal topic: unsupervised domain adaptation for chess-piece recognition across highly stylized boards
- Proposal already includes an explicit fallback to semi-automated pre-cropping if board extraction fails

## Scope Lock

The strongest minimum viable project is:

1. Train a source-only CNN baseline on one standard digital chess-piece domain.
2. Implement one working unsupervised domain adaptation method.
3. Evaluate on 2-3 target Lichess themes with strong visual shift.
4. Report accuracy, per-theme accuracy, confusion matrix, and a small qualitative error analysis.
5. Treat full-board extraction as optional preprocessing, not the central contribution.

Preferred target claim:

> Domain adaptation improves piece recognition robustness across stylized chess sets relative to a source-only classifier.

Avoid stronger claims unless supported by actual results.

## Ranking Of Candidate Scopes

Use this ranking unless actual code/assets strongly change feasibility:

1. `source-only baseline + RevGrad`
   - Best grade/risk balance
   - Directly fits the proposal and course topics
   - One adaptation method is enough for a strong methods/results story
2. `source-only baseline + ADDA`
   - Acceptable, but usually more fragile to finish quickly
   - Use only if already partly implemented and stable
3. `source-only baseline + both RevGrad and ADDA`
   - Nice only if both are already close to done
   - Do not pursue if it threatens results quality, analysis quality, or report completion
4. `full board extraction pipeline`
   - Worst same-day choice as the main scope
   - High engineering risk, weak fit to the rubric's emphasis on analyzable deep learning results

## Immediate Cuts If Behind

Cut in this order:

1. Full board extraction as a core deliverable
2. Second UDA method
3. Fancy visualizations that are not needed for the main claim
4. Broad hyperparameter sweeps
5. Any attempt to build a complete chess-state reconstruction pipeline

Never cut:

- the source-only baseline
- one adaptation method
- clean target-domain evaluation
- a reproducible command path
- a report discussion of limitations and lessons learned

## Concrete Experiment Matrix

Default finishable matrix for today:

| ID | Train setup | Eval domain | Required |
| --- | --- | --- | --- |
| E1 | Source-only CNN | source validation/test | yes |
| E2 | Source-only CNN | target theme A | yes |
| E3 | Source-only CNN | target theme B | yes |
| E4 | Source-only CNN | target theme C | optional if time allows |
| E5 | CNN + RevGrad | target theme A | yes |
| E6 | CNN + RevGrad | target theme B | yes |
| E7 | CNN + RevGrad | target theme C | optional if time allows |
| E8 | CNN + RevGrad | source validation/test | yes, to show source performance did not collapse |

If ADDA is already working, add it only after E1-E6 are complete.

Minimum publishable comparison:

- source-only vs RevGrad
- 2 target themes minimum
- one table with overall accuracy
- one confusion matrix on the hardest target theme
- one short qualitative panel of common mistakes

## Report Outline To Follow

Use this exact report logic unless results force a smaller claim:

1. Abstract
   - problem
   - why stylized chess themes create domain shift
   - baseline and chosen UDA method
   - main result pattern
   - conclusion and limitation
2. Introduction
   - chess-piece recognition is easy on standard domains and brittle under stylization
   - target problem and motivation
   - research gap
   - project objective(s)
   - summary of contributions
   - report structure
3. Background and Related Work
   - image classification under domain shift
   - unsupervised domain adaptation
   - RevGrad / DANN
   - ADDA if actually discussed in experiments
   - chess vision or board-state recognition background if relevant
4. Methods
   - objective IDs
   - source and target domains
   - data generation / collection
   - preprocessing or semi-automated cropping
   - model architecture
   - baseline training
   - UDA training method
   - evaluation metrics
   - rationale for design choices
5. Results
   - main comparison table
   - per-theme breakdown
   - confusion matrix
   - qualitative examples
   - short analysis of why certain themes are harder
6. Discussion
   - what improved
   - what did not
   - effect of stylization severity
   - limitations, including dataset size and preprocessing assumptions
7. Conclusion and Future Work
   - direct answer to the project objective
   - honest conclusion
   - future work: full board extraction, stronger architectures, more themes, larger target sets

## Rubric Priorities

The rubric heavily rewards:

- a clear research gap
- explicit research objectives
- method rationale, not just code
- analyzed results, not just screenshots
- citations in background and methods
- conclusions tied back to the objective

Therefore:

- prefer one completed method over two incomplete ones
- prefer clear tables and analysis over extra engineering
- prefer honest limitations over inflated claims

## Working Rules For Future Agents

1. Do not expand scope without evidence that the current critical path is complete.
2. Do not make full-board extraction central unless it is already reliable.
3. Default to `RevGrad` as the single UDA method unless `ADDA` is already working.
4. Prefer pre-cropped piece images over unstable detection pipelines.
5. Prefer reproducibility and analysis over architecture novelty.
6. Every claim in the report must map to a citation, metric, figure, table, or code artifact.
7. When time-constrained, write the report around completed experiments instead of chasing more experiments.

## Delegation Rules

Delegate only when tasks are independent and parallelizable.

Good delegation targets:

- literature packet creation
- repo inspection
- report draft polishing
- results interpretation after metrics already exist

Bad delegation targets:

- the immediate blocking bug on the critical path
- tasks that require repeated back-and-forth clarification
- overlapping edits to the same small set of files

Each delegated task must specify:

- exact objective
- owned files or output
- stop condition
- what not to touch

## Token Discipline

Minimize future token use:

1. Do not repeatedly reread the full documents once their constraints are mapped here.
2. Summarize before acting; avoid long chain-of-thought style notes.
3. Reuse the experiment IDs `E1`-`E8` in logs, tables, and handoffs.
4. When reporting status, use this compact format:

```text
Status:
- done:
- next:
- blocker:
- evidence:
```

5. When handing off, include only:
   - current scope
   - completed experiment IDs
   - exact next command or next file to edit
   - the one main blocker, if any

## Expected Repo Outputs

As work is added, prefer this structure:

- `README.md` - setup and exact run commands
- `src/` - training/eval code
- `configs/` - experiment configs
- `scripts/` - reproducible entry points
- `results/` - tables, confusion matrices, sample figures
- `report/` - paper sources/assets

Do not spend time perfecting structure if the report or experiments are still incomplete.

## Submission Standard

A good submission today is:

- one stable baseline
- one stable UDA comparison
- 2-3 target themes
- concise but real analysis
- honest limitations
- reproducible commands

A bad submission today is:

- a half-working end-to-end board pipeline
- multiple unfinished adaptation methods
- weak or missing result analysis
- inflated claims that the evidence cannot support
