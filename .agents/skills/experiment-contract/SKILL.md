---
name: experiment-contract
description: Use when a research repository lacks EXPERIMENT.md or the experiment plan is unclear. The agent infers the experiment from repo context, asks the user to confirm, then creates or updates EXPERIMENT.md as the source of truth.
---

# Experiment Contract skill

## Purpose

Create or update an `EXPERIMENT.md` that becomes the source of truth for research implementation.

## When to use

Use this skill when:

1. The repo has no `EXPERIMENT.md`.
2. The user asks to formalize an experiment.
3. The code and research goal appear misaligned.
4. A new experiment iteration changes the research question, metric, data, baseline, or output.
5. The user asks for an experiment plan before implementation.

## Missing EXPERIMENT.md protocol

If `EXPERIMENT.md` is missing, do not start coding.

First gather what is understood from:

1. The user task.
2. README files.
3. Existing scripts.
4. Notebooks.
5. Configs.
6. Comments.
7. Filenames.
8. Output folders.
9. Prior context available in the session.

Then present a draft experiment contract and ask whether it is correct.

Create `EXPERIMENT.md` only after the user confirms or corrects the draft.

## Draft contents

The draft must include:

1. Research question.
2. Hypothesis or expected effect.
3. Data and splits.
4. Method or model.
5. Exact computation.
6. Metrics.
7. Baselines or ablations.
8. Expected outputs, plots, tables, and saved artifacts.
9. Out of scope items.
10. Ambiguities that could affect the math, data flow, or conclusion.
11. Verification plan.

## Source of truth rule

After `EXPERIMENT.md` exists, treat it as the source of truth.

If a later task conflicts with `EXPERIMENT.md`, stop and ask whether the document should be updated before changing code.

## Style

Keep the document concise enough to be useful during implementation.

Do not turn `EXPERIMENT.md` into a literature review.

Do not include implementation details unless they define the experiment.
