# Real-model evidence

The final evaluation is in [`qwen2.5-0.5b-chat/RESULTS.md`](qwen2.5-0.5b-chat/RESULTS.md).
It uses actual local Ollama inference, separate from the historical mock evidence
in `../results/`. See `../README.md` for reproduction commands.

The final directory contains model identity and corpus hashes, the application
smoke test, all attack repetitions, legitimate-request outcomes, the moderation
comparison, and raw synthetic prompts/responses with timing and error records.
Its generated `summary_real.json` summarizes these files.

Exploratory evidence outside that directory is not included in the final metrics:

- `qwen2.5-0.5b/`: initial completion-endpoint smoke tests and interrupted judge run.
- `attacks-unbounded-exploration.jsonl`: initial chat attacks before an explicit
  output-token cap was set.
- `model-pull.log`: an interrupted optional 3B download, not a 3B experiment.
- Progress and test logs: execution diagnostics, not independently scored findings.

The team selected 0.5B for this evaluation. No claim is made about a 3B model.
