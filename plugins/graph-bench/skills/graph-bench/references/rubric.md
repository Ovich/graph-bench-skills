# Write and review the rubric

The **rubric** is the file's questions together. Each question is one criterion, asked of every output.

## The form of a question

| To know | Form | Say |
|---|---|---|
| which output serves better: most things, and the one that decides | **pairwise comparison** | `Which would you rather receive?`, under `better` |
| whether something is so: a fact, a harm | **binary criterion** | `yes or no` |
| anything a program can tell | **code-based grader**: free, the same answer every time | `check` |
| how good it is, or by how much it improved | **anchored rating scale**: 1 to 5, each grade described | `grade` |

- **The primary criterion** is the question that decides, under `better`. The verdict rests on it, and there is no overall score.
- **The guardrails** stand under `must not worsen`: what your change could most plausibly cost. Shorter could be colder: ask about warmth.
- **Five questions for judges at most**, each a cost at every replay. As many checks as you like.
- **Offer the person a grade when you propose the rubric**, for the output they care about most, beside the comparison that decides: which-is-better never says how good it is, only how often a version wins, and small gains don't always move a grade. They read the five grades before they count.
- **One thing a question**: a judge knows nothing of your change.
- **Trying a question out is the panel's work too** ([judging.md](judging.md)): launch no judge of your own, not even on a draft.

## Questions a judge can be trusted with

**A judge stands in for a real person.** It is asked what that person would decide, never whether the output follows your idea of a good one: an output can follow every rule and be the one nobody would choose.

1. **Read ten of the original's outputs first**, not three (`gbench show original/<case>`), and beside one case's input a real run's. Note what is wrong with each. Then read in the step's code every field it takes in, the optional ones too, and find for each a case that has it. **One that real use fills and no case has makes the comparison unfair**: a version that makes it up itself wins. Nothing recorded shows it, so the bench can't tell you. Record cases that have it, or tell the person before you go on.
2. **Name the person, and the moment**: the customer, opening the reply. For what must be true, someone who checks it against the sources.
3. **Show the judge what that person has in hand, no more and no less.** The customer has the reply as it is sent: later steps rewrite it, so the reader takes it after them. The checker has everything the step was given and nothing it wasn't, and is told that what the output leaves out is no error. A version is given a fact the original wasn't: show it on both sides, or a true date looks invented.
4. **Ask for their decision, in one plain sentence.** `Which would you rather receive?` decides. Add a question only for what this one can't tell: why, or a harm.
5. **A grade is one impression, clearly told**, how far that person is won over, small faults allowed at 4. Never a list of faults: one slip then costs a whole grade, and different outputs get the same one.
   - no: `3: the day is missing, or the apology is too long, or the next step is unclear`
   - yes: `3: my answer is in there, but I have to look for it`
6. **Try to cheat it.** Take one good output: cut something useful from it, then pad it with empty words. Would either do as well or better under your question? Then word it again. "Nothing superfluous" is won by cutting. The panel then tries it on one you edited: the [known-answer test](rehearsal.md#the-known-answer-test).
7. **Read one judge file whole**, of the first the bench writes: `gbench try` gives its path. Anything missing, extra, or not as the person would see it?
8. **Spot-check the judges on the first judged pairs, before you believe a verdict**, at best on the original against itself, before any version.
   - Choose between five pairs yourself, both outputs whole, a short one against a full one among them. Only then look at what the judges chose.
   - For a guardrail, take outputs that should fail as well as outputs that should pass, edited ones if there are none, and count apart: harms caught, good ones passed. A judge that always says yes is right 95 times in 100 when 5 in 100 fail.
   - Where you differ, suspect the question, then what the judges were shown, and only then the version. Correct it now: it is still cheap, the replays are kept.
   - Agreeing with you finds a badly worded question; it doesn't prove the judges right. **Only the person's own labels calibrate a judge**, and theirs count over yours: ask for them, or offer the pairs the page has for them to label, blind. Go on without waiting.

## Review the rubric, at v2 or v3

The questions were tried on the first pairs; now they have met real versions, and reading outputs changes what is worth asking (**criteria drift**). Once the second version is judged on its first wave, the third at the latest, **stop making versions and check the questions**, in every experiment. The bench says so once. Do it sooner, at v1 already, or again, when the same reason comes back in most replays of a case, or when a version makes a kind of output the questions were not written for:

1. **Spot-check five or six pairs** as above: those where judges disagree, a clear win, a clear loss, the lowest grades, one read the same.
2. **Then their reasons**, `gbench show v2/<case>` and `gbench show v2 --no`. Do they speak of what the person cares about?
3. **Say what each question is worth**:

| You find | Do |
|---|---|
| the reasons reward length (**verbosity bias**), wording or something harmless | word it again, with what counts and what doesn't |
| you and the judges choose apart, or they contradict each other | it asks two things, or a rule is missing |
| two questions give the same reasons | one goes |
| it reads the same on every pair | it can't tell versions apart: take it out, unless it guards against a harm |
| the original has nothing of what it asks about | beating it there means nothing: compare with the first version that has it, `--against` |
| the fault they name comes from another step, or the input supports what they call wrong | say so in the question |
| a fault you saw that no question caught | add one |

4. **Change it and tell the person**: two or three of those pairs, what the judges said, what you changed, and the result under the old questions and under the new. A guardrail taken out, or another question that decides, is named first. You wait for them only where they said they want to decide.
5. **Pick which versions to judge again, never all of them.** At the least the last one, or the one running, and those it depends on: the version it is judged against, and so on back to the original. Add another only if you may still go on from it.

Nothing to change is a good answer: say so in one line, with the pairs you read.

## Changing the rubric

Edit the file, then `gbench try <version>`: it is judged on the rubric of now, on the replays kept, nothing sent again. The other versions keep their result, marked `earlier rubric`, until you try them again. A reader or a check changed is a changed question too. Nothing catches a question bent to fit a version:

- **One planned review, at v2 or v3**, where any question may be reworded, added or taken out.
- **After that planned one, the question that decides is frozen**, but for a fault of its own. A guardrail may be added, for a fault read in any output; none is loosened.
- **Never change one because a version lost on it.** Only for a fault you can show on a pair: it rewards length, it asks two things.

**A question whose reader or check finds nothing in all of one side gets no verdict**: the outputs changed shape. Have the reader read both.
