# When its answer didn't settle it

- **`@graph-bench/… is not installed`, again and again.** npx keeps a copy that was installed before its other half was there. Delete the one folder under `_npx`, in the folder `npm config get cache` names, that holds `node_modules/graph-bench`, then the same line. Outside npx, the bench's own reason: `npm skipped optional dependencies? Reinstall without --no-optional / --omit=optional.`
- **Exit 5, no server.** `gbench doctor --url <url>` says why: nothing there, not an Agent Server, the other of http and https, or a graph that failed to import. For that last one, read the server's own console: usually a file its loader can't load, two copies of LangGraph, or a `langgraph.json` outside the package that owns the graphs.
- **A run fails `Anthropic API key not found`.** The bench says `the graph's server has no ANTHROPIC_API_KEY`, in the run's `hint:` and under that server in `doctor`. The person puts it in the project's `.env` (or that server's environment) and restarts the server. Never the key yourself (rule 4): tell them, and do what needs no run meanwhile.
- **`v3 not ready: … its log: <path>`.** The line says what is missing, else the log does. A file git doesn't hold goes under `copy`, a package under `install` ([settings.md](settings.md)).
- **A run was not kept.** The bench was down, and the app ran without the hook: its variables were missing when it started.
- **Over the budget.** The answer gives the line that extends today's. It goes to the person, with what you would do with the money. Without it, the budget starts again at midnight and the same line goes on. Meanwhile, everything that only reads is free.
- **`given before had no end`.** The project's budget dates from before budgets were a day's. Ask for a daily one once, proposing $15: the old amount was a total, never a day's.
- **The API refused.** A rate limit or an overload is tried again by itself. A replay the service failed isn't counted, and the same line sends it again. One that failed in the version's own code counts against that version.
- **This project's bench runs a newer gbench.** It refuses this one. Something else on this machine uses it, so tell the person before any `gbench --stop`.
- **Port 2024 twice.** A JS server listens on `[::1]`, a Python one on `127.0.0.1`: both can hold it. Bare `gbench` says which address it attached.
- **Garbled marks (`Â·`)** in Windows PowerShell 5.1: `[Console]::OutputEncoding = [Text.Encoding]::UTF8`, or `GBENCH_ASCII=1`.
