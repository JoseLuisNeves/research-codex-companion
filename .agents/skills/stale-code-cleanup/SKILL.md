---
name: stale-code-cleanup
description: Use after research iterations to identify and remove obsolete scripts, functions, classes, arguments, imports, comments, output paths, configs, and abandoned experiment branches.
---

# Stale Code Cleanup skill

## Purpose

Prevent research repositories from accumulating obsolete experiment code.

Stale code makes later review harder and can cause old logic to accidentally influence new results.

## When to use

Use this skill when:

1. An experiment has changed direction.
2. A metric, model, data path, or output format was replaced.
3. The repo has too many scripts.
4. The user asks to simplify the repo.
5. The implementation added code that is no longer needed.
6. There are abandoned branches, flags, or comments.

## Cleanup checklist

Look for:

1. Obsolete scripts.
2. Overlapping scripts that can be consolidated.
3. Unused functions.
4. Unused classes.
5. Dead arguments.
6. Unused imports.
7. Old config options.
8. Stale comments.
9. Abandoned output paths.
10. Old plots or tables no longer produced.
11. Old experiment modes.
12. Duplicated helper logic.
13. Commented out code.
14. New files created unnecessarily.
15. References to removed logic.

## Rules

Do not keep backup code in the repository. Version control is the backup.

Prefer deleting stale code over documenting it.

If unsure whether code is stale, list it separately and ask before deleting.

## Output format

1. Stale code found.
2. Why it appears stale.
3. Proposed deletion or consolidation.
4. Risk of deleting it.
5. Verification after cleanup.
