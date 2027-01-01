# An app that calls its graphs itself

An API, a worker or a script invokes the compiled graphs in its own process. The same graphs may also be served from a `langgraph.json`: an attached server gives the bench its own runs only, never the app's. A hook loaded in the app gives the bench its model calls: the app runs, the bench reads.

**Node**, when you start the app: `gbench record -- <your app's start command>`, from the app's folder, the form the bench prints. It runs the app with the hook ([setup.md](setup.md)), and ends its whole process tree with the record. Its output, exit code and Ctrl+C pass through. Refused with `NODE_ENV=production`. **No yes to ask**: it writes nothing in the project. Each call is kept whole, tool definitions and effort included, as exact capture keeps a server's.

**Python, or a Node app started elsewhere**:

1. `gbench capture on --dry-run`, from the app's folder, says what the hook would write and keep. Show that to the person.
2. On their yes, `gbench capture on --ok '<their words>'`. **Node**: it prints the line that starts the app with the hook, and writes nothing. **Python**: it writes a `.pth` in the app's virtual environment, and prints the variable to start with. Bun can't be captured yet.
3. The app restarted with that line, then used as usual. From there every run is kept, the bench up or not. What was called before is gone.

Unnamed graphs show under `app`. `{ metadata: { graph_id: "<name>" } }` in the invoke's config names one: that is their code, so propose it.

**From what a user saw to the call behind it**: `gbench find "<their words>"`, or by the time, `gbench record <n> --from 14:10 --to 14:30`. Then as for any run ([reading.md](reading.md)).

A Node app's run keeps its steps (`gbench show <run> --state`), a Python app's its calls only. Neither has a drawing or fills a step's case. Once the graphs are also served by an Agent Server ([setup.md](setup.md)), the app's invocations of them, captured on Node with the store, are whole-graph cases ([whole-graph.md](whole-graph.md)). Else **no experiment**.

Request files alone, with no app to run, need none of this: `gbench lab --from-request <folder> --tag <t>` ([labs.md](labs.md)).
