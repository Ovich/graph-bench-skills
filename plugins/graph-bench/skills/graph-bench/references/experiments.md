# An experiment, run on your own

You are given a goal, and work until it is answered or the budget is spent. **You never wait for the person.** They can look, steer or step in at any moment, and leave again.

## What you ask, once

Everything only they can give, in one message, at the start:

- leave to record, first of all, when there are fewer than 12 conversations;
- what they want to see, and where they see it;
- a budget, when `gbench budget` shows none;
- the permissions `start --check` lists: one prompt at night ends the run.

After that you don't ask, you say: "I do X meanwhile". How to go on is yours to settle. **What is right is not**: when an output could be right either way, don't guess. Put its case under `disputed`, say so, and go on; results then come with and without it. Their answer, whenever it comes, goes in the file.

If they didn't say which step to improve, finding it is your first job: read what their runs did ([calls.md](calls.md)).

## The conversations

A **case** is one recorded input of the step. Cases of one conversation count as one, so record separate ones, varied, as close to real use as you can.

- **Under 12, get more before you write a version.** Fewer than 6 settle nothing: read their outputs side by side, and what a check passes. Six are enough for one version; a second needs 7. From 12, a third is held back (6 at least) and never worked on, `finish` confirms on them, and you can try as many versions as you like. `start` opens on it when there are too few.
- **What is recorded already is yours to use**: `gbench record` lists the recordings, `gbench record <n>` one's runs. For more: `gbench record on`, use the app or `gbench run` ([runs.md](runs.md)), `gbench record off`.
- No server has to run for an experiment: the bench serves each version itself.
- **Cases belong to a graph.** When the step to improve and the one the person sees are in two graphs, write a small graph that joins them, record the conversations on it once, and work there.

## The file

An experiment is one file in the project, `experiment.yaml`. To change the experiment, edit the file.

```yaml
person:                          # theirs: changed only when they say so
  see: Customers learn when their order arrives, in a reply they'd want to receive
  final: support/send_reply      # the step they finally see, later in the same graph
  work_on: support/write_reply   # the step to improve

agent:                           # yours; a line moves up when they decide it
  cases: { recording: 3 }
  better:
    says when: Which reply tells the customer sooner when the order arrives?
  must not worsen:
    kind: "Which reply, if it were yours, would make you feel looked after?"
    facts: { yes or no: Does it promise only what the shop can keep? }
    length: { check: words 10-45 }
    day first: { check: ./checks/day-first.mjs }
  at the final step:
    better: { answers: Which message leaves the customer with no question to ask? }
  good enough: the day in 9 replies of 10, nothing worse
  may pay for: [claude-haiku-5-5]
  safe to replay: [write_reply, send_reply]
```

`gbench start --help` has every line, and how to write a check, a reader and references. A question that holds a comma or a colon goes in quotes, as `kind` does. What it can't tell you:

- **Find the questions in the outputs.** Read ten recorded ones (`gbench show support/r1/0001:response`), not three; note what is wrong with each, and ask about that.
- **One thing a question**, answered from the output alone. A judge knows nothing of your change. If it needs what the customer asked to answer, add a reader that shows it.
- **The form**: which of two is better, for most things; `yes or no` for facts; `check`, a program, for anything a program can tell; `grade` when the degree matters. Five questions for judges at most, as many checks as you like.
- **A check or a reader of yours is a file beside this one**, named by its path and committed with it. It is read from there, never from a version's commit. Edited, it asks another question: `start` again.
- **`must not worsen` holds what your change could cost.** Shorter could be colder: ask about warmth.
- **A question about warmth can end up measuring length**: the longer reply wins, whatever it says. Ask about the wish, not the words, as `kind` does, and read three losses before you reword it.
- **`safe to replay`**: these steps run for real at every replay. Read their code first. One that sends or writes for real is made safe, or not listed.

`gbench start experiment.yaml --check` is free: every fault at its line, how the project's packages are installed, what the run will cost. What it says first, above the cases, stops nothing, such as no question under `better`: go on only if you meant it.

## The loop

`start`, `try` and `finish` are **always two things, launched in the same message, both in the background**:

1. the line itself, such as `gbench try ../app-work`;
2. a judging agent, `graph-bench:judging-agent`, told only: ``Judge for <the project's folder>: `npx -y graph-bench@0.2.0 judge` ``

Without the second, the first waits for judges that never come. It launches a fresh judge for each file and ends by itself; say nothing to it of what you changed. The line's answer wakes you. Exit 3: both again. If it answers that it can't launch agents, as happens when you are yourself an agent of an agent, do its work: run its command, launch a fresh `graph-bench:judge` for each file, told only `Read <file>, whole, and do exactly what it says.`, and again until nothing is left.

1. **`gbench start experiment.yaml`** replays the original and tries the judges on it. If it finds that no case uses what your step writes at the final step, stop and think before you write a version: can improving this step change what they see? If so, say how in the file, as it asks. If not, work on another step.
2. **Make one working folder**, with the line `next:` gives. All your versions are commits there.
3. **Change one thing, commit it**, the subject saying the change in plain words: it names the version on the person's page.
4. **`gbench try <the folder>`.** Meanwhile, read outputs or write the next version in the same folder: the bench replays the commit, not the folder.
5. Read the verdict, choose, go back to 3.

For a cheap look first: `try … --only <case>`, one replay, no judge.

## Reading a verdict

```
v3 · the day first, then what to do if late · built on v2
  final step    answers: better · 8 of 10 cases up, 1 down
  better        says when: 9 of 10 cases up, 0 down · against v2: can't tell
  can't tell    kind: 2 of 10 down, up to 5 could hide · 12 more conversations would settle it
  no loss seen  length: 0 of 10 down, up to 2 could hide
  look at       r4 loses 3 of 3 on kind: "never says which day"
next: gbench show v3/r4
```

Start with the final step: it is what the person sees. There is no overall winner; each question stands alone.

| it says | do |
|---|---|
| **better** | your change did it if it's better against the version before too |
| **worse** | read the cases under `look at`. Repair it, or go back to the version before |
| **can't tell**, with cases down | a lead, not noise: three unclear cases have hidden a real loss. Read those cases before you build on it |
| **no loss seen** | the best a question that must not worsen can say with these conversations |
| *N more conversations would settle it* | record them if the answer decides something |

`gbench show v3/r4` gives both outputs, the judges' words and each call's raw answer. `gbench why v3/r4 '<question>'` asks the model itself: a lead, no proof.

## Choosing the next version

- Go from a failure you read, not from a hunch: say which cases it should turn.
- Build on the best version so far, even one that lost somewhere, if you can repair the loss. To go back to an older one, branch from its commit in the same folder.
- Two versions without a gain on the same idea: change the idea. Other than the wording: what the call is given, the model, a tool, splitting the step, taking it out.
- Stop when `good enough` is met, or when you have no failure left that you know how to turn.

## Changing the questions

Nothing catches questions bent to fit a version: fresh judges apply them faithfully. So change them:

- for a fault you saw in the outputs, never because of a verdict;
- to add or tighten what must not worsen, never to loosen it;
- before `finish` has read the held-back conversations.

Edit the file, then `start` again: every version is judged again on the outputs kept, at no replay cost. With no conversation held back, each change raises the evidence asked for; the report names the first questions when they give another result. Other cases, another step or another original make another experiment.

## Finishing

**`gbench finish v3`** replays it and the original on the conversations held back, and writes a report beside the file. Finish with the one version you would ship: with 6 held back there is one look, ever, in this experiment or another; each further one takes a conversation more.

- **Not confirmed** is an answer too. Read why; go on if the budget allows.
- **Nothing worth keeping?** `gbench finish`, with no version, ends with what was learnt.
- **Keep back what it costs**: `finish` replays too, the version and the original. With nothing left, only `gbench finish` with no version is free: end with it, and give them the line that raises the budget.

The code stays as it is: the version is a commit in your folder, and taking it into their branch is theirs to say.

## What you tell the person

At most five lines, the result first, as what changed for whoever uses the product:

> Customers now read the arrival day in the first sentence: in 9 replies of 10, against 2 before. Nothing else got worse. It is the commit "the day first" on `desk-work`. See it: http://localhost:4174/open/4e24acad1cc80eba?home=4911fa#exp:1/compare:3

- Then what got worse, if something did, and the disputed cases, each with the one question that settles it.
- The address is the version's or the case's, whole, from its answer's `page` line: it opens tomorrow too.
- Nothing else: not the cost, the judges, the versions that lost, how sure it is, nor what you didn't do. They ask if they want it, and the report beside the file has it.
- Never "better" without saying at what.

## When they want to be closer

"Show me each version before you run it", "let me read the outputs first", "I'll decide what we keep": do so, for as long as they say. `try … --until replays` stops before the judges, so you can read together. It is an instruction, not a mode: nothing is switched, and when they leave you go on alone.
