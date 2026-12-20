# Calls: a run's model calls, one call, one block

Open this to read what a model call was sent and what it answered.

A call is one model call inside a run, addressed `<graph_id>/<run>/<call>` (`0001`, `0002`, …, in run order), and one block of it `<graph_id>/<run>/<call>:<block>` (`research_py/r4/0004:messages[0].content[0]`).

## Read

1. `gbench show <graph_id>/<run>`: the run's calls in run order, the trace: model calls and tool calls only, each marked `capture: exact|stream|state`; whether it was streamed is in `--json` and on the page. Custom events are counted with a pointer to `--client` (`client.md`).
2. `gbench show <graph_id>/<run>/<call>`: the call's header (node, model, timing, tokens, stop reason), its parameters, its context block by block, and its response as the model gave it: one block per content block (text joined from the stream, a tool_use with its input parsed), ending with the stop reason and usage. Where the cached prefix ends is marked on its block, "inferred from token counts" when the markers are not visible.
   The answer is printed whole; the request is cut to `--max`. `--full` keeps the request whole.
   `--read <path,…>` prints values at paths (`--read usage`).
3. `gbench show <graph_id>/<run>/<call>:response`: the answer's text alone, whole. `:system`: the system prompt, whole. On a lab try, `v:<variant>/t:<n>:response` gives its answer; `:system` is refused there.
4. `gbench show '<graph_id>/<run>/<call>:<block>'`: that one block whole.

Quote a block address: its brackets mean something to the shell.

## Find and copy

- `gbench find "<text>"`: from a sentence to its call. Lists the calls whose answer holds the text or, when none does, those whose request does; case and line breaks do not matter. It searches the newest recording; `--in <n>` another one, `--in <graph_id>/<run>` one run. Its `next:` line opens the first hit.
- `gbench show '<call>[:<block>]' --find '<words>'`: the blocks holding the words, as `resend --patch` takes them.
- `gbench show '<call>:<block>' --up-to`: the context up to that block as `{headers, body}`; `--check` says whether it is sendable, `--out <file>` writes it.

Every call carries `capture: exact|stream|state` (text and `--json`): `exact` is recorded by exact capture (`setup.md`), `stream` is rebuilt from the server's stream (tools, `tool_choice`, thinking unknown), `state` is an outside run's call read from its state (no request). An `exact` call has its request as sent (system, messages, tools with their definitions, `tool_choice`, thinking, effort, every cache marker) and its response as received; cost and cache read its usage and real cache markers.

## What a call cannot show without capture

The stream does not carry a call's tool definitions, `tool_choice`, thinking or effort; the call says so and lists the tool names seen in its tool_use blocks. A run another client started has its calls as the state keeps them: usage, answer, and in Python the model; no request. Calls made outside LangChain (a provider's SDK in a node) cannot be seen; `gbench doctor` says so.

Next: their cost and cache, `cost-cache.md`; working one call, `labs.md`. Flags: `gbench show --help`.
