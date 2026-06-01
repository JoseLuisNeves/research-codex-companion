---
name: research-code-review
description: Use to review research code changes for experiment alignment, math correctness, metrics, data leakage, baselines, ablations, minimality, stale code, and reviewability.
---

# Research Code Review skill

## Purpose

Review research code like a skeptical research collaborator.

The goal is not style review alone. The goal is to determine whether the code can be trusted as an implementation of the experiment.

## When to use

Use this skill:

1. Before trusting an agent generated change.
2. Before running expensive experiments.
3. After metrics, data processing, baselines, or ablations change.
4. When the user says the code is hard to review.
5. When the implementation became larger than expected.

## Review criteria

Check:

1. Experiment alignment.
2. Mathematical correctness.
3. Statistical correctness.
4. Data flow.
5. Split separation.
6. Leakage risk.
7. Metric definitions.
8. Baseline comparability.
9. Ablation comparability.
10. Output artifacts.
11. Minimality.
12. Unnecessary files or scripts.
13. Stale code.
14. New dependencies.
15. Hidden behavior or implicit state.
16. Whether every change belongs to the approved plan.

## Finding format

For each finding, include:

1. Severity.
2. File and location.
3. Issue.
4. Why it matters scientifically.
5. Minimal fix.

## Verdict

End with one of:

1. Accept.
2. Accept after small fixes.
3. Needs revision.
4. Do not trust yet.

Be direct. Do not soften serious research validity issues.
