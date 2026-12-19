---
name: graph-bench
description: Use when working on a LangGraph project, served by an Agent Server or run inside an app's own process, and you need to see what a graph does at the model-call level - run a graph and watch the run, read each model call's full context and answer, what a run cost, what the prompt cache read or wrote and why, or improve a node by eval-driven experiments: its recorded inputs replayed on versions of the code, judged blind under a rubric the person approves, within a spending cap and mandate the person agrees to. Also when the person asks for graph-bench or gbench, or for a page to watch the runs. Not for writing or deploying the graph itself, LangGraph Studio, LangSmith tracing, or projects without LangGraph.
---

# graph-bench

graph-bench is a local bench for eval-driven development of LangGraph apps, Python or JS. It attaches to a running Agent Server by URL, runs its graphs, records every model call, prices it and reads its cache. Its experiments make a change eval-driven: a **case** is a node's recorded input, a **version** is code (a git ref or a worktree) served by its own Agent Server, a **sample** is that node replayed on a version with every call recorded. A version is kept only when fresh judges and checks, under the person's rubric, show it better on the project's own cases, and fresh samples confirm it. An app that runs its graphs in its own process, with no Agent Server, is an **app project**: its calls are captured there. You drive it with the `gbench` CLI; the person watches the same work on a page that is read-only except for labelling calibration pairs.

## The command

Every command in this skill and its references is written `gbench …` and is run as `npx -y graph-bench@0.2.0 …`. Node is all it needs. `gbench --version` says which bench answers; `gbench --help` lists the verbs, the exit codes and the environment it reads.

The first call, from the project's folder (the one holding `langgraph.json`):

```sh
npx -y graph-bench@0.2.0 http://localhost:<port>
```

It starts (or joins) this folder's instance, attaches the server, prints the page's address (`http://localhost:<port>/`, the same on every start unless another program took its port) and the brief: the servers, their graphs, whether the bench records, what happened since the last brief, and a `next:` line. In an app project (no `langgraph.json`), run it bare, without a URL, and read [references/app-projects.md](references/app-projects.md).

## The loop

1. Read the brief.
2. Act through the verbs the brief and each answer's `next:` line name: the `next:` line is runnable as printed.
3. Read every exit code: 0 done · 1 failed · 2 refused · 3 still running · 4 no progress · 5 unreachable · 6 interrupted · 7 waiting for the person.
4. Before a verb you have not used yet, run `gbench <verb> --help`. The help and the `next:` lines are the truth; where this skill and they differ, they win.

## An experiment at a glance

**record → cases → versions → cap → wizard → rounds → compare → decide → confirm**, then calibrate, golden, export and notes as the work needs them.

1. **Record** the graph doing its real work: `gbench record on` (on the person's word, rule 5), run it on the project's inputs ([runs.md](references/runs.md)).
2. **Cases**: one per recorded input of the node in question, tagged: `gbench lab --from-runs <graph_id> --node <node> --tag <t>` (`--call <label>` to keep only runs where that call ran). Refused ones are named with why ([replay.md](references/replay.md)).
3. **Versions**: the original is pinned (`gbench version pin <ref>`, else the checkout's HEAD), each change is code in a git worktree: `gbench version add v2 --worktree <path> --why '<what it changes>'`. `gbench.json` is optional ([versions.md](references/versions.md)).
4. **The cap**: the project's one spending cap, the person's: `gbench budget <dollars> --ok '<their words>'`. Nothing paid is sent without it.
5. **The wizard**: `gbench experiment '<question>' --cases <t> --why '<why>'`, then one step at a time (cases, versions, rubric, mandate, start), each shown to the person and closed with `--ok '<their words>'` ([experiments.md](references/experiments.md)).
6. **Rounds**: `gbench resend --tag <t> --versions v2 --n 3 [--through <node>]`, `--dry` first; the original alone first, then each version as you write it, which joins the running experiment ([round.md](references/round.md)).
7. **Compare**: `gbench compare original v2`: the first line writes the judges' files, you hand each to a fresh judge, the same line again reads their answers: per criterion a verdict with its 95 % interval, never an overall winner ([judging.md](references/judging.md)).
8. **Decide**: `gbench decide v2 continue|keep|drop '<reason>'`; a keep stands only once `gbench confirm v2` bears it out on the test cases.

## Is it better?

You never judge your own version, with or without peers: a fresh subagent does, and the bench refuses a decision nobody else judged. Never work out a share by hand, never set a pick or a grade of yours beside the judges'.

**Your judges** are fresh `graph-bench:judge` subagents, one per judge file, told only the file's path: `Read <file>, whole, and do exactly what it says.` Start them together, in the background, and go on working; run the same `compare` line again once they are done. Where `graph-bench:judge` does not exist, take any fresh agent that wrote neither version: the file tells it all.

## Writing to the person

Technical and short, in the terms the bench prints.

- Figures and identifiers first; always what was not better.
- Never "better" without the criterion and the comparison it comes from (`compare:<n>`); no adjectives of your own.
- One question a message. Another language if they write in it, the terms unchanged.
- Say what a term means once, the first time it decides something: unconfirmed, a win may be partly luck; "too few cases" means they come from fewer threads than a verdict needs, as the turns of one conversation count as one; the line says how many more to record.
- A draft: one step at a time, on its page (`gbench show '@draft' --md` for the chat); ask the question the `next:` line gives, never the whole draft at once.

What you write into the records reads the same way:

| | not | but |
|---|---|---|
| `--why` on a version, the change itself | "Make the dates easier to read by listing them" | "dates as list, 1 line per stop" |
| `decide`'s reason, criterion and figure | "it reads much better now" | "compare:3: better on clear 71 % (58–83), 1 of 9 cases lost; tone not settled, 24 to 64 % would look the same" |
| a note on a sample | "this one is bad" | "invents a second address not in the input" |

## The rules

1. **Install**: run the bench only as `npx -y graph-bench@0.2.0` (the pinned version); never install it globally unless the person asks.
2. **Keys**: never set or export `ANTHROPIC_API_KEY`, or any `ANTHROPIC_*` variable, in your own shell: Claude Code would bill that key instead of the person's subscription. The bench's own key for lab sends is `GBENCH_ANTHROPIC_API_KEY`, set by the person in the shell that runs `gbench resend`; replays run on the version's own server, with the project's own keys. Never write a key to a file, print it, or ask for it in chat.
3. **Spend**: every paid send (an experiment's round or confirm, a scratch replay, a lab's changed send, `gbench run`) is checked against the project's cap, which only the person sets (`gbench budget … --ok`); an experiment's sends also against its mandate's budget, agreed in the wizard. A lab's original-context samples and asks are free. `--ok`, `--why` on a budget, `--answer`, `--skip` and `--unpriced-ok` carry the person's words verbatim, never paraphrased or invented. Record what they say unasked too (`gbench human --answer`).
4. **What you may not decide**: the rubric, the cases, the budget and the cap, a keep, calibrating or skipping it, the golden set, a failure type, and lifting their Pause are the person's. You propose; their words close it. A keep needs their yes in chat before `gbench decide <v> keep`, its reason quoting them.
5. **The page is the person's**: at your first `gbench` in a project's folder in this conversation, open the address on its `page` line in their browser and give it as a link in chat ([setup.md](references/setup.md), *The page*). Once only, and never from a subagent. Their Pause is lifted (`gbench experiment --continue`) only on their word.
6. **Recording**: the bench keeps nothing until recording is on. When the brief says `recording: off` and the work needs runs kept, tell the person and ask them to press Record on the page; run `gbench record on` only on their word.
7. **Labs are a scratch pad**: a lab answers "why did it say that?" and "what if?", under the cap; it is never a case, a version or a keep ([labs.md](references/labs.md)).
8. **The contract**: follow the `next:` lines and the exit codes; for a verb's details, run `gbench <verb> --help`, never guess a flag.
9. **Clean up**: `gbench version stop --all` when the experiment's work is done; `gbench --stop` when the work is done, if you started the bench, or when the instance was started by another version.

## Where to read next

Open a reference only when the work reaches its part:

- [references/setup.md](references/setup.md): before the first call, or when attaching another server, checking one with `doctor`, giving the person the page or the index of projects, turning recording on, or the key is needed.
- [references/app-projects.md](references/app-projects.md): when the folder has no `langgraph.json` and the app invokes its graphs itself.
- [references/runs.md](references/runs.md): to run a graph (or one node alone), wait on it, resume an interrupt, or read a run.
- [references/state.md](references/state.md): to see a run's or a thread's state, who changed a value, where a text appeared, whether the state matches its schema, or a call's context against the previous one.
- [references/client.md](references/client.md): to see what a run received and what its nodes streamed to the client (custom stream events).
- [references/calls.md](references/calls.md): to read a run's model calls, one call, or one block of it, or to find the call that said (or was sent) a text.
- [references/cost-cache.md](references/cost-cache.md): when asked what a run cost, or why the cache wrote instead of read.
- [references/replay.md](references/replay.md): to make cases from recorded runs, replay one, read a sample, or understand a refusal (requires, drift, not replayable).
- [references/versions.md](references/versions.md): to pin the original, add a version from a worktree, serve and stop them, or write `gbench.json`.
- [references/experiments.md](references/experiments.md): before any experiment: the cap, the wizard and its steps, the mandate, who decides, the person's words, the Pause, reading, export and notes.
- [references/round.md](references/round.md): the checklist, at every round.
- [references/judging.md](references/judging.md): to write the rubric, readers and checks, at the first comparison, the numbers, the self-check, calibration and the golden set.
- [references/labs.md](references/labs.md): to take one call out as files, ask it why, or try a what-if under the cap.
- [references/grades.md](references/grades.md): to store pass/fail on runs, calls or lab tries, and count them per node or per lab.
- [references/contract.md](references/contract.md): exit codes, `--json`, `next:` lines, addresses, quoting `@` in PowerShell.
- [references/troubleshooting.md](references/troubleshooting.md): a server unreachable, a verb refused, an instance from another version.
