# Grades: pass or fail stored, counted per node or per lab

Open this to keep your graders' judgments on runs, calls or lab tries, and count them.

**The bench never grades.** A grader does, most often a script that checks each answer. Which of two versions is better is not a grade: that is an experiment's comparison (`judging.md`), whose verdicts `gbench rates exp:<n>` reads.

## Grade

- `gbench grade <target> pass|fail --why '<one line>' --by <grader> [--source <file@commit>]`. The target is a run (`<graph_id>/<run>`), a call (`<graph_id>/<run>/<call>`) or a lab's try (`v:<variant>/t:<n>`).
- `gbench grade -` (or `'@<file>'`) takes many, one JSON line each: `{"target","grade","why","by","source"?}`. A bad line is named and the others are kept (exit 1). `--by` and `--source` on the command fill the lines that lack them.
- The same grader on the same target again: the newer grade is the one shown, the earlier stays in history.

## Rates

- `gbench rates <graph_id> [--by <grader>] [--case <c>] [--version <A>[,<B>]]`: per node, `n pass / m graded / k calls reached (in r runs)`. Call grades count per call, run grades per run. `--case` takes the run's case (`run --case`, or its input file's name); `--version` a commit prefix, two at most.
- `gbench rates --tag <t> [--by <grader>] [--bar <0-1>]`: per tagged lab, pass / graded / samples of its current variant; exit 1 when a row is under the bar, not graded or not sent.
- `gbench rates exp:<n> [--tag <t>]`: an experiment's comparisons per criterion, then each case's paired delta.

## A quick gate on tagged labs

A scratch check, under the cap, never a keep: tag the labs of the calls you care about, then after a prompt edit sent on each lab (`gbench resend <lab> --why '<the change>'`), `gbench resend --tag <t> --n 3 --dry`, then without `--dry`; your grader reads `gbench show v:<variant> --answers --json` and pipes its grades to `gbench grade -`; `gbench rates --tag <t> --by <grader> --bar 0.8` exits 1 when a lab falls under the bar. A change it passes is measured as a version before it is kept.

Flags: `gbench grade --help`, `gbench rates --help`.
