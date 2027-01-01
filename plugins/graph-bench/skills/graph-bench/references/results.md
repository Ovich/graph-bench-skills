# Read a result, tell the person

| The bench says | It means |
|---|---|
| **better**, **worse** | beyond chance, on the cases it ran on. Under six cases it says how little that is |
| **same** | no replay went better or worse, or next to no change. No difference seen, which doesn't prove there is none |
| **can't tell** | inconclusive: a gain and a loss are both still possible. Common on 8 cases. A reason for 8 more when the idea is worth it. On a guardrail, say "no loss shown, one could be hidden", never "nothing got worse" |
| **better in 3 of 3: refund-refused (kind)** | that case won every replay, on that question. A count: among ten cases one does by chance. Read the case; it is no reason to keep the version |
| **earlier rubric** | judged before you changed it: `gbench try <version>` judges it on today's |

**You read what the person sees on their page**, in the same order: a version, then a pair you pick. The rest you ask for, one question a line.

1. **`gbench show v1`**: the criteria with their score and interval, then the cases, a line each, a column a criterion, a sign a replay, and why it lost, in the judges' words. What was lost comes first. One reason alone reads like chance; three alike are the next version.
2. **`gbench show v1 --sent`**, once a version, before you decide the next: what it changed in what the model is sent. Words `no longer said to the model` that you did not mean to take out: the version is not the one you think, correct it before you read its result. `gbench try` says them too, before the judging, and `gbench show v1` after.
3. **`gbench show v1/<case>/<replay>`** on the pairs that puzzle you: each judgement with its reasons, then what the judges read, both sides.

| To find out | Ask |
|---|---|
| what this pair's calls were sent, line by line; a change marked `from call <n>` is an earlier answer's | `gbench show v1/<case>/<replay> --sent` |
| which step wrote the words | `gbench show v1/<case>/<replay> --calls all` |
| which lines of the outputs differ | `gbench show v1 --diff` |
| why each no to a yes or no criterion, and where a check fails | `gbench show v1 --no` |
| every reason it lost | `gbench show v1 --lost` |

4. **Read the raw answers before you call a loss chance**, a case lost in one replay of three above all: that is how a bug hides.
5. **The questions look wrong, not the version**: the reasons praise length, or the judges contradict each other: [rubric.md](rubric.md#review-the-rubric-at-v2-or-v3).

- **An empty output can pass every guardrail**: have a check that something is there, `{ check: words 5-200 }` with bounds from real outputs.
- **Until the question that decides has answered, there is no result**, whatever the others say. A win is the whole version's: judges' reasons may suggest which of its changes did it, only a version with that one alone shows it.
- **The numbers don't choose.** Keep the version you want, a worse one included, go on from it, and say which and why.

## After a round

Whenever a round's judging ends and you write to the person, these three, in this order, the count before the result:

1. **What was tried, on how many of how many**: the cases of the experiment, from the first lines of `gbench show`.
2. **What it looks like so far.** On one or two cases it is a first look: never "final", "no better", "it works".
3. **What you do next, and what is left untried**, with its cost: a first wave, the rest, or the next version.

> The version that writes a job's work down without asking ran on 2 of the 16 cases, both picked because they were hard. So far it still asks in 3 tries of 6, too few to tell. I'm running it on six more now, about 6 cents.

> It has now run on 8 of the 16, and there is no clear gain. I'd go to the next version, which takes the choice to ask away. The other 8 would cost about 5 cents, if you'd rather see them first.

**Never propose the next version without the count of what this one wasn't tried on.**

## At the end

Five lines in all, in their words and none of the field's, as [SKILL.md](../SKILL.md) says to write:

> With this version customers would read the arrival day in the first sentence. It did better in 9 cases of 10, and no loss was seen in kindness or facts. It is the commit "the day first" on `reply-work`, not merged. The replies side by side: <the page's address>

"9 of 10" is how many did better, never how many are right. Then, in a few words, only what applies: what got worse; that it ran on few cases, or on ones you chose or wrote; that it wasn't confirmed; what wasn't measured; another model or more calls, with what a run costs before and after (`--cost`); each disputed case, with the one question that settles it.
