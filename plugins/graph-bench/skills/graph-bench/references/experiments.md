# Experiments: the mandate, ideas, verdicts, the person's words, the Pause

Open this before any send beyond a lab's baseline tries and asks: every other send is a round of an experiment the person agreed to (rule 3). At each round, reread `round.md`.

An experiment is a question asked over one or more labs, its sends counted against a budget, addressed `'@exp'` (the open one, one per project) or `exp:<n>`. An **idea** is what you try: every changed variant sent with exactly the same `--why`, on one lab or several (its **cases**). A verdict is on the idea. A lab's baseline belongs to none.

## The order

1. Write the mandate as a JSON file: the rubric (`judging.md`), the paths to read in the replies, the budget, how the person is involved, peers if any. `gbench experiment --help` shows the fields and an example.
2. `gbench experiment "<question>" --mandate <file>`: proposed. Try the rubric on the baselines (`judging.md`), show the mandate to the person in chat and ask.
3. They agree: `gbench experiment --agreed '<their words>'`. Nothing changed is sent before.
4. Send each lab's baseline first, its files untouched: `gbench resend <lab> --n 5` (more tries later: `gbench resend v:<lab> --n 2`). Then edit the files, check that nothing else changed (`gbench show lab:<lab> --diff`), and send the cases one after another, all with the same words:
   ```sh
   gbench resend <lab> --why '<the idea>' --n 5
   ```
   When each tagged lab's new request was imported (`labs.md`), `gbench resend --tag <t> --why '<the idea>'` sends them all at once. It sends what was imported, never files you edited.
5. Judge it (`judging.md`), then file one verdict for the idea, on any of its cases:
   `gbench verdict v:<variant> keep|drop|next '<what holds>' --then '<your next move>'`. `next` means the idea leads on to another. A later verdict of yours replaces it.
6. `gbench experiment --end`: closes it with its summary. A keep is confirmed before, never after.

**What the next idea starts from.** A lab's files go on from its last send, a dropped idea included. To go on from another version, open a lab on it: `gbench lab v:<variant> --as <name>`, edit, `gbench resend <name> --why '<the idea>'`; its baseline is `v:<variant>`.

**A refused send keeps its edit** (`--set`, `--patch`) in the lab's files, and the next send would carry it: look at `gbench show lab:<lab> --diff` and undo it.

## Who decides: `involve`

Ask the person which they want; the mandate holds it.

**`together`: they decide each idea.** Your verdict is a proposal. You may add cases until you file it; another idea is refused (exit 2, `no verdict yet on …`) until then. Once filed, every send waits (exit 7).
1. Put the proposal to them in chat: the finding, what you propose, your next move.
2. Record what they decide, with their words, the same kind as yours or another:
   `gbench verdict v:<variant> keep|drop|next --agreed '<their words>'`
Only that settles it. An `--answer` does not, even when the stop's hint offers it or the command says `lifted`.

**`at-end`: you work alone, they drop in.** `next` and `drop` hold at once. A keep is `to confirm` and nothing stops: go on, and have the keeps confirmed, with the same command, before `--end`.

**The others** (`every <n> rounds`, `every $<x>`, `on [keep, …]`, the default): `next` and `drop` hold; a keep stops the sends until their yes.

**You cannot go on without them**, in any mode: `gbench verdict v:<variant> ask '<your question>'`. Every send stops. Their answer: `gbench experiment --answer '<their words>'`; your earlier verdict stands again.

## The person's words

`--agreed` and `--answer` carry what they said in chat, verbatim; never paraphrased, never invented. The bench cannot know they are theirs: that is on you.

- **They say something you did not ask** ("stop trying tables"): `gbench experiment --answer '<their words>'`. It is kept where it came, on the page too, and lifts nothing. Then follow it.
- **They answer a stop** that is not an `ask` (exit 7: a keep outside `together`, the mode's count, a flag): `gbench experiment --asked '<your question>' --answer '<their words>'`.
- An answer is not a yes to a keep: that takes `--agreed`.

`gbench wait '@exp' [--for <s>]` returns 0 once nothing waits on them, 7 while it still does.

## Flags on your own steps

`gbench experiment --flag out-of-mandate|against-good --why '<why>'`: a step outside the mandate, or a result against what good means.

## Peers

A peer is a helper the mandate names, with what it looks for. It reads `gbench show v:<variant> --brief --by <peer>` and files `gbench verdict v:<variant> keep|drop|next '<its finding>' --by <peer>`; until it has filed on the idea it sees no verdict on it. Its finding is a note under yours: you weigh it, and your reason says what you took or set aside when that changed the decision. `show` says who has not filed.

## The Pause

The person can press Pause on the page. Then sends exit 7 "paused by the person". `gbench experiment --continue` lifts it, only on their word (rule 4).

## Reading

`gbench show '@exp'` (or `exp:<n>`) starts with `ideas:`: each idea, its standing, what was found, its cases and their counts; what waits on the person first. A case sent in two rounds has a count for each: add them. `gbench experiment --list`: every experiment. To compare answers: `gbench show v:<variant> --answers`, `--with v:<other>`, `--group '<regex>'` (`labs.md`).

Flags: `gbench experiment --help`, `gbench verdict --help`, `gbench wait --help`.
