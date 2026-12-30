# Choose the next version

**From the fault, never from the list.** 

1. **Start from one failure mode and its first upstream failure** ([error-analysis.md](error-analysis.md)). That call's input was already wrong: work on the step that made it.
2. **Say why it happens**, in one sentence: "the call never got the arrival day". To find it, ask: **could a careful newcomer, given exactly what this call was given, have answered well?**
   - No, something is missing: **A**. It is there but buried: **B**. The request is unclear, or two rules conflict: **C**.
   - Yes: **D** to **H**, by what the output shows. Wrong in every replay on one kind of input: say what that kind needs, or show an example of it; routing only when the kinds need opposite things. Wrong in some replays only: an unclear instruction first, then **I**.
3. **Take the smallest change that could remove that cause.** Remove before you add; then context, instructions, model setting, model, structure. Some faults no wording repairs: go straight to A, F, or code.
4. **Keep three to five candidates of different classes**, not five wordings of one, and put **one technique in a version**. The commit's body says the fault and its count, what should move, and what it may cost: `Day missing in 7 of 10: pass the arrival date. May lengthen replies.` That cost gets a guardrail or a case before you run.
5. **Two versions without a gain in one class: change class**, or locate the fault again. Most ideas change nothing or lose.

| The outputs show | Technique | What you change | What it costs, how it fails |
|---|---|---|---|
| **A. The call never had it** | | | |
| a value computed, picked or copied wrong | **code fix** | the code | nothing, when it is the cause |
| a fact the graph holds isn't in the call | **context completion** | pass the field | if the app must supply it, the cases are run again |
| the fact is in a source nobody searched, or the wrong passage came back | **retrieval**, **reranking** | a search before the answer | a wrong passage is believed: check what came back first |
| **B. It had it, and missed it** | | | |
| facts ignored or mixed up among many | **context pruning** | drop what the step doesn't use | drops what a rare case needs: have that case |
| the middle of a long input missed | **long-context ordering** | documents first, the request last | can break the cached prefix |
| early turns forgotten in a long thread | **compaction** | a summary in the state | a detail lost for good; not seen in a step's replay |
| **C. It misread what was wanted** | | | |
| something never said is left out or misjudged | **explicit instruction** | one rule, with its reason | rules pile up and conflict |
| rules that contradict, shout or are out of date | **prompt pruning** | remove them | a rule for a rare case goes too: make it a guardrail |
| data taken for instructions, sources mixed up | **delimiting** (XML tags) | mark each part | little gain on a short prompt |
| a tone or a judgment hard to put in words | **few-shot examples** | 3 to 5, varied | copies their wording and length |
| **D. It says what nothing supports** | | | |
| a gap filled with a guess | **permission to abstain** | a way to say "not found", a path for it | abstains too often: have a case that holds the answer |
| claims its source doesn't hold | **quote grounding** | quotes first, the answer from them, a check that each is real | longer; a true quote can carry a wrong claim |
| **E. It had everything, and reasoned badly** | | | |
| steps skipped, a shallow conclusion | **more thinking or effort** | a model setting | tokens and delay; no help for a missing fact |
| still wrong, with the context right and the request clear | **model change** | the model: a version like any other, limited by the budget alone | its price; the prompt was tuned for the other one |
| sums, dates, counts, fixed rules | **code in place of the model** | compute it in the node | brittle on free text |
| **F. The shape is wrong** | | | |
| the next step can't read it, a field is missing | **structured output** | a schema on the call | shape, not truth |
| **G. One call does too much** | | | |
| one duty gets better as another gets worse | **prompt chaining**, a check between | two calls in order | mistakes carry on, facts get lost between |
| kinds of input need opposite instructions | **routing** | a branch, a prompt a kind | a wrong route spoils all after it: check the route by itself |
| independent parts crowd each other | **parallelization** | branches, then a merge | parts contradict each other; rate limits |
| a fault a second reader names reliably | **evaluator-optimizer** | a loop with a limit | at least twice the calls; worse without clear criteria |
| **H. The agent acts wrongly** | | | |
| wrong tool, wrong argument, the same call again | **tool redesign** | fewer tools, told apart, errors that say what to do | touches every step that uses them |
| a step skipped, an order broken, a loop without end | **agent to workflow** | the decision moves to an edge | less room for the unforeseen |
| **I. It comes and goes** | | | |
| right on most replays, wrong at random | **self-consistency** (majority vote) | several calls, one vote | as many times the price; only for answers that can be counted; useless on a steady fault |
| rate limits, timeouts, a tool that fails | **retry policy** | the node's policy | repeats real effects; hides a steady bug |
| **J. No fault, too costly or too slow** | | | |
| nobody knows what a part gives | **ablation** | take out a step, a rule, an example | a rare duty lost unseen: have the case that needs it |

**One exception to the smallest change, the capability probe**: the best model on the same prompt, early, on one case. It fails the same way: look at context, instructions or structure first. It succeeds: capability is one limit. It tells you where to look; it isn't yet the version to keep.

**Never put a case of the experiment in a prompt**, nor a close paraphrase, as an example or a rule. It leaks the answer (**leakage**): the case proves nothing any more.

**Never tune to the judge.** What only lengthens or decorates the output treats no fault.

**More structure must beat the best version with less** (`--against`), not only the original. A win made of several changes: an ablation says which one did it.

**Don't start from**: an expert persona to make it more accurate; "think step by step" for a model that already reasons; "check your work" with no criteria; capitals and "CRITICAL", which current models overdo.

## Keep it replayable

- **Keep the names of the steps under `work_on` and `final`.** Without them the version is refused: `not replayable: v1's <graph> has no step <name>`. To split a step, try two calls inside its node first: another `final` opens another experiment.
- **A new step that sends or writes for real** stands under `safe to replay` only once it is stubbed.
- **A change of what comes in** goes into the app first, alone, and the cases are run again: a replay gives the step what was recorded.
- **A retrieval added inside the step**: a step case's replay reads an empty store, so measure it on a whole-graph case ([whole-graph.md](whole-graph.md)). Anything else outside is read as it is today.
- **A change of what goes out**: one reader reads both shapes. `--only` on one case, both texts read by you, before the first wave. Never a stop for the person.
- **A replay shows one place.** What only shows over several runs of a thread is tried in the app, and said as not measured.
