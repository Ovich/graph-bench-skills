# graph-bench skills

A Claude Code plugin marketplace with one plugin, `graph-bench`, holding one skill, `graph-bench`, and two agents. The skill lets a coding agent install and drive [graph-bench](https://www.npmjs.com/package/graph-bench), the local bench for LangGraph apps, served by an Agent Server or run inside an app: it reads every graph run down to each model call, its cost and its cache, and makes a step better on its own: given a goal and a budget, it replays the step's recorded conversations on each version of the code, has them judged blind, and confirms the best one on conversations it never worked on. `graph-bench:judging-agent` runs beside it and hands each file of outputs to a fresh `graph-bench:judge`, which doesn't know which version wrote them; the judges run on your Claude subscription, with Opus at high effort.

## Add it

In Claude Code:

```
/plugin marketplace add Ovich/graph-bench-skills
/plugin install graph-bench@graph-bench
```

The repository is private for now: only those with read access to `Ovich/graph-bench-skills` can add it. Claude Code clones it with your own git credentials and never prompts; for background updates, set up a credential helper (`gh auth login`, then `gh auth setup-git`).

The skill needs Node (for `npx`) and nothing else installed: it runs the bench through `npx` at the exact version it pairs with.

## The pairing rule

The skill names the exact bench version it pairs with, once, in `SKILL.md`; the references write `gbench` and name no version. The plugin's version, in `plugins/graph-bench/.claude-plugin/plugin.json`, is kept loosely by hand: equal to the bench's when both release, bumped alone for a skill-only change. Every change users should get bumps it: a change pushed without a new version never reaches them.

## License

MIT. See [LICENSE](LICENSE).
