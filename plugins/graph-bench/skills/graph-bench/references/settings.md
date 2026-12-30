# gbench.json, the project's settings

**One file, beside `langgraph.json` or above, for every setting of the project**, a section a subject, each optional, written on the person's yes. `gbench doctor`'s `settings:` line says where it is, or where it would go, which sections it has, and any name the bench doesn't know. One thing stands elsewhere: the key's value ([setup.md](setup.md#the-key): it is never written in the repository).

Versions are served from the bench's own copies. Each gets the packages of the project's lockfile, the server command of `langgraph.json`, and its env file. Only when that isn't enough, `versions` says the rest. The file is found walking up from the served folder and never moves the project: the budget, recording and records stay.

```json
{
  "budget": { "dollars a day": 15 },
  "versions": {
    "install": "npm ci",
    "serve": "npx @langchain/langgraph-cli dev --port {port} --no-browser",
    "copy": [".env", "fixtures/private"],
    "minutes at most": 10
  },
  "replay": { "at once": 4, "minutes at most": 10, "writer": { "requires": ["configurable.user_id"] } },
  "prices": {
    "house-model-7": { "input": 1, "output": 5, "cache_read": 0.1, "write_5m": 1.25, "write_1h": 2 }
  },
  "capture": { "keep days": 14 },
  "lab": { "key": "MY_API_KEY", "base url": "MY_BASE_URL" }
}
```

- `budget`: what may be spent a day. **`gbench budget 15 --ok '<their words>'` writes it: never change it in the file yourself.** The person may, and it counts as it stands. An extension is a day's, and isn't written here.
- `copy` is for files git doesn't hold, the usual reason a version doesn't start.
- `replay.<graph>.requires` names what a recorded run must hold to be replayed.
- `replay: { "at once": 2 }`: replays in flight at most, 8 when not said: the bench starts at 4 and goes up while the model's API answers every one. Lower it when the account's rate limit is shared: the bench already slows down on a 429 or 529.
- `replay: { "minutes at most": 10 }`: how long one replay may run, 5 when not said. Set it when `it ran past 5 min` ends one of a graph that is slow by nature. `versions: { "minutes at most": 10 }`: how long an install, then a server's start, may each take, 5 when not said.
- `capture: { "keep days": 14 }`: how many days captured calls of no kept run stay, 7 when not said.
- `prices`: a model the bench has no price for, or priced otherwise for the person, in $ per million tokens. Never guess one: from the provider's price page, or the person. A model with none stops the line, since the budget couldn't count it. Those in an older `.graph-bench/prices.json` are still read: move them here.
- `lab: { "key": "MY_API_KEY", "base url": "MY_BASE_URL" }`: what the app's env file calls the key and base URL a call lab's Run sends with, when they aren't `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL`. Names, never the values.

The bench reads `gbench.json`, its tags program and the experiment's readers and checks from the working copy: nothing needs committing. Its store keys, for whole-graph cases ([whole-graph.md](whole-graph.md)):

- `"store": { "seed": [["documents", "{userId}"]] }` scopes what a seed takes. A `{<path>}` placeholder is a dotted path into the root invocation's input (`{owner.person}`, `{items.0.id}` for an array index), or `{configurable.<key>}` from its config. Its value counts only as a string, number or boolean. One that resolves to nothing takes the default seed, and `gbench record` says `store.seed <declaration>: <path> missing in N of M runs (default seed taken)`. Recording only observes the app's store: a declared prefix is the one thing the hook lists itself, once per run, and `gbench record` and doctor say `the hook lists <prefix> once per run (declared in gbench.json)`; a write the app made without reading the item first shows `before not read`.
- `"tags": "./case-tags.mjs"`, a program of the project's: `({ input, seed }) => string[]` of `key:value` tags, run once per recorded case. A changed program tags them again. It answers a list and nothing else: another shape, or a program that fails, leaves the case without tags, and the bench says it once: in the brief, in Activity, and on the line that finds no case. `gbench record <n>` shows the tags kept.
