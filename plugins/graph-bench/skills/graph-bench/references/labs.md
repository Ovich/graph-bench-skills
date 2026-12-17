# Labs: a call as files, resent

Open this to work one model call as text: edit its request, send it, read the replies. Only `resend` costs money (rule 3): read `experiments.md` before any send beyond the original's free samples.

A lab is a call taken out to its own folder, its request as plain files, one per block, addressed `lab:<name>`. Each send of the lab's files is a variant, `v:<variant>` (`v:warm-2`), with its samples `v:<variant>/t:<n>` and asks `v:<variant>/t:<n>/ask:<k>`.

## The order

1. `gbench lab <graph_id>/<run>/<call> --as <name>`: writes the lab and prints its folder and files, and which files are missing (tools, format, parameters the stream does not carry), to fill from the project's code.
2. `gbench resend <name>`: sends the original, the files unchanged, `--n` samples (1–20, default 3). The first send checks that the lab matches the recorded call; a mismatch says what is missing. The original's 3 samples and asks are free of any experiment.
3. Edit the files with your own tools, or with `resend --set '<file>.json:<path>=<value>'` or `--patch <file|->`.
4. `gbench show lab:<name> --diff`: the files against the variant they started from.
5. `gbench resend <name> --why '<words>'` (or `--why-file <file|->`, out of the shell's quoting): a changed variant, a case of the version those words name (`experiments.md`). `--without '<block>[,<block>]'` sends it without those blocks (a whole turn by its address), the files untouched. `--dry` prints what would be sent and sends nothing.
6. `gbench show v:<variant>`: its samples. `--diff` against its parent; `--read <path,…>` a mask over the replies, `--varies` only what varies, `--count <regex>`. `--answers` gives each sample's answer whole, identical ones grouped (`--json` samples carry `id`, `n`, `text`, `parsed`); `--answers --with v:<other>` sets two variants sample by sample; `--answers --group '<regex>'` groups samples by the regex's first capture (`--group 'years: (\d+)'`).
7. `gbench resend v:<variant>/t:<n> --ask '<question>'`: ask a sample why it answered so.

Other forms: `gbench lab v:<variant> --as <name>` (a lab from a variant's files), `gbench lab --new <name> [--from <call>]` (a lab written by hand). A lab from a failed call has no original; it is sent once its files change.

## A request your app sent

`gbench lab --from-request <file|-> --as <name>`: a Messages request body captured elsewhere (your app's own call, outside the graph server) becomes an exact lab; its `stream` key is set by the bench, headers are not carried. Into a lab that exists, it is that lab's next variant; its first `resend --why` names its version. When each version has labs of its own, `--case <name>` says which case a lab is, so that `gbench compare` can pair them.

## Tagged labs

`--tag <t>[,<t>]` on any `lab` line tags the lab. `gbench resend --tag <t> [--n <1-20>] [--why '…']` sends each tagged lab's current variant, one lab after another, priced and gated once, one round per lab. `--version v12|original` sends each lab's request of that version instead, never what it holds now; without `--tag`, every lab that has it. `--missing` brings each to `--n` samples in all, nothing sent twice.

## A folder of requests

`gbench lab --from-request <folder> --tag <t>`: a lab a `<case>.json`, named after it. The same folder line again with the next requests, `--why '<the version>'` and `--from v7`, the version they were written from: each lab's next request, one version. The original stays the original whichever is sent first. Rates per tagged lab, and the regression gate built on it: `grades.md`.

Next: `experiments.md`; grading the answers, `grades.md`. Flags: `gbench lab --help`, `gbench resend --help`, `gbench show --help`.

A lab from an `exact` call (its header says `exact`) starts from the request bytes as sent, and `resend` sends them with your edits only. A lab from a call without capture says `request not captured` and is `approximate`: tools, `tool_choice` and thinking are unknown. Its original always goes as recorded, without them (`sent without: tools.json`), whatever you filled in the folder; what you filled goes as its first version, `gbench resend <name> --why 'filled from the code'`, under an agreed experiment, as a version of its own (`together`: the human decides on it). Compare later changes to that version, not to the original. With exact capture on (`setup.md`), a new run's lab needs no fill.
