---
name: graph-bench
description: Use when working on a LangGraph project, served by an Agent Server or run inside an app's own process, and you need to see what a graph does at the model-call level - run a graph and watch the run, read each model call's full context and answer, what a run cost, what the prompt cache read or wrote and why, or improve a call's prompt by eval-driven experiments: versions measured on recorded cases against a baseline, graded under a rubric the human approves, under a mandate the human agrees to. Also when the human asks for graph-bench or gbench, or for a page to watch the runs. Not for writing or deploying the graph itself, LangGraph Studio, LangSmith tracing, or projects without LangGraph.
---

# graph-bench

graph-bench is a local bench for eval-driven development of LangGraph apps: it traces every graph run down to each model call, and measures prompt changes in experiments. It attaches to a running Agent Server by URL, runs its graphs, records every model call, prices it and reads its cache, and lets you work one call as text. Its experiments make prompt work eval-driven: a change is kept only when fresh judges and checks, under the human's rubric, show it better on the project's own cases. An app that runs its graphs in its own process, with no Agent Server, is an **app project**: its calls are captured there. You drive it with the `gbench` CLI; the human watches the same work on a read-only page.

## The command

Every command in this skill and its references is written `gbench …` and is run as `npx -y graph-bench@0.1.13 …`. Node is all it needs. `gbench --version` says which bench answers; `gbench --help` lists the verbs, the exit codes and the environment it reads.

The first call, from the project's folder:

```sh
npx -y graph-bench@0.1.13 http://localhost:2024
```

It starts (or joins) this folder's instance, attaches the server, prints the page's address (`http://localhost:<port>/`, the same on every start unless another program took its port) and the brief: the servers, their graphs, whether the bench records, what happened since the last brief, and a `next:` line. In an app project (no `langgraph.json`), run it bare, without a URL, and read [references/app-projects.md](references/app-projects.md).

## The loop

1. Read the brief.
2. Act through the verbs the brief and each answer's `next:` line name: the `next:` line is runnable as printed.
3. Read every exit code: 0 done · 1 failed · 2 refused · 3 still running · 4 no progress · 5 unreachable · 6 interrupted · 7 waiting for the human.
4. Before a verb you have not used yet, run `gbench <verb> --help`.

The work goes **run → show → lab → experiment → resend → compare → decide**: run the graph, read its calls, their cost and cache, take the call in question to a lab, agree with the human what good means, send one version at a time, have it judged, decide.

## Is it better?

You never judge your own version, with or without peers: a subagent does, and the bench refuses a decision nobody else judged. Versions are numbered in the order they were first sent, `v1`, `v2`, …, beside `original`: the human sees the same numbers on the page, so use them in chat too, and `gbench show v12` when they name one: the version as the page opens it, `v12/<case>` one case's samples (`v12` is a version, `v:c7-2` one request of it). What the page shows, `show` gives under the same names: `'@exp'`, `compare:<n>`, `baseline` ([experiments.md](references/experiments.md), *Reading*).

Before the human agrees, two references are enough: [judging.md](references/judging.md) for the rubric, [experiments.md](references/experiments.md) for starting the experiment (a draft, its parts, their yes, the self-check). The others when the work reaches them.

1. Agree with the human on the rubric and the budget: `gbench experiment`.
2. One lab per case, 20 or more. With fewer real ones go on, and tell the human that only a clear difference will show: at 12 cases a version truly better in two cases of three is missed about as often as it is seen. Never invent cases to reach 20. Bring the requests in from a folder, `<case>.json` each, the original first, then each version, and send one sample a case of each:
   `gbench lab --from-request <folder> --tag <t>`
   `gbench lab --from-request <folder> --tag <t> --why '<the change itself, at most 60 characters>' --from original`, or `--from v2`: the version it was written from
   `gbench resend --tag <t> --n 1` sends each lab's newest request, the version just brought in, and only that
   `gbench resend --tag <t> --version original --n 1` sends the original, once, for the pilot to read it
   `--dry` first names the requests a line would send.
3. **A pilot, at once:** one judge, one sample a case, a direction per criterion and nothing to keep on. `gbench compare v12 --pairs 1`, against the baseline, or `gbench compare v12 v11 --pairs 1` to see whether the last change itself helped. Hand its line to your judge, in the background, and go on working. The same command again says which way it leans on each criterion, its targets first: `pilot, better on clear · same on plain`.
4. `gbench decide v12 continue|drop '<reason>'`. Drop on a pilot only for a fault you can name; else draw more: a good but slight version leans worse in one pilot of three. Better, but not on its targets: its targets decide; continue only if what else it gained is worth keeping. More samples only for what continues, and for the original once, each by its name: `gbench resend --tag <t> --version v12 --n 3 --missing`. Without `--version` a tag sends what its labs hold now: the newest version, not the one you mean.
5. **Before a keep, the whole comparison:** `gbench compare v12`, one fresh judge a file, all at once. The same command again gives the evidence per criterion, the version's `--targets` first (`experiments.md`): `better on clear 68 % (55–79) · same on plain · guardrails held`. Better or worse on a criterion only when its 95 % CI leaves 50; no overall winner.
6. **A keep is the human's.** Send them the block that answer ends with, as it stands (*Writing to the human*). On their yes, in one step: `gbench decide v12 keep '<reason>' --agreed '<their words>'`. It is then the baseline. Follow `next:` at once: it is unconfirmed until it and the version it was kept over are drawn again and compared on fresh samples. No other version is kept before that, or before the human says so. Failed confirmation: show the human, who keeps it or goes back.

**Your judge** is one `graph-bench:judge` you start at the first version and keep: send it each new line (resume it, or message it). Start another in its place after three files, when a keep changes the baseline, and when the rubric changes. Where a subagent cannot be resumed, start a fresh one each time; nothing else changes. Where `graph-bench:judge` does not exist, take any fresh agent: the file tells it all. It never judges a whole comparison: it has met the baseline.

Never send a judge's prompt as a lab, and never work out a share by hand. The same on a target is an answer: `gbench show compare:<n>` says what to fix, the worse pairs first.

## Writing to the human

Technical and short, in the terms the bench prints. `gbench compare` ends its evidence with a block, *for the human, as it stands*: copy it whole. Where a keep is theirs to say it asks; else it is the result. A rubric's change: old and new side by side, why, the question. A draft: one step at a time on its page; ask the question the `next:` line gives, never the whole draft in chat (`experiments.md`).

- Figures and identifiers first; always what was not better.
- Never "better" without the criterion and the comparison it comes from; no adjectives of your own.
- One question a message. Another language if they write in it, the terms unchanged.
- Say what a term means once, the first time it decides something: unconfirmed, its win may be partly luck.

What you write into the records reads the same way:

| | not | but |
|---|---|---|
| `--why`, the change itself, at most 60 characters | "Make the dates easier to read by listing them" | "dates as list, 1 line/stop" |
| `decide`'s reason, criterion and figure | "it reads much better now" | "better on no closed door 71 % (58–83); same on the rest" |
| between steps | "This looks promising, let me try a few more" | "pilot better on clear, n=21; +2 samples/case" |
| a judge's `why`, per criterion, before its pick; the bench asks it so | "Reply 1 is clearer and more helpful" | `"clear":{"why":"A: timed stops; B: prose, no times","pick":"A"}` |

## The rules

1. **Install**: run the bench only as `npx -y graph-bench@0.1.13` (the pinned version); never install it globally unless the human asks.
2. **Keys**: never set or export `ANTHROPIC_API_KEY`, or any `ANTHROPIC_*` variable, in your own shell: Claude Code would bill that key instead of the human's subscription. The bench's own key is `GBENCH_ANTHROPIC_API_KEY`, read from the shell that runs `gbench resend`, and the human sets it. Never write it to a file, print it, or ask for it in chat.
3. **Spend**: only `gbench resend` costs money. Outside an experiment, only the original's free samples and asks are allowed. Every other send is under an experiment the human agreed to, judging is a subagent's and costs nothing here, and `--agreed` and `--answer` carry the human's words verbatim, never paraphrased or invented. Record what they say unasked too.
4. **The page is the human's**: at your first `gbench` in a project's folder in this conversation, open the address on its `page` line in their browser and give it as a link in chat ([setup.md](references/setup.md), *The page*). Once only, and never from a subagent. Their Pause is lifted (`--continue`) only on their word.
5. **Recording**: the bench keeps nothing until recording is on. When the brief says `recording: off` and the work needs runs kept, tell the human and ask them to press Record on the page; run `gbench record on` only on their word. They can stop it at any time.
6. **The contract**: follow the `next:` lines and the exit codes; for a verb's details, run `gbench <verb> --help`, never guess.
7. **Clean up**: run `gbench --stop` when the work is done, if you started the bench, or when the instance was started by another version.

## Where to read next

Open a reference only when the work reaches its part:

- [references/setup.md](references/setup.md): before the first call, or when attaching another server, checking one with `doctor`, giving the human the page or the index of projects, turning recording on, or the key is needed.
- [references/app-projects.md](references/app-projects.md): when the folder has no `langgraph.json` and the app invokes its graphs itself.
- [references/runs.md](references/runs.md): to run a graph (or one node alone), wait on it, resume an interrupt, or read a run.
- [references/state.md](references/state.md): to see a run's or a thread's state, who changed a value, where a text appeared, whether the state matches its schema, or a call's context against the previous one.
- [references/client.md](references/client.md): to see what a run received and what its nodes streamed to the client (custom stream events), and whether each UI change matches a state write.
- [references/calls.md](references/calls.md): to read a run's model calls, one call, or one block of it, or to find the call that said (or was sent) a text.
- [references/cost-cache.md](references/cost-cache.md): when asked what a run cost, or why the cache wrote instead of read.
- [references/labs.md](references/labs.md): to take a call (or a request your app sent) out as files, edit and resend it, compare variants and their answers, or ask a try why.
- [references/experiments.md](references/experiments.md): before any send beyond the original's free samples: the mandate, versions, who decides, the human's words, the Pause.
- [references/judging.md](references/judging.md): to write the rubric, and at the first comparison: the judges' folder, what a judge reads, the numbers; when the human corrected the judges.
- [references/round.md](references/round.md): the checklist, at every round of an experiment.
- [references/grades.md](references/grades.md): to store pass/fail on runs or calls, count them per node or per lab, or run a tagged set of labs as a regression gate.
- [references/contract.md](references/contract.md): exit codes, `--json`, `next:` lines, addresses, quoting `@` in PowerShell.
- [references/troubleshooting.md](references/troubleshooting.md): a server unreachable, a verb refused, an instance from another version.
