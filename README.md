# graph-bench skills

A Claude Code plugin marketplace with one plugin, `graph-bench`, holding one skill, `graph-bench`, and one agent, `graph-bench:judge`, which judges a node's outputs without knowing which version wrote them. The skill lets a coding agent install and drive [graph-bench](https://www.npmjs.com/package/graph-bench), the local bench for eval-driven development of LangGraph apps, served by an Agent Server or run inside an app: it traces every graph run down to each model call, its cost and cache, and measures each change to a node's code in experiments: the node's recorded inputs replayed on each version, judged blind under a rubric you approve.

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
