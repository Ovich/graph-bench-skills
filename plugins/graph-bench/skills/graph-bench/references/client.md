# Client: what came in, what the graph streamed out

Open this to see a run's exchange with its client: the input it received, and what its nodes sent out through LangGraph's custom stream (`get_stream_writer()` / `config.writer`): status rows, progress, partial text, UI changes. Read from the records, never live.

## Read

- `gbench show <graph>/<run> --client`: IN (the run's input; a resume is not recorded), OUT (each custom event in order: `+s` from run start, `node@step`, kind, a one-line summary), then the run's final output. Text events of one node and step are joined into one row; progress reads `n/m · item`, repeats folded.
- `--kind <k,…>` keeps those kinds. `--json` for parsing. `gbench show <graph>/<run>/client/out/<n>`: one event's payload whole.
- `gbench show <graph>/thread:<id> --client`: every turn's exchange.

## Changes and their state writes

An event whose kind is `change` is linked to the state write it reflects (`→ state write questionBank@24`), matched by name (dots and case ignored) or by the channels the same node wrote at that step. `⚠ no state write` names what it looked for: either the change is not stored by design, or it was lost. Check which before reporting it as a bug.

The summary of an event is generic: its `kind`, a nested object's `kind`, and a count of its first list. Payloads are the app's own; read one whole when the summary is not enough.

Next: the trace of model and tool calls, `calls.md`; the state a change should match, `state.md`.
