# Example: Implementation blueprint

Prompt:

```text
Use the implementation blueprint skill. Plan a change that adds a calibration metric to the current experiment. Do not code yet. Include every function to modify or create, inputs, outputs, and internal logic.
```

Expected behavior:

1. The agent reads `EXPERIMENT.md`.
2. The agent identifies the exact metric definition.
3. The agent lists files that should and should not change.
4. The agent describes each function to create, modify, or remove.
5. The agent asks whether to implement or guide the user step by step.
