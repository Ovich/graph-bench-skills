# Experiments: the mandate, versions, decisions, the human's words, the Pause

Open this before any send beyond the original's free tries and asks in a lab: every other send is a round of an experiment the human agreed to (rule 3). At each round, reread `round.md`.

An experiment is a question asked over one or more labs, its sends counted against a budget, addressed `'@exp'` (the open one, one per project) or `exp:<n>`. A **version** is what you try: every request sent with exactly the same `--why`, on one lab or several (its **cases**). A decision is on the version. The requests as recorded, sent without a `--why`, are the **original**.

## The order

1. Write the mandate as a JSON file: the rubric (`judging.md`), the paths to read in the replies, the budget, how the human is involved, peers if any. `gbench experiment --help` shows the fields and an example.
2. `gbench experiment "<question>" --mandate <file>`: proposed. Show the mandate to the human in chat and ask.
3. They agree: `gbench experiment --agreed '<their words>'`. Nothing changed is sent before.
4. Send the original first, then one version after another, all its cases with the same words, as the main page says (*Is it better?*). Edited files are sent lab by lab (`gbench resend <lab> --why '<the version>'`), after `gbench show lab:<lab> --diff` showed nothing else changed; imported requests all at once, `gbench resend --tag <t> --why '<the version>'`.
5. Have it judged, then decide, by its number:
   `gbench decide v12 go-on|keep|drop '<reason>' --then '<your next move>'`. It rests on someone else's judgment: a pilot is enough for `go-on` (printed as continue) and `drop`; a `keep` needs a whole comparison, a check or the human. Without one it is refused, and the answer is the command that gets it. A version that never answered may be dropped. A later decision of yours replaces it. (`gbench verdict … next` is the old name.)
6. `gbench experiment --end`: closes it with its summary. A keep is confirmed before, never after.

**The baseline** is what new versions are compared with: the original until a confirmed keep names another, or you do: `gbench experiment --baseline v12`.

**What the next version starts from.** A lab's files go on from its last send, a dropped version included (the send then says `starts from v:…, dropped`). To go on from another version, open a lab on it: `gbench lab v:<variant> --as <name>`, edit, `gbench resend <name> --why '<the version>'`; its original is `v:<variant>`.

## Who decides: `involve`

Ask the human which they want; the mandate holds it.

**`together`: they decide each version.** Your decision is a proposal. You may add cases until you file it; another version is refused (exit 2, `no verdict yet on …`) until then. Once filed, every send waits (exit 7).
1. Put the proposal to them in chat: the finding, what you propose, your next move.
2. Record what they decide, with their words, the same kind as yours or another:
   `gbench decide v12 go-on|keep|drop --agreed '<their words>'`
Only that settles it: `gbench human --answer` does not.

**`at-end`: you work alone, they drop in.** `go-on` and `drop` hold at once. A keep waits for their yes and nothing stops: go on, and have the keeps confirmed, with the same command, before `--end`.

**The others** (`every <n> rounds`, `every $<x>`, `on [keep, …]`, the default): `go-on` and `drop` hold; a keep stops the sends until their yes.

**You cannot go on without them**, in any mode: ask them in the chat, one question, with what they need to answer it there. The page does not show the question, only that something waits for them. `gbench human '<your question>'` sets that mark and stops every send until `gbench human --answer '<their words>'`: use it when something would go on without you, otherwise the chat is enough.

## The human's words

`--agreed` and `--answer` carry what they said in chat, verbatim; never paraphrased, never invented. The bench cannot know they are theirs: that is on you.

- **They say something you did not ask** ("stop trying tables"): `gbench human --answer '<their words>'`. It is kept where it came, on the page too, and lifts nothing. Then follow it.
- **They answer a stop** that is not your question (exit 7: a keep outside `together`, the mode's count, a flag): `gbench human '<your question>' --answer '<their words>'`.
- An answer is not a yes to a keep: that takes `--agreed`.

`gbench wait '@exp' [--for <s>]` returns 0 once nothing waits for them, 7 while it still does, each thing named: a keep or a decision to say yes to, a question, a change of the rubric, a failed confirmation, a calibration under way.

## Flags on your own steps

`gbench experiment --flag out-of-mandate|against-good --why '<why>'`: a step outside the mandate, or a result against what good means.

## Peers

A peer is a helper the mandate names, with what it looks for. It reads `gbench show v:<variant> --brief --by <peer>` and files `gbench decide v12 go-on|keep|drop '<its finding>' --by <peer>`; until it has filed on the version it sees no decision on it. Its opinion stands beside the judge's, never in its place: you weigh it, and your reason says what you took or set aside when that changed the decision. `show` says who has not filed.

## The Pause

The human can press Pause on the page. Then sends exit 7 "paused by the human". `gbench experiment --continue` lifts it, only on their word (rule 4).

## Reading

`gbench show '@exp'` (or `exp:<n>`): the baseline, then a line for each version judged or decided on: its Δ, the decision and what it rests on, how many of its samples a judge has read. `gbench show compare:<n>` has a comparison's pairs, `compare:<n>/<pair>` one of them whole. `gbench experiment --list`: every experiment. To compare answers: `gbench show v:<variant> --answers`, `--with v:<other>`, `--group '<regex>'` (`labs.md`).

Flags: `gbench experiment --help`, `gbench decide --help`, `gbench wait --help`.
