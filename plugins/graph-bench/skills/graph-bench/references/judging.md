# Launch a line with its judges

`gbench try`, once the file has questions, and `gbench finish <version> --confirm` are **two things launched in the same message, both in the background**:

1. **The line itself**, bare: behind a pipe (`| tail`) the exit code is the pipe's.
2. **The agent `graph-bench:judging-agent`**, with your agent tool, told only: ``Judge for <the folder you run the line from>: `npx -y graph-bench@0.4.16 judge`. It waits for files of saved outputs and lists them, and changes no code; a fresh graph-bench:judge reads each, not told which version wrote what. ``. **From your main session**: one launched by a subagent can't launch its judges. The line prints the command it needs, with a `GBENCH_HOME=<home>` before it when the home is not the person's: hand it over as printed.

**Never tell it what you changed, nor write which version you expect to win while judges run.** Your words can reach the judges, who are blind.

| You see | Do |
|---|---|
| the line's answer | it wakes you: [results.md](results.md) |
| exit 3 | the line again, and the judging agent if the last one ended |
| exit 4, `no judging agent asked for them` | the line waited a minute for one. The replays are kept, nothing is judged: the same line again, its judging agent beside it |
| it passes on a `saw: …` line | **unblinding**: that judge started with words from your conversation, or a commit, on what changed or what is hoped for. Tell the person, with the question and the words: its answers may lean that way |
| it can't launch agents, or it was refused | below |

- **A line holds `--wait <minutes>`**, 8 when not given, then exit 3 and the work goes on. The same line joins it.
- **Another line stops the one at work**: nothing more of it is sent. Tell the person: no judge asked of it yet, its version stands crossed out in the list, with what it had. Its own line goes on with it.
- **The versions' servers stay up between lines**, two of them, 10 minutes at most. The next line starts them again and says so. `gbench finish` stops them.
- Lost the thread: `gbench show`.

## It can't launch judges

As under an agent of an agent. Do its work: run its command, launch a fresh `graph-bench:judge` for each file, told only `Read <file>, whole, and do exactly what it says.`, and again until nothing is left. If you can't launch any either, read the replays yourself with `gbench show <version> --diff`, never as a verdict, and hand back that they wait for judges.

## It was refused

Its command, or its launch, was refused by the person or by their permission mode (auto mode does at times, and may give no reason). **The decision is theirs**: send nothing again, worded otherwise or by another route.

Tell them, in a few lines: what was refused and the refusal's words; what it does, truthfully: it lists files of saved outputs of this experiment, on this machine, for judges that aren't told which version wrote what, and changes no code; that the replays are kept, and wait. They can allow it themselves (`/permissions`, among those recently denied).

They say yes: launch it again as it was. Refused again: stop, and ask whether you may run that exact command yourself, from this session; only on their yes do its work as above. They say no: the replays wait, nothing is judged, and you say so in your result.
