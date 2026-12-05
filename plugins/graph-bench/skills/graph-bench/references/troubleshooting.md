# Troubleshooting: unreachable, refused, another version

Open this when a verb exits 5 or 2 and its answer did not settle it, or the bench behaves as an older one.

## Unreachable (exit 5)

`gbench doctor --url <url|port>` says why:

- nothing answered: the server is not started, is reloading, or one of its graphs failed to import (see its console);
- it answers but not as an Agent Server;
- the other scheme (http or https) answers: use that URL;
- unhealthy: restart the server in its project.

Once the server answers, run bare `gbench`: it sees the server come back.

## Refused (exit 2)

The answer says why and the form that works. Common ones: JSON given inline that does not parse (give it with `--input-file`, `--value-file` or `-`), a bare `@` read by PowerShell (quote it, `contract.md`), a call number the run does not have, a send that needs an agreed experiment (`experiments.md`). Run `gbench <verb> --help`; never guess a flag.

## An instance from another version

An instance started by an older or newer bench keeps running and answers the new CLI. When answers look wrong for this version, or a verb it should know is refused: `gbench --stop` from the project's folder, then `gbench <server url>` to start again (rule 6).

## The person is waited on (exit 7)

Not an error: see `experiments.md`.
