# App projects: graphs an app runs in its own process

Open this when the folder has no `langgraph.json`, above or below, and the app (an API, a worker, a script) invokes its compiled graphs itself.

Only request files, no app to run? Nothing here is needed: `gbench lab --from-request <folder> --tag <t>` brings them in (`labs.md`).

There is no server to attach: the capture hook, loaded in the app's process, gives the bench its model calls. The bench starts no run here; the app does.

## Set it up

From the app's folder (the one with its `package.json` or Python project file):

1. `gbench capture`: what the hook needs here, without turning it on. Show it to the person, with what capture holds (`setup.md`, *Exact capture*), and go on only on their yes: in an app project `capture on` does not ask again.
2. `gbench capture on`:
   - **Node**: prints the start line per shell (PowerShell, cmd, bash), with `NODE_OPTIONS` and `GBENCH_CAPTURE_DIR` before the app's own start command. Nothing is written in the app.
   - **Python**: writes a `.pth` file in the app's virtual environment; the app is then started with the `GBENCH_CAPTURE_DIR` it prints.
   - **Bun**: not supported yet.
3. Recording on, on the person's word (rule 5): calls made before it are not kept.
4. The app is restarted with that line, then used as usual.

Name each graph where the app invokes it: `{ metadata: { graph_id: "<name>" } }` in the invoke's config. Runs with no name show under `app`. This edits the person's code: propose it first.

## Read

One invoke is one run; a graph invoked inside another stays in the outer run, its nodes shown as `<graph> › <node>`.

- `gbench`: the latest run. `gbench record <n>`: a recording's runs with their times and nodes; `--from`/`--to` narrows to the minutes the person was testing.
- `gbench find "<text>"`: from a sentence seen in the app to the call that wrote it.
- `gbench show <graph_id>/<run>`, then its calls (`calls.md`), cost and cache (`cost-cache.md`) and labs (`labs.md`), as for any run.

An app's run has calls only: no graph drawing, state, checkpoints or client events, and `run`, `resume` and `--node` need an Agent Server. So do experiments: a case is a node's recorded input and state, replayed on each version's own Agent Server (`replay.md`, `versions.md`); an app with no `langgraph.json` and no `versions.serve` in `gbench.json` has no server to replay on.

## Turn it off

`gbench capture off` removes the `.pth` file (Python). For Node, drop the two variables from the app's start.

Flags: `gbench capture --help`, `gbench record --help`, `gbench find --help`.
