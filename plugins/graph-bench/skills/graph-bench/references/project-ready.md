# Is this project ready for gbench

The code is theirs: propose each fix, change nothing without their yes (rule 1).

**Rate findings against what the person wants.** Watching runs needs a served graph and calls the bench sees. An experiment needs the rest, in its workflow only: elsewhere a blocker is advice. **Fix that workflow, not the architecture**: routing all outside data through the store is the person's call.

Severity: **blocks**, refused or replayed wrong. **degrades**, shows or proves less. **advice**, smoother.

## What the bench says itself

Run these first, and after one recorded run. Never guess what they report.

- `gbench doctor`: a failed import, `capture bypass: <reason>`, a Node too old for store capture.
- `gbench show <graph>/<run>`: each call `exact`, `stream` or `state`. One in the code and not in the run is invisible.
- `gbench show <graph>/<run> --store`, with store capture: its seed, store calls, misses, outside traffic and `not hermetic`.
- `gbench start <file> --dry-run`, free: per case, what can't be replayed and why.

**Its silence proves little**: outside reads are warned over new connections and HTTP only, never a warm pool, a cache or a file.

## The checks

Search the modules `langgraph.json` names and what they import. Links are Python's: `javascript` for `python` in JS.

**1. Outside data beside the store, or the store in a global** · reads degrade, writes block
- Find: `rg -n "fetch\(|axios|httpx|requests\.|prisma|drizzle|sqlalchemy|psycopg|redis|mongo|readFile|open\("` in nodes, module-level maps they fill, a store built at module level.
- Hurts: a replay reads today's world, so versions are judged on data that moved, and writes run again. A store in a global escapes the private one a replay gets.
- Fix: the store as the one door, a custom store over their database, `compile({ store })` in the app, `runtime.store` in nodes. A namespace keyed by the run's thread or run id is seedable through its placeholder ([whole-graph.md](whole-graph.md)). [Stores](https://docs.langchain.com/oss/python/langgraph/stores)

**2. Workflow not servable alone** · blocks
- Find: its entry under `graphs` in `langgraph.json`.
- Hurts: cases replay on a served graph only.
- Fix: a module exporting the compiled workflow ([setup.md](setup.md)). [Structure](https://docs.langchain.com/oss/python/langgraph/application-structure)

**3. Graph not named** · blocks, in an app that runs its graphs
- Find: `compile(` with no `name`, and no `metadata.graph_id` at the invoke.
- Hurts: its runs land under `app`, never as cases.
- Fix: `compile({ name: "<id>" })`, Python `compile(name="<id>")`, its `langgraph.json` id.

**4. A subgraph run inside a node** · blocks, when a step inside is worked on
- Find: `.invoke(`, `.stream(` or `.ainvoke(` of a compiled graph in a node.
- Hurts: its calls sit two levels down, beyond step cases. A node that only runs graphs calls no model, and is refused as the step.
- Fix: the compiled subgraph as a node, sharing the parent's state keys. Schemas that differ: serve it alone (check 2). [Subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs#add-a-subgraph-as-a-node)

**5. The clock read in a node** · degrades
- Find: `rg -n "Date\.now|new Date\(|datetime\.now|date\.today|time\.time"` in nodes and prompt builders.
- Hurts: a replay days later puts another date in the prompt, and judges compare that.
- Fix: one `now(config)` reading `configurable.gbench.at`, the recorded start a replay gets, else the real clock. [Nodes](https://docs.langchain.com/oss/python/langgraph/graph-api-nodes)

**6. Model calls it can't see** · degrades
- Find: provider SDKs called directly (`new Anthropic(`, `openai`), model endpoints in `fetch`, `requests`, `aiohttp`, calls from background tasks.
- Hurts: the stream shows LangChain chat models only, exact capture Anthropic calls through `fetch` or `httpx` inside a run. Others have no cost, no lab.
- Fix: a LangChain chat model in the node. **Python under 3.11, async**: pass the node's `config` to `ainvoke`, or the call leaves the run. [Streaming](https://docs.langchain.com/oss/python/langgraph/streaming)

**7. Stored data with no version stamp** · advice, until a stored shape changes
- Find: no `dataVersion` in `gbench.json`, migrations that change stored shapes.
- Hurts: older cases replay against code expecting the new shape.
- Fix: a `dataVersion` in `gbench.json`, bumped with each such change ([setup.md](setup.md)).

**8. A real effect with no stub** · blocks
- Find: `rg -n "nodemailer|sendgrid|smtplib|stripe|twilio|slack|webhook|INSERT|UPDATE"`.
- Hurts: recording runs it for real, and replays run the steps under `safe to replay` again, a whole graph's every step.
- Fix: the step writes the effect as an item of an outbox namespace in the store, and a worker outside the graph performs it. With store capture (check 11) a replay's store is private, so nothing goes out, and a whole graph's judges read the intended effect among the store's changes. A step case's replays read an empty store, and their judges the step's output alone. Without store capture, Python included, the replay writes the store its server is configured with: the real one when that is their database. Where that can't be done: the effect in its own last node, behind an adapter stubbed when `configurable.gbench.replay` is set, keyed for idempotency. [Fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance)

**9. What the import needs** · blocks
- Find: clients built at module level, secrets fetched at import, files `git check-ignore` names, two versions in `pnpm why @langchain/langgraph`.
- Hurts: the graph fails its import on a version, which holds the commit and the env file only.
- Fix: keys in the env file `langgraph.json` names, clients made on first use, untracked files under `copy` ([setup.md](setup.md)), one LangGraph through `overrides`. [CLI](https://docs.langchain.com/langsmith/cli)

**10. Values that aren't data in state or input** · blocks, for that step
- Find: functions, clients, class instances or `Map`s in state, input or `configurable`.
- Hurts: a recording keeps JSON. A function in state is gone at replay.
- Fix: data in state (an id, the text), the function rebuilt in the node. [State](https://docs.langchain.com/oss/python/langgraph/graph-api-state)

**11. Node too old for store capture** · degrades
- Find: `node --version` where server and app start.
- Hurts: under 22.15 (23.5 on 23), no store capture: no whole-graph case on a graph with a store. Bun runs no hook, Python no store capture yet.
- Fix: Node 22.15+.

## The report

The verdict per use first, then two or three blockers in a table. Mark each finding seen by the bench or read in the code.
