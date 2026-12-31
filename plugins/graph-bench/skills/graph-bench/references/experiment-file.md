# The experiment's file

An experiment is one file in the project: `gbench start <graph>` drafts `experiments/<graph>.yaml`. It needs a goal and a graph or its step. Its questions, the **rubric**, can come later: [rubric.md](rubric.md), before you write one. To change the experiment, edit the file.

```yaml
person:                          # what they said, changed only when they say so
  # they said: customers should learn when their order arrives, in a reply they'd want to receive
  see: Replies say when orders arrive

agent:                           # yours; a line moves up when they decide it
  final: support/send_reply      # the step whose output they look at; here it only writes the state
  work_on: support/write_reply   # the step to improve
  cases:                         # the list; only a run put under a name here is a case
    second-late-parcel: { shows: the customer already wrote once }
    no-order-number: { shows: the reply must ask for it }
  better:
    customer-would-rather-get: You wrote to the shop, and one of these comes back. Which would you rather receive?
  must not worsen:
    says-when-it-arrives: { yes or no: Does it say when the order arrives? }
    promises-only-true: { yes or no: Does it promise only what the shop can keep? }
    stays-10-to-45-words: { check: words 10-45 }
    day-comes-first: { check: ./checks/day-first.mjs }
  at the final step:
    better: { leaves-no-question: Which message leaves the customer with no question to ask? }
  good enough: the day in 9 replies of 10, nothing worse
  safe to replay: [write_reply, send_reply]
```

Any line may stand under either: where it stands says who decided it. `gbench start --help` has every line, and how to write a check, a reader and references. What it can't tell you:

- **`see:` is the experiment's name on the page: five words at most, understood at first glance** by someone who has not followed your work. Say the result they will see, in everyday words: `Replies say when orders arrive`, `Shorter answers`. Never the change you try, a step's or a field's name, or a term of yours: not `Grounded synthesis with tiered evidence`. **Never the whole sentence they said**: `the reply tells the customer at once when the order arrives, politely, and nothing they did not ask` is `Replies say when orders arrive`. What they said in full stays in a comment over it, and your questions carry it. `gbench start` refuses a name of more than eight words. One already long or unclear: edit the line, then `gbench start <file>`.
- **Names the person understands alone**, as they read them on the page without the question beside: three words at least, `outsider-understands-section` and not `clear`. The same for the cases: `second-late-parcel`, never a date, a number or a piece of an id.
- **What a judge is shown** is the step's output, or what a **reader**, a small program, makes of it: only a part, what the customer asked beside it, the text after later steps. A question about one part of a long output names a reader of its own, `opens-well: { which: Which opening makes you read on?, read: ./readers/opening.mjs }` (`read:` goes beside `yes or no` and `grade` too): its judges see that part alone, the others the file's `read:` or the whole output. A reader gives a text, `{ markdown: "…" }`, which the page shows formatted, or `{ json: <value> }`, shown as a tree. Only a part of a JSON output matters: a reader of one line, `export default ({ nodes: [{ output }] }) => ({ json: output.experience })`.
- **Several criteria may share one reader**: name the same file beside each. `read:` at the file's own level serves every criterion that names none; with neither, judges read the whole output. `gbench start` and `gbench try` say which reader serves which criteria and how much it gives: too much for a quick question makes a judge reward the longer text.
- **Reference answers**, when the person has them (their own examples, never text an agent wrote): `references: <file>`, an entry a case. Checks receive their case's entry, judges never see it.
- **`cases` is written before anything runs**, each a name and what it `shows`. How to choose them, and to fill them with `gbench case`: [recording-cases.md](recording-cases.md). A line taken out counts no more, its replays are kept; one taken out after it was judged is named wherever the verdict stands: say why in your result.
- **A last step that really sends**: leave `final` out, and `work_on` is where each replay stops.
- **`safe to replay`**: these steps run for real at every replay, the original's first. One that sends or writes for real is not listed, or is made safe **in the original too**: commit the stub on a branch of yours, and name it under `original:` before you start.
- **A check or a reader is a file beside this one**, named by its path. Nothing needs committing.
- **A check declares the nodes it reads**: `export const nodes = ["<node>", …]`, or `"*"` for every node of a whole graph. Without it `start` says `declares no steps`.

`gbench start <file>` says every fault at its line and sends nothing. `gbench try` runs each reader and check on what its cases recorded before it sends anything, and says where one gives nothing.

Another step, `final` or original opens another experiment. Other cases or another rubric don't.
