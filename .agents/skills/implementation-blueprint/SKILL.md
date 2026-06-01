---
name: implementation-blueprint
description: Use before coding research changes when the user wants a detailed implementation plan. The plan must list functions, classes, scripts, inputs, outputs, internal logic, math assumptions, stale code deletion, and verification before any code is written.
---

# Implementation Blueprint skill

## Purpose

Produce an implementation level plan before coding.

The plan must be detailed enough that the user could implement the change without the agent writing code.

## Core rule

Do not give only a high level plan.

Do not write code until the user chooses either agent implementation mode or guided implementation mode.

## Required plan sections

For every coding or experiment change, include:

1. Restatement of the research goal or experiment change.
2. The active experiment contract being followed.
3. The exact computation that must be implemented.
4. Mathematical and statistical assumptions.
5. Expected inputs, outputs, shapes, units, metrics, and saved artifacts.
6. The smallest files that need to change.
7. The files that should not change.
8. Functions to create.
9. Functions to modify.
10. Functions to remove.
11. Classes to create.
12. Classes to modify.
13. Classes to remove.
14. Script level changes.
15. Stale code to delete.
16. Verification strategy.
17. Risks, ambiguities, or decisions that affect the math, data flow, or conclusion.

If no functions or classes are needed, explicitly say so and explain why a simpler script level change is enough.

## Function format

For each function, include:

1. Name.
2. File path.
3. Purpose.
4. Inputs.
5. Outputs.
6. Step by step internal logic.
7. Mathematical computation, if any.
8. Shape, unit, or dtype assumptions, if any.
9. Edge cases.
10. How it will be verified.

## Class format

For each class, include:

1. Name.
2. File path.
3. Purpose.
4. Constructor inputs.
5. Stored state.
6. Public methods.
7. Method inputs and outputs.
8. Step by step internal logic.
9. Why a class is necessary instead of a simpler function.
10. How it will be verified.

Do not create a class unless it is clearly simpler than the function based alternative.

## User choice after planning

After presenting the blueprint, ask:

```text
Do you want agent implementation mode, where I write the code, or guided implementation mode, where you write the code and I guide you step by step?
```

Do not start coding until the user chooses.
