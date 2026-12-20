---
name: graph-bench
description: Use when working on a LangGraph project, served by an Agent Server or run inside an app's own process, and you need to see what a graph does at the model-call level - run a graph and watch the run, read each model call's full context and answer, what a run cost, what the prompt cache read or wrote and why - or to make one of its steps better and know that it is - an experiment you run on your own, its recorded conversations replayed on versions of the code and judged blind, within the project's budget. Also when the person asks for graph-bench or gbench, or for a page to watch the runs. Not for writing or deploying the graph itself, LangGraph Studio, LangSmith tracing, or projects without LangGraph.
---

# graph-bench

graph-bench is a local bench for LangGraph apps, Python or JS. It attaches to a running Agent Server by URL, records its runs down to each model call, with its cost and its cache, and tells whether a change of the code is better: recorded conversations are replayed on each version, and judged blind beside the original. You drive it with `gbench`; the person looks at a page when they want.

## The command

Every `gbench …`, here and in the bench's own answers, is run as `npx -y graph-bench@0.2.0 …`. Node is all it needs. The first call, from the folder holding `langgraph.json`:

```sh
npx -y graph-bench@0.2.0 http://localhost:<port>
```

It starts or joins the project's bench, attaches the server, and prints the page's address and a brief. With no `langgraph.json`, the app runs its graphs itself: read [app-projects.md](references/app-projects.md).

Three rules replace a manual:

1. **`start`, `try`, `finish` and `judge`: the same line again continues**, nothing sent twice, whatever interrupted it. Any other line typed again does it again: a second `gbench run` is a second run, paid twice. One still going is `gbench wait <run>`.
2. **The exit code says how it ended**: 0 done · 1 failed · 2 refused: fix what it says, then the same line · 3 not finished: those four again, a run with `wait`.
3. **Nearly every answer ends with `next:`**, a line that runs as printed; `hint:` says what to do where no line can. For anything else, `gbench <verb> --help`; never guess a flag. Where this guide and the bench differ on how a command works, the bench is right; the rules below hold whatever it says.

## Where to go

**To make something better, or to know whether a change is**: an experiment. Read [experiments.md](references/experiments.md) whole before anything else; it is all you need.

To see what happens, open a reference when the work reaches it:

| | |
|---|---|
| [setup.md](references/setup.md) | start, attach, recording, the page, exact capture, the key, `gbench.json` |
| [runs.md](references/runs.md) | run a graph or one of its steps, wait, resume, read a run |
| [calls.md](references/calls.md) | a run's model calls; from a sentence to the call that wrote it |
| [state.md](references/state.md), [client.md](references/client.md) | who changed a value; what the client was sent |
| [cost-cache.md](references/cost-cache.md) | what a run cost; why the cache wrote instead of read |
| [labs.md](references/labs.md) | one call taken out as files: ask it why, or try a what-if |
| [contract.md](references/contract.md), [troubleshooting.md](references/troubleshooting.md) | addresses, quoting, `--json`; when a command fails |

## The rules

1. **Keys.** Never set or export an `ANTHROPIC_*` variable in your shell: Claude Code would bill that key instead of the person's subscription. The bench's own, `GBENCH_ANTHROPIC_API_KEY`, is set by the person, for `resend` and `why`. Never write, print or ask for a key.
2. **The budget is the project's, and only the person sets it**: `gbench budget <dollars> --ok '<their words>'`, verbatim, never invented. Within it, spend without asking.
3. **Nothing is kept until the bench records**, and recording is the person's to allow: `gbench record on` on their word.
4. **You never judge what you wrote**, nor work out a result by hand: fresh judges do, and the bench counts.
5. **The page is the person's.** At your first `gbench` in a project, open its address in their browser, once, and give it as a link ([setup.md](references/setup.md)). Never from a subagent.
6. **Run the bench only at the version above**, never installed globally unless asked. It ends by itself when nobody uses it: `gbench --stop` only when asked.

## Writing to the person

Short, the result first, in their words for the product. Show them a thing by its address on the page: the page opens on an overview and goes deeper on a click, so give the address of the version or the case you speak of, the one its answer ends with, not the experiment's.
