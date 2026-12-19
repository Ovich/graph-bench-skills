# The contract: exit codes, --json, next: lines, addresses

Open this when an answer's exit code or address form is unclear, or to parse answers.

## Exit codes

The same for every verb; each verb's `--help` ends on the ones it gives.

| code | meaning | what to do |
|---|---|---|
| 0 | done | go on |
| 1 | failed | read the error the answer gives |
| 2 | refused | read why; the answer says the form that works |
| 3 | still running | a run: `gbench wait <graph_id>/<run>`; `compare` (judges out) and `resend --missing`: the same line again |
| 4 | no progress | the run stopped moving; read it with `show` |
| 5 | unreachable | `troubleshooting.md` |
| 6 | interrupted | `gbench show '@interrupted'`, then `resume` |
| 7 | waiting for the person | ask them, record their words (`experiments.md`); `gbench wait '@exp'`. A send the person must allow, and `wait`, exit 7; `show` exits 0 and says `human needed: …` |

## next: lines

Every answer ends with a `next:` line: the command that comes next, runnable as printed. Follow it unless the person's task says otherwise.

## --json

Every verb takes `--json`, compact unless `--pretty`. Use it to parse an answer.

## Addresses

- `<graph_id>`: a graph. `<graph_id>/<run>`: a run, `r<n>`, its label, or `@last` (your checkout's newest; with none there, the project's, its checkout named). `<graph_id>/thread:<id>`: a thread.
- `<graph_id>/<run>/<call>[:<block>]`: a model call (`0001`…), one block. `:response` and `:system` in place of a block: the answer's text, the system prompt.
- `'@interrupted'`: threads waiting on a resume.
- `lab:<name>`; `v:<variant>[/t:<n>[/ask:<k>]]`: a variant, a sample, an ask.
- `'@exp'` | `'@draft'` | `exp:<n>`: the open experiment, the draft, or one by number.
- `original`, `v2`: versions, by the names `gbench version` gives them (`versions.md`).
- `case <name>`, `sample exp:<n>/<case>/<version>/<k>`: a case, a sample (`gbench show case …`, `gbench show sample …`); a sample id is the same in `note`, `golden` and every exported row.
- `compare:<n>[/p<k>]`: a comparison, one pair.
- `tag:<t>`: every sample of a tag's labs.

## Quoting

Quote what starts with `@` (`'@exp'`, `'@example'`): PowerShell reads a bare `@` as a splat. Quote a block address too (`'agent_js/r1/0001:messages[0].content[0]'`). Give JSON from a file or stdin, not inline.

The table of addresses: `gbench show --help`. The verbs and the codes: `gbench --help`.
