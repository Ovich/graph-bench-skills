# Making an experiment's cases

A case is one input to the graph: a document, a ticket, a question, a series of messages. The experiment's file names each case, a run of yours fills it, and **nothing else ever becomes one**.

```yaml
cases:
  refund-refused: { shows: a refund the rules forbid }
  long-document:  { shows: "40 pages, two languages" }
  empty-order:    { shows: nothing to work on }
```

**No daily budget, or none left today? Ask before you run anything**: the first replay needs it.

1. **Write the list first**, in the file, each with a name that says it (`second-late-parcel`, not `test-3`) and what it should show: the usual input, the hard ones, the one that goes wrong. Close to real use, and unlike each other. **Balance them**: for a behaviour you want, a case where it must happen and one where it must not, or a version that always does it wins. Six make a verdict possible, 8 may hold one loss, the final check needs others again. `gbench start <file>` shows the list on the page, each with no run yet.
2. **Have the runs kept.** Runs on an attached server are. An app that calls its graphs itself: a Node app started with `gbench record -- <its command>`, in a background shell of its own, no yes needed. A Python app needs exact capture, which takes the person's yes ([setup.md](setup.md#exact-capture)).
3. **Serve the code to measure.** Look first who else uses that server: another agent, the person's browser. Taken: serve your own, from your folder, on another port.
4. **Run one case, timed**, and read its answer whole.
5. **From that time decide how many, and how many at once**, and say it in the chat before you go on. At 4 minutes each, a few now and the others behind the work.
6. **Name them**: `gbench case` lists the cases and the latest threads that no case names, with the runs of each and the first words each was given: read those before you name one. `gbench case refund-refused=support/r41 long-document=support/r44` fills them, all or none.

The run you name is what is tested. **A step's case** starts from the state recorded before it, the thread's earlier runs included; a step that ran several times in the run: the last one, and the answer says so. A run stopped before a later step, one that sends, will do. **A whole graph's case** is the input it was given, the store it read, and what the thread's earlier runs left in its state. Where that state isn't recorded (an app calling its graph itself), `gbench case` says so: the replay then knows only what the input holds, so choose a thread's first run, or have the app give the history in the input. A run given a key, or text in a field named like one (`apiKey`, `password`), is no case: the hook takes it out, and the refusal names the field. Have the app give keys outside the input and the state. A second run of the same thread is a second case, though a verdict counts the two as one. For a whole graph, two threads given the very same input are not seen as one: name only one of them. A step's count as one. Once a version ran on a case, another run is another case, with a name of its own.

**A name is the graph's, not the experiment's**: one filled in an earlier experiment is filled here from the start, by the same run, and `gbench start` says since when. After a change that makes that run old, take a new name.

## The script that runs them

It lives in the project, beside the experiment's file, and grows with each fault met. None there: write it. The bench never runs an app's inputs, as every app takes them its own way.

- **Go in where the graph's input is made.** An app that loads, checks or stores something around the graph: through the app's own API, or a second run misses what the first one stored. The graph is the whole app: straight to its server, `gbench run` or the SDK. A browser only when the screen is what you test.
- **Go through what real use goes through before the step you test**, the person's choices and approvals too. Skip one, and what it fills is missing from every case: the original looks worse than it is.
- **Each case starts clean**: a thread of its own, and an account or a set of data of its own where the app keeps any. That is also what makes running several at once safe.
- **Over means quiet.** Read the answer's stream to its end, with a time limit, then wait until nothing changes any more: work may go on after the answer.
- **Two or three at once**, one where the graph makes many calls in parallel. The provider's rate limit sees the runs at once times the calls each makes in parallel, and it stops you first, or the machine's memory does.
- **Give each case's thread its id yourself, and write down which was which.** `gbench case` shows how it begins, and `--json` the whole of it: match on that, never on the time.

**Where the graph talks with someone**, their replies are fixed texts, or a model that answers from written facts.

- **Fixed**: free, and true to the facts. The reply can miss what was asked: read each thread before you name it.
- **A model, the simulated user**: follows any question. It costs, and can make a fact up: read what it said against its facts before you name it.

Every version is replayed on the same recorded input, so both compare fairly. Say in your result that the inputs were written.

## More cases

Asked by the person, or by a sentence copied from the page ("Run v1 on the 6 cases…", which names cases that have their run: go to 2):

1. **First those the version hasn't been tried on**: "v1 ran on 1 of 7". `gbench try v1 --cases all` sends only what is missing. Add lines to the list when they are used up, or when none shows the trouble you look for.
2. **Then the line `gbench case` prints**, `gbench try <version> --cases all`, with its judging agent beside it: it replays the new ones on the original too, and judges only what is new. One such line for each version still in the running. Say which you leave out, and why. The held-out ones are left to the final check.

## A run recorded earlier

It fills a case like any other, under a name. It will do when nothing before the step changed since (`git diff <its commit>`), or when the step comes so late that getting there again takes too long. After a change to what a graph receives or stores, read one replayed case whole before you trust a count: a renamed field may be ignored without a word, on both sides.

Cases belong to one graph. When the step to improve and what the person looks at are in two, write a small graph that joins them, and run the cases on it.
