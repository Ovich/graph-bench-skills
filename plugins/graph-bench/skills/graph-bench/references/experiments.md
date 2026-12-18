# Experiments: the mandate, versions, decisions, the human's words, the Pause

Open this before any send beyond the original's free samples and asks in a lab: every other send is a round of an experiment the human agreed to (rule 3). At each round, reread `round.md`.

An experiment is a question asked over one or more labs, its sends counted against a budget, addressed `'@exp'` (the open one, one per project) or `exp:<n>`. A **version** is what you try: every request sent with exactly the same `--why`, on one lab or several (its **cases**). A decision is on the version. The requests as recorded, sent without a `--why`, are the **original**.

## Starting an experiment

1. The question: one sentence on what is to improve, agreed in the chat. No command yet.
2. The cases: record or import their labs first, outside any experiment (free first sends), the tuning set under one tag, the test set under another: the test set is never tuned on, checked once at the end to see the gain holds on cases you have not seen. They are information for the person, not a choice; there is no baseline to name: it is these cases' current requests.
3. **One step at a time, on the page.** Never collect every part in chat and fill the draft in one go. The steps go in order, cases, rubric, mandate, start; only the open step's command is accepted:
   - cases: `gbench experiment "<question>" --cases tag:<tag> [--test tag:<tag>] --why '<why>'` creates the draft (`exp:N (draft)`), one at a time; it may exist while another runs. `--test` is optional, either may name one lab in place of a tag, and `--source '<where they come from>'` says where they come from;
   - rubric: `--rubric <file> --why '<why>'` (`judging.md`);
   - mandate: `--mandate <file>`, `{ "budget": <dollars>, "involve": "<mode>", "why": "<why>" }`: the budget and when the person is asked; only if the person waives the self-check, `"self_check": false` there;
   - start: nothing to set; its ok is the yes.

   Set the open step, as often as needed: the page shows the latest. Then ask the person the question the answer gives (`ask the person "…"`), about that step on the page, and record their reply, verbatim: `gbench experiment --ok '<their words>'`. It closes the step and opens the next. To change a closed step: `gbench experiment --step <name>`; the steps after it keep their content and ask again for an ok. Fewer than 20 cases is warned, not refused.
4. The ok on start is the yes. Then, nothing to approve: the baseline drawn (the `next:` line: the cases' current requests, 3 samples a case), then the self-check: `gbench compare baseline baseline`. The test cases are left out of the baseline. If it fails, propose a new rubric (`--rubric <file> --why '<why>'`), their yes (`--agreed '<their words>'`), check again. No version goes before it holds. Then the calibration, `gbench calibrate`: the person labels 30 baseline pairs on the page, each criterion gets its agreement with the judges ([judging.md](judging.md#calibrating-the-judges)); `--skip '<their words>'` if they choose not to.

**Words the person reads.** The page shows what you write verbatim, to someone who may never have seen gbench: the question, each `--why`, criterion names, questions, anchors, briefs, rules. Write each so it reads cold: plain words, short, one idea, specific; no internal names, ids, tags or jargon (`writer call`, `dev`, `e1`, file names); a number with what it counts.
   - a case description: `15 writer cases (10 dev, 5 held), one case per post with a writer call` → `CVs of 15 people, two jobs each`
   - a why: `the experience lines are most of the CV's text; the summary is decent now (exp:20)` → `Experience lines are most of the CV; the summary was fixed in experiment 20`
   - a check: `no I, me, my, je, j', mon, ma, mes` → name `no first person`, rule `Written without I or my, in English or French`

5. Then versions, one after another, all its cases with the same words, as the main page says (*Is it better?*). Name what each was made to improve, of the rubric's criteria: `gbench experiment --version v12 --targets '<criterion>,<criterion>'`; they lead its evidence, and its keep is measured and confirmed on them. Edited files are sent lab by lab (`gbench resend <lab> --why '<the version>'`), after `gbench show lab:<lab> --diff` showed nothing else changed; imported requests all at once, `gbench resend --tag <t> --why '<the version>'`.
6. Have it judged, then decide, by its number:
   `gbench decide v12 continue|keep|drop '<reason>' --then '<your next move>'`. It rests on someone else's judgment: a pilot is enough for `continue` and `drop`; a `keep` needs a whole comparison, a check or the human. Without one it is refused, and the answer is the command that gets it. A version that never answered may be dropped. A later decision of yours replaces it. A reason hard to quote: `--why-file <file|->`. (`gbench verdict … next` is the old name.)
7. `gbench experiment --end`: closes it with its summary. A keep is confirmed before, never after.
   **Confirm a keep with `gbench confirm v12 [--samples 5]`, the one way:** new samples of it and of what it was kept over, on every case (tuning set and test set together), then one blind comparison under the rubric and guardrails in force, its evidence per criterion: confirmed when its targets hold up and no guardrail is breached, `guardrail not checked` when one could not be read. Samples missing: it gives the resend lines and their price; run them, then `confirm` again. While its comparison is with the judges, and after, the same line reads that comparison and draws nothing; `--again` draws new samples for another. An ended experiment that kept it reopens. It records, decides nothing. The mandate file's `"confirm": { "mode": "ask" | "auto" | "off", "samples": 5 }` says when: `ask` (default) the line after a keep is the question for the person, `auto` you run it within the budget, `off` none.
   On a running experiment, `gbench experiment --mandate <file> --ok '<their words>'` raises the budget or changes the involvement, as the person said; it is kept in its history. "budget reached" points to it.
   `gbench experiment exp:<n> --reopen` runs an ended one again as it was (rubric, mandate, cases, keeps, budget), when the person wants more of it, e.g. a larger confirmation run; one experiment at a time.

**The baseline** is what new versions are compared with: the cases' current requests, until a confirmed keep names another, or you do on the running experiment: `gbench experiment --baseline v12`. With a draft beside the running one, a flag that fits both needs the address: `gbench experiment exp:N --rubric <file>`.

**What the next version starts from.** A lab's files go on from its last send, a dropped version included (the send then says `starts from v:…, dropped`). To go on from another version, open a lab on it: `gbench lab v:<variant> --as <name>`, edit, `gbench resend <name> --why '<the version>'`; its original is `v:<variant>`.

## Cases are recorded calls

An experiment's cases (tuning and test) are the graph's own recorded calls, never requests written or imported by hand: `--cases` refuses a lab that doesn't trace back to a recorded call. Record a batch (`gbench record on`, run the graph on your fixtures), then open one lab a matching call with `gbench lab --from-runs <graph_id>[/recording:<n>] --call <node|n> --tag <t>`. In an app project (capture inside the app, `app-projects.md`), each invoke is a run: take every graph with `--from-runs '*'` or one recording with `--from-runs recording:<n>`, and name the call by its node label (`--call section-review.rewrite` matches `section-review › rewrite`; a prefix takes its nested nodes); running it again only tags what is already open. Each case shows its origin ("run r4, call 2"). Experiments drafted before this rule read "N cases not from the graph" and keep working.

## Who decides: `involve`

Ask the human which they want; the draft's mandate file holds it (`"involve"`).

**`together`: they decide each version.** Your decision is a proposal. You may add cases until you file it; another version is refused (exit 2, `no decision yet on …`) until then. Once filed, every send waits (exit 7).
1. Put the proposal to them in chat: the finding, what you propose, your next move.
2. Record what they decide, with their words, the same kind as yours or another:
   `gbench decide v12 continue|keep|drop --agreed '<their words>'`
Only that settles it: `gbench human --answer` does not.

**`at-end`: you work alone, they drop in.** `continue` and `drop` hold at once. A keep waits for their yes and nothing stops: go on, and have the keeps confirmed, with the same command, before `--end`.

**The others** (`every <n> rounds`, `every $<x>`, `on [keep, …]`, the default): `continue` and `drop` hold; a keep stops the sends until their yes.

**You cannot go on without them**, in any mode: ask them in the chat, one question, with what they need to answer it there. The page does not show the question, only that something waits for them. `gbench human '<your question>'` (on the experiment; `gbench human '<your question>' v12` on that version) sets that mark and stops every send until `gbench human --answer '<their words>'`: use it when something would go on without you, otherwise the chat is enough.

## The human's words

`--ok`, `--agreed` and `--answer` carry what they said in chat, verbatim; never paraphrased, never invented. The bench cannot know they are theirs: that is on you.

- **They say something you did not ask** ("stop trying tables"): `gbench human --answer '<their words>'`. It is kept where it came, on the page too, and lifts nothing, unless a question of yours waits: then it lifts that. Then follow it.
- **They answer a stop** that is not your question (exit 7: a keep outside `together`, the mode's count, a flag): `gbench human '<your question>' --answer '<their words>'`.
- An answer is not a yes to a keep: that takes `--agreed`.

`gbench show '@exp'` names it on a `human needed: …` line and exits 0. `gbench wait '@exp' [--for <s>]` returns 0 once nothing waits for them, 7 while it still does, each thing named: a keep or a decision to say yes to, a question, a change of the rubric, a failed confirmation, calibration pairs being labelled.

## A model without a price

A send of a model the bench has no price for is refused: ask the human its price, then `gbench experiment --price <model>=<input>/<output>`, dollars a million tokens; it is kept for this project.

## Flags on your own steps

`gbench experiment --flag out-of-mandate|against-good --why '<why>'`: a step outside the mandate, or a result against what good means.

## Peers

A peer is a helper the mandate names, with what it looks for. It reads `gbench show v:<variant> --brief --by <peer>` and files `gbench decide v12 continue|keep|drop '<its finding>' --by <peer>`; until it has filed on the version it sees no decision on it. Its opinion stands beside the judge's, never in its place: you weigh it, and your reason says what you took or set aside when that changed the decision. `show` says who has not filed.

## The Pause

The human can press Pause on the page. Then sends exit 7 "paused by the human". `gbench experiment --continue` lifts it, only on their word (rule 4).

## Reading

What the human sees on the page, you read under the same names, in the same order:

- `gbench show '@exp'` (or `exp:<n>`): the counts (cases, versions, samples, spend; comparisons compared and pilots), the baseline and its keep line (`Confirmed: v12 "…" is kept; …`), what waits for the human (`human needed: labelling calibration pairs …`), then the comparisons a line each with their evidence (`judging 2/3`, or `stopped: 0 of 6 judges answered` when no judge works on it any more: the experiment ended or its judge files are gone) and the versions, the newest first. `--rounds` adds every round and the decisions on them, `--rubrics` the rubrics' history (whose, why, what changed, what each judged), `--all` every mark.
- `gbench show compare:<n>`: the comparison as the page's pane: its evidence, a row per criterion (win rate, 95 % CI, W · T · L on cases, grader, guardrail held / breached / not checked, trust), the guardrails, the decision on it and who took it, the peers, the diff, the single graders' grades, the checks, how sure, then its pairs by case, the worse case first, each with its picks per criterion, and the shared cases that gave no pick and why. `compare:<n>/<pair>`: one pair whole. Where the person labelled otherwise: `gbench calibrate --disagreements '<criterion>'` ([judging.md](judging.md#calibrating-the-judges)).
- `gbench show v12`: the version: its head, decision and what it rests on, what it was compared with, its diff against that one (`--diff original|parent|v7` for another), its cases. `gbench show v12/<case>`: that case's samples.
- `gbench show baseline`: why it is the baseline, its path, its challengers, its weakest criterion.
- `gbench show tag:<t> [--version v12]`: every sample of the tag's labs, `--out <file>` all of it to a file.

The addresses: `exp:<n>`, `compare:<n>[/<pair>]`, `v12`, `original`, `baseline`, `tag:<t>`, and a request `v:<variant>` (`contract.md`). `gbench experiment --list`: every experiment. To compare answers: `gbench show v:<variant> --answers`, `--with v:<other>`, `--group '<regex>'` (`labs.md`).

Flags: `gbench experiment --help`, `gbench decide --help`, `gbench wait --help`.
