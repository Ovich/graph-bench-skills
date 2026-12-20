# Troubleshooting: unreachable, refused, another version

Open this when a verb exits 5 or 2 and its answer did not settle it, or the bench behaves as an older one.

## Unreachable (exit 5)

`gbench doctor --url <url|port>` says why:

- nothing answered: the server is not started, is reloading, or one of its graphs failed to import (see its console);
- it answers but not as an Agent Server;
- the other scheme (http or https) answers: use that URL;
- unhealthy: restart the server in its project.

Once the server answers, run bare `gbench`: it sees the server come back.

## Refused (exit 2)

The answer says why and the form that works. Common ones: JSON given inline that does not parse (give it with `--input-file`, `--value-file` or `-`), a bare `@` read by PowerShell (quote it, `contract.md`), a call number the run does not have, a paid send with no budget or over it (the answer gives the line that raises it, for the person), files not committed in the folder `try` was given. Run `gbench <verb> --help`; never guess a flag.

## An instance from another version

An instance started by an older or newer bench keeps running and answers the new CLI. When answers look wrong for this version, or a verb it should know is refused: `gbench --stop` from the project's folder, then `gbench <server url>` to start again (rule 6). `--stop` also ends an instance that no longer answers.

## Nothing was kept

A run that says `not kept: recording: off` happened on the server but the bench kept nothing: ask the person to press Record on the page (`setup.md`), then run again.

In an app project, no run at all means recording was off, or the app was not started with the hook's variables (`app-projects.md`).

## A send refused by the API

A sample refused by the API shows the API's own error (`<status> <type>: <message>`). A rate limit (429) or overload (529) is retried up to 3 times by itself; a try still failed is counted as failed. A replay that failed on the service is not counted, and the same line sends it again; one that failed on the version's own code counts against it.

## A version is not ready

`v3 not ready: …; its log: <path>`: read the log. A missing package or file is usually its install or a copied file (`setup.md`, *gbench.json*).

## The project is not served, or a graph failed to import

`gbench doctor` lists the `langgraph.json` problems (a missing file or export, a graph id, Python's `dependencies`). A server that does not answer is often a graph that failed to import: the person reads the server's own console. The README's *Connect your project* lists the usual causes (a loader for non-JS imports, one LangGraph copy, monorepos).

## Two servers on port 2024

A JS server listens on `[::1]`, a Python one often on `127.0.0.1`: both can hold port 2024. The brief prints the address it attached; serve each project on its own port when two run at once.


## Marks garbled (`Â·` for `·`)

The bench prints UTF-8, piped or not, so that the block for the person reaches the chat as the page shows it. Windows PowerShell 5.1 reads a pipe in its codepage: set `[Console]::OutputEncoding = [Text.Encoding]::UTF8` in that shell, or `GBENCH_ASCII=1` for plain ASCII marks.
