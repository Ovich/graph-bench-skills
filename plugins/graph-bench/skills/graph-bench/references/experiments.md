# An experiment

You get a goal and search for a better version of the graph. **How closely the person works with you is theirs to choose**, from how they ask, else one question at the start. They can change it at any moment.

- **In pair**: they decide each step with you. Nothing is sent without their go. After each step, one message that stands alone on a phone: the result, two or three lines before and after, what surprised you, what you would do, one question.
- **Alone**: you work until the goal is met or the budget is spent, and never wait for them. They may look or steer, and leave again.

## First: what will they look at in the end?

The costliest mistake is four good versions of a step whose output never reaches what the person cares about. Settle three things before anything is sent:

1. **What they look at in the end**: the reply, the report, the rows of the CV. Not what a step hands to the next.
2. **The step that makes it wrong.** If they didn't name it, read what recent runs did ([reading.md](reading.md)).
3. **That your conversations get that far**: each one runs through that step to what they look at.

Look at what is there: `gbench show` (one experiment runs at a time in a repository: if one runs that isn't yours, leave it and say so), `gbench budget`, `gbench record`, `git status` (the original is the last commit).

Then one short message, with only what applies of:

- what you understood they want to see, as a question in their words: "which of these two replies would you rather get?". The judges will be asked the same, on their Claude account.
- leave to record, when there are fewer than 12 different conversations, and to start their server for it when it isn't running.
- a budget, when there is none.
- the graph has changes not committed: is it those they want improved, or the last commit?
- leave to add a `gbench.json`, when the graph reads a file git doesn't hold ([setup.md](setup.md)).
- the permissions `gbench start <file> --dry-run` lists, exactly those: one prompt at night ends the run.

Working alone, after that you don't ask, you say: "I do X meanwhile". If they are gone before answering, do all that needs no yes: the file, its `--dry-run`, the first version. Your own guess of what they want stands under `agent:` until they have said it, and your last message says so.

**How to go on is yours to settle. What counts as right is theirs.** Where an output could be right either way, don't guess: put its case under `disputed` in the file and go on. Results then come with and without it, and their answer goes in the file whenever it comes.

## The conversations

**Only different conversations count.** Ten turns of one thread, or one message run ten times, are one. Use what the person gives, then real ones, then ones you write yourself, varied and close to real use, and say which are yours.

| different conversations | what they can settle |
|---|---|
| fewer than 6 | nothing: read outputs side by side, and what a check passes |
| 6 to 11 | 6 settle one version, 7 settle three, 8 settle six. None is held back, so `finish` proves less |
| 12 or more | any number of versions. A third, 6 at least, is held back for `finish` and never worked on |

**Get 12 before you write a version, better 20.** With 6 held back, `finish` can be run on them once, for all your versions and experiments together. 20 conversations hold 7 back, and it can be run twice. When no more are to be had, work with what there is: `start` says what it can settle.

- What is recorded already ([setup.md](setup.md)) is yours to use.
- For more: `gbench record on --ok '<their words>'`, then the app or `gbench run` ([running.md](running.md)), then `gbench record off`, if it was you who turned it on.
- Cases belong to one graph. When the step to improve and what the person looks at are in two, write a small graph that joins them, and record on it.
- **Recording runs the whole graph for real**: an email step sends an email. Read every step's code first. Where one sends or writes something, the yes to recording doesn't cover it. Stop each run before that step ([running.md](running.md)), or ask, naming it.
- Recording needs their server running. The experiment doesn't, nor `run --seed` ([whole-graph.md](whole-graph.md)): the bench serves each version itself.

## The file

What is tested, on which cases, by which questions: one file, `gbench start <graph>` drafts it. **Read [experiment-file.md](experiment-file.md) before you write it or change a question.** Then `gbench start <file> --dry-run`, free: every fault at its line, what your conversations can settle, the cost.

## The loop

`start`, `try` and `finish` are **always two things, launched in the same message, both in the background**:

1. the line itself, such as `gbench try ../app-work`.
2. the agent `graph-bench:judging-agent`, told only: ``Judge for <the folder you run the line from>: `npx -y graph-bench@0.3.0 judge` ``. **Launch it from your main session**: one launched by a subagent can't launch its judges.

Each of the three prints, once at its start, `  the judging agent, beside this line in a shell of its own: <bench> judge`, then `, with GBENCH_HOME=<home> in its environment` when the home is not the person's: the prompt is then ``Judge for <the folder>: `GBENCH_HOME=<home> npx -y graph-bench@0.3.0 judge` ``. Start the judging agent the moment that line prints, if you haven't. Without it, the line waits for judges that never come. The line's answer wakes you. On exit 3, the line again, and the judging agent if the last one ended. Tell it nothing of what you changed.

**A line holds `--wait <minutes>`**, 8 when not given, under an agent tool's 10-minute limit, printing `still under way, <N> min: <stage>` each minute. Past it, `still under way: <stage>; the same line joins it`, exit 3, and the work goes on. Give your tool's timeout at least that long.

**If it answers that it can't launch agents**, as under an agent of an agent, do its work: run its command, launch a fresh `graph-bench:judge` for each file, told only `Read <file>, whole, and do exactly what it says.`, and again until nothing is left. If you can't launch any either, stop at `gbench try … --until replays` and hand back what you have.

1. **`gbench start experiment.yaml`** opens the experiment and tries the judges on the original. If it says that no conversation uses what your step writes by the final step, believe it: say in the file how a change would be seen, or work on another step.
2. **Make one working folder of your own**, a worktree, with the line `next:` gives, beside the repository. Its branch is yours, as the folder is. `try` takes that folder's root. Building on an older version, `next:` gives a `git switch -c` marked `(this asks the person once: it isn't in the experiment's permissions)`: a `next:` marked so needs them there, so build forward meanwhile. All your versions are commits there. Never commit, switch branch or `try .` in the checkout the person works in.
3. **Change one thing and commit it**, the subject saying the change in plain words: it names the version on the person's page.
4. **Try it on a few cases, look, decide**: the next section. Meanwhile read outputs, or write the next version in the same folder: the bench replays the commit.

**Nothing has to be complete.** Another `try`, `start` or `finish` typed while one is at work begins at once: the one before is left as it is, what is in is kept, and its own line picks it up. So never type two lines meant to run together.

Lost the thread, after a break or a long session: `gbench show` says where the experiment stands.

## A few cases first, then decide

**The person's way of working comes first.** "Try three ideas before you show me", "one replay each", "all cases on this one", "I pick what we keep": do it so, every number here is only what to do when they said nothing.

**Many ideas tried a little beat few ideas tried in full.** Most versions change nothing or lose, and a few cases show it: never run a new one on everything at once. Every step is a decision, never the next one by habit.

| step | line | look at |
|---|---|---|
| 1. it works | `gbench try <folder> --only <case>`: one replay, no judge | the output: is your change in it at all? If not, fix it before a judge is asked |
| 2. first impression | `gbench try v3 --cases 8` | the counts, then the outputs of a case it lost, one it won, one it left level |
| 3. all it works on | `gbench try v3 --cases <all of them>` | whether the lead holds on cases it hadn't seen: the verdict you may tell |
| 4. on unseen ones | `gbench finish v3 --confirm` | see Finishing |

`--cases` is how many in all: 17 after 8 sends the 9 new ones, nothing twice. Every version gets the same first ones, each from another conversation. **Pass it on every new version**: without it, `try` runs all of them. 8, because with fewer than 6 no result is possible, with 6 or 7 it must win every one, with 8 it may lose one. With more than 30 to work on, stop once halfway.

**After each step, one of three:**

- **Leave it**: as many down as up, or the outputs show the idea doesn't do what you meant. A fix of a plain fault is the exception: it stays when its own case is right now and nothing else got worse, whatever the count. Nothing to stop or tidy: commit another idea and try that one.
- **Repair it**: it wins where you meant it to and loses for a reason you read. The repair is a new version, on 8 cases again.
- **Go on**: at least two more cases up than down, and the outputs show why. Only this one earns more cases. A big change that shows no lead on 8 is over; a small one may be real and missed, so come back to it only if nothing bigger is left.

In pair, show the count and two outputs side by side, say which of the three you would do, and let them choose. Alone, choose and go on.

**What to compare with**: the original, as `try` does by itself. `--against v3` when two versions both beat it and you must pick, or when v5 repairs v3 and you need to know that it did.

**How many replays**: 3 a case. `--replays 1` when many ideas wait and the budget is short: a third of the cost, and it still shows a big change; more than 3 only when the same case goes both ways from one replay to the next. More cases tell more than more replays of the same.

**Which questions**: start with the one that decides, the one your change could most plausibly break, and every check a program can do, which cost nothing. Add the others that need a judge once a version is worth keeping: `gbench set-aside` the ones left behind, edit the file, `start`.

**Honest with yourself**:

- A count on 8 cases steers your work. It is never a result: don't tell it as one.
- **Don't stop at the step where it first says better**: looking again and again, chance shows a "better" sooner or later. The version you keep goes to all the cases, then to `--confirm`, whatever the steps said.
- Never pick the cases, or add only to those that look good: `--cases` takes them in their order.
- **Before you call a lost case chance, read its raw answer** (`gbench show v3/r4`), one lost in a single replay of three above all: that is how a bug in the code hides.
- **An empty output can pass every `must not worsen` question.** Have a check that something is there.
- Say how many versions you tried. The best of ten looks better than it is.

## Reading a verdict

```
v3 · the day first, then what to do if late
  final step    leaves-no-question: better · 8 of 10 cases up, 1 down
  better        says-when-it-arrives: 9 of 10 cases up, 0 down
  can't tell    feels-looked-after: 2 of 10 down, up to 4 could hide · 4 more conversations would settle it
  no loss seen  stays-10-to-45-words: 0 of 10 down, up to 2 could hide
  look at       r4 loses 3 of 3 on feels-looked-after: "never says which day"
next: gbench show v3/r4
```

Start with the final step: it is what the person looks at. There is no overall winner, each question stands alone.

| it says | do |
|---|---|
| **better** | it holds against the original, on the cases it ran on: the count beside it says how many |
| **worse** | read the cases under `look at`. Repair it, or go back to the version before |
| **can't tell** | no news, good or bad. With cases down, read them before you build on it: three unclear ones have hidden a real loss |
| **no loss seen** | the best that a question under `must not worsen` can say |

**Don't act on a count the verdict calls `can't tell`**: 4 cases of 5 up is often luck, and the next version would be built on it.

`gbench show v3/r4` gives both outputs and the judges' words. `gbench why v3/r4 '<question>'` asks the model itself: a lead, no proof.

## Choosing the next version

- **Know what goes wrong before the first version**: read ten outputs, name the kinds of failure, count them. The commonest that matters to the person is the target.
- **Write down three to five ideas, different in kind**, not five wordings of one: what the call is given, its instructions, the model, a tool, splitting the step, taking it out. Try the ones that could change most first, and polish last.
- Go from a failure you read, not from a hunch: say which cases it should turn. After the first look, check those cases first: if they didn't turn, the idea is wrong, whatever the count.
- Small fixes can be unclear one by one and clear together: keep each that does no harm, stack them, and try the stack against the original.
- Two versions that win on different failures: join them in one, and try it against the better of the two.
- Build on the best version so far, even one that lost somewhere, if you can repair the loss.
- Two versions without a gain on the same idea: change the idea.
- **Another model is a version like any other**: change it in the code, commit, name it under `may pay for`, `gbench try`. The budget pays for its replays.
- Stop when `good enough` is met, or when no failure is left that you know how to turn.

## Finishing

**`gbench finish v3`** writes a report beside the file on what is in, however far it is, and sends nothing. **`gbench finish v3 --confirm`** first replays that version and the original on the conversations held back: the only proof on cases no version was made from. Confirm the one version you would ship, once it ran on all it works on.

- **`--confirm` costs up to two full tries: keep that back** from the budget. With less left, `finish v3` alone, or `gbench finish` with no version, ends with what was learnt.
- **`confirmed`** rests on the questions to win alone: one of them better again, none worse. A `must not worsen` question either `held` or `got worse`, and one that got worse confirms nothing. `how sure` says `a result counts only when it is 95 % sure`, more at each later look at the conversations held back.
- `but not confirmed under the questions first asked` appears when the questions changed on the way: the version is judged on the held-back conversations under the first set too, so a change of questions can't turn a result unsaid. Report both.
- **Not confirmed** is an answer too. Read which question failed and why, and not the conversations held back: a version made from one of those can't be confirmed on them. Go on if the budget and the looks left allow it.

The code stays as it is: the version is a commit in your folder, and taking it into their branch is theirs to say.

## What you tell the person

Five lines in all, as [SKILL.md](../SKILL.md) says to write:

> With this version customers would read the arrival day in the first sentence. It did better in 9 conversations of 10, and no loss was seen in kindness or facts. It is the commit "the day first" on `desk-work`, not merged. The replies side by side: http://localhost:4174/open/4e24acad1cc80eba?home=4911fa#exp:1/compare:3

"9 of 10 cases up" is how many did better, never how many are right. Then, in a few words, only what applies:

- what got worse, and what `can't tell` leaves open.
- it wasn't confirmed: not asked, or worse there, no difference there, too few to tell. Only the last is "likely, not proven".
- most conversations were written by you.
- the version uses another model or more calls, with what a run costs before and after (`--cost`).
- each disputed case, with the one question that settles it.

What the experiment cost, the judges and the versions that lost are in the report beside the file: say them when they ask, or have asked before.
