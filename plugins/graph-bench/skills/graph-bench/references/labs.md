# Labs: one call taken out

A scratch pad: one model call written out as files, to ask it why or to try a what-if. Never a result. What looks better there becomes code, and is measured in an experiment ([experiments.md](experiments.md)). What a call behind a version's output was sent and answered needs no lab: `gbench show <version>/<case>/<replay>/<call>`.

Both need `GBENCH_ANTHROPIC_API_KEY`, set by the person ([setup.md](setup.md)). With no key, a quick look at a change of the code is `gbench try … --only <case>`, inside an experiment.

## Ask it why

1. `gbench lab <graph>/<run>/<call> --as <name>` writes the call's files, and says what is missing.
2. `gbench resend <name>` sends it unchanged, 3 samples.
3. `gbench resend v:<variant>/t:<n> --ask '<question>'` asks one of them.

With no budget set, only those 3 samples and their questions go, and the key still pays for them. Everything else counts on the budget.

What it answers is a lead: a model explains itself plausibly, not truly.

## Try a what-if

1. Edit the files.
2. `gbench resend <name> --why '<the change, in a few words>' --dry` gives the price. Then without `--dry`.
3. `gbench show v:<variant> --answers --with v:<original>` puts the two side by side.

Read several samples of both: the same prompt sent twice gives two answers, so one pair tells nothing. Tell the person it was a quick look.

- A lab from an `exact` call starts from the bytes sent. Any other is `approximate`: its tools, `tool_choice` and thinking are unknown. Fill them from the code, or say so.
- A request captured elsewhere: `gbench lab --from-request <file> --as <name>`.
- One change on many calls: give their labs a `--tag <t>`, then `gbench resend --tag <t>`. Each such line is a new round, paid again.
