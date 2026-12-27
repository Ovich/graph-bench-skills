# The experiment's file

An experiment is one file in the project: `gbench start <graph>` drafts `experiments/<graph>.yaml`. It needs a goal and a graph or its step. Its questions, the **rubric**, can come later. To change the experiment, edit the file.

```yaml
person:                          # what they said, changed only when they say so
  see: Customers learn when their order arrives, in a reply they'd want to receive

agent:                           # yours; a line moves up when they decide it
  final: support/send_reply      # the step whose output they look at; here it only writes the state
  work_on: support/write_reply   # the step to improve
  cases:                         # the list; only a run put under a name here is a case
    second-late-parcel: { shows: the customer already wrote once }
    no-order-number: { shows: the reply must ask for it }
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
  may pay for: [claude-haiku-5-5]
  safe to replay: [write_reply, send_reply]
```

Any line may stand under either: where it stands says who decided it. `gbench start --help` has every line, and how to write a check, a reader and references. What it can't tell you:

- **Find the questions in the outputs.** Read ten of the original's, not three (`gbench show original/<case>`), before a version's: note what is wrong with each, and ask about that.
- **Names the person understands alone**, as they read them on the page without the question beside: three words at least, `outsider-understands-section` and not `clear`. The same for the cases: `second-late-parcel`, never a date, a number or a piece of an id.
- **One thing a question**, answered from the output alone: a judge knows nothing of your change. If it needs to see what the customer asked, a **reader**, a small program, shows it that. A question about one part of a long output names a reader of its own, `opens-well: { which: Which opening makes you read on?, read: ./readers/opening.mjs }` (`read:` goes beside `yes or no` and `grade` too): its judges see that part alone, the others the file's `read:` or the whole output. A reader gives a text, `{ markdown: "…" }`, which the page shows formatted, or `{ json: <value> }`, shown as a tree. Only a part of a JSON output matters: a reader of one line, `export default ({ nodes: [{ output }] }) => ({ json: output.experience })`.
- **The form**: which of two is better, for most things. `yes or no` for facts. A **check**, a program, for whatever a program can tell. `grade`, 1 to 5 with each grade described, where the person will ask how good it is or by how much it improved: which-is-better never says that, only how often a version wins. **Offer them one when you propose the rubric**, for the output they care about most, beside the which-is-better that decides: small gains don't always move a grade. Each grade is a point a judge can see met (`4: names the day and what to do if it slips`), never `good` or `very good`; the person reads the five before they count. Few questions for judges, five at most, each a cost at every replay: the one that decides, the one your change could most plausibly break. As many checks as you like: they are free.
- **What an output should hold**, when the person has it (their own examples, never text an agent wrote): `references: <file>`, an entry a case. Checks receive their case's entry, judges never see it.
- **`must not worsen` holds what your change could cost.** Shorter could be colder: ask about warmth.
- **Watch for a question that rewards length**: the longer reply wins, whatever it says. Ask about the reader's wish, as `feels-looked-after` does, not about the words.
- **`cases` is written before anything runs**, each a name and what it `shows`. How to choose them, and to fill them with `gbench case`: [recording-cases.md](recording-cases.md). A line taken out counts no more, its replays are kept; one taken out after it was judged is named wherever the verdict stands: say why in your result.
- **`safe to replay`**: these steps run for real at every replay, the original's first. One that sends or writes for real is not listed, or is made safe **in the original too**: commit the stub on a branch of yours, and name it under `original:` before you start.
- **A check or a reader is a file beside this one**, named by its path. Nothing needs committing.
- **A check declares the nodes it reads**: `export const nodes = ["<node>", …]`, or `"*"` for every node of a whole graph. Without it `start` says `declares no nodes`.

`gbench start <file>` says every fault at its line and sends nothing. `gbench try` runs each reader and check on what its cases recorded before it sends anything, and says where one gives nothing.

## Changing the rubric

Edit the file, then `gbench try <version>`: it is judged on the rubric of now, on the replays kept, nothing sent again. The other versions keep their result, marked `earlier rubric`, until you try them again. A reader or a check changed is a changed question too. Nothing catches a question bent to fit a version:

- **One planned review, at v2 or v3**, where any question may be reworded, added or taken out: [Step back on the rubric](experiments.md#step-back-on-the-rubric-at-v2-or-v3).
- **After it, the one that decides is frozen.** A guard may be added, for a fault read in any output; none is loosened.
- **At no time does one change because a version lost on it.** Only for a fault you can show on a pair: it rewards length, it asks two things.

**A question whose reader or check finds nothing in all of one side gets no verdict**: the outputs changed shape. Have the reader read both.

Another step, `final` or original opens another experiment. Other cases or another rubric don't.
