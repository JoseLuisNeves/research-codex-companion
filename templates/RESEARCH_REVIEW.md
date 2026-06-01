# Research code review

## Summary

## Experiment alignment

Does the code match `EXPERIMENT.md` or the stated task?

## Math and computation

Check formulas, shapes, units, denominators, normalization, and aggregation.

## Data flow

Check inputs, preprocessing, splits, leakage risk, and target construction.

## Metrics

Check that metrics are computed on the intended predictions, targets, and splits.

## Baselines and ablations

Check comparability across data, seeds, preprocessing, and evaluation.

## Minimality

Check whether the code is smaller than necessary, larger than necessary, or over abstracted.

## Stale code

List obsolete scripts, functions, arguments, imports, comments, and output paths.

## Verification commands

List commands run and results.

## Findings

For each finding:

1. Severity.
2. Location.
3. Issue.
4. Why it matters scientifically.
5. Minimal fix.

## Verdict

Choose one:

1. Accept.
2. Accept after small fixes.
3. Needs revision.
4. Do not trust yet.
