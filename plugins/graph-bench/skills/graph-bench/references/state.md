# State: what the graph's state is, and how it changed

Open this to see a run's or a thread's state: which steps changed which channels, who wrote a value, where a text appeared, whether the state matches its declared shape.

The bench shows LangGraph's own state as data: channels by JSON type, changes as JSON-path diffs ("items added" or "value replaced", as observed), the writer from each task's result. Every answer is bounded and every line carries an address you can paste back into `gbench show`.

## Ask the question you have

- `gbench show <graph>/<run> --state`: first a summary, one line per channel the run changed, ranked: channels in the output schema or read by a node that made a model call first, then input channels, the rest folded as "+N other channels changed" (`--all` lists all N); each line a badge (`+6 messages`, `3 of 26 changed · 1 added`, `text 1.0k → 1.1k`, `2 keys`, `old → new`) and its writer; then the steps, those that wrote nothing folded. `--steps` unfolds every step; `--node <name>` shows one node: what it read and what it wrote. Start here: the summary says where to look, its `next:` names the node that changed the most.
- `gbench show <graph>/<run> --changed <path>`: every step that touched the path, shaped by the value: a list that only grew shows the appended items; a list of objects with ids a table of the added, removed and changed items, only their changed fields (keyed by id, items without one matched by value); a long text its changed sentences; an object its changed keys; a scalar old → new; with its writer. On a thread address it covers every run; there `--since turn:N` answers "not touched since", naming the last writer.
- `gbench show <graph>/<run> --find '<text>'`: the first step and path holding the text.
- `gbench show <graph>/<run> --check [--all-steps]`: mismatches against the declared schema. Exit 0 none, 1 mismatches, 2 no schema.
- `gbench show <graph> --state-schema [--channel <c>]`: each channel's declared type, input/output/internal, description.
- `gbench show <graph>/thread:<id>`: every run of the thread, each with its input, its ranked channels changed, calls, cost and cache; the first run reads "started with N channels" (its seeding). `--channel <c>` gives that channel's log: each write once, with run, writer@step, address and change.
- `gbench show <graph>/<run>/<call> --context-diff [--against run]`: a model call's messages against the previous call of the same node (or of the run, or the thread's previous run).

The summary covers subgraphs too: each channel a subgraph changed, under its parent node, and whether the parent took the change up (`offer_phase › requirements: 2 items changed by judge ×2 → parent: unchanged`). A subgraph seeded from its parent each turn diffs against the parent's value at the end of the previous turn (`vs turn N`), item by item: lists keyed by id (plus occurrence when an id repeats), objects by key. A subgraph's input step is addressed `ns:<node>@input`.

## Addresses

`<graph>/<run|@last|turn:N>/node:<name>/state:<path>`, `<graph>/thread:<id>`, `…/state@<step>[/ns:<subgraph node>@<step>]:<path>`; list items as `[id=<v>]` when the items carry an id. Quote what starts with `@` in PowerShell.

## Size

Answers stop near 16,000 characters and say what was cut; the `next:` lines name the narrower command. `--max <tokens>` and `--full` override. `--json` gives `{address, kind, summary, items, truncated, next[]}`, `next` ranked.

Flags: `gbench show --help`.
