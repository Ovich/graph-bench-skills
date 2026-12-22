# Running a graph

**A run is for real.** Every step runs, and one that sends an email, charges a card or writes to a database does so. Read the steps before you run a graph you don't know. Where one does, the person's yes names it, or the run stops before it: `--interrupt-before <step>`.

And it is kept only while recording is on ([setup.md](setup.md)): with it off the run is paid, and lost.

1. `gbench show <graph> --input-example` gives a first input: a kept run's, else a skeleton to fill, each required field typed.
2. `gbench run <graph> --input-file <path>`, or `--input -` for stdin. It waits up to 90 s.
3. Still running, exit 3: `gbench wait <graph>/<run>`. Never the same `run` again: that starts a second one.

A first message for a graph that takes messages:

```sh
printf '%s' '{"messages": [{"role": "user", "content": "<text>"}]}' | gbench run <graph> --input -
```

```powershell
'{"messages": [{"role": "user", "content": "<text>"}]}' | gbench run <graph> --input -
```

- **It spends on the person's server.** Once a graph has had a run that cost something, the next one needs a budget. The words to send are theirs, unless the task gives them or you record for an experiment they agreed to.
- **The next turn of a conversation**: `--thread '@last'`, or a thread's id.
- **One step alone**: `--node <node> --input-file <its input>`, with `--continue` to run on to the end. A step inside a subgraph needs that subgraph in `langgraph.json`.
  A node that calls `interrupt()` waits there, on Python as on JS: exit 6, then `gbench resume`. Read the wait through gbench, not the server's `/threads/<id>/state`: on Python a goto's interrupt shows only in the thread's `interrupts`.
- **Settings the graph needs** (`configurable`): `--config-file <path>`. `'@last'` takes the last run's.
- `--label <name>` names a run, which makes it easier to find than `r12`.
- **On a store state of your own**, never the person's store: `--seed <file|run>`, with `--thread <uuid>` for the thread id it gets: the server takes a UUID only, any other id is refused before anything is sent ([whole-graph.md](whole-graph.md)).

**Exit 6, the run waits for an answer**: `gbench show '@interrupted'` shows what it asks, `gbench resume <graph>/thread:<id> --value <answer>` gives it. The answer is the person's when it approves something.

**Exit 4, no progress**: the run stopped moving. Read it with `gbench show <graph>/<run>`, and look at the server's own console.

**A seeded run that throws** answers `failed on the original's server: <error>`, exit 1, with `its server's log: <path>`: the bench's server, not the person's. Seeded runs keep their input, state and output, labelled `seeded`.
