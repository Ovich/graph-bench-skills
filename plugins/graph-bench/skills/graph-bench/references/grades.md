# Grades: pass or fail stored, counted per node or per lab

Open this to keep your graders' judgments on runs, calls or samples, count them, or gate a prompt change on a tagged set of labs.

**The bench never grades.** A grader does, most often a script that checks each answer. Which of two versions is better is not a grade: `gbench compare` (`judging.md`). The bench stores what it said and counts it.

## Grade

- `gbench grade <target> pass|fail --why '<one line>' --by <grader> [--source <file@commit>]`. The target is a run (`<graph_id>/<run>`), a call (`<graph_id>/<run>/<call>`) or a try (`v:<variant>/t:<n>`).
- `gbench grade -` (or `'@<file>'`) takes many grades, one JSON line each: `{"target","grade","why","by","source"?,"check"?}`. A bad line is named and the others are kept (exit 1). `--by`, `--source` and `--check` on the command fill the lines that lack them.
- `--check <name>` marks one check of the experiment's rubric; without it the grade is overall. A target `r-<id>` is a reply of a blind read.
- If the same grader grades the same target and check again, the newer grade is shown, the count says `judged again`, and the earlier one stays in history.
- A sample that failed to send has no answer, and grading it is refused.

Grades show on `show` and in the brief. An experiment counts those filed from its agreement to its end, per grader and check.

## Rates

- `gbench rates <graph_id> [--by <grader>] [--case <c>] [--version <A>[,<B>]]` counts per node: `n pass / m graded / k calls reached (in r runs)`. Call grades count per call and run grades per run. `--case` takes the run's case (`run --case`, or its input file's name). `--version` takes a commit prefix and compares two at most.
- `gbench rates --tag <t> [--by <grader>] [--bar <0-1>]` counts per tagged lab: pass / graded / samples of its current variant, with failed sends held apart. It exits 1 when a row is under the bar, not graded, or not sent. It counts overall grades only, never one check's.

## A regression gate on tagged labs

Keep each case as a lab with a tag. Before a prompt change is committed:

1. Your code rebuilds each case's request with the current prompt, and imports them all with `gbench lab --from-request <folder> --tag <t>`, a file a case. Into a lab that exists, the request becomes its next variant.
2. `gbench resend --tag <t> --n 5` sends the whole set as one priced batch, one round per lab, under the open experiment (`experiments.md`).
3. Your grader reads `gbench show v:<variant> --answers --json` and pipes its grades to `gbench grade -`.
4. `gbench rates --tag <t> --by <grader> --bar 0.8` gives one row per lab, and exits 1 when any row is below the bar.

Flags: `gbench grade --help`, `gbench rates --help`.
