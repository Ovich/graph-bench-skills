# Labs: a call as files, resent

Open this to work one model call as text: edit its request, send it, read the replies. Only `resend` costs money (rule 3): read `experiments.md` before any send beyond the baseline's free tries.

A lab is a call taken out to its own folder, its request as plain files, one per block, addressed `lab:<name>`. Each send of the lab's files is a variant, `v:<variant>` (`v:warm-2`), with its tries `v:<variant>/t:<n>` and asks `v:<variant>/t:<n>/ask:<k>`.

## The order

1. `gbench lab <graph_id>/<run>/<call> --as <name>`: writes the lab and prints its folder and files, and which files are missing (tools, format, parameters the stream does not carry), to fill from the project's code.
2. `gbench resend <name>`: sends the baseline, the files unchanged, `--n` tries (default 3). The first send checks that the lab matches the recorded call; a mismatch says what is missing. The baseline's 3 tries and asks are free of any experiment.
3. Edit the files with your own tools, or with `resend --set '<file>.json:<path>=<value>'` or `--patch <file|->`.
4. `gbench show lab:<name> --diff`: the files against the variant they started from.
5. `gbench resend <name> --why '<words>'`: a changed variant, a round of an agreed experiment. `--dry` prints what would be sent and sends nothing.
6. `gbench show v:<variant>`: its tries. `--diff` against its parent; `--read <path,…>` a mask over the replies, `--varies` only what varies, `--count <regex>`.
7. `gbench resend v:<variant>/t:<n> --ask '<question>'`: ask a try why it answered so.

Other forms: `gbench lab v:<variant> --as <name>` (a lab from a variant's files), `gbench lab --new <name> [--from <call>]` (a lab written by hand). A lab from a failed call has no baseline; it is sent once its files change.

Next: `experiments.md`. Flags: `gbench lab --help`, `gbench resend --help`, `gbench show --help`.

A lab from an `exact` call (its header says `exact`) starts from the request bytes as sent, and `resend` sends them with your edits only. A lab from a call without capture says `request not captured` and is `approximate`: tools, `tool_choice` and thinking are unknown.
