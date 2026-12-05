# Setup: start, attach, the page, the key, doctor

Open this before the first call, or when a server has to be attached, checked, or the key is needed.

## Start

From the LangGraph project's folder, with its Agent Server running:

1. `gbench <server url>` (for example `gbench http://localhost:2024`): starts this folder's instance, or joins the one already running, attaches the server's graphs, and prints the page's link and the brief.
2. Bare `gbench` later: the brief again, with what happened since the last one (runs other clients started, threads interrupted), and a fresh link. With nothing attached it tries `localhost:2024`.

One instance per project folder; run every verb from that folder.

## Attach

- `gbench attach <url>`: attach another Agent Server's graphs.
- `gbench attach <graph_id> <url>`: re-point one graph to another server.

## Doctor

`gbench doctor [--url <url|port>]`: a server's state, language and graphs, and the instance. Run it when the brief says nothing is attached, or a server reads unreachable or unhealthy (then see `troubleshooting.md`).

## The page

The link `gbench` prints opens the person's read-only page: the graph, its runs, every call, cost, cache, labs and experiments. Give it to the person as printed. Each bare `gbench` prints a fresh one-time link; when the person asks for the page again, run it.

## The key

Only `gbench resend` sends to the API. It uses `GBENCH_ANTHROPIC_API_KEY` (and `GBENCH_ANTHROPIC_BASE_URL`, default `https://api.anthropic.com`) from the shell that started the instance. The person sets it before the instance starts; you never set, write, print or ask for it, and never touch `ANTHROPIC_*` (rule 2). Runs and reads need no key: the graph's own model calls use the server's environment.

## Stop

`gbench --stop` from the project's folder, when the work is done (rule 6).

Flags: `gbench --help`, `gbench attach --help`, `gbench doctor --help`.
