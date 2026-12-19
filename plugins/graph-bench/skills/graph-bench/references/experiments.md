# Experiments: the cap, the wizard, decisions, the person's words

Open this before any experiment. At each round, reread `round.md`.

An experiment asks one question about one node (or a few) over its cases: are a version's outputs better than the original's, under the person's rubric? Versions are tested as you go: it can start with the original alone, and each version you write joins while it runs. It is addressed `'@exp'` (the open one; one open at a time), `'@draft'` while it is drafted, or `exp:<n>`. Its samples are the cases replayed on its versions ([replay.md](replay.md)), ids `exp:<n>/<case>/<version>/<k>`.

## Before: the cap

`gbench budget`: the project's spending cap, what is spent and what is left (experiments, scratch replays, labs, recordings). With no cap, the first paid send is refused. Ask the person for one, and record it in their words:

```sh
gbench budget 5 --ok 'up to five dollars for now'
```

It has no period: it stands until they raise it. `0` is allowed: then nothing paid is sent. An experiment's own budget (its mandate) is a limit inside the cap.

## The wizard, one step at a time

A draft is set in order, **1 cases, 2 versions, 3 rubric, 4 mandate, 5 start**. For each step: set it (as often as needed; the page shows the latest), show it (`gbench show '@draft' --md`, or the page), ask the person the question the `next:` line gives, and close it with their words: `gbench experiment --ok '<their words>'`. Never collect every part in chat and fill the draft in one go.

1. **Cases**: `gbench experiment '<question>' --cases <t> [--test <t>] --why '<why>'` creates the draft. The bare tag, not `tag:<t>`. The test cases are kept apart: never tuned on, read once at the end by `confirm` to see the gain holds on cases you have not seen. Each tag needs cases from 6 threads at least, or no verdict, and no confirmation, can come of it. Cases of one thread, the turns of one conversation, count as one, and so do cases of one recorded input: `9 cases from 2 threads` are 2. How many: on made-up judges a version that wins 3 of 4 judgements was kept and confirmed 3 times in 4 with 12 and 12, 1 time in 3 with 8 and 6. `⚠` lines say what these cases cannot do and how many more threads to record (too few, several of one thread, one thread in both tags): settle them before the person's ok. Split by conversation: whole conversations go to one side or the other, never some turns to each (`gbench lab --from-runs … --thread <id>,<id> --tag <tune>`, then the same line with the other tag and no `--thread` for the rest).
2. **Versions**: nothing to set. The pinned original alone, the step closes by itself and nobody is asked; versions that exist already are included, but those dropped in an earlier experiment, which it names; the person says yes to them. `gbench experiment --versions original,v2` names fewer. No original pinned: `gbench version pin <ref>` ([versions.md](versions.md)).
3. **Rubric**: first read about ten of the original's outputs (the cases' recorded runs), note what is wrong with each, and write the criteria from those notes. `gbench experiment --rubric <file> --why '<why>'` ([judging.md](judging.md)). Every fault is said at once.
4. **Mandate**: `gbench experiment --budget <dollars> --why '<why>'`, or `--mandate <file>` holding `{ "budget": <dollars>, "why": "<why>" }`: dollars across the samples, every version's. `0` is a $0 experiment. The draft says what one version's round may cost (`est. $0.004 a version`): propose a budget for the several versions you expect to try, as each one that joins spends from it.
5. **Start**: nothing to set; its ok is the yes.

`--step <step>` opens a closed step again; the later steps keep their content and need a new ok. `exp:<n>` on any line names the experiment; else the open one.

**Words the person reads.** The page shows what you write verbatim, to someone who may never have seen gbench: the question, each `--why`, criterion names and questions, anchors, briefs. Write each to read cold: plain words, short, one idea; no internal names, ids, tags or jargon; a number with what it counts.

- a case description: `14 writer cases (8 tune, 6 held), one per run with a summary call` → `12 summaries of real support threads`
- a why: `the summary node is most of the cost; draft is ok now (exp:2)` → `Summaries cost the most; the draft step was fixed in experiment 2`

## Running

Once started, the two tags are fixed: to change them, `gbench experiment --end` and draft another. Cases recorded since can still join a tag (`gbench lab --from-runs … --tag <t>`, then its rounds with `--missing`), which is how too few become enough. What can change while it runs:

- **a version joins with its first round**, no ok needed within the agreed budget: `gbench version add v3 …`, then `gbench resend --tag <t> --versions v3 --n 3` (`--dry` says `v3 joins exp:<n>` and changes nothing). One with the same code as a version already in it is refused;
- **the rubric**, on the person's word: `gbench experiment --rubric <file> --why '<why>'` proposes it, with the whole rubric in the file; show them both (`gbench show '@exp' --rubrics`), then `gbench experiment --ok '<their words>'`, or `gbench experiment --rubric keep --ok '<their words>'` for their no. Nothing changes and nothing stops before that. The history keeps every rubric with its own words, one they turned down too, with why it was proposed and their no: read it before you propose the same again. When they asked for the change themselves, `--rubric`, `--why` and `--ok` go in one line. A comparison stays with the rubric that judged it, and its figures are never set beside another rubric's. The `next:` lines then name what to judge again, `gbench compare original <v> --again`: the same samples, nothing sent;
- the budget, on the person's word: `gbench experiment --budget <dollars> --why '<their words>'`;
- `--pause` and `--continue` (a pause stops every send; lift it only on their word), `--end`, `--list` (every experiment);
- `gbench experiment exp:<n> --reopen`: an ended one running again, its samples, comparisons and decisions kept.

After the start, in this order: the original's round ([round.md](round.md)), the **self-check** on its samples, `gbench compare original original`, then **calibration**, `gbench calibrate` ([judging.md](judging.md)). Then each version in turn: write it, `version add`, its round, `gbench compare original <v>`, a decision, and the next one from what you learnt. The `next:` lines route through the self-check while the experiment has none: follow them, never skip to `compare original <v>`.

## Decisions

```sh
gbench decide v2 continue|keep|drop '<reason>'
```

- It rests on a comparison of the version with the original, judged by others; without one it is refused and says what to run. A reason hard to quote: `--why-file <file|->`.
- **A keep is the person's.** Put the comparison's verdicts to them in chat; on their yes, `gbench decide v2 keep '<reason, quoting them>'`. It rests on the newest comparison of the whole rubric, its judges all in and every guardrail read: one with `--targets` or `--checks-only` carries no keep. While it waits for confirmation no other version is kept. It reads every comparison of the version on the same samples, partial ones too: where any read it worse on a criterion or breached a guardrail (a later judging does not wash that away), or cases of it are missing, it is refused, each named, unless it carries the person's own words: `gbench decide v2 keep '<reason>' --ok '<their words>'`, shown beside the decision.
- **Confirm it**: `gbench confirm v2 --dry`, then `gbench confirm v2 [--n <k>]`: fresh samples of v2 and the original on the test cases, gated by the mandate and priced, compared blind on the whole rubric. Only `confirm` replays the test cases: `resend` and `replay` refuse them. With cases from fewer threads than this look takes, it is refused before anything is sent. Each further look at the same recorded inputs is read stricter (95 %, then 97.5 %, 98.75 %) and needs more of them, whichever experiment or tag had the earlier looks: after two or three, record new ones. An experiment with no test cases confirms on fresh samples of its tuning cases, none a comparison had read; it says `on the tuning cases`, and that proves less: the keep was chosen on those cases, and each try is read stricter too. Run it again once its judges are in: `confirmed` (a criterion the keep rested on better again, none of them worse, every guardrail read and none breached) or `not confirmed`, with why. `confirmed …; worse: kind` means another criterion got worse on fresh cases: say it to the person with the confirmation. Cases that cannot be replayed whole leave it waiting: `gbench confirm v2` sends them again, or the person accepts them missing, `gbench confirm v2 --ok '<their words>'`. `--again` another comparison on the test cases as they are now. A failed confirmation goes to the person: they keep it or go back.
- A later `continue` or `drop` on the version withdraws a keep.

## Who decides, and their words

You propose; the person decides the rubric, the cases, the budget and the cap, a keep, calibration, the golden set and the failure types. `--ok`, `--why` on a running budget, `--answer`, `--skip` and `--unpriced-ok` carry their words verbatim, never paraphrased or invented. The bench cannot know they are theirs: that is on you.

- **You cannot go on without them**: ask in the chat, one question, with what they need to answer it there. `gbench human '<your question>'` marks it on their page and stops every send until `gbench human --answer '<their words>'`; use it when something would go on without you, otherwise the chat is enough.
- **They say something you did not ask** ("stop trying shorter prompts"): `gbench human --answer '<their words>'`, then follow it.
- `gbench wait '@exp' [--for <s>]`: 0 once nothing waits for them, 7 while something does, each thing named.

## A model without a price

A send whose recorded calls name a model the bench has no price for is refused. Ask the person: with their words, `--unpriced-ok '<their words>'` on that `resend`, `replay` or `confirm` sends it and counts those calls as $0.

## Reading

What the person sees on the page, you read under the same names:

- `gbench show '@exp'` (or `exp:<n>`, `--md` for the chat): its steps, cases, versions, rubric, mandate, spend, questions to the person; `--rubrics` every rubric it was judged by: whose, why, what changed, what it judged.
- `gbench show compare:<n>`: per criterion its verdict and interval, per case its paired difference, no overall winner; how many versions were tried by then and since, and how often one reads better by chance (an earlier verdict is never read again); `compare:<n>/p<k>` one pair, both sides and every judge's answer.
- `gbench rates exp:<n> [--tag <t>]`: each comparison per criterion, then every case's paired delta, lowest first.
- `gbench show sample <id> [--node <n>]`, `gbench show case <name>` ([replay.md](replay.md)).
- `gbench find '<text>' --node <n>`: the calls, then the samples whose node output holds the text.

## Notes and failure types

While you read samples, write what you see, one sample at a time: `gbench note exp:3/t-r4-s2/v2/1 'drops the second address'`. `gbench notes exp:<n>` lists them with their ids (`<sample-id>#<k>`); `--group` prints them for grouping, with counts. Propose failure types from them, `gbench notes exp:<n> --type '<name>' <note ids>`, and have the person confirm each in the chat. A failure type that recurs is a criterion or a check for the next rubric.

## Export

`gbench export exp:<n> samples|calls|verdicts|labels|notes [--out <file>]`: one kind as JSONL, one row per item, each carrying `sample_id`, so a notebook joins them. Written under the project's bench folder (`exports/exp-<n>-<kind>.jsonl`) unless `--out` names a file.

Flags: `gbench experiment --help`, `gbench decide --help`, `gbench confirm --help`, `gbench human --help`, `gbench note --help`, `gbench notes --help`, `gbench export --help`.
