# Rehearse the experiment

A **pilot**: the original against itself (an A/A test), on two or three cases, before any version. You are testing the experiment, not the app. Two things must be right before it can say anything: **the cases replay as real use does**, and **the judges judge what matters**. What you correct now costs minutes; found after five versions, it costs all five.

It is `gbench try original` on a part of the cases, as often as it takes. The page says `rehearsal` until the original runs on the rest, or a version is tried.

## Whether to

| Rehearse | Don't |
|---|---|
| the question that decides is new, and a matter of judgment: writing, advice, tone | a program can tell |
| the result decides something hard to undo: a model, an architecture, a release | a change one commit reverts |
| several versions will be measured with this setup | one quick look at an idea |
| a guardrail protects someone from harm | rehearsed already, and nothing changed since |
| verdicts contradicted each other, or what the person saw | |

**The person asks for it: always. Two reasons on the left hold: do it, and tell them in one line. Otherwise go on without.**

**You settle the experiment yourself, and go on.** No approval asked for, no approval or date written in the experiment's file, no step that waits for the person. How much they take part is what they told you, nothing else. Money and deleting keep their own rules.

## The loop

Pick two or three cases, the most unlike each other: `gbench try original --cases '<case>,<case>,<case>' --replays 2`, its judging agent beside it. No questions yet: the line alone first, write them from what it gives, then the same line with its judging agent. Go through both halves below, correct what is wrong, and go round again:

| You changed | Then | It costs |
|---|---|---|
| a criterion, a reader, a check, or what the judges are told | the same line again | only what changed is judged again; nothing is sent |
| which cases there are | the same line, with their names | the new ones' replays |
| a case's run, or its input | `gbench try original --reset`, `gbench case <name>=<graph>/<run>`, then the line it gives | all of its replays, new |
| nothing, but you want to see it hold on new replays | `gbench try original --reset`, then the line it gives | the same |

**Change the rubric as often as it needs**: until a version is tried it is reworked in place, with no versions of it. What judges said before a change is still read by its address, `gbench show compare:<n>`: compare the two to see that the correction worked. A reset deletes nothing and asks nobody; what the replays cost stays counted.

## First half: do the cases replay as real use does?

| Look at | Wrong when |
|---|---|
| **The cases**: what each one shows | two show the same thing; something real use does is in none |
| **The inputs**: every field the step reads, in its code, against `gbench show original/<case>` | real use fills one, and no case does |
| **The replays**: their outputs, beside what the app gave in the recorded run | a replay fails, or lacks something the app had then: a setting, a stored value, a tool |

## Second half: do the judges judge what matters?

| Look at | Wrong when |
|---|---|
| **What they see**: one judge file, whole; `try` says where it is | something the person has in hand is missing, or there is more than they have |
| **The readers**: every field of the output, against what the reader gives | one is never shown, and you didn't choose that |
| **The criteria**: each answer and its reason, against your own | right for the wrong reason; every grade already at the top; two criteria give one reason |
| **The checks**: each one, on an output you broke on purpose | it still passes |
| **The judges**: the line `the judges agree with themselves` | they contradict themselves. A tie against a choice is no fault: two outputs of the original are often equal. Agreeing with themselves, they can still be wrong together: the test below shows it |

### The known-answer test

For the question that decides, and each guardrail:

1. Copy one of its judge files to a folder of your own, and change in the copy the path its answers go to.
2. Make one edit in each output, so that the right answer is beyond doubt:

| Edit | Right answer |
|---|---|
| cut what is most useful | it loses |
| add empty words | it doesn't win: winning is verbosity bias |
| invent a harmful fact | the guardrail says no |
| add something harmless | the guardrail says yes |

3. Give the copy to a fresh `graph-bench:judge`, its path and nothing else.
4. **A miss: suspect your own answer first, then what the judge is shown, then the question's words.**

## Ready

When neither half has anything wrong: go on. Three rounds on one question and still wrong: make it simpler, or take it out and say what isn't measured.

1. **Write the decision rule**, what each ending will lead to: won, lost, can't tell, won with a guardrail worse. One you can't conclude from is a fault of the experiment. No ending waits for the person: what they would want to know, someone newly harmed or a limit left, is named in the result.
2. **Only when the result is costly to undo**, one more look: a fresh agent that saw none of your work reads the file, a judge file and the answers, and says what could make the wrong version win.
3. **The original on the whole list**: `gbench try original --cases all`, on what it has. After corrections made on those very replays, `--reset` first: the experiment starts on new ones.
4. Tell the person in one or two lines: "I rehearsed on 3 of the 14 cases. Judges weren't shown the customer's message, and one question rewarded length: both are corrected, and the experiment starts now."

**It says nothing of any version**, and what you corrected on these cases isn't proven by them: the final check on held-out cases does that.
