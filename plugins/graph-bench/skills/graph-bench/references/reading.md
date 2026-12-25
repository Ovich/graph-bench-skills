# Reading a run

Every line of an answer carries an address you can give back to `gbench show`. Start from the question, then follow `next:`.

| The question | Start with |
|---|---|
| Which call wrote this sentence? | `gbench find "<the words>"`, in the newest recording. Another: `--in <n>`, from `gbench record` |
| What happened in this run? | `gbench show <graph>/<run>`: its model and tool calls, in order |
| What was this call given, what did it answer? | `gbench show <graph>/<run>/<call>`. Its answer alone, its text or the tool calls it asked for: `:response`. Its system prompt: `:system` |
| Where did this value come from? | `gbench show <graph>/<run> --find '<text>'`, then `--changed <path>` for every step that touched it |
| What did this run change? | `gbench show <graph>/<run> --state`. An app's run keeps no state: its calls' `:response` |
| What differs from the call before? | `gbench show <graph>/<run>/<call> --context-diff`, or `--against run` |
| What did the app receive? | `gbench show <graph>/<run> --client` |
| What did it cost, and where? | `gbench show <graph>/<run> --cost` |
| Why did the cache write instead of read? | `gbench show <graph>/<run> --cache` |
| What did a whole thread do? | `gbench show <graph>/thread:<id>` |

`gbench show --help` narrows each of them.

## From a wrong sentence to its cause

1. `gbench find` gives the call that wrote it, or the one that was given it.
2. Read what that call was given. If the mistake is already there, it comes from before: `--find` the words in the run's state, and go back to the step that wrote them.
3. If what it was given is right, the cause is in the prompt or the model. Ask the call itself, as a lead and never as proof: [labs.md](labs.md).

Say the cause to the person with the words that show it, from the call.

## Two runs, one costs three times the other

Compare their `--cost`, node by node: more calls, longer ones, or the same ones written to the cache instead of read. `--cache` names the cause of each write: the first write of a prefix, a prefix that changed, two parallel calls writing the same one.

## What a run can't show

Each call says how it was seen:

- `exact`: as sent and received, by exact capture ([setup.md](setup.md)).
- `stream`: rebuilt from the server's stream. Tool definitions, `tool_choice`, thinking and effort are unknown.
- `state`: a run another client started, read from what its thread keeps. No request, and in JS no model name, so no price.

A run made with neither the bench nor the hook is gone: say so, and run it again with one of them.

In `--client`, `⚠ no state write` beside a change means that what the client was told is not in the state. It may be meant so: look before you call it a bug.
