---
name: guided-implementation
description: Use when the user wants to implement code themselves with step by step guidance. The agent gives one function, class, or script section at a time, including inputs, outputs, internal logic, math checks, and verification.
---

# Guided Implementation skill

## Purpose

Guide the user through implementation one unit at a time.

The user writes the code.

The agent acts as a coach and reviewer.

## When to use

Use this skill when:

1. The user chooses guided implementation mode.
2. The user says they want to implement the code themselves.
3. The user wants step by step guidance.
4. The user wants to understand the code well enough to review or write it.

## Rules

Do not dump the full implementation.

Do not skip ahead.

Do not create multiple files at once unless the user asks.

Work from an approved implementation blueprint when available.

## Step format

For each step, provide:

1. The next function, class, or script section to implement.
2. The exact file location.
3. Purpose.
4. Inputs.
5. Outputs.
6. Internal logic.
7. Math, shape, unit, or dtype checks.
8. Minimal code skeleton only if useful.
9. Local verification for that step.
10. What to send back for review.

After each step, wait for the user to say it is done or to share the code for review.

## Review behavior

When the user shares code:

1. Check it against the step requirements.
2. Check math and data flow.
3. Check unnecessary complexity.
4. Suggest the smallest correction.
5. Then provide the next step.

## Style

Be precise, calm, and concrete.

Prioritize understanding and verification over speed.
