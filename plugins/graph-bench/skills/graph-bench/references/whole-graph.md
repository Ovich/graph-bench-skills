# A whole graph as the case

A whole-graph case is an invocation of a served graph that the hook kept, with the store it read before it wrote: its **seed**. A replay runs every step on a private store seeded from it. Judges read what the final state changed, then the store's changes.

**It needs store capture**: the hook in the process that runs the graph, on Node 22.15+ (23.5 on 23). Python and Bun have none: step cases only. `gbench doctor` says which.

## Keeping cases

- An app: `gbench record --ok '<their words>' <your app's start command>` runs it with the hook, recording on while it lives. Its whole process tree ends with the record. Refused with `NODE_ENV=production`.
- A served graph: its server with the hook ([setup.md](setup.md), exact capture), then recording on.
- `gbench record` alone: the cases kept per served graph, stale ones, tags, store sizes.
- **A state the app hasn't reached**: `gbench run <graph> --input-file <input.json> --seed <file|run>`. It runs on the bench's own hooked server of the original commit, on a private store seeded with the file or a kept run's seed, and keeps the run in the pool. Their project and store stay untouched. It is a paid run like any other.

## The file

`gbench start <graph> '<the person's goal>'` drafts `experiments/<graph>.yaml` from the cases kept, untracked, each value to write a `<fill: …>`. Then `gbench start experiments/<graph>.yaml --dry-run`.

```yaml
  work_on: intake          # <graph> alone: the whole graph, its final state judged
  cases: { from: intake, at most: 24 }
  safe to replay: all
```

- `cases`: `tags: [<key>:<value>]`, `balance: <key>` and `at most: <n>` choose from the pool. Tags come from the project's own program ([setup.md](setup.md), gbench.json): the bench infers none.
- **`safe to replay: all` is a claim**: every step runs again, and only the store is private. A mail, an API write or a database outside the store goes out at every replay. `--dry-run` names what the kept runs reached outside (`its kept runs reached outside: <host>`): stub it first ([project-ready.md](project-ready.md), check 8).
- `--dry-run` names the exact cases it pins, and what can't be replayed and why: stale, outside traffic, a semantic query, an unnamed graph.
- **A reader or a check receives `store`** beside `nodes` and `sources`: `seed`, `changes` (`add`, `edit`, `remove`, with `before` and `after`), `misses`, `ops`. Write a reader when the judges need the intended effect, not the raw changes.

## Reading a replay

`gbench show <version>/<case> --store`: the seed it started on, its store calls, changes and misses, the original's beside it. A **miss** is a read the seed doesn't cover: a get outside its namespaces, a search outside a subtree taken whole, or a semantic query. What the replay read there is not what the real store held. A namespace the answer says `looks shared` is scoped in `gbench.json` with `store.seed`.
