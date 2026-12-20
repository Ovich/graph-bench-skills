# The contract: exit codes, --json, next: lines, addresses

Open this when an answer's exit code or address form is unclear, or to parse answers.

## Exit codes

The same for every verb; each verb's `--help` ends on the ones it gives.

| code | meaning | what to do |
|---|---|---|
| 0 | done | go on |
| 1 | failed | read the error the answer gives |
| 2 | refused | read why; the answer says the form that works |
| 3 | not finished | `start`, `try`, `finish`, `judge`, `why`: the same line again; a run: `gbench wait <graph_id>/<run>`, never the same line |
| 4 | no progress | the run stopped moving; read it with `show` |
| 5 | unreachable | `troubleshooting.md` |
| 6 | interrupted | `gbench show '@interrupted'`, then `resume` |

## next: lines

Nearly every answer ends with a `next:` line: the command that comes next, runnable as printed. Follow it unless the person's task says otherwise. A `hint:` line says what to do where no command does it alone; in `--json`, `hint`.

## --json

Every verb takes `--json`, compact unless `--pretty`. Use it to parse an answer.

## Addresses

- `<graph_id>`: a graph. `<graph_id>/<run>`: a run, `r<n>`, its label, or `@last` (your checkout's newest; with none there, the project's, its checkout named). `<graph_id>/thread:<id>`: a thread.
- `<graph_id>/<run>/<call>[:<block>]`: a model call (`0001`…), one block. `:response` and `:system` in place of a block: the answer's text, the system prompt.
- `'@interrupted'`: threads waiting on a resume.
- `lab:<name>`; `v:<variant>[/t:<n>[/ask:<k>]]`: a variant, a sample, an ask.
- `v2`, `v3`: a version of an experiment; `v3/r4[/<replay>[/<call>]]`: one case of it, one replay, one model call behind it. `original` is what they are measured from.
- `exp:<n>`, `compare:<n>[/p<k>]`: an experiment, one of its comparisons, one pair.
- `tag:<t>`: every sample of a tag's labs.

## Quoting

Quote what starts with `@` (`'@last'`, `'@example'`): PowerShell reads a bare `@` as a splat. Quote a block address too (`'agent_js/r1/0001:messages[0].content[0]'`). Give JSON from a file or stdin, not inline.

The table of addresses: `gbench show --help`. The verbs and the codes: `gbench --help`.
