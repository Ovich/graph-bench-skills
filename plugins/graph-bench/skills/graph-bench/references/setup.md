# Setup

## Nothing is served yet

Bare `gbench` names the graphs it found in `langgraph.json` and gives the start command. The server is the person's: tell them the command, or start it yourself, in the background, on their yes. It takes its key from the project's own `.env`: with none there, leave the start to them, as a key in your shell would pay for their runs. The bench attaches by itself once it answers. Serve it with `--no-reload` (the brief's command carries it): the reload watcher costs memory and restarts the server when files change under a running line. For a JS graph with store capture the brief gives the record form, `gbench record -- <serve> --port <n>`, after the line that turns recording on, `gbench record on --ok '<their words>'`. The last `--port` wins, so a script's hard-coded 2024 is overridden there. **One server a folder**: a second `langgraph dev` in the same folder shares its `.langgraph_api/` and rewrites its state files, and `doctor` says `stop all but one`.

- **A server runs but wasn't attached**: `gbench attach <its url>`, on another machine or in a container too. A Python server on Windows doesn't say where it was started: attach it only when its graphs are those of your `langgraph.json`.
- **Several `langgraph.json`**: run from the folder of the one you work on. The project is the repository and that folder. At the repository's root gbench refuses, `this repository serves graphs from <a> and <b>: run gbench from one of them`, its `next:` lines `cd <server>; <the line>`.
- **No `langgraph.json`, and they want the graphs served**: propose a module that exports the compiled graph, with this beside it.

```json
{ "node_version": "20", "graphs": { "agent": "./src/graph.ts:graph" }, "env": ".env" }
```

```json
{ "dependencies": ["."], "graphs": { "agent": "./src/graph.py:graph" }, "env": ".env" }
```

Every checkout of a repository shares one project: its runs, labs and experiments. The attached server and `@last` are each checkout's own. The recording switch is the project's, for every checkout.

## The page

When to open it is in SKILL.md (*The page*). Over SSH, in a container, or when opening fails: the link alone, with `ssh -L <port>:localhost:<port> <host>`, as the page listens on this machine only. `http://localhost:4174` lists every project of the machine.

## Recording

Nothing is kept until recording is on, and it is the person's to allow (rule 1): they press Record on the page, or you run `gbench record on --ok '<their words>'`, quoting their yes. `gbench record off` ends it and withdraws their words, when it was you who turned it on. One switch for the whole project, every checkout. An app started by `gbench record -- <cmd>` doesn't end it: recording stays on after the app ends, however it ended (`app exited with code 3 · recording on until gbench record off`), and restarting the app needs no new `--ok`. `gbench record`, the brief and `doctor` say it: `recording on for <project> (all its checkouts) (rec 3, since 13:30:05, by '<their words>') (no hooked app running)`, the last part gone while a hooked app writes.

`gbench record` lists the recordings with their day, `gbench record <n>` the runs of one. `--from 14:10 --to 14:30` lists only the runs active then.

## Exact capture

Without it, a call is read from the server's stream: no tool definitions, `tool_choice`, thinking or effort. With it, every call is recorded byte for byte inside the server's process. Turn it on when the question depends on one of those, or for a lab that must match.

1. `gbench capture on --dry-run` says what it would write and keep. Show that to the person, and go on only on their yes.
2. `gbench capture on --ok '<their words>'`, quoting their yes. Then they restart their server.
3. `gbench doctor` says `active` once a call came through.

It writes a line in the server's env file (Node) or a `.pth` in its virtual environment (Python), and `gbench capture off` takes out exactly that. The key is never written. What the prompts hold is: its own files for 7 days, what is recorded until `gbench purge`. Development servers only.

## Disk

`gbench projects` lists every project home on this machine, each one's size split by what holds it, and what goes on its own and when. At each start the bench drops, each said once: capture files and the captured calls of no kept run after 7 days (`gbench capture --retention <days>`), a version's worktree no unfinished experiment needs after 14 unused days, a gather's copies after 30, an upgrade's after 90, and a home that holds nothing. A kept run's calls and store capture go with the run, and the store of a root call with no run in its tree with the capture files.

**Versions live as git worktrees of the person's repository**, under the bench home: `git worktree list` shows them. `gbench purge --versions` stops the version servers and removes them now, with no `--ok`: no record, spend or experiment goes. **Cleaning up after a scratch home**: `gbench finish` (free, it ends the experiment the version servers still run), `gbench purge --versions`, then `gbench --stop`, and the home is a plain folder you can delete.

To free more, on the person's yes (rule 1): `gbench purge --older-than <n>m|h|d|w`, the recordings older than that, or `gbench purge exp:<n>`, one ended experiment's replays, comparisons, judges' files and report, its cases and versions kept. Nothing but `purge exp:<n>` or `purge --all` removes an experiment, never by age. Every purge takes the store the hook kept with what it removes. A root call a kept case or another experiment's sample needs stays, and the purge says who needs it. `gbench projects --forget <key>` removes a home whose folder is gone, one holding records only on their words.

## The key

`resend` and `why` send to the API themselves, with `GBENCH_ANTHROPIC_API_KEY` from the shell they run in. You can't set it, and neither can a message: the person sets it, then starts you again from that shell. Tell them so, once, and do what needs no key meanwhile. Runs, replays and judges don't use it.

## gbench.json

Versions are served from the bench's own copies. Each gets the packages of the project's lockfile, the server command of `langgraph.json`, and its env file. Only when that isn't enough, a `gbench.json` beside `langgraph.json` or above says the rest, on the person's yes. It is found walking up from the served folder and never moves the project: the budget, recording and records stay.

```json
{
  "versions": {
    "install": "npm ci",
    "serve": "npx @langchain/langgraph-cli dev --port {port} --no-browser",
    "copy": [".env", "fixtures/private"]
  },
  "replay": { "writer": { "requires": ["configurable.user_id"] } }
}
```

- `copy` is for files git doesn't hold, the usual reason a version doesn't start.
- `replay.<graph>.requires` names what a recorded run must hold to be replayed.
- `replay: { "at once": 2 }`: replays in flight at most, by default 2 for a whole graph and 4 for a step. Lower it when the account's rate limit is shared: the bench already slows down on a 429 or 529.

The bench reads `gbench.json`, its tags program and the experiment's readers and checks from the working copy: nothing needs committing. Its store keys, for whole-graph cases ([whole-graph.md](whole-graph.md)):

- `"dataVersion": "1"`, bumped with each change of a stored shape: a case recorded under another is stale, never replayed. A first `dataVersion` stales every case recorded before it, and the dry run says so: record them again. A version whose committed `gbench.json` declares another keeps its own, and the bench says so: `dataVersion "<n>", <version>'s committed gbench.json, not this checkout's <m>`.
- `"store": { "seed": [["documents", "{userId}"]] }` scopes what a seed takes. A `{<path>}` placeholder is a dotted path into the root invocation's input (`{owner.person}`, `{items.0.id}` for an array index), or `{configurable.<key>}` from its config. Its value counts only as a string, number or boolean. One that resolves to nothing takes the default seed, and the dry run and `gbench record` say `store.seed <declaration>: <path> missing in N of M runs (default seed taken)`. Recording only observes the app's store: a declared prefix is the one thing the hook lists itself, once per run, and `gbench record` and doctor say `the hook lists <prefix> once per run (declared in gbench.json)`; a write the app made without reading the item first shows `before not read`.
- `"tags": "./case-tags.mjs"`, a program of the project's: `({ input, seed }) => string[]` of `key:value` tags, run once per recorded case. A changed program tags them again. It may answer `{ tags, description }`: the description, one line of the business case, is the label the case is shown by, on the CLI and the page (else `<tag> · turn N · "<its input's first words>…"`).
