---
name: math-verification
description: Use to verify mathematical, statistical, metric, tensor, dataframe, normalization, denominator, shape, unit, random seed, and data split correctness in research code.
---

# Math Verification skill

## Purpose

Verify that the implemented computation matches the research plan.

Passing tests is not enough. The implementation must match the experiment, the math, the data flow, and the metric definitions.

## When to use

Use this skill when:

1. The user asks whether computation is correct.
2. Metrics, losses, statistics, normalization, or aggregation changed.
3. Dataset splits or target construction changed.
4. Baselines or ablations are added.
5. Results look surprising.
6. The code runs but the user wants scientific verification.

## Verification checklist

Check:

1. Formulas.
2. Update rules.
3. Tensor, array, and dataframe shapes.
4. Units and scaling.
5. Denominators.
6. Normalization.
7. Aggregation.
8. Random seeds.
9. Sources of nondeterminism.
10. Train, validation, and test separation.
11. Leakage across data splits.
12. Target construction.
13. Metric definitions.
14. Whether metrics use the intended predictions and targets.
15. Whether baselines and ablations use comparable data, preprocessing, seeds, and evaluation.
16. Whether plots, tables, filenames, and saved artifacts correspond to the stated experiment.
17. Whether logged hyperparameters and sample counts are sufficient to interpret the run.

## Required method

1. Read `EXPERIMENT.md` if present.
2. Identify the exact computation being verified.
3. Trace data from input to output.
4. Inspect intermediate transformations.
5. Compare the implementation against the formula or metric definition.
6. Prefer a small deterministic example when possible.
7. Report findings with file and function locations.

## Output format

1. Computation checked.
2. Expected math.
3. Implemented math.
4. Mismatches.
5. Shape, unit, denominator, or normalization concerns.
6. Data split or leakage concerns.
7. Minimal checks run or recommended.
8. Verdict.
