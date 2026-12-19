# Versions: the original and each change, as code

Open this to pin the original, add a version, serve or stop them, or write `gbench.json`.

A **version** is the project's code at a commit, in a git worktree, served by an Agent Server of its own on a free port. The **original** is what every other version is compared with: any git ref or commit, pinned. The versions' servers are the bench's own: they are never attached as the project's graphs, and only replays and rounds use them.

## The original

```sh
gbench version pin <ref>
```

Any branch, tag or commit (`main`, `v1.4.0`, `HEAD`, `3f2a9c1`); gbench makes a detached worktree of it and serves it. Pin it when the experiment starts, and say which to the person. None pinned, the checkout's `HEAD` is pinned when first needed. Its samples are reused by later rounds and experiments while its commit is unchanged.

## A version

1. Make the change in a git worktree of the project's repository, never in the checkout the person works in: `git worktree add ../<repo>-v2 -b try/v2`, edit there, commit.
2. `gbench version add v2 --worktree ../<repo>-v2 --why '<what it changes>'`: installed once per lockfile, the copy files put in, served on a free port; `--for <s>` how long its server has to answer (default 120). A subfolder of the worktree names the worktree.
3. `gbench version list`: the pinned original, then each version, its commit, its files against the original, what it changes against its parent (the version it was branched from, as git shows it; else the one added before it), served, stopped or missing. `the same code as v2` means just that: samples of both measure noise, so fix the worktree or drop one.

A name is a letter, then letters, digits, `.`, `_` or `-`; `original` and `all` are taken. `--why` is the change itself, short, in words the person reads cold: it shows on their page. One change is one version: a further change is a new commit and a new name (`v3`), so every sample names the code it ran; once a version has samples in an experiment, gbench refuses more of them on other code.

**The next try, quicker**: commit in the same worktree and add it under the next name, `gbench version add v3 --worktree ../<repo>-v2 --why '…'`. Nothing is installed again while the lockfile is the same. The version before keeps its samples and can be replayed no more, so give a version you may keep (and confirm) a worktree of its own.

## Stopping them

`gbench version stop <name>` or `gbench version stop --all`: the server ended, its port confirmed free, the copied files deleted. Stop them when the experiment's work is done; a round or a replay serves them again when it needs them.

`gbench version rm <name>`: the version dropped, its server stopped first; a worktree is removed only when gbench made it (the pinned original's), never yours. A version whose worktree is gone is listed `missing`: never offered by default, refused in a round; drop it with `rm`.

## gbench.json, all optional

The nearest `gbench.json` up from the project's folder, every key optional. Without it, nothing is installed, each version is served by `langgraph.json`'s dev command (`npx @langchain/langgraph-cli dev` for JS; `uv run`, the project's `.venv`, or `langgraph` for Python), and `langgraph.json`'s env file is copied in when present.

```json
{
  "versions": {
    "install": "npm ci",
    "serve": "npx @langchain/langgraph-cli dev --port {port} --no-browser",
    "copy": [".env", "fixtures/private"]
  },
  "replay": {
    "writer": { "requires": ["configurable.user_id"] }
  }
}
```

- `versions.install`: run once per worktree and lockfile.
- `versions.serve`: the command that serves a version; `{port}` is the free port gbench picked.
- `versions.copy`: files a worktree lacks (not in git) copied in byte for byte while it is served, compared by hash and never shown, deleted at stop. They come from your checkout when it holds them all, else whole from another one, which the answer names. The original is shared: it is given your checkout's files, and its server started again, when another checkout's were there; while that checkout replays on it, yours waits. A worktree's own file stays, and the answer says when it differs from the one the other versions are given.
- `replay.<graph>.requires`: what a recorded run must hold for its cases to replay (`configurable.<key>`); a case without it is refused before any spend ([replay.md](replay.md)).

The key is `versions`, plural: `version` is refused with the rename as `next:`. Write the file only with the person's ok: it sits in their repository.

Flags: `gbench version --help`.
