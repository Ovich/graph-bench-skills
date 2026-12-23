# An experiment, run on your own

You get a goal, and work until it is met or the budget is spent. **You never wait for the person.** They may look, steer or step in at any moment, and leave again.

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

After that you don't ask, you say: "I do X meanwhile". If they are gone before answering, do all that needs no yes: the file, its `--dry-run`, the first version. Your own guess of what they want stands under `agent:` until they have said it, and your last message says so.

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

An experiment is one file in the project: `experiment.yaml` here, `experiments/<graph>.yaml` beside `gbench.json`, else beside `langgraph.json`, when `gbench start <graph>` drafts it. To change the experiment, edit the file.

```yaml
person:                          # theirs: changed only when they say so
  see: Customers learn when their order arrives, in a reply they'd want to receive
  may pay for: [claude-haiku-5-5]

agent:                           # yours; a line moves up when they decide it
  final: support/send_reply      # the step whose output they look at; here it only writes the state
  work_on: support/write_reply   # the step to improve
  cases: { from: recording:3 }
  better:
    says-when-it-arrives: Which reply tells the customer sooner when the order arrives?
  must not worsen:
    feels-looked-after: "Which reply, if it were yours, would make you feel looked after?"
    promises-only-true: { yes or no: Does it promise only what the shop can keep? }
    stays-10-to-45-words: { check: words 10-45 }
    day-comes-first: { check: ./checks/day-first.mjs }
  at the final step:
    better: { leaves-no-question: Which message leaves the customer with no question to ask? }
  good enough: the day in 9 replies of 10, nothing worse
  safe to replay: [write_reply, send_reply]
```

Any line may stand under either: where it stands says who decided it, as `gbench start <graph>` drafts it. `gbench start --help` has every line, and how to write a check, a reader and references. What it can't tell you:

- **Find the questions in the outputs.** Read ten recorded ones, not three (`gbench show support/r1/0001:response`, a whole graph's `gbench show <graph>/<run> --state`), note what is wrong with each, and ask about that.
- **Names the person understands alone**, as they read them on the page without the question beside: three words at least, saying what does what, `outsider-understands-section` and not `clear`. The same for the conversations: `gbench run … --label nurse-to-clinic-lead`, never a date, a number or a piece of an id.
- **One thing a question**, answered from the output alone: a judge knows nothing of your change. If it needs to see what the customer asked, a **reader**, a small program, shows it that.
- **The form**: which of two is better, for most things. `yes or no` for facts. A **check**, a program, for whatever a program can tell. `grade` where the degree matters. Five questions for judges at most, as many checks as you like.
- **What an output should hold**, when the person has it (their own examples, never text an agent wrote): `references: <file>`, an entry a case. Checks receive their case's entry, judges never see it.
- **`must not worsen` holds what your change could cost.** Shorter could be colder: ask about warmth.
- **Watch for a question that rewards length**: the longer reply wins, whatever it says. Ask about the reader's wish, as `feels-looked-after` does, not about the words.
- **`safe to replay`**: these steps run for real at every replay, the original's first. One that sends or writes for real is not listed, or is made safe **in the original too**: commit the stub on a branch of yours, and name it under `original:` before you start.
- **A check or a reader is a file beside this one**, named by its path. The bench reads it from the working copy: nothing needs committing.
- **A check declares the nodes it reads**: `export const nodes = ["<node>", …]`, or `"*"` for every node of a whole graph. Without it `--dry-run` says `declares no nodes`.

`gbench start experiment.yaml --dry-run` is free: every fault at its line, what your conversations can settle, the cost.

## The loop

`start`, `try` and `finish` are **always two things, launched in the same message, both in the background**:

1. the line itself, such as `gbench try ../app-work`.
2. the agent `graph-bench:judging-agent`, told only: ``Judge for <the folder you run the line from>: `npx -y graph-bench@0.3.0 judge` ``. **Launch it from your main session**: one launched by a subagent can't launch its judges.

Each of the three prints, once at its start, `  the judging agent, beside this line in a shell of its own: <bench> judge`, then `, with GBENCH_HOME=<home> in its environment` when the home is not the person's: the prompt is then ``Judge for <the folder>: `GBENCH_HOME=<home> npx -y graph-bench@0.3.0 judge` ``. Start the judging agent the moment that line prints, if you haven't. Without it, the line waits for judges that never come. The line's answer wakes you. On exit 3, the line again, and the judging agent if the last one ended. Tell it nothing of what you changed.

**A line holds `--wait <minutes>`**, 8 when not given, under an agent tool's 10-minute limit, printing `still under way, <N> min: <stage>` each minute. Past it, `still under way: <stage>; the same line joins it`, exit 3, and the work goes on. Give your tool's timeout at least that long.

**If it answers that it can't launch agents**, as under an agent of an agent, do its work: run its command, launch a fresh `graph-bench:judge` for each file, told only `Read <file>, whole, and do exactly what it says.`, and again until nothing is left. If you can't launch any either, stop at `gbench try … --until replays` and hand back what you have.

1. **`gbench start experiment.yaml`** replays the original and tries the judges on it. If it says that no conversation uses what your step writes by the final step, believe it: say in the file how a change would be seen, or work on another step.
2. **Make one working folder of your own**, a worktree, with the line `next:` gives, beside the repository. Its branch is yours, as the folder is. `try` takes that folder's root. Building on an older version, `next:` gives a `git switch -c` marked `(this asks the person once: it isn't in the experiment's permissions)`: a `next:` marked so needs them there, so build forward meanwhile. All your versions are commits there. Never commit, switch branch or `try .` in the checkout the person works in.
3. **Change one thing and commit it**, the subject saying the change in plain words: it names the version on the person's page.
4. **`gbench try <the folder>`.** Meanwhile read outputs, or write the next version in the same folder: the bench replays the commit.
5. Read the verdict, choose, go back to 3.

A cheap look first: `gbench try … --only <case>`, one replay, no judge. Lost the thread, after a break or a long session: `gbench show` says where the experiment stands.

## A try runs in waves

`try` replays a version in waves: first a **quick look**, one case a conversation, replayed once and judged in full; then the rest by whole conversations, two or three waves. Its first line says the plan, what it may send at most, and the budget left. After each wave it says the tally so far, `won 3 of 3 so far · not a verdict yet`: no better or worse is said before the last wave.

**A version that can't win any more stops** after the wave that shows it:

```
v2 · the day first
  better out of reach after wave 1 (3 of 7 conversations): stopped for futility · not won: 2 of 3 judged
  not replayed: waves 2–3 · 4 conversations · 32 replays and 256 judgments not sent · optional: gbench try v2 --full
hint: stopped: better out of reach · commit a new idea, then gbench try
next: gbench show v2 --not-won
```

- **The stop is final for a plain `try`**: the same line again sends nothing and says the stop. Read `show v2 --not-won`, the cases it didn't win, and commit a new idea.
- **`--full`** is the only way on: no early stop, every wave replayed and judged; it also continues a stopped version. Only when the person asks to see one whole.
- **`--quick`** stops after the quick look: a cheap first read, `not a verdict`. A later `gbench try v2` goes on from it, nothing replayed twice.
- **Too few conversations** for a result at this bar: the round stops before anything is sent, `better out of reach: 7 conversations, a result needs 8`. Record more, or `--quick` to read outputs.
- **A breached guard vetoes the version**: the round stops on it (`<guard> breached after wave 1 whatever the rest gives`), or, on a complete round, `<guard> breached: finish will refuse; commit a fix, then gbench try`. Never `finish` it.

What a stop means, for the person: an early stop never changes a verdict. A stopped version could not have read better even with every conversation replayed, so the chance of a false "better" and the chance of catching a real gain are those of a full round. Stopping saves replays only. "Better" must also leave the original's own band, how far it moves against itself: centred on no change, from its replays at `start`.

How much it finds and saves, at the 95 % bar (more at stricter bars): with 7 conversations a real +0.3 reads better 14 % of the time, +0.6 63 % of the time. About half of the versions that change nothing stop by wave 1, about 95 % by wave 2: about 37 % of the replays saved on average.

## Reading a verdict

```
v3 · the day first, then what to do if late · built on v2
  final step    leaves-no-question: better · 8 of 10 cases up, 1 down
  better        says-when-it-arrives: 9 of 10 cases up, 0 down · against v2: can't tell
  can't tell    feels-looked-after: 2 of 10 down, up to 4 could hide · 4 more conversations would settle it
  no loss seen  stays-10-to-45-words: 0 of 10 down, up to 2 could hide
  look at       r4 loses 3 of 3 on feels-looked-after: "never says which day"
next: gbench show v3/r4
```

Start with the final step: it is what the person looks at. There is no overall winner, each question stands alone.

| it says | do |
|---|---|
| **better** | it holds against the original. Read `against v2` to know whether this change did it |
| **worse** | read the cases under `look at`. Repair it, or go back to the version before |
| **can't tell** | no news, good or bad. With cases down, read them before you build on it: three unclear ones have hidden a real loss |
| **no loss seen** | the best that a question under `must not worsen` can say |

**Don't act on a count the verdict calls `can't tell`**: 4 cases of 5 up is often luck, and the next version would be built on it.

`gbench show v3/r4` gives both outputs and the judges' words. `gbench why v3/r4 '<question>'` asks the model itself: a lead, no proof.

## Choosing the next version

- Go from a failure you read, not from a hunch: say which cases it should turn.
- Build on the best version so far, even one that lost somewhere, if you can repair the loss.
- Two versions without a gain on the same idea: change the idea. Beyond the wording, there is what the call is given, the model, a tool, splitting the step, taking it out.
- **Another model is a version like any other**: change it in the code, commit, name it under `may pay for`, `gbench try`. The budget pays for its replays.
- Stop when `good enough` is met, or when no failure is left that you know how to turn.

## Changing the questions

Edit the file, then `start` again: every version is judged again on the outputs kept, with nothing replayed. A reader or a check changed is a changed question too, held to the same rules: `--dry-run` says `reader changed: <n> judgments asked again, 0 replays (<question>)`. Versions that lead nowhere first: `gbench set-aside v3 v4` keeps them readable but judges them no more (`--undo` brings one back). Nothing catches a question bent to fit a version, as fresh judges apply it faithfully. So:

- **Never because a version lost on it.** Only for a fault you can show in the outputs: it rewards length, two judges read it two ways, it asks two things.
- `must not worsen` is tightened or added to, never loosened.
- Not once `finish` has read the conversations held back.

Other conversations, another step or another original make another experiment.

## Finishing

**`gbench finish v3`** replays that version and the original on the conversations held back, and writes a report beside the file. Finish with the one version you would ship.

- **It costs up to two tries: keep that back** from the budget. With less left, `gbench finish` with no version is free, and ends with what was learnt.
- **`confirmed`** rests on the questions to win alone: one of them better again, none worse. A `must not worsen` question either `held` or `got worse`, and one that got worse confirms nothing. `how sure` says `a result counts only when it is 95 % sure`, more at each later look at the conversations held back.
- `but not confirmed under the questions first asked` appears when the questions changed on the way: the version is judged on the held-back conversations under the first set too, so a change of questions can't turn a result unsaid. Report both.
- **Not confirmed** is an answer too. Read which question failed and why, and not the conversations held back: a version made from one of those can't be confirmed on them. Go on if the budget and the looks left allow it.

The code stays as it is: the version is a commit in your folder, and taking it into their branch is theirs to say.

## What you tell the person

Five lines in all, as [SKILL.md](../SKILL.md) says to write:

> With this version customers would read the arrival day in the first sentence. It did better in 9 conversations of 10, and no loss was seen in kindness or facts. It is the commit "the day first" on `desk-work`, not merged. The replies side by side: http://localhost:4174/open/4e24acad1cc80eba?home=4911fa#exp:1/compare:3

"9 of 10 cases up" is how many did better, never how many are right. Then, in a few words, only what applies:

- what got worse, and what `can't tell` leaves open.
- `finish` didn't confirm it: worse there, no difference there, or too few to tell. Only the last is "likely, not proven".
- most conversations were written by you.
- the version uses another model or more calls, with what a run costs before and after (`--cost`).
- each disputed case, with the one question that settles it.

Not what the experiment cost, the judges or the versions that lost: the report beside the file has them.

## When they want to be closer

"Show me each version before you run it", "let me read the outputs first", "I'll decide what we keep": do so for as long as they say. `gbench try … --until replays` stops before the judges, so you can read together. When they leave, go on alone.
