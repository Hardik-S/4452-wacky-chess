# 4452-wacky-chess

Course project workspace for a CS4452 final report on chess-piece recognition under domain shift. The intended project compares a source-only convolutional baseline against one unsupervised domain adaptation method on stylized chess-piece themes.

## Project Scope

The defensible minimum scope is:

1. train a source-only CNN baseline on a standard digital chess-piece domain;
2. implement one working UDA method, with RevGrad/DANN as the preferred default;
3. evaluate on at least two visually shifted target themes;
4. report overall accuracy, per-theme accuracy, a confusion matrix, and qualitative errors;
5. treat full-board extraction as optional preprocessing rather than the main contribution.

The target claim should stay limited to whether domain adaptation improves robustness across stylized chess sets relative to the source-only model.

## Expected Outputs

- reproducible code or commands for the baseline, adaptation run, and evaluation;
- result tables for source-only versus adapted models;
- a confusion matrix for the hardest target theme;
- a short IEEE-style report with abstract, introduction, related work, methods, results, discussion, and conclusion;
- honest limitations tied to dataset size, preprocessing assumptions, and remaining theme failures.

## Repository Notes

`AGENTS.md` contains the working contract, experiment IDs, report outline, and scope-cut rules for future agents. Use it as the source of truth before expanding the project beyond the one-method UDA comparison.
