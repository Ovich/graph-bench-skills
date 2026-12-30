# Find the fault: error analysis

Before a rubric, before a version, and whenever the person asks why it said that. You read real outputs, name what goes wrong, count it, and find where it starts.

1. **Read the recorded outputs**, about ten, and go on while new ones still show a new kind of fault: `gbench show <graph>/<run>/<call>:response`, and what the person looks at in the end. For each, note the first thing wrong, in plain words, with no list of faults made beforehand.
2. **Group the notes into failure modes, and count them.** Work on the one that comes back most, or does most harm. Not on the last one you read.
3. **Find the first upstream failure**: the earliest call whose input was right and whose output was wrong. Later faults often follow from it.
   - `gbench find "<the words>"` gives the call that wrote them, or the one that was given them.
   - What that call was given already holds the mistake: `gbench show <graph>/<run> --find '<text>'` finds it in the run's state. Go back to the step that wrote it.
4. **Name the cause.** In the code: no prompt will change it, and the code fix is a version like any other. What the call was given is right: the cause is in its instructions or the model. Asking the call itself gives a lead, never a proof ([labs.md](labs.md)).
5. **Follow that step's output to what the person sees.** A better step whose output never gets there is the costliest mistake there is, and a next step that rewrites every line throws polish away.

**Done when you can write**: `<failure mode>, <n> of <m> read, first at <step>, and it reaches what they see`.

One wrong sentence to explain, and nothing to improve: steps 3 and 4 alone. Tell the person the cause with the words that show it, from the call.
