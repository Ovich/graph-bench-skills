# Runs: run, wait, resume, show

Open this to run a graph or one node of it, follow a run, resume an interrupt, or read a run.

A run is kept only while recording is on (`setup.md`): with it off, the run happens on the server and the bench says it was not kept.

A run is one execution of a graph, addressed `<graph_id>/<run>`: `r<n>`, its label, or `@last` (`research_py/r2`).

## Run

1. `gbench show <graph_id>`: its server, nodes and edges, its runs. `--input-example` gives a first input; `--read schema` its whole input schema.
2. `gbench run <graph_id> --input '@example'` (or `'@last'`, or JSON): starts a run and waits up to 90 s. In a shell, give JSON from a file (`--input-file <path>`) or stdin (`--input -`), never inline.
3. The exit code says how it ended: 0 done, 1 failed, 3 still running, 6 interrupted.

### When there is no example

`gbench show <graph_id> --input-example` may answer "no example: a messages state needs its first message" (or name required fields with no default). It then writes a skeleton file and prints its path:

**The message is the person's to give**: a run spends on their server. Ask for it, unless the task names it.

**When the message is known**, give the input on stdin with `--input -`, which reads all of stdin as the JSON. A messages state takes its first message as `{"messages": [{"role": "user", "content": "<text>"}]}`:

```sh
printf '%s' '{"messages": [{"role": "user", "content": "<text>"}]}' | gbench run <graph_id> --input -
```

```powershell
'{"messages": [{"role": "user", "content": "<text>"}]}' | gbench run <graph_id> --input -
```

Read the skeleton (or `gbench show <graph_id> --read schema`) only for the shape. The skeleton file lies outside the project, under the bench's home: edit it and run `--input-file <path>` only when you can write there.

**Never start the run until the input is final**: write the input, then run, one command after the other, never side by side.

`--label <name>` names the run. `--case <name>` names the case it runs, for `rates` (default: `--input-file`'s base name). `--interrupt-before <node,…>` or `--interrupt-after <node,…>` stops it there. `--background` returns at once (exit 3). `--config-file <path|->` gives the run's `configurable` (a JSON object), sent and recorded, shown as a `config:` hash; `'@last'` reuses the last run's, and `resume` carries it. While an experiment is open, a run counts in its spend; `--no-exp` leaves it out.

## Run one node

While building a graph, run a node alone without the nodes before it:

`gbench run <graph_id> --node <node> --input-file <node input>`: that one node on the input you give it, stopped after it. `--state-file <values>` writes the thread's values first; `--continue` runs on from the node to the graph's end. It takes top-level nodes only: for a node inside a subgraph, register the subgraph as its own graph in `langgraph.json`, attach it, and run the node there (the refusal's `hint:` says so).

## Continue a thread

`gbench run <graph_id> --thread <thread|run|'@last'> --input -`: a new run on an existing thread (a chat's next turn, a workflow's next step), its state carried over. An interrupted thread is refused: resume it instead. Read the thread with `gbench show <graph_id>/thread:<id>` (`state.md`).

## Wait

`gbench wait <graph_id>/<run>`: wait on a run still running (exit 3), up to `--for` seconds. Exit 4: no progress.

## Resume

A run that exits 6 is interrupted: its thread waits on a resume.

1. `gbench show '@interrupted'`: the threads waiting.
2. `gbench resume <graph_id>/thread:<id> --value <text|json>` (or `--value-file <path>`, `--value -`). Text that is not JSON is sent as a JSON string.

## Read a run

`gbench show <graph_id>/<run>`: its nodes per namespace, its calls, its interrupt or error. `--checkpoints` lists its checkpoints; `--read <path,…>` prints values at paths; `--max <tokens>` caps a long answer.

Runs another client started (the developer's app, Studio) appear too; their calls hold only what the thread's state keeps. A run the bench starts records everything.

Next: a run's calls, `calls.md`; its cost, `cost-cache.md`; grading it, `grades.md`. Flags: `gbench run --help`, `gbench wait --help`, `gbench resume --help`, `gbench show --help`.
