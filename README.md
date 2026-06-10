# bench - the eval execution layer

The lab bench, as a repo. Everything that *runs* evals lives here: Inspect task
definitions in development, the LLM-judge scorers, the adapter that converts native
harness logs into run-manifests, and the toolchain. Nothing here is a finding and
nothing here is a record.

The four-repo split, one identity each:

| repo | identity |
|---|---|
| `composable-beliefs` | the ledger framework (Elixir, deterministic, no execution) |
| `belief-collections` | the graph data: `method:`, `toy:`, finding collections |
| **`bench`** (this repo) | eval execution infra: tasks, judges, adapter, venv |
| `evals` | append-only archive of executed evals |

The bench touches the ledger through exactly one contract: the **run-manifest**
(`composable-beliefs/docs/run-manifest.md`). Inspect adapts *to it* via
`inspect2manifest.py`; CB never reads a native log format.

## Setup

```bash
python3 -m venv .venv
.venv/bin/pip install inspect-ai
```

## Layout

- `inspect2manifest.py` - N Inspect `.eval` logs (one per run) -> one version-1
  run-manifest. Mechanical except for one judgment input (`--load-bearing`). Logs
  from `mockllm/*` models force the `fixture` tag (`method:a5`): a mock-derived
  collection must never be mistaken for a finding.
- `smoke/` - the adapter's standing test fixture: a trivial task run 3x under
  Inspect's `mockllm` provider (genuine logs, zero API cost), its manifest, and the
  imported `fxm:` collection. Verify from the composable-beliefs repo:
  `mix cb.verify.collection fxm --registry ../bench/smoke/collections.json`.
- `dag-vs-prose-v2/` - the four-condition isolation study
  (`evals/NEXT_EXPERIMENT.md`) plus the flat-bullets control arm. Conditions `a`/`b`
  verbatim from `evals/purity-test`; review `c` (compounds-as-prose) before the real
  run - its framing carries the specificity-vs-structure question. Nine
  `llm-judge-*` scorers via the grader model role; `sample_judge_validation.py`
  (sample -> human sheet -> kappa) feeds the `m-judge-validation` record.

## Running the v2 study

```bash
cd dag-vs-prose-v2
./run.sh anthropic/<model-under-test> anthropic/<judge-model>   # N=10, R=3 runs/condition
```

then per condition, with your judgment supplying the load-bearing cases:

```bash
../.venv/bin/python ../inspect2manifest.py logs/b/*.eval \
    --eval-id dag-vs-prose-v2-b --out manifest-b.json --load-bearing gen03,gen07
```

then in composable-beliefs: `mix cb.import.eval ... --write` and
`mix cb.verify.collection ...`. The importer emits observation primitives only -
compounds, verdicts, and guidance are authored by a human through the write flow.

## The archive discipline

When a study actually runs for real, its record leaves the bench: copy the exact
task files, conditions, logs, manifest, and report into `evals/<eval-id>/` as a
snapshot. The manifest's `config_digest` pins which bench state produced which
record; the bench's head keeps moving, the archive never does.
