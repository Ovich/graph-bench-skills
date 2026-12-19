# Cases and replay: a node's recorded input, run again on a version

Open this to make an experiment's cases, to replay one, to read a sample, or when a case or a replay is refused.

A **case** is one recorded input of one node: what the node was given (its task input), the run's `configurable`, and when the run started. A **sample** is that node run again on a version's own Agent Server from that input, with every model call it made recorded, priced, its cache read and, when the captured request carries it, its effort. Nothing else of the graph runs, unless you ask it to run on (`--through`).

## Cases from recorded runs

Cases come only from what the graph recorded: record a batch first (`gbench record on` on the person's word, then run the graph on the project's inputs, [runs.md](runs.md)).

```sh
gbench lab --from-runs <graph_id> --node <node> --tag <t>
gbench lab --from-runs <graph_id> --node <node> --call <label> --tag <t>
```

- One case per recorded input of the node, named after the tag, the run and the step (`t-r4-s2`); running the line again adds only what is new.
- `--call <label|*.pattern>` keeps the inputs of runs where that model call ran in the node (its run name, tag or label).
- **Known limit, app-started JS runs**: a run your app starts, captured by the Node hook only, gives its calls the node as their only label (the model's own tags and metadata reach LangChain's callbacks, not the hook). `--call <label>` then matches nothing, and its `next:` says so. Give the calls labels: name the run with the label (`runName`, or the model's `toJSON` id), or record through `gbench run`; or match by `--node` alone.
- `--from-runs <graph_id>/recording:<n>` takes only that recording's runs of the graph; `--thread <id>[,<id>]` only those conversations'. A wrong id is answered with the threads there are and their runs.
- **One subgraph level down**: a node inside a subgraph of the graph is a case too; it replays with the subgraph's state, the subgraph runs on to its end, and only that node's output is kept (the sample says so).
- Each refused input is named, with why, and the others are made: `refused <run>: <why>`.
- Tag the tuning cases and the test cases apart (`--tag draft-tune`, `--tag draft-test`): the wizard takes them as `--cases <t> --test <t>` ([experiments.md](experiments.md)). A verdict needs cases from 6 threads at least, in each tag: the turns of one conversation, or cases of one input, count as one.

`gbench show case <name>`: the node it replays, its recorded input, the run it comes from, the node its state is written as.

## Why a case or a replay is refused

Every refusal comes before any spend, with its cause and a `next:` line:

| Refusal | What it means | What to do |
|---|---|---|
| `recorded run lacks configurable.<key> (replay.<graph>.requires)` | `gbench.json` says the graph needs that key, and the run that recorded the case did not have it | record the run again with that configurable (`gbench run … --config-file`), or drop the key from `requires` if it is not needed ([versions.md](versions.md)) |
| `not replayable: …` | no recorded input of the node, no recorded state before it, or nesting deeper than one subgraph level | record again with recording on; replay a node of the graph or of a subgraph one level down |
| the version's graph lacks the node | the version renamed or removed it | name the node as the version has it, or add the version from another worktree |
| drift: a field of the case is not in the version's state | the version's state schema changed under the case | record the case again on that version, or keep the schema; the answer names the field |

## One scratch replay

```sh
gbench replay <case> --version <v> --dry
gbench replay <case> --version <v> [--through <node>]
```

A scratch sample, outside any experiment: the case replayed once on `<v>` (`original` or an added version), every call recorded, priced and printed. It counts toward the project's cap, never toward an experiment, and is never compared or kept. At most 3 per case and version. Use it to see that a case replays at all, or what a version does with one input, before you spend a round.

- `--dry`: checked and estimated, nothing sent. Run it first.
- `--through <node>`: run on through that later top-level node, so the samples carry what it made of the node's output too (a writer node read through its reviewer).
- `--for <s>`: how long the version's server has to answer (default 120).
- `--unpriced-ok '<their words>'`: the recorded calls name a model with no price; with the person's words, it is sent and counted as $0. Else refused: ask them for the price instead.

## Reading a sample

`gbench show sample exp:<n>/<case>/<version>/<k> [--node <n>]`: each node's output (only the target's when it ran inside a subgraph), then each call: model, effort when recorded, usage, cost, cache. The sample id is the same everywhere: on the page, in `note`, in `golden`, in every exported row.

Next: [versions.md](versions.md) for the versions to replay on, [experiments.md](experiments.md) for rounds. Flags: `gbench replay --help`, `gbench lab --help`, `gbench show --help`.
