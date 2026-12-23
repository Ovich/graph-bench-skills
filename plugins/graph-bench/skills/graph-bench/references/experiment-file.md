# The experiment's file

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
- **The form**: which of two is better, for most things. `yes or no` for facts. A **check**, a program, for whatever a program can tell. `grade` where the degree matters. Few questions for judges, five at most, each a cost at every replay: the one that decides, the one your change could most plausibly break, and others once a version is worth keeping. As many checks as you like: they are free.
- **What an output should hold**, when the person has it (their own examples, never text an agent wrote): `references: <file>`, an entry a case. Checks receive their case's entry, judges never see it.
- **`must not worsen` holds what your change could cost.** Shorter could be colder: ask about warmth.
- **Watch for a question that rewards length**: the longer reply wins, whatever it says. Ask about the reader's wish, as `feels-looked-after` does, not about the words.
- **`safe to replay`**: these steps run for real at every replay, the original's first. One that sends or writes for real is not listed, or is made safe **in the original too**: commit the stub on a branch of yours, and name it under `original:` before you start.
- **A check or a reader is a file beside this one**, named by its path. The bench reads it from the working copy: nothing needs committing.
- **A check declares the nodes it reads**: `export const nodes = ["<node>", …]`, or `"*"` for every node of a whole graph. Without it `--dry-run` says `declares no nodes`.

`gbench start experiment.yaml --dry-run` is free: every fault at its line, how many cases there are, what one costs.

## Changing the questions

Edit the file, then `start` again: every version is judged again on the outputs kept, with nothing replayed. A reader or a check changed is a changed question too, held to the same rules: `--dry-run` says `reader changed: <n> judgments asked again, 0 replays (<question>)`. Versions that lead nowhere first: `gbench set-aside v3 v4` keeps them readable but judges them no more (`--undo` brings one back). Nothing catches a question bent to fit a version, as fresh judges apply it faithfully. So:

- **Never because a version lost on it.** Only for a fault you can show in the outputs: it rewards length, two judges read it two ways, it asks two things.
- `must not worsen` is tightened or added to, never loosened.
- Not once `finish --confirm` has run.

Another step or another original makes another experiment. Other cases don't: any recorded case of the graph can be run at any time.
