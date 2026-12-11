# Experiments: the mandate, rounds, verdicts, peers, the person's words, the Pause

Open this before any send beyond a lab's baseline tries and asks: every other send is a round of an experiment the person agreed to (rule 3).

An experiment is a question asked over one or more labs, its rounds counted against a budget, addressed `'@exp'` (the open one, one per project) or `exp:<n>`.

## The order

1. Write the mandate as a JSON file: what good means, what to read in the replies, the budget, when the person is involved, and peers if any. `gbench experiment --help` shows its fields and an example.
2. `gbench experiment "<question>" --mandate <file>`: proposed, not agreed. Show the mandate to the person in chat and ask.
3. When the person agrees: `gbench experiment --agreed '<their words>'`. Nothing changed is sent before.
4. Rounds: `gbench resend <lab> --why '<words>'`, each one round; `resend --tag <t>` is one round per tagged lab, priced and checked once before any send. A run started while it is open counts in its spend (`run --no-exp` leaves it out).
5. Exit 7 means waiting on the person (the mandate's involvement, a keep, a step out of the mandate, the budget, or their Pause). Ask them in chat, then `gbench experiment --asked '<your question>' --answer '<their words>'`, which lifts every due stop.
6. Verdicts: `gbench verdict v:<variant> keep|drop|next '<what holds>'` (or `--why-file <file|->`). A keep holds only with the person's yes: `--agreed '<their words>'`. A verdict filed again by the same author replaces its earlier one.
7. `gbench experiment --end`: closes it with its summary.

## The person's words

`--agreed` and `--answer` carry what the person said in chat, verbatim; never paraphrased, never invented. The bench cannot know they are theirs: that is on you. Your own question goes to `--asked`.

## Flags on your own steps

`gbench experiment --flag out-of-mandate|against-good --why '<why>'`: a step outside the mandate, or a result against what good means.

## Peers

A peer named in the mandate reads `gbench show v:<variant> --brief --by <peer>` and files `gbench verdict v:<variant> … --by <peer>`; it sees the others' verdicts only once it has filed. A peer may file after the experiment ended; it then sees the roster at its end.

## The Pause

The person can press Pause on the page. Then sends exit 7 "paused by the person". `gbench wait '@exp' [--for <s>]` returns 0 once nothing waits on them, 7 while it still does. `gbench experiment --continue` lifts the Pause, and only on the person's word (rule 4).

## Reading

`gbench show '@exp'` (or `exp:<n>`): mandate, state, spend, rounds with their grade counts, verdicts, the person's words. `gbench experiment --list`: every experiment.

To compare what a round answered: `gbench show v:<variant> --answers` (each answer whole, identical ones grouped), `--with v:<other>` (two variants try by try), `--group '<regex>'` (tries grouped by a value the answers hold). A brief says what it shows, `showing k of n`, and marks what an answer copied from its input.

Flags: `gbench experiment --help`, `gbench verdict --help`, `gbench wait --help`.
