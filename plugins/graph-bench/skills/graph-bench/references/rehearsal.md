# Rehearse the experiment

A **pilot**: the original against itself (an A/A test), on two or three cases, before any version. You are testing the experiment, not the app. Two things must be right before it can say anything: **the cases replay as real use does**, and **the judges judge what matters**. What you correct now costs minutes; found after five versions, it costs all five.

**Every experiment starts with it**, and it ends when a fresh auditor finds nothing that must be corrected. The page says `Rehearsal` in amber until the original runs on the rest of the cases.

**Skip it only when** programs alone decide (every criterion is a check), or this very setup was rehearsed already and nothing changed since: the same cases, criteria, readers and checks. Tell the person which, in one line. With three cases or fewer, those are the rehearsal: the same loop, on all of them.

**You settle the experiment yourself, and go on.** No approval asked for, no approval or date written in the experiment's file, no step that waits for the person. How much they take part is what they told you, nothing else. Money and deleting keep their own rules.

## The loop

1. **Replay**: two or three cases, the most unlike each other: `gbench try original --cases '<case>,<case>,<case>' --replays 2`. No criteria yet: the line alone, read what it gives, write them from it ([rubric.md](rubric.md)).
2. **Judge**: the same line, judged now ([judging.md](judging.md)). Go through the two halves below yourself, and correct what you see.
3. **Audit**: launch a fresh `graph-bench:experiment-auditor` from your main session, told only: ``Audit the rehearsal in <the folder you run from>: `npx -y graph-bench@0.4.26`, experiment <n>, compare:<c>. The person asked: "<their words>".`` From the second round on, add `Changed since: <the names of the criteria, readers, checks or cases>.` **Never your reasons, your doubts, nor what the last one found**: it would look where you look.
4. **Correct**: open each finding's proof first. One that doesn't hold is dropped, and you say why in your result. Correct every other `must fix`, and the `minor` ones that cost nothing.
5. **Round again**, from the line the table gives, with a new auditor. **It ends when one says `validated`**, or when every `must fix` left was dropped on its proof.

**Three rounds at most.** A criterion still wrong: make it simpler, or take it out and say what isn't measured. Cases that still don't replay as real use does: stop there, and tell the person what is missing.

| You changed | Then | It costs |
|---|---|---|
| a criterion, a reader, a check, or what the judges are told | the same line again | only what changed is judged again; nothing is sent |
| which cases there are | the same line, with their names | the new ones' replays |
| a case's run, or its input | `gbench try original --reset`, `gbench case <name>=<graph>/<run>`, then the line it gives | all of its replays, new |
| nothing, but you want to see it hold on new replays | `gbench try original --reset`, then the line it gives | the same |

**Change the rubric as often as it needs**: until a version is tried it is reworked in place, with no versions of it. What judges said before a change is still read by its address, `gbench show compare:<n>`: compare the two to see that the correction worked. A reset deletes nothing and asks nobody; what the replays cost stays counted.

## The first half: do the cases replay as real use does?

| Look at | Wrong when |
|---|---|
| **The cases**: what each one shows | two show the same thing; something real use does is in none |
| **The inputs**: every field the step reads, in its code, against `gbench show original/<case>` | real use fills one, and no case does |
| **The replays**: their outputs, beside what the app gave in the recorded run | a replay fails, or lacks something the app had then: a setting, a stored value, a tool |

## The second half: do the judges judge what matters?

| Look at | Wrong when |
|---|---|
| **What they see**: one judge file, whole; `try` says where it is | something the person has in hand is missing, or there is more than they have |
| **The readers**: every field of the output, against what the reader gives | one is never shown, and you didn't choose that |
| **The criteria**: each answer and its reason, against your own | right for the wrong reason; every grade already at the top; two criteria give one reason |
| **The checks**: each one, on an output you broke on purpose | it still passes |
| **The judges**: the line `the judges agree with themselves` | they contradict themselves. A tie against a choice is no fault: two outputs of the original are often equal. Agreeing with themselves, they can still be wrong together: the test below shows it |

### The known-answer test

The auditor runs it, on the question that decides and on each guardrail: it edits copies of a few judge files so that the right answer is beyond doubt, and the panel judges them. You run it yourself only when you doubt a judge later:

1. Copy one of its judge files to a folder of your own, and edit an output in it: cut what is most useful (it loses), add empty words (it doesn't win), invent a harmful fact (the guardrail says no), add something harmless (the guardrail says yes).
2. `gbench judge --exp <n> --test <copy> --right '<id>=<answer>'`, an answer for each edit, `not A` allowed. Exit 3: the same line again.
3. **A miss: suspect your own edit first, then what the judge is shown, then the question's words.**

It says whether a criterion's words hold. **It is no judgment**: never report it as a result, nor as proof that the rubric is ready.

## Ready

Once validated:

1. **Write the decision rule**, what each ending will lead to: won, lost, can't tell, won with a guardrail worse. One you can't conclude from is a fault of the experiment. No ending waits for the person: what they would want to know, someone newly harmed or a limit left, is named in the result.
2. **The original on the whole list**: `gbench try original --cases all`, on what it has. After corrections made on those very replays, `--reset` first: the experiment starts on new ones.
3. Tell the person in one or two lines: "I rehearsed on 3 of the 14 cases. Judges weren't shown the customer's message, and one question rewarded length: both are corrected, and the experiment starts now."

**It says nothing of any version**, and what you corrected on these cases isn't proven by them: the final check on held-out cases does that.

## It can't launch the auditor

You run inside another agent, or the launch was refused. Refused: the decision is theirs, as for judges ([judging.md](judging.md#it-was-refused)). Otherwise go through both halves and the known-answer test yourself, and say in your result that nobody else checked the experiment.
