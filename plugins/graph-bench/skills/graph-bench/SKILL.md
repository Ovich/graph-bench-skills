---
name: graph-bench
description: Use when working on a LangGraph project, served by an Agent Server or run inside an app's own process, and you need to see what a graph does at the model-call level - run a graph and watch the run, read each model call's full context and answer, what a run cost, what the prompt cache read or wrote and why, or experiment on one call's prompt as plain text (a call lab, resent to the API) under a mandate the person agrees to. Also when the person asks for graph-bench or gbench, or for a page to watch the runs. Not for writing or deploying the graph itself, LangGraph Studio, LangSmith tracing, or projects without LangGraph.
---

# graph-bench

graph-bench is a local bench for LangGraph projects. It attaches to a running Agent Server by URL, runs its graphs, records every model call, prices it and reads its cache, and lets you work one call as text. An app that runs its graphs in its own process, with no Agent Server, is an **app project**: its calls are captured there. You drive it with the `gbench` CLI; the person watches the same work on a read-only page.

## The command

Every command in this skill and its references is written `gbench …` and is run as `npx -y graph-bench@0.1.12 …`. Node is all it needs.

The first call, from the project's folder:

```sh
npx -y graph-bench@0.1.12 http://localhost:2024
```

It starts (or joins) this folder's instance, attaches the server, prints the page's address (`http://localhost:<port>/`, the same on every start unless another program took its port) and the brief: the servers, their graphs, whether the bench records, what happened since the last brief, and a `next:` line. In an app project (no `langgraph.json`), run it bare, without a URL, and read [references/app-projects.md](references/app-projects.md).

## The loop

1. Read the brief.
2. Act through the verbs the brief and each answer's `next:` line name: the `next:` line is runnable as printed.
3. Read every exit code: 0 done · 1 failed · 2 refused · 3 still running · 4 no progress · 5 unreachable · 6 interrupted · 7 waiting on the person.
4. Before a verb you have not used yet, run `gbench <verb> --help`.

The work goes **run → show → lab → experiment → resend → judge → verdict**: run the graph, read its calls, their cost and cache, take the call in question to a lab, agree with the person what good means, send one idea at a time, have its replies marked blind by `graph-bench:judge`, close it with a verdict. You never judge your own change.

## The rules

1. **Install**: run the bench only as `npx -y graph-bench@0.1.12` (the pinned version); never install it globally unless the person asks.
2. **Keys**: never set or export `ANTHROPIC_API_KEY`, or any `ANTHROPIC_*` variable, in your own shell: Claude Code would bill that key instead of the person's subscription. The bench's own key is `GBENCH_ANTHROPIC_API_KEY`, read from the shell that runs `gbench resend`, and the person sets it. Never write it to a file, print it, or ask for it in chat.
3. **Spend**: only `gbench resend` costs money. Outside an experiment, only the baseline's tries and asks are allowed. Every other send is a round of an experiment the person agreed to, and `--agreed` and `--answer` carry the person's words verbatim, never paraphrased or invented. Record what they say unasked too.
4. **The page is the person's**: at your first `gbench` in a project's folder in this conversation, open the address on its `page` line in their browser and give it as a link in chat ([setup.md](references/setup.md), *The page*). Once only, and never from a subagent. Their Pause is lifted (`--continue`) only on their word.
5. **Recording**: the bench keeps nothing until recording is on. When the brief says `recording: off` and the work needs runs kept, tell the person and ask them to press Record on the page; run `gbench record on` only on their word. They can stop it at any time.
6. **The contract**: follow the `next:` lines and the exit codes; for a verb's details, run `gbench <verb> --help`, never guess.
7. **Clean up**: run `gbench --stop` when the work is done, or when the instance was started by another version.

## Where to read next

Open a reference only when the work reaches its part:

- [references/setup.md](references/setup.md): before the first call, or when attaching another server, checking one with `doctor`, giving the person the page or the index of projects, turning recording on, or the key is needed.
- [references/app-projects.md](references/app-projects.md): when the folder has no `langgraph.json` and the app invokes its graphs itself.
- [references/runs.md](references/runs.md): to run a graph (or one node alone), wait on it, resume an interrupt, or read a run.
- [references/state.md](references/state.md): to see a run's or a thread's state, who changed a value, where a text appeared, whether the state matches its schema, or a call's context against the previous one.
- [references/client.md](references/client.md): to see what a run received and what its nodes streamed to the client (custom stream events), and whether each UI change matches a state write.
- [references/calls.md](references/calls.md): to read a run's model calls, one call, or one block of it, or to find the call that said (or was sent) a text.
- [references/cost-cache.md](references/cost-cache.md): when asked what a run cost, or why the cache wrote instead of read.
- [references/labs.md](references/labs.md): to take a call (or a request your app sent) out as files, edit and resend it, compare variants and their answers, or ask a try why.
- [references/experiments.md](references/experiments.md): before any send beyond a baseline's free tries: the mandate, ideas, who decides, verdicts, the person's words, the Pause.
- [references/judging.md](references/judging.md): to write the rubric and have replies judged blind. [references/judge.md](references/judge.md) only where `graph-bench:judge` cannot be started.
- [references/round.md](references/round.md): the checklist, at every round of an experiment.
- [references/grades.md](references/grades.md): to store pass/fail on runs or calls, count them per node or per lab, or run a tagged set of labs as a regression gate.
- [references/contract.md](references/contract.md): exit codes, `--json`, `next:` lines, addresses, quoting `@` in PowerShell.
- [references/troubleshooting.md](references/troubleshooting.md): a server unreachable, a verb refused, an instance from another version.
