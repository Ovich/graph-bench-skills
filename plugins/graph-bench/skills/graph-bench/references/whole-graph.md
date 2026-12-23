# A whole graph as the case

A whole-graph case is an invocation of a served graph that the hook kept, with the store it read before it wrote: its **seed**. A replay runs every step on a private store seeded from it. Judges read what the final state changed, then the store's changes.

**It needs store capture**: the hook in the process that runs the graph, on Node 22.15+ (23.5 on 23). Python and Bun have none: step cases only. `gbench doctor` says which.

## Keeping cases

- An app: recorded on Node as [app-projects.md](app-projects.md) says.
- A served JS graph: its server started in record form ([setup.md](setup.md)), `--ok '<their words>'` when recording is off. Bare `gbench` finds and attaches it on any port. Stop it by ending that `gbench record` (Ctrl+C, or stopping its background shell): recording stays on until `gbench record off` ([setup.md](setup.md)). `store capture: on` in the brief or `doctor` means a server here loads the hook.
- `gbench record` also lists the cases recorded per served graph, stale ones, tags and store sizes, and `gbench record <n>` each case's tags. One input on one seed is one case, whatever its thread: the newest is kept.
- **A state the app hasn't reached**: `gbench run <graph> --input-file <input.json> --seed <file|run> --label <name>`. It runs on the bench's own hooked server of the original commit, on a private store seeded with the file or a kept run's seed, and keeps the run in the pool. It needs neither the person's server nor recording on, and leaves their project and store untouched. Its spend counts on the budget. With `--background` it answers at once, exit 3: `gbench record` then shows it, as a seeded run has no `wait`.
- The seed file is a JSON array of items, `"key": null` for a namespace taken empty:

```json
[{ "namespace": ["documents", "u1"], "key": "cv", "value": { "text": "…" } },
 { "namespace": ["notes", "u1"], "key": null }]
```

- **A namespace keyed by the run's own thread or run id** names it by placeholder, `"{configurable.thread_id}"` or `"{configurable.run_id}"`: each replay reads its own. A kept run's seed does so already, and `--dry-run` says `store namespace <namespace> is keyed by the run's own id: seeded through its placeholder, each replay reading its own`. `--thread <id>` with `--seed` gives the seeded run that thread id.
- **What a seed holds**: an undeclared touch seeds only what its call returned, a get its item or its absence, a search the items it returned. A prefix declared under `store.seed` ([setup.md](setup.md)) is walked whole at its first touch, up to 2,000 items, past which it says `seed of <prefix> cut at 2000 items`. Declare a namespace a version may search more widely than the original read: the dry run and its miss say `a version's search on <namespace> may need items the original never read: declare it under store.seed`.
- **A store that can't list** seeds only the keys its calls touch, and `gbench record` and the dry run say `store.seed <declaration>: this store can't list, so only touched keys are seeded`. Cases recorded before that are seeded once from their recorded reads, said once: `<n> app cases seeded from their recorded reads`.
- **`hook error ×<n>: <first message>`** in `gbench record`, `doctor` or the page: the hook's own error: the call it concerned went through untouched, uncaptured. Read the first message, and say with your result what it left out. After an upgrade, `gbench record` and `doctor` name a process still on an older hook, `pid <n> runs the hook of <old>; restart it to load <new>'s`: restart that app or server.

## The file

`gbench start <graph> '<the goal>'` drafts `experiments/<graph>.yaml` ([experiment-file.md](experiment-file.md)) from that graph's recorded cases only, untracked, each value to write a `<fill: …>`. The goal you pass is your proposal, under `agent:` as `see`, until the person says it in their words under `person:`. Bare `gbench start` proposes the graph with the most recorded. Then the `--dry-run` line it gives.

```yaml
  work_on: intake          # <graph> alone: the whole graph, its final state judged
  cases: { from: intake }
  safe to replay: all
```

- `cases`: `from:` takes the graph, or a list of `<graph>/<run>`, a label naming a run. `tags: [<key>:<value>]` narrows them, `balance: <key>` spreads a wave evenly over that key's values. Tags come from the project's own program ([setup.md](setup.md), gbench.json): the bench infers none.
- **`safe to replay: all` is a claim**: every step runs again, and only the store is private. A mail, an API write or a database outside the store goes out at every replay. `--dry-run` names what the recorded runs reached outside (`its recorded runs reached outside: <host>`): stub it first ([project-ready.md](project-ready.md), check 8).
- `--dry-run` names the exact cases it pins, and what can't be replayed and why: stale, outside traffic, a semantic query, an unnamed graph.
- A check of a whole graph declares `export const nodes = "*"` ([experiment-file.md](experiment-file.md)).
- **What a reader's `nodes` holds**: the final state as a node named after the graph, `{ node: "<graph>", output: <final state> }`, and each node it declares in `export const nodes`.
- **Without a reader**, a whole graph's judges first read `### store read`: the seed items the pair's runs read, each once, which an output is checked against. **With a reader they read only its text**: it passes on the store items its judges need, the `store.seed` items its `store.ops` gets and searches found.
- **A reader or a check receives `store`** beside `nodes` and `sources`. Write a reader when the judges need the intended effect, not the raw changes:

```js
store = {
  seed: [{ namespace: ["documents", "u1"], key: "cv", value: { … } }],   // the store before the run
  seedNamespaces: [{ namespace: ["documents", "u1"], size: 1 }],
  changes: [{ namespace: ["documents", "u1"], key: "summary", change: "add", after: { … } }],   // "edit" and "remove" carry before
  misses: [],   // reads the seed didn't cover
  ops: [{ step: 2, node: "write", seq: 1, op: "put", namespace: ["documents", "u1"], key: "summary" }],
}
```

- **`--dry-run` runs each reader and check on every recorded case**, free, and says `gives nothing on <n> of <m> as recorded`: a warning, as a recorded run may lack what a replay gives. `start` then tries them on the original's first 2 replays and stops there, nothing more sent, when one gives nothing on both.

## Reading a replay

`gbench show <version>/<case> --store`: the seed it started on, its store calls, changes and misses, the original's beside it. A **miss** is a read the seed doesn't cover: a get outside its namespaces, a search outside a subtree taken whole, or a semantic query. What the replay read there is not what the real store held. A namespace the answer says `looks shared` is scoped in `gbench.json` with `store.seed`. A miss in a namespace keyed by the run's own id says `keyed by this run's own configurable.thread_id`: the seed names it by placeholder, no widening helps.
