# When its answer didn't settle it

- **`@graph-bench/… is not installed`, again and again.** npx keeps a copy that was installed before its other half was there. Delete the one folder under `_npx`, in the folder `npm config get cache` names, that holds `node_modules/graph-bench`, then the same line.
- **Exit 5, no server.** `gbench doctor --url <url>` says why: nothing there, not an Agent Server, the other of http and https, or a graph that failed to import. For that last one, read the server's own console: usually a file its loader can't load, two copies of LangGraph, or a `langgraph.json` outside the package that owns the graphs.
- **`v3 not ready: … its log: <path>`.** The line says what is missing, else the log does. A file git doesn't hold goes under `copy`, a package under `install` ([setup.md](setup.md), gbench.json).
- **Exit 3 again and again.** The answer says what it waits for. A count that moves (`judging v2 · 40 of 72 judgments`) is work under way: the line again. Stuck on the judges, for `start`, `try` and `finish`: launch the judging agent again beside the line, if the last one ended. The same reason a second time, nothing moved, is no accident: stop, and say it.
- **A run was not kept.** Recording was off, or is off in this checkout: each has its own switch. In an app, the hook's variables were missing when it started.
- **Over the budget.** The answer gives the line that raises it. It goes to the person, with what you would do with the money. Meanwhile, everything that only reads is free.
- **The API refused.** A rate limit or an overload is tried again by itself. A replay the service failed isn't counted, and the same line sends it again. One that failed in the version's own code counts against that version.
- **This project's bench runs a newer gbench.** It refuses this one. Something else on this machine uses it, so tell the person before any `gbench --stop`.
- **Port 2024 twice.** A JS server listens on `[::1]`, a Python one on `127.0.0.1`: both can hold it. The brief says which address it attached.
- **Garbled marks (`Â·`)** in Windows PowerShell 5.1: `[Console]::OutputEncoding = [Text.Encoding]::UTF8`, or `GBENCH_ASCII=1`.
