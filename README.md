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

## Concepts

Five ideas govern everything in this repo; the tools are just their enforcement.

- **The run-manifest is the only door into the ledger.** A manifest is a neutral
  JSON record of one harness execution: which eval, which model snapshot, which
  runs, what each scorer counted, and where the raw logs live. Because belief ids
  derive from the manifest's identity fields (never its content), importing the
  same manifest twice is a detected no-op, and *changing* results under an existing
  run id is a hard error - measurements are immutable; a corrected run is a new
  run id. The harness can be swapped without the ledger noticing.
- **Load-bearing is a human word.** A 4-run x 50-case study produces hundreds of
  scored cases; the graph would drown if each became a belief. Every (run, scorer)
  pair always yields one aggregate observation, but per-case observations exist
  only for cases a human names with `--load-bearing` - the cases a finding will
  actually stand on. The judgment stays upstream; the adapter stays mechanical.
- **The importer never authors.** Out of a manifest come observation primitives,
  nothing else. Cross-ruler agreement, verdicts, and routing guidance are written
  by a human through CB's preflight/adjudicate/import flow. The moment a tool
  emits verdicts, the judgment layer has been automated away.
- **Judges get judged.** An LLM scorer is itself a model that can be wrong, so the
  house methodology (`method:c8`, m-judge-validation) refuses any finding whose
  LLM-judge observations lack a human-agreement record. `sample_judge_validation.py`
  produces that record: it samples judge decisions into a sheet, a human scores
  them blind, and the computed agreement/kappa becomes the citable artifact.
- **Synthetic data wears a uniform.** Anything produced under `mockllm` (or any
  test data) is `fixture`-tagged automatically and forever - honest provenance,
  so the ledger's test scaffolding can never be dressed up as a finding later.

One more floor worth knowing: a verdict must cite at least **three distinct runs**
(`method:c7`, m-runs), with no escape hatch - one run of a nondeterministic system
is an anecdote, and two disagreeing runs give no way to tell signal from noise.
That is why `run.sh` defaults to R=3 repetitions per condition: results that cannot
clear the floor are not weaker verdicts, they are observations or exploratory
guidance, and the kind system handles them as such.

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
