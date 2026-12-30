# The experiment's file

An experiment is one file in the project: `gbench start <graph>` drafts `experiments/<graph>.yaml`. It needs a goal and a graph or its step. Its questions, the **rubric**, can come later. To change the experiment, edit the file.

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
  may pay for: [claude-haiku-5-5]
  safe to replay: [write_reply, send_reply]
```

Any line may stand under either: where it stands says who decided it. `gbench start --help` has every line, and how to write a check, a reader and references. What it can't tell you:

- **`see:` is the experiment's name on the page: five words at most, understood at first glance** by someone who has not followed your work. Say the result they will see, in everyday words: `Replies say when orders arrive`, `Shorter answers`. Never the change you try, a step's or a field's name, or a term of yours: not `Grounded synthesis with tiered evidence`. What they said in full stays in a comment over it, and your questions carry it. One already long or unclear: edit the line, then `gbench start <file>`.
- **What to ask, what the judge is shown, how grades are worded**: [Questions a judge can be trusted with](#questions-a-judge-can-be-trusted-with), before you write one.
- **Names the person understands alone**, as they read them on the page without the question beside: three words at least, `outsider-understands-section` and not `clear`. The same for the cases: `second-late-parcel`, never a date, a number or a piece of an id.
- **One thing a question**: a judge knows nothing of your change. What it is shown is the step's output, or what a **reader**, a small program, makes of it: only a part, what the customer asked beside it, the text after later steps. A question about one part of a long output names a reader of its own, `opens-well: { which: Which opening makes you read on?, read: ./readers/opening.mjs }` (`read:` goes beside `yes or no` and `grade` too): its judges see that part alone, the others the file's `read:` or the whole output. A reader gives a text, `{ markdown: "…" }`, which the page shows formatted, or `{ json: <value> }`, shown as a tree. Only a part of a JSON output matters: a reader of one line, `export default ({ nodes: [{ output }] }) => ({ json: output.experience })`.
- **The form**: which of two is better, for most things. `yes or no` for facts. A **check**, a program, for whatever a program can tell. `grade`, 1 to 5 with each grade described, where the person will ask how good it is or by how much it improved: which-is-better never says that, only how often a version wins. **Offer them one when you propose the rubric**, for the output they care about most, beside the which-is-better that decides: small gains don't always move a grade. The person reads the five grades before they count. Few questions for judges, five at most, each a cost at every replay: the one that decides, the one your change could most plausibly break. As many checks as you like: they are free.
- **What an output should hold**, when the person has it (their own examples, never text an agent wrote): `references: <file>`, an entry a case. Checks receive their case's entry, judges never see it.
- **`must not worsen` holds what your change could cost.** Shorter could be colder: ask about warmth.
- **`cases` is written before anything runs**, each a name and what it `shows`. How to choose them, and to fill them with `gbench case`: [recording-cases.md](recording-cases.md). A line taken out counts no more, its replays are kept; one taken out after it was judged is named wherever the verdict stands: say why in your result.
- **`safe to replay`**: these steps run for real at every replay, the original's first. One that sends or writes for real is not listed, or is made safe **in the original too**: commit the stub on a branch of yours, and name it under `original:` before you start.
- **A check or a reader is a file beside this one**, named by its path. Nothing needs committing.
- **A check declares the nodes it reads**: `export const nodes = ["<node>", …]`, or `"*"` for every node of a whole graph. Without it `start` says `declares no nodes`.

`gbench start <file>` says every fault at its line and sends nothing. `gbench try` runs each reader and check on what its cases recorded before it sends anything, and says where one gives nothing.

## Questions a judge can be trusted with

**A judge stands in for a real person.** It is asked what that person would decide, never whether the output follows your idea of a good one: an output can follow every rule and be the one nobody would choose.

1. **Read ten of the original's outputs first**, not three (`gbench show original/<case>`), and beside one case's input a real run's. Note what is wrong with each. Then read in the step's code every field it takes in, the optional ones too, and find for each a case that has it. **One that real use fills and no case has makes the comparison unfair**: a version that makes it up itself wins. Nothing recorded shows it, so the bench can't tell you. Record cases that have it, or tell the person before you go on.
2. **Name the person, and the moment**: the customer, opening the reply. For what must be true, someone who checks it against the sources.
3. **Show the judge what that person has in hand, no more and no less.** The customer has the reply as it is sent: later steps rewrite it, so the reader takes it after them. The checker has everything the step was given and nothing it wasn't, and is told that what the output leaves out is no error.
4. **Ask for their decision, in one plain sentence.** `Which would you rather receive?` decides. Add a question only for what this one can't tell: why, or a harm.
5. **A grade is one impression, clearly told**, how far that person is won over, small faults allowed at 4. Never a list of faults: one slip then costs a whole grade, and different outputs get the same one.
   - no: `3: the day is missing, or the apology is too long, or the next step is unclear`
   - yes: `3: my answer is in there, but I have to look for it`
6. **Try to cheat it, and tell the person how it went.** Take one good output: cut something useful from it, then pad it with empty words. Would either do as well or better under your question? Then word it again. "Nothing superfluous" is won by cutting.
7. **Read one judge file whole**, of the first the bench writes: `gbench try` gives its path. Anything missing, extra, or not as the person would see it?
8. **Test it on the first judged pairs, before you believe a verdict.** At best before any version, on the original against itself: [rehearsal.md](rehearsal.md). Choose between five yourself, both outputs whole, a short one against a full one among them, then look at the judges' choice. The person's choice counts over yours: ask for theirs, or offer the pairs the page has for them to label, blind. Where you differ from the judges, suspect the question, then what they were shown, and only then the version. Correct it now: it is still cheap, the replays are kept.

Until the question that decides has answered, there is no result, whatever the others say. A win is the whole version's: judges' reasons may suggest which of its changes did it, only a version with that one alone shows it.

## Changing the rubric

Edit the file, then `gbench try <version>`: it is judged on the rubric of now, on the replays kept, nothing sent again. The other versions keep their result, marked `earlier rubric`, until you try them again. A reader or a check changed is a changed question too. Nothing catches a question bent to fit a version:

- **One planned review, at v2 or v3**, where any question may be reworded, added or taken out: [Step back on the rubric](experiments.md#step-back-on-the-rubric-at-v2-or-v3).
- **After it, the one that decides is frozen.** A guard may be added, for a fault read in any output; none is loosened.
- **At no time does one change because a version lost on it.** Only for a fault you can show on a pair: it rewards length, it asks two things.

**A question whose reader or check finds nothing in all of one side gets no verdict**: the outputs changed shape. Have the reader read both.

Another step, `final` or original opens another experiment. Other cases or another rubric don't.
