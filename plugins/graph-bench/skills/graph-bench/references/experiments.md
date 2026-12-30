# Run an experiment

A **paired comparison**: the code before and after a change, on the same real inputs, the outputs judged blind. The bench counts, copies and stops. It proposes no size, no next wave, no end: that is your work. **Run the smallest thing that answers the question, read it, decide the next one.**

**You work alone, from the goal to the final check**, and wait for no go. The person says so if they want to take part, and how much. What they say wins over any number here: "all of them", "one replay each", "three ideas before you show me".

**Only the budget is theirs.** Use what is left of the day. When it is spent, nothing more is sent: say where it stands, what is left to run and what an extension for today would buy. With no answer, the same line goes on after midnight, on the new day's budget: say that too.

**Running a case is for real.** It runs the whole graph: a step that sends an email sends it. Read every step first. Look for the project's local stub, its test account, its sandbox key, and run with those. None there: stop each run before that step ([running.md](running.md)), or leave it out and say so.

## Open it

1. **Do the error analysis**: [error-analysis.md](error-analysis.md). You come out with one failure mode, its count, and the step where it starts. `gbench show` lists what was tried before.
2. **Write the file**, its cases first: `gbench start <graph> '<the goal, five words at most>'` drafts it, [experiment-file.md](experiment-file.md) says how to fill it. No questions yet is fine: replays run, nothing is judged.
3. **`gbench start <file>`** opens it, measured from today's commit. It sends nothing. The page shows the list, each case with no run yet: the person can say what is missing.
4. **Run the cases, then name them**: [recording-cases.md](recording-cases.md). One first, timed. A run recorded earlier may do.
5. **Rehearse**: the original on two or three cases, never the whole list first: `gbench try original --cases '<case>,<case>,<case>' --replays 2`. Steps 6 and 7 are done on those, then a fresh auditor checks the experiment, and you correct it until nothing must be fixed: [rehearsal.md](rehearsal.md), which says the two reasons to skip it. **Then only** `gbench try original --cases all`, with its judging agent, and v1.
6. **Read its answers before any change**, `gbench show original/<case>`, and write the questions from them: [rubric.md](rubric.md). Open the file again only once the line of step 5 is over: `gbench start` can end it early.
7. **Judge the original against itself**, an **A/A test**: the same line again, now with its judging agent ([judging.md](judging.md)). Its replays are kept, only the judging is new. From the first case with two replays it gives the noise band, how far chance alone moves each question, and how often each yes or no question holds. On its first judged pairs, check the judges: the known-answer test, then the spot check ([rubric.md](rubric.md#questions-a-judge-can-be-trusted-with)).

Whose fix is it? Checking a commit they made: `original:` in the file is the commit before it, and their commit is the version.

## Three sets of cases

- **Development cases**, picked by name, to work on: first the one where the original fails, in 3 replays of 3 if there is one, then those most unlike it. What the last one showed says who comes next.
- **Validation cases**, by a count, to tell versions apart. Every version meets the same ones. Your choices depend on them, so they confirm nothing.
- **Held-out cases**, which no version ran on: the final check's alone. `--cases all` on a version uses up the whole list, so add them once the version is final: recorded runs you left out of it, or new ones, which prove more if you read those runs to choose the fault. The original's own replays use none up.

**The verdict counts development cases with the others**, and says how many were picked. Rest no claim on them: where a fault comes and goes, a case picked for failing can do better next time by luck alone (**regression to the mean**). Told in other words, it is still the same case.

## A version

**Choose the technique from the fault**: [techniques.md](techniques.md), before each version.

1. **Change one thing and commit it** in a working folder of your own, the worktree the `next:` line gives, never in the checkout the person works in. The subject says the change in plain words: it names the version on their page.
2. **On one case**: `gbench try <folder> --cases '<case>'`, 3 replays. **With questions in the file, never launch it alone**: the line and its judging agent go in the same message, both in the background ([judging.md](judging.md)). Read what changed: `gbench show v1 --diff`. Not what you meant: fix that first.
3. **The same line with `--replays 10`** sends 7 more. For a good result as for a bad one: 3 replays mislead both ways. Drop only what crashes, or misses its own target.
4. **Then a first wave, about six more**: `gbench try v1 --cases 6`, those picked by name not counted in the six, without being asked, once the cases are recorded. Only a clearly bad first look stops you here: drop it, and say why.
5. **Then stop and look**, with what was lost read ([results.md](results.md)):
   - **a clear gain, or one worth proving**: the rest, `--cases all`. A loss repaired runs on the same cases: that says it holds.
   - **no clear gain**: say so, and go to the next version, made from what the answers show. The rest stays untried, and you say how many.

   Each stop is the person's to decide if they take part. Left to work alone, you decide by this same rule. The day's budget is the limit: when it stops you, say what is left.

**They say wait, doubt the change, or have another idea while a version runs: stop it first, then talk.** `gbench try v3 --stop`: nothing more is sent or paid for, and it counts in nothing, crossed out in their list under its own number. The experiment and the original's replays stay. What you then agree on, committed, is the next version, from 0 replays. One already judged keeps its result.

**Three failures in a row stop a version.** It says why and what to open: repair it, commit, try again.

**Once the second version is judged on its first wave, the third at the latest, stop making versions and review the questions**, in every experiment: [rubric.md](rubric.md#review-the-rubric-at-v2-or-v3).

| Say | With |
|---|---|
| so many cases in all, only the missing ones sent | `--cases 16`, `--cases all` |
| these, to work on | `--cases '<case>,<case>'` |
| so many replays of each in all, 3 when not said | `--replays 10` |
| against another version, whatever its result | `gbench try v4 --against v3` |
| one replay, no judge: does it run at all? No version number yet: read it as `<commit>/<case>` | `--only <case>` |

## Replays or cases

**Before you spend, ask what this size can show** (its statistical power).

| The fault | Add | Because |
|---|---|---|
| comes and goes on the same input | replays, `--replays 10` | seen once in ten, 3 replays of one case miss it 7 times out of 10 |
| belongs to one kind of input | cases of that kind | replays of another case never show it |
| is rare | 24 cases, or 8 at 10 replays, and a final check as large | a perfect repair reads better on 8 cases only 1 time in 7 |

Replays make one case surer; they never stand for more cases. **One or two cases are never a result, good or bad**: a version read 0 better, 2 worse on its two picked cases, and 3 better, 0 worse on the six after. A fault you never saw can still be out there: say "not seen in 8 cases", never a share of all inputs, as yours were chosen by hand.

## The final check

A **held-out test**: `gbench finish v3 --confirm --cases 8`, its judging agent beside it, runs the version and the original on cases no version ran on.

- **Every case tried already**: add a few new ones and run them, with no `try` on them. On cases already met it says so, and proves less.
- **Settle first which version it is for**, and never tune on those cases and confirm on them.
- **Not confirmed is an answer too**: read why. A version changed after its final check, even by one line, is another version: confirm it on new cases, or tell the person it isn't confirmed.

Then **`gbench finish`**: it ends the experiment and writes the report beside the file, every version in it. Tell how many you tried: among many, one looks better by chance (multiple comparisons). Several ideas and no win: say so, and stop.

The version stays a commit in your folder. Taking it into their branch is theirs to say.

## Several at once

`gbench start <file>` ends the experiment that is open. **`gbench start <file> --beside`** leaves it going and opens this one apart: its own versions, servers and judges. Only the budget and the cases' runs are shared. Give each a branch of its own, and an idea that starts from the original again a side branch: an idea that failed then needs no undoing.

With several open, `--exp 2` says which one a line is about. The lines gbench prints carry it already: copy them whole, the judging agent's too. A line that doesn't say is answered with the open ones and the line for each.

**A step further down the graph**: improve the earlier step first, judged `at the final step` too. Only if the end is still not good enough, a second experiment on the later step, its `original:` the first one's version. Its cases are new runs of the app on that version: the ones recorded before hold what the old step gave it.

**Two winners were never tried together.** One taken in: merge it into the other's branch and try that commit.
