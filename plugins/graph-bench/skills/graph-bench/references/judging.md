# Run a line that is judged

`gbench try`, once the file has questions, and `gbench finish <version> --confirm` are **one command, in the background**, bare: behind a pipe (`| tail`) the exit code is the pipe's. There is nothing to launch beside it.

**The judging panel judges it.** The line starts it when it isn't up: an agent process of its own, one a project, its session named `judging panel · <project>`. It gives each experiment with outputs waiting to a judge orchestrator, which launches a fresh judge for each file. Several experiments open are judged at once. **It is sealed**: it starts with none of your conversation, the project's rules or its commits, which any agent you launch would be given.

**The panel only judges.** It reports nothing to you, and knows nothing of the change. Reading the result, finding why, and deciding what comes next is your work: [results.md](results.md).

**You never judge, and never launch a judge**, for a real result or to try a criterion out. Whatever an agent you launched says of an output is no judgment: gbench counts only what the panel was handed, and puts any other answer aside. Never send the panel a message, never run `gbench judge`: it is refused to you. Your words would reach the judges, who are blind. An unclear criterion is corrected in the experiment's file, never explained to them.

**To try a criterion, give it to the panel**: write it in the experiment's file, then `gbench try original` with two or three cases, or `gbench try <version>` once there is one. The replays are kept, and only what changed is judged.

| You see | Do |
|---|---|
| the line's answer | it wakes you: [results.md](results.md) |
| exit 3 | the line again: it joins the work under way |
| exit 4, `not judged, no result to read yet: <why>` | the panel stopped short: below |
| exit 4, `no judging panel asked for them` | none came within a minute. `npx -y graph-bench@0.4.26 judge --panel` says what keeps it from starting; then the same line |

- **A line holds `--wait <minutes>`**, 8 when not given, then exit 3 and the work goes on. The same line joins it.
- **Another line stops the one at work**: nothing more of it is sent. Tell the person: no judge asked of it yet, its version stands crossed out in the list, with what it had. Its own line goes on with it.
- **`gbench try <version> --stop`** takes its files back from the panel.
- **The versions' servers stay up between lines**, two of them, 10 minutes at most. The next line starts them again and says so. `gbench finish` stops them.
- **The panel's last words** are in `experiments/judging-panel/last.txt`, written when its session ends, a little after the last judging: no file yet says nothing. A `saw: …` line there is **unblinding**: a judge was given words on what changed or what is hoped for. Tell the person, with the words: its answers may lean that way.
- Lost the thread: `gbench show`.

## It ended before its files were judged

The line says why, exit 4. The replays and what is judged are kept: the same line goes on from there, and has the panel try again.

| It says | Do |
|---|---|
| a rate limit, or the plan's limit | the line again, once it is over |
| not logged in | the person logs in to Claude Code; tell them |
| `claude is not on this shell's PATH` | the person installs it, or names another agent in `gbench.json`: `{ "judges": { "command": "<command>" } }`, a command that takes its instructions on its standard input and starts with nothing else |
| anything else, twice | stop, and tell the person its words |

Read the replays yourself meanwhile with `gbench show <version> --diff`, never as a verdict.

## It was refused

The line was refused by the person or by their permission mode (auto mode does at times, and may give no reason). **The decision is theirs**: send nothing again, worded otherwise or by another route.

Tell them, in a few lines: what was refused and the refusal's words; what it does, truthfully: it replays the recorded cases on a version, and starts another Claude Code process, on the same plan, that has the saved outputs judged on this machine by judges that aren't told which version wrote what, and changes no code. They can allow it themselves (`/permissions`, among those recently denied).

They say yes: run it again as it was. Refused again: stop, and say so. They say no: nothing is judged, and you say so in your result.
