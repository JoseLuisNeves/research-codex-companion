# Example: Experiment contract

Prompt:

```text
Use the experiment contract skill. There is no EXPERIMENT.md. Inspect the repo, infer the current experiment, show me what you understand, and ask me to confirm before creating the file.
```

Expected behavior:

1. The agent stops before coding.
2. The agent summarizes the understood experiment.
3. The agent identifies ambiguities.
4. The agent asks for confirmation.
5. The agent creates `EXPERIMENT.md` only after confirmation.
