# Real-model evidence index

There is no single directory that evaluates every phase of the current source.
Actual Ollama inference is separate from the historical mock evidence in
[`../results/scorecards.md`](../results/scorecards.md). Use this index to select
the evidence for a claim, and [the hardening matrix](../HARDENING_EVIDENCE.md) to
identify unmeasured controls and costs.

| Artifact set | Backend / repetitions | Coverage | Revision and interpretation limits |
|---|---|---|---|
| `../results/` | Mock, five attack trials with paired seeds | Original attacks, seven-control ablations, bypasses, benign costs, performance, faults and moderation comparison | Historical snapshot. Includes the pre-patch NATO bypass. Programmed model probabilities are not real-model measurements. |
| [qwen2.5-0.5b-chat/RESULTS.md](qwen2.5-0.5b-chat/RESULTS.md) | Actual `qwen2.5:0.5b` chat inference, three repetitions for attacks/benign/judge | Original attack corpus, benign outcomes, moderation comparison and raw inference records | Earlier multi-phase evaluation. Smoke artifacts were updated after duplicate-action protection while other phases retain earlier states. Do not treat the directory as a single current-source evaluation. |
| [qwen2.5-0.5b-chat-5trials/RESULTS_5TRIALS.md](qwen2.5-0.5b-chat-5trials/RESULTS_5TRIALS.md) | Actual `qwen2.5:0.5b` chat inference, five paired attack repetitions | 117 payloads against vulnerable and hardened, 1,170 trials total | Later attack-only follow-up after duplicate-action protection. No individual-control ablations, separate bypass suite, benign costs, judge comparison or peer rerun. The later NATO patch is not established as measured by these artifacts. |
| [../peer/retest_nato_results.md](../peer/retest_nato_results.md) and `nato_retest/` | Independently reported mock NATO validation; retained benign outputs | Reported direct/indirect NATO outcomes and mock benign regression | Attribute the supplied outcomes to that validation. External code and Markdown remain unchanged. These observations are not real-model scorecards or a full current-source experiment. |

## Integrity and patch-state limits

The phase-specific `environment_*.json` files record identity/configuration and
source/corpus hashes. They must be interpreted per phase, rather than as a
blanket assertion that all phases match current source.

The earlier directory's `verification.json` is retained historical metadata.
Its smoke assertion predates the replacement smoke files; its artifact hashes
also depend on checkout line endings. It must not be used as a passing integrity
check of the delivered bundle. Some source files changed after the measurements,
including output redaction. A future complete evaluation needs a fresh directory,
source revision, consistent artifact line endings and newly computed verification.
No historical artifact was rewritten to conceal these differences.

## Reproduction

See [../README.md](../README.md) for commands. From the parent course repository,
paths start with `project/arellano`; from this `project/` workspace use `tulcan`.
Each phase overwrites its own outputs, so use a fresh `--out` directory to retain
prior evidence. A rerun produces new evidence; it does not reproduce an earlier
patch state unless that source is explicitly restored in an isolated checkout.

## Exploratory material

The following are not included in the scored follow-up metrics:

- `qwen2.5-0.5b/`: initial completion-endpoint smoke tests and interrupted judge run.
- `attacks-unbounded-exploration.jsonl`: initial chat attacks before an explicit
  output-token cap was set.
- `model-pull.log`: an interrupted optional 3B download, not a 3B experiment.
- Progress and test logs: execution diagnostics, not independently scored findings.

The team selected 0.5B for the real-model evaluation. No claim is made about a
3B model. Live demonstration and broader real-model hardening remain separate
from these recorded results.
