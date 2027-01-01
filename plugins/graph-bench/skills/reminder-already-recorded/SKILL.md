---
name: reminder-already-recorded
description: "Use whenever you think of preparing something for graph-bench (gbench): recording an app, collecting runs, inputs or model calls, or writing a script for it. A reminder of what the bench already does."
---

**The bench already records every run: its model calls and costs, and its steps, but for a Python app's own runs. Never write a script to save or count them.**

- **The real app**: start it with `gbench record -- <its start command>`, then use it. Node only, no approval needed.
- **A served graph**: recorded while the bench is up; the exact requests, tools included, need `gbench capture on`.
- **Yours to write**: the inputs, and the script that sends them.

Anything else: look in the `graph-bench` skill first.
