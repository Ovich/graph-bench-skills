# Setup: start, attach, the page, recording, the key, gbench.json, doctor

Open this when the first call does not settle it: a server to attach or check, recording, exact capture, the key, or a project with needs of its own.

## Start

From the LangGraph project's folder:

1. Bare `gbench`: starts this folder's instance (or joins it) and prints the page's address and the brief.
   - **A server already runs from this checkout**, on any port: its graphs are attached, and the brief says so. Several: they are named, attach the one you work on. Another checkout's is never attached. None: one that answers on port 2024 (`127.0.0.1` or `[::1]`) is, while yours is the only checkout in use.
   - **`its folder not known`**: a Python server on Windows does not tell where it was started; attach it by its address if it is this project's.
   - **Nothing served yet, a `langgraph.json` found** (this folder, up to the git root, or the only one below the project's folder): the brief names its graphs and prints the exact start command as `next:`. Serving is the person's: tell them the command. Start it yourself, in the background, only when the person says yes; the server takes its key from the project's own `.env`, never from your shell. The bench attaches by itself once the server answers.
   - **Several servers named**: the project holds more than one `langgraph.json`; attach the one you work on, or run from its folder.
   - **No `langgraph.json`**: the bench reads the folder as an app project. If the app invokes its graphs in its own process, go to `app-projects.md`. To serve the graphs with LangGraph's Agent Server instead, propose the fewest files that do it, and write them only on the person's yes: a module exporting the compiled `graph`, and beside it a `langgraph.json`, `{ "node_version": "20", "graphs": { "agent": "./src/graph.ts:graph" }, "env": ".env" }` for JS, `{ "dependencies": ["."], "graphs": { "agent": "./src/graph.py:graph" }, "env": ".env" }` for Python.
2. `gbench <server url>`: attach a server by its address, one on another machine or in a container too.

One project and one instance for every checkout of a git repository; run every verb from the checkout you work in. Runs, labs and experiments are shared; the attached server, the recording switch, `@last` and `--stop` are your checkout's own. Each checkout's own server is attached by itself. A copy outside git is a project of its own. The instance stops by itself once unused.

## Recording

The bench keeps nothing until recording is on. One switch covers every graph your checkout runs: `gbench record`, or the page's Record button (the sonar dot), which switches every checkout in use.

- `gbench record`: whether the bench records, and the recordings, newest first. The brief says `recording: off` too.
- When it is off and the work needs runs kept: tell the person, and ask them to press Record on the page. `gbench record on` only on their word, which a goal that needs conversations asks for once, at the start.
- `gbench record off` closes the recording (a run still running is cut there). The person can stop it at any time; stopping the bench, or your checkout's use of it, leaves it open and on hold: your checkout's next command goes on with it.
- `gbench record <n>`: one recording's runs, one per line, by graph then thread: start time, status, calls, and for an app's run the nodes it went through. `--from HH:MM[:SS]` and `--to HH:MM[:SS]` (local time) keep only the runs active in that window.

## Attach

- `gbench attach <url>`: attach another Agent Server's graphs.
- `gbench attach <graph_id> <url>`: re-point one graph to another server.

## Exact capture (opt-in)

Without it, a call is read from the server's stream: no tool definitions, `tool_choice`, thinking or effort, and labs are approximate. With it, every model call is recorded byte for byte inside the server's own process.

- `gbench capture`: status. `gbench capture on`: shows exactly what it adds (Node: `NODE_OPTIONS` and `GBENCH_CAPTURE_DIR` lines in the server's env file, merged with an existing `NODE_OPTIONS`; Python: a `.pth` file in the project's venv and the `GBENCH_CAPTURE_DIR` line) and the "what it captures" text, then asks. Run it only on the person's yes, and show them that text; pass `--yes` only on their word. Restart the server afterwards.
- `gbench capture off` removes exactly what `on` added. `gbench capture --dry-run` shows one record as it would be stored, the key redacted.
- The hook records only model API calls, keeps an allowlist of headers (the key is never written), writes only to this folder's instance home, makes no network call, and does nothing in a process without `GBENCH_CAPTURE_DIR` or when `CI` is set. Development servers only.
- `gbench doctor` says per server: `capture active`, `capture on · no graph call yet`, `capture bypass: <reason>` or `capture off`, and `key redacted: yes`.
- Captures are kept 7 days (`gbench capture --retention <days>`); `gbench purge [--all|<graph>|<graph>/<run>|<graph>/thread:<id>]` deletes them: everything, one graph, one run, or one thread's runs. `gbench purge --older-than <n>m|h|d|w` deletes whole recordings older than that.
- **Captured requests hold the project's prompts and its users' data.** Reading a call brings that text into your context, and so to your model provider: read only what the work needs, and say so to the person when the data may be sensitive.

## Doctor

`gbench doctor [--url <url|port>]`: a server's state, language and graphs, the instance, and the project's `langgraph.json` checks with what to change. Run it when the brief says nothing is attached, or a server reads unreachable or unhealthy (then see `troubleshooting.md`). Once a day it asks npm for a newer version, and says so: keep to the version this skill names.

## The page

The address `gbench` prints, `http://localhost:<port>/`, opens the person's page: the graph, its runs, every call, cost, cache, labs and experiments. It has no token and stays the same on every start, unless another program took its port: the answer then says `the bench moved to <port>`.

**Open it for the person**, at your first `gbench` in this project's folder in the conversation, whether it started the instance or joined it:

1. Take the address on the `page <address>` line, without a trailing `(joined)`; never the index's. When the line is there, open it even if the command exits 5. When another verb came first and printed no address, run bare `gbench`.
2. Open it:
   - Windows, from PowerShell or Git Bash: `powershell.exe -NoProfile -Command "Start-Process '<address>'"`
   - macOS: `open '<address>'`
   - Linux, with `DISPLAY` or `WAYLAND_DISPLAY` set: `xdg-open '<address>'`
3. Give the same address as a link in chat, in one line.

Do it once: not on later verbs, nor after a restart. If the port moved, give the new link. A subagent never opens it; it reports the address to the session that talks to the person.

Over SSH, in a container or in CI, or when the open fails: give the link only, say the page was not opened, and go on. The page listens on 127.0.0.1, so over SSH the person needs a port forward (`ssh -L <port>:localhost:<port> <host>`).

Every project on the machine is listed at one index, `http://localhost:4174` (`GBENCH_PORT` moves the index alone; each project's page keeps the port its folder gives it): each project's page, its app data path and size, and a "purge older than" control. Any verb starts it; `gbench projects` prints the same list, `gbench hub stop` stops it.

## gbench.json, all optional

Versions are served by the bench itself, from copies of its own. Without this file each copy gets the packages of the project's lockfile (npm, pnpm, yarn, bun, uv, poetry or `requirements.txt`), is served by `langgraph.json`'s dev command, and the env file it names is copied in. Only when that isn't enough, the nearest `gbench.json` up from the project's folder says the rest:

```json
{
  "versions": {
    "install": "npm ci",
    "serve": "npx @langchain/langgraph-cli dev --port {port} --no-browser",
    "copy": [".env", "fixtures/private"]
  },
  "replay": { "writer": { "requires": ["configurable.user_id"] } }
}
```

- `install` replaces the lockfile's own; it runs each time the bench's copy is switched to another commit. `{port}` in `serve` is the free port the bench picked.
- `copy`: files git does not hold, taken from the checkout the line is typed in, else whole from another one, which the answer names. They are never shown, and never put in your folder.
- `replay.<graph>.requires`: what a recorded run must hold to be replayed. A run without it is refused, before anything is spent.

It sits in the person's repository: write it on their yes.

## The key

Only `gbench resend` and `gbench why` send to the API themselves. They use `GBENCH_ANTHROPIC_API_KEY` (and `GBENCH_ANTHROPIC_BASE_URL`, default `https://api.anthropic.com`) from the shell that runs the send, carried with that send only; the bench holds no key and never reads `ANTHROPIC_*`. The person sets it in that shell; you never set, write, print or ask for it (rule 1). Runs, replays and reads need no key: the graph's own model calls use its server's environment, and judges run on the person's subscription.

## Stop

`gbench --stop` from your checkout, when it is asked of you or another version of the bench runs (rule 6): the instance ends once no other checkout uses it, else the answer names who does. It also ends an instance that no longer answers.

Flags: `gbench --help`, `gbench attach --help`, `gbench doctor --help`, `gbench record --help`.
