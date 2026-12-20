# Cost and cache: what a run cost, what the cache did

Open this when asked what a run or a call cost, or why a call wrote to the prompt cache instead of reading it.

## Cost

`gbench show <graph_id>/<run> --cost`: the run's cost, calls, tokens in and out, the share read from the cache, then per node, costliest first. `gbench run` and `wait` print the cost on their summary line; a call's header (`gbench show <graph_id>/<run>/<call>`) adds its cache read, cache written and cost. `--json` carries them all.

Prices come from the table shipped with the bench. A model it does not know reads "no price"; a run another client started is priced from its state, which in JS does not name the model: it has no price.

## Cache

`gbench show <graph_id>/<run> --cache`: the run's share read, then each call's outcome (read, written, not cached, parallel double write) and, when it wrote, its cause. `--node <path|name>` narrows it to one node.

What it names:

- **Markers**: where the prompt marks blocks with `cache_control`; each call's 5 min and 1 h write split, or "split not reported".
- **Write causes**: why a call wrote when it could have read, for example the first write of a prefix, or a prefix that changed.
- **Double writes**: parallel calls that wrote the same prefix twice, their tokens and cost. What ends it: the second call sent once the first has begun to answer.
- **Rules broken**: more than four markers, a 1 h marker after a 5 min one.

To see a cache read, run the graph again within the cache's lifetime and read the second run's `--cache`.

Next: a fix tried on one call, `labs.md`. Flags: `gbench show --help`.
