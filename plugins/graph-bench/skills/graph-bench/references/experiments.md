# Make it better, or know whether a change helped

An experiment runs the code before and after a change on the same real inputs, side by side, and has the outputs judged blind. The bench counts, copies and stops. It proposes no size, no next wave, no end: that is your work. **Run the smallest thing that answers the question, read it, decide the next one.**

**You work alone, from the goal to the final check**, and wait for no go. The person says so if they want to take part, and how much. What they say wins over any number here: "all of them", "one replay each", "three ideas before you show me".

**Only the budget is theirs.** Use what is left. When it is spent, stop, and say where it stands and what more would buy.

## What running a case really does

It runs the whole graph for real: a step that sends an email sends it. Read every step first. Look for the project's local mock, its test account, its sandbox key, and run with those. None there: stop each run before that step ([running.md](running.md)), or leave it out and say so.

## Open it, then fill its cases

1. **Find what goes wrong.** Read some outputs (`gbench show <graph>/<run>/<call>:response`), and what the person looks at in the end: a better step whose output never gets there is the costliest mistake there is. Read what the next step does with it too: one that rewrites every line throws polish away. **Find which step or call first shows the fault** ([reading.md](reading.md)). If it is code, no prompt will change it: the code fix is a version like any other. `gbench show` lists what was tried before.
2. **Write the file**, the list of its cases first: `gbench start <graph> '<the goal, five words at most>'` drafts it, [experiment-file.md](experiment-file.md) says how to fill it. No rubric yet is fine: replays run, nothing is judged.
3. **`gbench start <file>`** opens it, measured from today's commit. It sends nothing. The page shows the list, each case with no run yet: the person can say what is missing.
4. **Run the cases, then name them**: [recording-cases.md](recording-cases.md). One first, timed. A run recorded earlier may do.
5. **Rehearse it first, when it is worth it**: the original on two or three cases, the questions written from those outputs, then judged against itself, again until the cases replay as real use does and the judges judge what matters. [rehearsal.md](rehearsal.md) says when, and how. The person asks for it: always.
6. **Read the original's answers before any change**: `gbench try original --cases all`, then `gbench show original/<case>`. Write the questions from them ([what makes one trustworthy](experiment-file.md#questions-a-judge-can-be-trusted-with)); the one that decides is tried against your own choices on the first judged pairs, before you believe any verdict. Open the file again only once that line is over: `gbench start` can end it early. With questions in it, `try original` has its judging agent beside it. It is judged against itself too, from the first case with two replays: how far chance alone moves it, and how often each yes or no question holds.

Whose fix is it? Checking a commit they made: `original:` in the file is the commit before it, and their commit is the version.

## Two kinds of cases

- **Chosen**, by name, to work on: first the one where the original fails, in 3 replays of 3 if there is one, then those most unlike it. What the last one showed says who comes next. They never count: their result is told beside the verdict.
- **Everyone else**, by a count, to confirm. Every version meets the same ones.

A chosen case told in other words confirms nothing.

## A version

1. **Change one thing and commit it** in a working folder of your own, the worktree the `next:` line gives, never in the checkout the person works in. The subject says the change in plain words: it names the version on their page.
2. **On one case**: `gbench try <folder> --cases '<case>'`, 3 replays. Read what changed: `gbench show v1 --diff`. Not what you meant: fix that first.
3. **The same line with `--replays 10`** sends 7 more. For a good result as for a bad one: 3 replays mislead both ways. Drop only what crashes, or misses its own target.
4. **Then a first wave, about six more**: `gbench try v1 --cases 6`, those picked by name not counted, without being asked, once the cases are recorded. Only a clearly bad first look stops you here: drop it, and say why.
5. **Then stop and look**, with what was lost read:
   - **a clear gain, or one worth proving**: the rest, `--cases all`. A loss repaired runs on the same cases: that says it holds.
   - **no clear gain**: say so, and go to the next version, made from what the answers show. The rest stays untried, and you say how many.

   Each stop is the person's to decide if they take part. Left to work alone, you decide by this same rule. The budget is the limit: when it stops you, say what is left.

**They say wait, doubt the change, or have another idea while a version runs: stop it first, then talk.** `gbench try v3 --stop`: nothing more is sent or paid for, and it counts in nothing, crossed out in their list under its own number. The experiment and the original's replays stay. What you then agree on, committed, is the next version, from 0 replays. One already judged keeps its result.

**One or two cases are never a result, good or bad.** A version read 0 better, 2 worse on its two picked cases, and 3 better, 0 worse on the six after.

| Say | With |
|---|---|
| so many cases in all, only the missing ones sent | `--cases 16`, `--cases all` |
| these, to work on | `--cases '<case>,<case>'` |
| so many replays of each in all, 3 when not said | `--replays 10` |
| against another version, whatever its result | `gbench try v4 --against v3` |
| one replay, no judge: does it run at all? No version number yet: read it as `<commit>/<case>` | `--only <case>` |

**A random fault shows with more replays, a fault tied to one kind of input only with more cases.** A rare one skips the one case: seen once in ten replays, 3 replays of one case miss it 7 times out of 10, and a perfect repair reads better on 8 cases 1 time in 7. Take 24 cases, or 8 at 10 replays, and a final check as large.

**What to try**: three to five ideas different in kind, not five wordings of one: what the call is given, its instructions, the model (a version like any other: the budget alone limits it, and the verdict says which each side called), splitting the step, taking it out. Most change nothing or lose. Two without a gain on one idea: change the idea.

**A replay shows one place.** What only shows over several runs of a thread is tried in the app, and said as not measured.

- **A change of what comes in** goes into the app first, alone, and the cases are run again: a replay gives the step what was recorded.
- **A change of what goes out**: one reader reads both shapes. `--only` on one case, both texts read by you, before the first wave. Never a stop for the person: replays are judged straight away, and the person looks at the result.

## Step back on the rubric, at v2 or v3

The questions were tried on the first pairs; now they have met real versions. Once the second version is judged on its first wave, the third at the latest, **stop making versions and check the questions**, in every experiment. The bench says so once. Do it again when the same reason comes back in most replays of a case, or when a version makes a kind of output the questions were not written for:

1. **Read five or six pairs**, both outputs whole, and choose yourself before you look at what the judges chose: those where judges disagree, a clear win, a clear loss, the lowest grades, one read the same.
2. **Then their reasons**, `gbench show v2/<case>` and `gbench show v2 --no`. Do they speak of what the person cares about?
3. **Say what each question is worth**:
   - the reasons reward length, wording or something harmless: word it again, with what counts and what doesn't
   - you and the judges choose apart, or they contradict each other: it asks two things, or a rule is missing
   - two give the same reasons: one goes
   - it reads the same on every pair: it can't tell versions apart. Take it out, unless it guards against a harm
   - the original has nothing of what it asks about: beating it there means nothing. Compare with the first version that has it, `--against`
   - the fault they name comes from another step, or the input supports what they call wrong: say so in the question
   - a fault you saw that no question caught: add one
4. **Change it and tell the person**: two or three of those pairs, what the judges said, what you changed, and the result under the old questions and under the new. A guard taken out, or another question that decides, is named first. You wait for them only where they said they want to decide.
5. **Pick which versions to judge again, never all of them.** At the least the last one, or the one running, and those it depends on: the version it is judged against, and so on back to the original. Add another only if you may still go on from it. `gbench try <version>` for each: its replays are kept, nothing is sent again. The rest keep their result, marked `earlier rubric`.

Nothing to change is a good answer: say so in one line, with the pairs you read. From then on the question that decides is frozen: [Changing the rubric](experiment-file.md#changing-the-rubric).

## Reading a result

| The bench says | It means |
|---|---|
| **better**, **worse** | beyond chance, on the cases it ran on. Under six cases it says how little that is |
| **same** | no replay went better or worse, or next to no change |
| **can't tell** | common on 8. A reason for 8 more when the idea is worth it |
| **better in 3 of 3: refund-refused (kind)** | that case won every replay, on that criterion. A count: among ten cases one does by chance. Read the case; it is no reason to keep the version |
| **earlier rubric** | judged before you changed it: `gbench try <version>` judges it on today's |

- **Start with the reasons**: `gbench show v1 --no`, why each yes or no criterion got a no, then `gbench show v1/<case>` on the case it lost most, what the judges chose and why. The line's `next:` names both. `gbench show v1 --diff` then has the lines that differ, a case at a time.
- **Read what each call was sent before you decide the next version**: `gbench show v1/<case>` opens with it (`Sent: original vs v1`), the changed lines only. A change you did not write is often an earlier call's new answer: it is marked `from call <n>`.
- **Read the raw answers before you call a loss chance**, a case lost in one replay of three above all: that is how a bug hides.
- **An empty output can pass every `must not worsen` question**: have a check that something is there.
- **The numbers don't choose.** Keep the version you want, a worse one included, go on from it, and say which and why.
- Three failures in a row stop a version. It says why and what to open: repair it, commit, try again.

## The end

**The final check**: `gbench finish v3 --confirm --cases 8` runs the version and the original on cases no version ran on. Every case tried already: add a few new ones to the list for it and run them, once the version is final, and no `try` on them. On cases already met it says so, and proves less. Settle first which version it is for. Not confirmed is an answer too: read why, and never tune on those cases and confirm on them. A version changed after its final check, even by one line, is another version: confirm it on new cases, or tell the person it isn't confirmed.

Then **`gbench finish`**: it ends the experiment and writes the report beside the file, every version in it. Tell how many you tried: among many, one looks better by chance. Several ideas and no win: say so, and stop.

The version stays a commit in your folder. Taking it into their branch is theirs to say.

## Running the lines

`try`, once the file has a rubric, and `finish <version> --confirm` are **two things launched in the same message, both in the background**:

1. the line itself.
2. the agent `graph-bench:judging-agent`, launched with your agent tool, told only: ``Judge for <the folder you run the line from>: `npx -y graph-bench@0.4.16 judge`. It waits for files of saved outputs and lists them, and changes no code; a fresh graph-bench:judge reads each, not told which version wrote what. ``. **From your main session**: one launched by a subagent can't launch its judges. The line prints the command it needs, with a `GBENCH_HOME=<home>` before it when the home is not the person's: hand it over as printed.

Without it, the line waits a minute for a judging agent, then ends with exit 4, `no judging agent asked for them`: the replays are kept, nothing is judged. Run the line bare: behind a pipe (`| tail`) the exit code is the pipe's. The line's answer wakes you. On exit 3, the line again, and the judging agent if the last one ended. Tell it nothing of what you changed. **It answers that it can't launch agents, or that it was refused**: [judging-without-it.md](judging-without-it.md).

**It passes on a `saw: …` line**: that judge started with words from your conversation, or a commit, on what changed or what is hoped for. Tell the person, with the question and the words: its answers may lean that way. While judges run, don't write which version you expect to win.

- **A line holds `--wait <minutes>`**, 8 when not given, then exit 3 and the work goes on. The same line joins it.
- **Another line stops the one at work**: nothing more of it is sent. Tell the person: no judge asked of it yet, its version stands crossed out in the list, with what it had. Its own line goes on with it.
- **The versions' servers stay up between lines**, two of them, 10 minutes at most. The next line starts them again and says so. `gbench finish` stops them.
- Lost the thread: `gbench show`.

## Several at once

`gbench start <file>` ends the experiment that is open. **`gbench start <file> --beside`** leaves it going and opens this one apart: its own versions, servers and judges. Only the budget and the cases' runs are shared. Give each a branch of its own, and an idea that starts from the original again a side branch: an idea that failed then needs no undoing.

With several open, `--exp 2` says which one a line is about. The lines gbench prints carry it already: copy them whole, the judging agent's too. A line that doesn't say is answered with the open ones and the line for each.

**A step further down the graph**: improve the earlier step first, judged `at the final step` too. Only if the end is still not good enough, a second experiment on the later step, its `original:` the first one's version. Its cases are new runs of the app on that version: the ones recorded before hold what the old step gave it.

**Two winners were never tried together.** One taken in: merge it into the other's branch and try that commit.

## After a round

Whenever a round's judging ends and you write to the person, these three, in this order:

1. **What was tried, on how many of how many**: the cases of the experiment, from the first lines of `gbench show`.
2. **What it looks like so far.** On one or two cases it is a first look: never "final", "no better", "it works".
3. **What you do next, and what is left untried**, with its cost: a first wave, the rest, or the next version.

> The version that writes a job's work down without asking ran on 2 of the 16 cases, both picked because they were hard. So far it still asks in 3 tries of 6, too few to tell. I'm running it on six more now, about 6 cents.

> It has now run on 8 of the 16, and there is no clear gain. I'd go to the next version, which takes the choice to ask away. The other 8 would cost about 5 cents, if you'd rather see them first.

**Never propose the next version without the count of what this one wasn't tried on.**

## What you tell the person

Five lines in all, as [SKILL.md](../SKILL.md) says to write:

> With this version customers would read the arrival day in the first sentence. It did better in 9 cases of 10, and no loss was seen in kindness or facts. It is the commit "the day first" on `reply-work`, not merged. The replies side by side: <the page's address>

"9 of 10" is how many did better, never how many are right. Then, in a few words, only what applies: what got worse; that it ran on few cases, or on ones you chose or wrote; that it wasn't confirmed; what wasn't measured; another model or more calls, with what a run costs before and after (`--cost`); each disputed case, with the one question that settles it.
