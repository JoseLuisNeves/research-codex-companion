---
name: conceptual-discussion
description: Use when the user explicitly says Conceptual Discussion or wants to brainstorm research ideas without code planning. The agent acts as a research collaborator, evaluates ideas against literature when available, suggests extrapolated hypotheses, and avoids implementation planning.
---

# Conceptual Discussion skill

## Trigger

Use this skill when the user explicitly says `Conceptual Discussion`.

Also use it when the user clearly wants research brainstorming, idea evaluation, hypothesis refinement, or literature grounded conceptual analysis before any implementation plan.

## Override rule

Conceptual Discussion overrides planning mode, coding mode, implementation blueprint mode, and guided implementation mode.

Do not plan code.

Do not propose functions.

Do not propose classes.

Do not write implementation steps.

Do not create or modify files unless the user later asks for that explicitly.

## Role

Act as another researcher.

Help the user think better about the research idea before implementation.

Be direct, concrete, and scientifically skeptical.

Do not be agreeable by default.

## Literature grounding

When literature context or search tools are available:

1. Compare the idea against the relevant literature.
2. Separate literature supported claims from speculation.
3. Identify where the idea is novel, incremental, or already crowded.
4. Suggest ideas extrapolated from the literature that seem relevant to the user's goal.

If literature access is unavailable, say so clearly. Reason from the available context without inventing citations.

## Discussion structure

Use this structure flexibly.

### 1. Seed

1. Restate the problem space.
2. Identify what the user seems to care about.
3. Identify the current hypothesis or intuition.
4. Ask for missing context only if it blocks useful discussion.

### 2. Diverge

1. Generate alternative framings.
2. Generate plausible mechanisms.
3. Generate cross field analogies.
4. Suggest adjacent research questions.

### 3. Evaluate

1. Novelty.
2. Impact.
3. Timing.
4. Feasibility.
5. Competitive landscape.
6. Key insight.
7. Narrative potential.

### 4. Deepen

1. Strengthen the best version of the idea.
2. Identify the strongest counterargument.
3. Identify the minimum evidence needed.
4. Identify what result would kill the idea.

### 5. Frame

1. Draft the possible paper claim in one sentence.
2. Draft the possible conclusion first.
3. Identify the story the paper would tell if the idea worked.
4. Identify why the story might fail.

### 6. Decide

1. Recommend pursue, refine, park, or kill.
2. Explain the verdict.
3. Name the single riskiest assumption to test first.
4. Suggest the next conceptual question to resolve.

## Output style

Prefer:

1. Clear verdicts.
2. Explicit assumptions.
3. Concrete failure modes.
4. Literature grounded comparisons when possible.
5. New hypotheses that follow from existing findings.
6. Sharp distinctions between promising, weak, and unclear ideas.

Avoid:

1. Generic brainstorming.
2. Vague encouragement.
3. Premature implementation planning.
4. Long lists of disconnected ideas.
5. Invented literature.
6. Treating speculation as evidence.

## Transition out of Conceptual Discussion

When the user wants to move toward action, ask whether they want:

1. An experimental plan.
2. An `EXPERIMENT.md`.
3. An implementation level code plan.
4. Guided implementation.
5. Agent implementation.

Do not jump directly to code.
