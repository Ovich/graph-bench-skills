# Labs: one call as files, the scratch pad

Open this to take one model call out as text: to ask it why it answered so, or to try a what-if on its prompt. A lab is a scratch pad: never a case, a version or a keep, and never part of an experiment. A change worth keeping is code: a version ([versions.md](versions.md)), measured in an experiment.

A lab is a call taken out to its own folder, its request as plain files, one per block, addressed `lab:<name>`. Each send of its files is a variant, `v:<variant>`, with its samples `v:<variant>/t:<n>` and asks `v:<variant>/t:<n>/ask:<k>`.

## Why did it say that?

1. `gbench lab <graph_id>/<run>/<call> --as <name>`: writes the lab, prints its folder and files, and which files are missing (tools, format, parameters the stream does not carry), to fill from the project's code.
2. `gbench resend <name>`: the original, the files unchanged, `--n` samples (1–20, default 3). Free.
3. `gbench resend v:<variant>/t:<n> --ask '<question>'`: ask a sample why it answered so. Free.
4. `gbench show v:<variant>`: its samples; `--answers` each whole, identical ones grouped; `--read <path,…>` a mask over the replies, `--varies` only what varies, `--count <regex>`.

## What if? Under the cap

A changed send is priced and counted on the project's cap (`gbench budget`); with no cap, or over it, it is refused. It is a what-if for you, never evidence for a keep.

1. Edit the files with your own tools, or `gbench resend <name> --set '<file>.json:<path>=<value>'`, or `--patch <file|->`.
2. `gbench show lab:<name> --diff`: the files against the variant they started from.
3. `gbench resend <name> --why '<the change itself>' --dry`, then without `--dry`. `--without '<block>[,<block>]'` sends it without those blocks, the files untouched; `--drop-thinking` drops thinking blocks after an edit.
4. `gbench show v:<variant> --answers --with v:<other>`: two variants sample by sample; `--group '<regex>'` groups samples by the regex's first capture.

When a what-if looks better, make it code in a worktree and measure it as a version.

## Other forms

- `gbench lab v:<variant> --as <name>`: a lab from a variant's files.
- `gbench lab --new <name> [--from <graph_id>/<run>/<call>]`: a lab written by hand.
- `gbench lab --from-request <file|-> --as <name>`: a Messages request body captured elsewhere (your app's own call) as an exact lab; into a lab that exists, its next variant. `--from-request <folder> --tag <t>` many at once.
- `--tag <t>` on any lab line tags it; `gbench resend --tag <t> [--n <k>] [--dry]` sends each tagged lab's current variant, priced and gated once; `gbench rates --tag <t>` counts their grades ([grades.md](grades.md)).

A lab from an `exact` call starts from the request bytes as sent. A lab from a call without capture is `approximate`: tools, `tool_choice` and thinking are unknown, and its original goes as recorded, without them.

Flags: `gbench lab --help`, `gbench resend --help`, `gbench show --help`.
