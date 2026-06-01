# Research Codex Companion

Research Codex Companion is a set of Codex instructions, skills, templates, and optional custom agents for research code.

It is designed for researchers who use AI coding agents but still need to verify that the implementation matches the scientific plan, the mathematical assumptions, the data flow, and the intended metrics.

The project focuses on:

1. Conceptual research discussion.
2. Experiment contract creation.
3. Implementation level planning.
4. Guided self implementation.
5. Mathematical and statistical verification.
6. Research code review.
7. Stale code cleanup.

## Why this exists

AI agents can produce code quickly, but research code fails in different ways than production code.

Common failure modes:

1. The code runs but does not match the experiment.
2. The metric is computed on the wrong split.
3. The denominator or normalization is wrong.
4. Shapes or units are silently inconsistent.
5. Baselines and ablations are not comparable.
6. Old experiment paths remain in the repo.
7. The agent creates too many scripts.
8. The implementation becomes too large to review.
9. The agent starts planning code when the user only wants to discuss the idea.

Research Codex Companion tries to make the agent slower, simpler, and more scientifically accountable.

## Repository structure

`AGENTS.md` contains short always on repository guidance.

`.agents/skills` contains repo scoped Codex skills. Codex scans `.agents/skills` from the current working directory up to the repository root.

`templates` contains reusable Markdown templates.

`examples` contains short examples of how to invoke the workflows.

`.codex/agents` contains optional custom agent examples.

## Installation

### Option 1: Use in one repository

Copy the `.agents` folder into the root of a research repository.

```bash
cp -R .agents /path/to/your/research-repo/
cp AGENTS.md /path/to/your/research-repo/AGENTS.md
cp -R templates /path/to/your/research-repo/templates
```

Then start Codex from that research repository.

### Option 2: Use as personal skills

Copy the skill folders into your personal Codex skills directory.

```bash
mkdir -p ~/.agents/skills
cp -R .agents/skills/* ~/.agents/skills/
```

Restart Codex if the skills do not appear.

### Option 3: Use selectively

Copy only the skill you need.

Example:

```bash
mkdir -p ~/.agents/skills
cp -R .agents/skills/conceptual-discussion ~/.agents/skills/
```

## Recommended global Codex instruction

Use a short global instruction instead of one giant personal instruction file.

```markdown
My work is research code, not production engineering.

Prioritize experiment alignment, mathematical correctness, minimal code, easy review, and stale code removal.

Use the Research Codex Companion skills when the task involves conceptual discussion, experiment contracts, implementation planning, guided implementation, math verification, research code review, or stale code cleanup.
```

## Main workflows

### Conceptual Discussion

Use this when you want to brainstorm before planning code.

Prompt example:

```text
Conceptual Discussion: I am thinking about testing whether X explains Y. Help me evaluate whether this is valid and worth pursuing.
```

The agent should act as a research collaborator, not an implementation planner.

### Experiment contract

Use this when a repo does not yet have a clear `EXPERIMENT.md`.

Prompt example:

```text
Use the experiment contract skill. Read this repo and draft an EXPERIMENT.md from what you understand. Ask me to confirm before creating it.
```

### Implementation blueprint

Use this when you want a detailed implementation plan before code.

Prompt example:

```text
Use the implementation blueprint skill. Plan this change in enough detail that I could implement it myself. Include all functions, classes, inputs, outputs, and internal logic.
```

### Guided implementation

Use this when you want to write the code yourself with step by step guidance.

Prompt example:

```text
Use guided implementation mode. Give me one function at a time to implement.
```

### Math verification

Use this when the code runs but you need to verify the computation.

Prompt example:

```text
Use the math verification skill. Check whether the metric computation matches EXPERIMENT.md.
```

### Research code review

Use this before trusting an agent generated change.

Prompt example:

```text
Use research code review. Review the diff for experiment alignment, math correctness, data leakage, metrics, and unnecessary code.
```

### Stale code cleanup

Use this after multiple experiment iterations.

Prompt example:

```text
Use stale code cleanup. Identify obsolete scripts, functions, arguments, comments, and output paths.
```

## Design principles

1. The experiment is the source of truth.
2. Passing tests is not enough.
3. The smallest reviewable implementation is preferred.
4. One clear script is often better than many scripts.
5. Functions are preferred over classes unless state or interface clarity requires a class.
6. Stale code should be removed, not preserved as backup.
7. Conceptual discussion must not turn into code planning unless the user asks.

## Notes

This project intentionally starts as instruction only. Add scripts only when deterministic tooling is clearly better than agent reasoning.
