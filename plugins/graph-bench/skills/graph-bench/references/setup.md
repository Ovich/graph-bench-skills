# Setup

## Nothing is served yet

Bare `gbench` names the graphs it found in `langgraph.json` and gives the start command. Start it yourself, in the background, or tell them the command. It takes its key from the project's own `.env`: with none there, leave the start to them, as a key in your shell would pay for their runs. The bench attaches by itself once it answers. Serve it with `--no-reload` (the brief's command carries it): the reload watcher costs memory and restarts the server when files change under a running line. For a JS graph with store capture the brief gives the record form, `gbench record -- <serve> --port <n>`, whose hook keeps what its runs read and wrote in the store. The last `--port` wins, so a script's hard-coded 2024 is overridden there. **One server a folder**: a second `langgraph dev` in the same folder shares its `.langgraph_api/` and rewrites its state files, and `doctor` says `stop all but one`.

- **A server runs but wasn't attached**: `gbench attach <its url>`, on another machine or in a container too. A Python server on Windows doesn't say where it was started: attach it only when its graphs are those of your `langgraph.json`.
- **Several `langgraph.json`**: run from the folder of the one you work on. The project is the repository and that folder. At the repository's root gbench refuses, `this repository serves graphs from <a> and <b>: run gbench from one of them`, its `next:` lines `cd <server>; <the line>`.
- **No `langgraph.json`, and they want the graphs served**: propose a module that exports the compiled graph, with this beside it.

```json
{ "node_version": "20", "graphs": { "agent": "./src/graph.ts:graph" }, "env": ".env" }
```

```json
{ "dependencies": ["."], "graphs": { "agent": "./src/graph.py:graph" }, "env": ".env" }
```

Every checkout of a repository shares one project: its runs, labs and experiments. The attached server and `@last` are each checkout's own.

## The page

When to open it is in SKILL.md (*The page*). Over SSH, in a container, or when opening fails: the link alone, with `ssh -L <port>:localhost:<port> <host>`, as the page listens on this machine only. `http://localhost:4174` lists every project of the machine.

## Recording

There is no switch: what runs decides.

- **The bench is up**: every run on its attached servers is kept.
- **An app runs with the hook** (`gbench record -- <its command>`, or exact capture on): its runs are kept, the bench up or not. It reads at its next start what it missed. Started with `gbench record`, it is shown as running before its first run; with exact capture alone, from its first call. A Node app's runs keep their steps: `gbench show <run> --state`.

`gbench record` says what was recorded. A day's runs, or an hour's: `gbench show '@today'`, `'@2026-12-24T14:10..14:30'`.

## Exact capture

Without it, a call is read from the server's stream: no tool definitions, `tool_choice`, thinking or effort. With it, every call is recorded byte for byte inside the server's process. Turn it on when the question depends on one of those, or for a lab that must match.

1. `gbench capture on --dry-run` says what it would write and keep. Show that to the person, and go on only on their yes.
2. `gbench capture on --ok '<their words>'`, quoting their yes. Then they restart their server.
3. `gbench doctor` says `active` once a call came through.

It writes a line in the server's env file (Node) or a `.pth` in its virtual environment (Python), and `gbench capture off` takes out exactly that. The key is never written. What the prompts hold is: its own files for 7 days, what is recorded until `gbench purge`. Development servers only.

## Disk

`gbench projects` lists every project home on this machine, each one's size split by what holds it, and what goes on its own and when. At each start the bench drops, each said once: capture files and the captured calls of no kept run after 7 days (`capture`, `"keep days"` in `gbench.json`), a version's worktree no unfinished experiment needs after 14 unused days, a gather's copies after 30, an upgrade's after 90, and a home that holds nothing. A kept run's calls and store capture go with the run, and the store of a root call with no run in its tree with the capture files.

**Versions live as git worktrees of the person's repository**, under the bench home: `git worktree list` shows them. `gbench purge --versions` stops the version servers and removes them now, with no `--ok`: no record, spend or experiment goes. **Cleaning up after a scratch home**: `gbench finish` (free, it ends the experiment the version servers still run), `gbench purge --versions`, then `gbench --stop`, and the home is a plain folder you can delete.

To free more, on the person's yes (rule 1): `gbench purge --older-than <n>m|h|d|w`, the recordings older than that, or `gbench purge exp:<n>`, one ended experiment's replays, comparisons, judges' files and report, its cases and versions kept. Nothing but `purge exp:<n>` or `purge --all` removes an experiment, never by age. Every purge takes the store the hook kept with what it removes. A run that fills a case stays whole, with the runs it called, and the purge says so. `gbench projects --forget <key>` removes a home whose folder is gone, one holding records only on their words.

## The key

`resend` sends to the API itself, with a key of the person's. **They write it themselves, in one file**; you never write it, ask for it in the chat, or open that file. `gbench doctor`'s last line, `lab sends`, says whether there is a key, and where the file goes. When it is off, explain it once, with the path filled in, and do what needs no key meanwhile:

> To let me test a prompt on its own, I need an API key. Please don't paste it here. Create the file `<the path>` with this line in it, and save:
>
> `GBENCH_ANTHROPIC_API_KEY=<your key>`
>
> It is outside your repository, and other programs don't get it, as they would from your system's environment. Programs running as you can still open the file, me included, so a key of its own with a spending limit is best. Delete the file to stop. Tell me when it is there.

On a Mac or Linux, add: "then run `chmod 600 <the path>`, so that other accounts of the machine can't read it".

No restart: it is read at each send. A key in the shell `resend` runs in still goes first. Runs, replays and judges don't use it.

## gbench.json, the project's settings

**One file, beside `langgraph.json` or above, for every setting of the project**, a section a subject, each optional, written on the person's yes. `gbench doctor`'s `settings:` line says where it is, or where it would go, which sections it has, and any name the bench doesn't know. Two things stand elsewhere: the budget (`gbench budget`, on their words), and the key's value (above: it is never written in the repository).

Versions are served from the bench's own copies. Each gets the packages of the project's lockfile, the server command of `langgraph.json`, and its env file. Only when that isn't enough, `versions` says the rest. The file is found walking up from the served folder and never moves the project: the budget, recording and records stay.

```json
{
  "versions": {
    "install": "npm ci",
    "serve": "npx @langchain/langgraph-cli dev --port {port} --no-browser",
    "copy": [".env", "fixtures/private"],
    "minutes at most": 10
  },
  "replay": { "at once": 4, "minutes at most": 10, "writer": { "requires": ["configurable.user_id"] } },
  "prices": {
    "house-model-7": { "input": 1, "output": 5, "cache_read": 0.1, "write_5m": 1.25, "write_1h": 2 }
  },
  "capture": { "keep days": 14 },
  "lab": { "key": "MY_API_KEY", "base url": "MY_BASE_URL" }
}
```

- `copy` is for files git doesn't hold, the usual reason a version doesn't start.
- `replay.<graph>.requires` names what a recorded run must hold to be replayed.
- `replay: { "at once": 2 }`: replays in flight at most, 8 when not said: the bench starts at 4 and goes up while the model's API answers every one. Lower it when the account's rate limit is shared: the bench already slows down on a 429 or 529.
- `replay: { "minutes at most": 10 }`: how long one replay may run, 5 when not said. Set it when `it ran past 5 min` ends one of a graph that is slow by nature. `versions: { "minutes at most": 10 }`: how long an install, then a server's start, may each take, 5 when not said.
- `capture: { "keep days": 14 }`: how many days captured calls of no kept run stay, 7 when not said.
- `prices`: a model the bench has no price for, or priced otherwise for the person, in $ per million tokens. Never guess one: from the provider's price page, or the person. A model with none stops the line, since the budget couldn't count it. Those in an older `.graph-bench/prices.json` are still read: move them here.
- `lab: { "key": "MY_API_KEY", "base url": "MY_BASE_URL" }`: what the app's env file calls the key and base URL a call lab's Run sends with, when they aren't `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL`. Names, never the values.

The bench reads `gbench.json`, its tags program and the experiment's readers and checks from the working copy: nothing needs committing. Its store keys, for whole-graph cases ([whole-graph.md](whole-graph.md)):

- `"store": { "seed": [["documents", "{userId}"]] }` scopes what a seed takes. A `{<path>}` placeholder is a dotted path into the root invocation's input (`{owner.person}`, `{items.0.id}` for an array index), or `{configurable.<key>}` from its config. Its value counts only as a string, number or boolean. One that resolves to nothing takes the default seed, and `gbench record` says `store.seed <declaration>: <path> missing in N of M runs (default seed taken)`. Recording only observes the app's store: a declared prefix is the one thing the hook lists itself, once per run, and `gbench record` and doctor say `the hook lists <prefix> once per run (declared in gbench.json)`; a write the app made without reading the item first shows `before not read`.
- `"tags": "./case-tags.mjs"`, a program of the project's: `({ input, seed }) => string[]` of `key:value` tags, run once per recorded case. A changed program tags them again. It answers a list and nothing else: another shape, or a program that fails, leaves the case without tags, and the bench says it once: in the brief, in Activity, and on the line that finds no case. `gbench record <n>` shows the tags kept.
