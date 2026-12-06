# Setup: start, attach, the page, the key, doctor

Open this before the first call, or when a server has to be attached, checked, or the key is needed.

## Start

From the LangGraph project's folder:

1. Bare `gbench`: starts this folder's instance (or joins it) and prints the page's link and the brief.
   - **A server already answers on port 2024** (`127.0.0.1` or `[::1]`): its graphs are attached.
   - **Nothing served yet, a `langgraph.json` found** (this folder, or up to the git root): the brief names its graphs and prints the exact start command as `next:`. Serving is the person's: tell them the command. Start it yourself, in the background, only when the person says yes; the server takes its key from the project's own `.env`, never from your shell. The bench attaches by itself once the server answers.
   - **No `langgraph.json`**: the project is not served by LangGraph's Agent Server yet. Propose the minimal files (a module exporting the compiled `graph`, a `langgraph.json` naming it, the LangGraph CLI as a dev dependency) as the README's *Connect your project* shows them, and write them only on the person's yes.
2. `gbench <server url>`: attach a server on another address or port.

One instance per project folder; run every verb from that folder. The instance stops by itself once unused.

## Attach

- `gbench attach <url>`: attach another Agent Server's graphs.
- `gbench attach <graph_id> <url>`: re-point one graph to another server.

## Exact capture (opt-in)

Without it, a call is read from the server's stream: no tool definitions, `tool_choice`, thinking or effort, and labs are approximate. With it, every model call is recorded byte for byte inside the server's own process.

- `gbench capture`: status. `gbench capture on`: shows exactly what it adds (Node: `NODE_OPTIONS` and `GBENCH_CAPTURE_DIR` lines in the server's env file, merged with an existing `NODE_OPTIONS`; Python: a `.pth` file in the project's venv and the `GBENCH_CAPTURE_DIR` line) and the "what it captures" text, then asks. Run it only on the person's yes, and show them that text; pass `--yes` only on their word. Restart the server afterwards.
- `gbench capture off` removes exactly what `on` added. `gbench capture --dry-run` shows one record as it would be stored, the key redacted.
- The hook records only model API calls, keeps an allowlist of headers (the key is never written), writes only to this folder's instance home, makes no network call, and does nothing in a process without `GBENCH_CAPTURE_DIR` or when `CI` is set. Development servers only.
- `gbench doctor` says per server: `capture active`, `loaded, no model call yet`, `bypass: <reason>` or `off`, and `key redacted: yes`.
- Captures are kept 7 days (`gbench capture --retention <days>`); `gbench purge [--all|<graph>|<graph>/<run>|<graph>/thread:<id>]` deletes them: everything, one graph, one run, or one thread's runs.
- **Captured requests hold the project's prompts and its users' data.** Reading a call brings that text into your context, and so to your model provider: read only what the work needs, and say so to the person when the data may be sensitive.

## Doctor

`gbench doctor [--url <url|port>]`: a server's state, language and graphs, the instance, and the project's `langgraph.json` checks with what to change. Run it when the brief says nothing is attached, or a server reads unreachable or unhealthy (then see `troubleshooting.md`).

## The page

The link `gbench` prints opens the person's read-only page: the graph, its runs, every call, cost, cache, labs and experiments. Give it to the person as printed. Each bare `gbench` prints a fresh one-time link; when the person asks for the page again, run it. Only a browser opening the page spends the link: a HEAD request or a check without `Accept: text/html` does not.

## The key

Only `gbench resend` sends to the API. It uses `GBENCH_ANTHROPIC_API_KEY` (and `GBENCH_ANTHROPIC_BASE_URL`, default `https://api.anthropic.com`) from the shell that started the instance. The person sets it before the instance starts; you never set, write, print or ask for it, and never touch `ANTHROPIC_*` (rule 2). Runs and reads need no key: the graph's own model calls use the server's environment.

## Stop

`gbench --stop` from the project's folder, when the work is done (rule 6).

Flags: `gbench --help`, `gbench attach --help`, `gbench doctor --help`.
