# A round, and its checklist

Reread this at every round. The how is in `experiments.md`, `replay.md` and `judging.md`.

## The round

```sh
gbench resend --tag <t> --versions original --n 3 --dry   # the first: the original alone
gbench resend --tag <t> --versions original --n 3
gbench resend --tag <t> --versions v2 --n 3 --dry         # then each version, as it is written: it joins
gbench resend --tag <t> --versions v2 --n 3
```

Each case of the tag replayed `--n` times (1–20) on each version, ids `exp:<n>/<case>/<version>/<k>`, every call recorded and priced.

- **Gated before any spend**: the experiment started, not paused, no question waiting on the person, every case checked on every version ([replay.md](replay.md), the refusals), its estimate within the mandate's budget and the project's cap. A refusal sends nothing and says why.
- `--dry`: checked and priced, nothing sent. Always first; read its estimate, the round's own price first, against what it leaves.
- `--through <node>`: each sample runs on through that later top-level node, for criteria that read what it made of the output.
- The original's samples are reused from an earlier experiment while its commit is unchanged. Name only the version that joins: naming the original too sends more of its samples, unless with `--missing`.
- A version's code is fixed by its first sample: edit its worktree after that and the round is refused, with the line that adds the change as a new version. Edited while it is replayed, its samples are left out.
- `<t>` is the tuning cases' tag: the test cases are `gbench confirm`'s alone.
- `--missing`: brings each case and version to `--n` in all, nothing sent twice. A round that stopped (exit 3) is finished with the same line and `--missing`.
- **A replay that fails on the version itself is a sample**: its code raised an error, or the API found its request wrong (400). It is kept with the error (`failed on v2, and counts`), never asked again, and counts as the worst there is on every criterion: its pair lost, the lowest grade, the check failed. `compare` says how many, `v2 failed on 4 of 30 samples`: say it to the person. One that failed on a service (the model's API or a tool: overloaded, 429, 5xx), a missing key, a connection or a time limit is `not counted`: send it again with `--missing`. Those past the time limit stay said beside the verdicts, `v2: 24 replays ran too long`, though later ones took their place: a version that hangs is worse in a way no judge sees, so tell the person. The same error on both versions is the project's: look there first.
- **A failure that was an outage after all**: only the person sets it aside, `gbench resend --tag <t> --versions v2 --n <k> --missing --ok '<their words>'` (on test cases `gbench confirm v2 --missing --ok …`): those samples are sent again, the old ones kept with the words and not counted.
- **Nothing usable counts as failed too**, where the original answered: an empty output, one the reader leaves out, one the check breaks on. `v2: 3 of 9 cases missing` beside the verdicts means samples that were never replayed whole: fill them with `--missing` before you give the files to judges, or the next judging is read stricter.
- `--for <s>`: how long a version's server has to answer (default 120). `--unpriced-ok '<their words>'`: `experiments.md`.

Then `gbench compare original v2` ([judging.md](judging.md)).

## Before sending

- [ ] Nothing waits for the person: `gbench show '@exp'` asks them nothing.
- [ ] `gbench version list`: each version's files against the original hold its change and nothing else; its `--why` names that change.
- [ ] The `--dry` line read: every case checked on every version, its estimate within what is left.

## After the samples

- [ ] A few samples read on each side (`gbench show sample <id>`), a note on each failure you saw (`gbench note`).
- [ ] The judges' files each with a fresh judge, the path and nothing else in its message.
- [ ] The comparison read once all its files are in: verdicts per criterion, guardrails, too few cases.

## The decision

- [ ] Made from another version of the experiment: that comparison too (`gbench compare v2 v3`, its `next:` line offers it), shown beside the verdict; the decision rests on the one with the original.
- [ ] The rubric changed since: that comparison judged again first (`gbench compare original <v> --again`); a keep and its confirmation rest on the rubric in force.
- [ ] One per version, on a comparison with the original, its reason the criterion and figure as the bench gives them, then what was not settled and how much it could hide, each guardrail as the line says it, and every case a check passed before and fails now.
- [ ] Before a keep: the person's yes in chat, quoted in the reason; worse on a criterion or a guardrail breached, their own words with `--ok`.
- [ ] After a keep: `gbench confirm` before any other keep, on the test cases (with none, on fresh samples of the tuning cases).
- [ ] You did not judge: no pick and no grade of yours.
