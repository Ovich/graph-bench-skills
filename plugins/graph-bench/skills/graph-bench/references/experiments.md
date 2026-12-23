# Make it better, or know whether a change helped

An experiment shows what a change does to real recorded inputs: the code before and after, side by side, judged blind. It is a tool for developing, not a ceremony: **run the smallest thing that answers the question, show it, decide the next one.**

## Start from what they want to know

| They say | Run | Enough when |
|---|---|---|
| "did my fix work?" | their commit, on the 1 to 3 cases where it went wrong, `--cases r4,r9`; the original is the commit before the fix | the fault is gone in every replay, read in the outputs |
| "is this better?", "try this idea" | a first wave of about 8 cases | you can say leave it, repair it or go on |
| "make this step better" | several ideas, a first wave each, more waves for the best | the best one holds on cases it hadn't seen |
| "can I ship it?", "does it break anything?" | many cases, then the final check | the result holds on cases no version ran on |
| "is v4 better than v3?" | `gbench try v4 --against v3`, on the cases both have run, then more | one leads clearly, or neither does and they pick |
| "too slow", "too dear" | fewer cases, `--replays 1`, fewer questions for judges | they get an answer sooner; say that small gains won't show |
| "why does it say that?" | no experiment: [reading.md](reading.md) | |

**What they say wins over any number here**: "all of them", "one replay each", "only the nurses", "three ideas before you show me". Do it, and say first what it costs them, when it does:

- **every case used leaves none for the final check**, short of new recordings.
- **many cases take many judges**, on the Claude account they work with, not on the budget: say how many judgments, from the bench's answer.
- one replay each gives no noise band, so a small difference can't be told from chance.

**How closely they work with you** shows in how they ask. Talking with you about the change: in pair, each wave waits for their go. What they asked for is the go for all it takes: "try this" for the first wave, "run everything" for everything. "Work on it tonight", "tell me when it's done": alone, you choose and go on, and wait for nothing, until the goal is met, no idea is left that a failure you read supports, or the budget is spent. Then the final check, when what is left pays for it. Unclear: in pair. They change it at any moment.

## Before the first version

As much of this as the question needs: to check a fix, the outputs that were wrong and one question or check that names the fault are enough.

1. **Read about ten outputs** of the step (`gbench show <graph>/<run>/<call>:response`), or all there are. Name what goes wrong, count it, and take the kind that matters most to the person.
2. **Find what they look at in the end**: the reply, the report, the rows of the CV. A better step whose output never gets there is the costliest mistake there is.
3. **Look at what was tried before**: `gbench show` lists the project's experiments. Don't try again what lost, unless you can say what is different now.
4. **Write the file**: the goal, the original, the questions. `gbench start <graph>` drafts it; read [experiment-file.md](experiment-file.md) before you fill it. `gbench start <file> --dry-run` is free, and names each fault at its line.

Ask the person in one message what only they can give, and only what is missing: what a better output is, in their words; a budget; leave to record; whether uncommitted changes are theirs to improve or not. **What counts as right is theirs**: an output that could be right either way goes under `disputed`, and you go on.

Too few recordings, none of the kind that fails, or the graph changed since they were made: [recording-cases.md](recording-cases.md). Few is no reason to wait: start on what there is.

## A wave

`gbench start <file>` opens the experiment. Then, for each version:

1. **Change one thing and commit it** in a working folder of your own, the worktree the bench's `next:` line gives, never in the checkout the person works in. A change they committed themselves is a version too: try that commit. The subject says the change in plain words: it names the version on their page.
2. **Check it does what you meant**: `gbench try <folder> --only <case>`, one replay, no judge. Your change isn't in the output: fix it first.
3. **Run a wave**: `gbench try v3 --cases 8`. The judging agent goes with it (*Running the lines*).
4. **Read outputs, not only counts**: one it won, one it lost, one left level, `gbench show v3/<case>`. Then decide.

| Say | With |
|---|---|
| how many cases, in all: 16 after 8 sends the 8 new ones | `--cases 16` |
| which ones: named, by tag, or every one | `--cases r4,r9` · `--cases domain:nurse` · `--cases all` |
| how many replays of each, 3 when not said | `--replays 1` |
| compared with what, the original when not said | `--against v2` |

A number takes the same cases for every version, the newest recordings first, from different conversations and kinds. The original runs only on the cases a wave uses, once for all versions, and shows there how much it moves by itself: the **noise band**, which gets surer with each wave.

**After each wave, one of four**, with its reason from the outputs:

- **Leave it**: as many down as up, or the idea doesn't do what you meant. Nothing to tidy: commit the next idea.
- **Repair it**: it wins where you meant, and loses for a reason you read. This comes before going on. The repair is a new version.
- **Go on**: at least two more up than down, no loss you can explain by the change. Only this earns another wave: more cases, or the kind you haven't covered.
- **Keep it**: a fix of a plain fault, right now on its own cases, nothing else worse. It needs no win.

**In pair, a wave ends in one message** that stands alone on a phone: what happened, one output before and after in two or three lines, what surprised you, which of the four you would do, one question. Alone, take the decision and go on.

## Choosing what to try

- **Many ideas tried a little beat few tried in full.** Most change nothing or lose, and a few cases show it.
- **Three to five ideas different in kind**, not five wordings of one: what the call is given, its instructions, the model, a tool, splitting the step, taking it out. What could change most goes first, polish last.
- **Say which cases an idea should turn**, and look at those first. They didn't turn: the idea is wrong, whatever the count.
- Two versions that win on different failures: join them, `--against` the better of the two.
- Small fixes can be unclear one by one and clear together: keep those that do no harm, and try the stack against the original.
- Two versions without a gain on one idea: change the idea.
- Another model is a version like any other: change it in the code, and name it under `may pay for`.

## What a count can tell you

| The bench says | It means |
|---|---|
| **better**, **worse** | beyond chance and beyond the noise band, on the cases it ran on |
| **can't tell** | no news, good or bad. Read the cases that went down before you build on it |
| **no loss seen** | the best a `must not worsen` question can say |

- **A first wave steers, it proves nothing**: it shows big changes only, and fewer than 6 conversations can never read better. Ten turns of one conversation count as one.
- **Cases you picked by name show whether the fault is gone**, not whether the version is better in general: say so when you tell it.
- **Before you call a lost case chance, read its raw answers**, each replay's (`gbench show v3/<case>`), one lost in a single replay of three above all: that is how a bug hides.
- **An empty output can pass every `must not worsen` question**: have a check that something is there.
- **Looked at often enough, chance says "better" once.** What you keep goes on to more cases whatever the first wave said, and you say how many versions you tried.

`gbench why v3/<case> '<question>'` asks the model itself: a lead, no proof.

## The final check

Before something is shipped for good, or when they ask for proof: `gbench finish v3 --confirm` runs the version and the original on cases no version has run on, so nothing was tuned on them. It is compared with the original, whatever else you compared it with, so first settle which version you would ship: the check is for that one, once. None left: it says so, record new ones. Not confirmed is an answer too: read why, and never build a version from those cases and confirm it on them.

`gbench finish v3` alone sends nothing: it writes the report on what is in, however far it is. The version stays a commit in your folder. Taking it into their branch is theirs to say.

## Running the lines

`start`, `try` and `finish` are **always two things, launched in the same message, both in the background**:

1. the line itself, such as `gbench try ../app-work`.
2. the agent `graph-bench:judging-agent`, launched with your agent tool, told only: ``Judge for <the folder you run the line from>: `npx -y graph-bench@0.3.0 judge` ``. **Launch it from your main session**: one launched by a subagent can't launch its judges.

Each of the three prints, once at its start, `  the judging agent, beside this line in a shell of its own: <bench> judge`, then `, with GBENCH_HOME=<home> in its environment` when the home is not the person's: the prompt is then ``Judge for <the folder>: `GBENCH_HOME=<home> npx -y graph-bench@0.3.0 judge` ``. Without it, the line waits for judges that never come. The line's answer wakes you. On exit 3, the line again, and the judging agent if the last one ended. Tell it nothing of what you changed.

**A line holds `--wait <minutes>`**, 8 when not given, under an agent tool's 10-minute limit, printing `still under way, <N> min: <stage>` each minute. Past it, `still under way: <stage>; the same line joins it`, exit 3, and the work goes on.

**It answers that it can't launch agents**: [judging-without-it.md](judging-without-it.md).

**Another line can start while one is at work**: the one before is left as it is, what is in is kept, and its own line picks it up. So never type two that are meant to run together. Lost the thread: `gbench show` says where the experiment stands.

## What you tell the person

Five lines in all, as [SKILL.md](../SKILL.md) says to write:

> With this version customers would read the arrival day in the first sentence. It did better in 9 conversations of 10, and no loss was seen in kindness or facts. It is the commit "the day first" on `desk-work`, not merged. The replies side by side: http://localhost:4174/open/4e24acad1cc80eba?home=4911fa#exp:1/compare:3

"9 of 10" is how many did better, never how many are right. Then, in a few words, only what applies: what got worse or stays open; that it ran on few cases, or on ones you picked or wrote; that it wasn't confirmed; another model or more calls, with what a run costs before and after (`--cost`); each disputed case, with the one question that settles it. What the experiment cost and which versions lost: when they ask, or have asked before.
