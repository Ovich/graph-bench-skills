# An app that calls its graphs itself

No `langgraph.json`, and an API, a worker or a script invokes the compiled graphs in its own process. There is no server to attach. A hook loaded in the app gives the bench its model calls: the app runs, the bench reads.

**Node**, when you start the app: on the person's yes to recording, `gbench record on --ok '<their words>'`, then `gbench record -- <your app's start command>`, from the app's folder, the form the bench prints. It runs the app with the hook ([setup.md](setup.md)), and ends its whole process tree with the record. Its output, exit code and Ctrl+C pass through. Refused with `NODE_ENV=production`.

**Python, or a Node app started elsewhere**:

1. `gbench capture on --dry-run`, from the app's folder, says what the hook would write and keep. Show that to the person, and ask for recording in the same message.
2. On their yes, `gbench capture on --ok '<their words>'`. **Node**: it prints the line that starts the app with the hook, and writes nothing. **Python**: it writes a `.pth` in the app's virtual environment, and prints the variable to start with. Bun can't be captured yet.
3. `gbench record on --ok '<their words>'`, the app restarted with that line, then used as usual. What was called before is gone.

Unnamed graphs show under `app`. `{ metadata: { graph_id: "<name>" } }` in the invoke's config names one: that is their code, so propose it.

**From what a user saw to the call behind it**: `gbench find "<their words>"`, or by the time, `gbench record <n> --from 14:10 --to 14:30`. Then as for any run ([reading.md](reading.md)).

These runs have calls only: no state, no drawing, no step case. Once the graphs are also served by an Agent Server ([setup.md](setup.md)), the app's invocations of them, captured on Node with the store, are whole-graph cases ([whole-graph.md](whole-graph.md)). Else **no experiment**.

Request files alone, with no app to run, need none of this: `gbench lab --from-request <folder> --tag <t>` ([labs.md](labs.md)).
