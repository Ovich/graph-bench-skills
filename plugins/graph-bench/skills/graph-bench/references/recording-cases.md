# Playing the app for an experiment's cases

An experiment takes what is played after it opened, recording on: one conversation, one case. `gbench record` says what is there.

**What is played becomes a case only where the app's model calls are kept.** Otherwise only what `gbench run` starts is one.

- **A Node app**: start it with `gbench record -- <its command>`, no yes needed. It ends with the shell that started it: give it a background one of its own.
- **A Python app**: exact capture on, and that takes the person's yes ([setup.md](setup.md#exact-capture)). Ask before anyone plays.

**No budget left? Ask for it now too**, before anyone plays: the first replay needs it.

1. **`gbench start <file>`**, then `gbench record on`.
2. **Restart the app on the code to measure.** Look first who else uses it: another agent, the person's own browser. Taken: serve your own, from your folder, on another port.
3. **Play one person, timed**, and read the answer whole.
4. **From that time, decide how many**: at 10 seconds each, as many as there are. At 4 minutes, three or four, and the others behind the work. Play what will be drawn, not all there is: playing costs too. **Say the plan in the chat before you go on**: how many people, how many at once, for how long.
5. **When the time is up, no conversation begins.** Those going finish, then `gbench record off`, or a version you try in the app becomes a case.

**The people are written, varied and close to real use, by a script that lives in the project**: each its own situation, manner and trouble, with a name that says it (`angry-second-delay`, not `test-3`). The list is what lasts, and grows with each fault met. No script: writing one is the first thing to offer. Say in your result that the people were written.

**Who gets played, in the list's order.** The ones you choose are worked on, the others confirm: play enough of both. Six conversations make a verdict possible, 8 may hold one loss, and the final check needs others again.

## Asked for more cases

By the person's words, or by a sentence copied from the page ("Run v1 on the 6 cases the original is already judged on, and judge them: gbench://…"): that one names recorded cases, so record nothing, go to 3.

1. **Say first which recorded ones the version hasn't been tried on**, and propose those: "v1 ran on 1 of 7 cases; the original is judged on the 6 others". `gbench try v1 --cases all` sends only what is missing. Record more only when they are used up, or none shows the trouble you look for.
2. **New ones recorded: the original runs on them first**, `gbench try original --cases all`, with its judging agent beside it.
3. **Then each version still in the running, on the same ones.** One given up isn't run: say which you leave out, and why. People played for the final check are left to it.

## An earlier recording

Name it in the file, `cases: { from: recording:5 }`, or beside what is played, `from: [<graph>, recording:5]`. `gbench start` names the latest, and the commit it was played on. It will do when:

- nothing before the step changed: `git diff <its commit>` says it. The step itself may have, as both sides run anew.
- or the step comes so late in a conversation that playing up to it takes too long.

After a change to what a graph receives or stores, read one replayed case whole before you trust a count: a renamed field may be ignored without a word, on both sides. The answer says how many cases were played on another commit than the original's.

- Cases belong to one graph. When the step to improve and what the person looks at are in two, write a small graph that joins them, and record on it.
- Every turn of every graph is kept while recording is on, and takes disk.
