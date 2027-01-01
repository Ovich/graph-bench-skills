# Labs: one call taken out

A scratch pad: one model call written out as files, to look at with the person, to ask it why or to try a what-if. Never a result. What looks better there becomes code, and is measured in an experiment ([experiments.md](experiments.md)). What a call behind a version's output was sent and answered needs no lab: `gbench show <version>/<case>/<replay>/<call>`.

Looking needs no key. `gbench resend` needs `GBENCH_ANTHROPIC_API_KEY`, set by the person ([setup.md](setup.md)); Run on the page uses the app's own key, from its env file, and only the person presses it. With no key, a quick look at a change of the code is `gbench try … --only <case>`, inside an experiment.

## Look at a call with the person

The page's **Call labs** shows exactly what the model saw, whole, with its answers below. The person can copy it up to any block, and run it again.

1. `gbench lab exp:<n>/<version>/<case>/<replay>/<call> --as <name>` opens a version's call, or `<graph>/<run>/<call>` a run's. Give the person the page's address.
2. To set a second call beside it, when they ask: `gbench lab exp:<n>/<other version>/<case>/<replay>/<call> --as <other name> --beside <name>`, the same case. `gbench lab lab:<name> --alone` takes it away.
3. To show your next idea: edit the lab's files. With no call beside it, the edit appears at once next to the original, before anything is sent.

A replay whose exact request was not recorded is refused.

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
- One change on many calls: edit each lab's files and send each with `gbench resend <name>`. Opened with the same `--tag <t>`, `gbench show tag:<t>` reads them all, and `gbench resend --tag <t>` sends again what each sent last, never an edit: a new round, paid again.
