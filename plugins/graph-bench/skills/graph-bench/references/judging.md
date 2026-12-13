# Judging: the rubric, the blind read, the marks

Open this to write what good means as checks, and to have the replies marked by someone who does not know which version wrote them. On by default in every experiment; skipped only when the person says so.

You do not judge your own change. You send, you hand over the files, you read the counts, you decide.

## The rubric

`good` in the mandate is 2 to 5 checks, each pass or fail on one reply (a plain sentence is still accepted, for a small question):

```json
"good": [
  { "name": "dates", "passes_when": "every date of the thread is in the summary" },
  { "name": "length", "passes_when": "at most 120 words", "by": "script" }
]
```

A check is one fact a stranger can verify on one reply. `by: "script"` when code can tell; the rest is the judge's. It is fixed once agreed: another rubric is another experiment (`gbench experiment --end`, then a new one; on the same question the budget carries over).

1. **Draft it** from the person's words.
2. **Three fresh agents review it at once**, one lens each. *Relevance*: does passing all of it mean what the person asked for? *Loopholes*: what bad reply would pass? *Clarity*: where would two readers disagree? Revise once, 5 checks at most. A small experiment may skip this, on the person's word.
3. **Propose it**, and send each lab's baseline, its files untouched (3 free tries need no agreement):
   ```sh
   gbench experiment "<question>" --mandate <file>
   gbench resend <lab>
   ```
4. **Two judges mark the same baseline replies**, apart. Make one blind file of them, `gbench show v:<lab> --blind > blind-trial.txt`, give it to two judges, file their marks as `judge-1` and `judge-2`: under one name the second would replace the first. `gbench show v:<lab> --answers` lists both marks under each reply. A check they disagree on is reworded or dropped, then proposed again with the same command.
5. **The person approves** the mandate. What stays disputed goes to them as one question of one line. Marks made before they agree are not counted.

## A blind read

After a round, per case: the version against its baseline.

1. Write the file. Its name says nothing: `blind-1.txt`, never the variant's.
   ```sh
   gbench show v:<variant> --blind --with v:<baseline> > blind-1.txt
   ```
   In PowerShell end it with `| Out-File -Encoding utf8 blind-1.txt` in place of `>`. As many replies of each version, mixed: send both the same `--n`. Your command names the versions; the file does not.
2. Start a fresh `graph-bench:judge`. Its prompt is paths, nothing else: `Mark the replies in <absolute path of blind-1.txt>. Sources: <absolute paths, or none>.` A source is the input the replies were written from (the thread, the offer), as a file; never the prompt, the diff or your view. A judge used twice would meet the same baseline replies again.
3. Save what it returns, unchanged, as `marks-1.jsonl`, with your file tool. Then:
   ```sh
   gbench grade '@marks-1.jsonl' --by judge --source graph-bench:judge@0.1.13
   ```
   `graded <n>: …; refused 0` means all are in. Many `cannot tell` mean a source is missing: give it and judge again, they are not the version's fault. A refused line is named: ask the same judge for that line again; never write or correct a mark yourself.
4. Checks `by` a script: run it on `gbench show v:<variant> --answers --json` (`data.sides[].tries[]`: `id`, `text`), for the baseline too, and pipe `{"target":"<id>","check":"length","grade":"pass","why":"98 words"}` lines to `gbench grade - --by <script> --source <file@commit>`.
5. `gbench show '@exp'`: each case's counts per check under `ideas:`. Read the baseline's beside it.

The marks are the judge's: each carries its name, the agent's version and the neutral id, and your `marks-1.jsonl` stays beside `blind-1.txt`. The bench cannot prove you did not edit them.

**Two marks to know** in `show` and on the page: `self-judged` (in one of the idea's cases, a check of the judge's has no independent mark, or only yours, filed `--by agent`), `not judged blind` (someone marked by variant name). They tell how the replies stand now: a later blind mark on the same replies clears them. With a rubric, only the judge's checks count here: a script's mark never clears them, a missing one never shows, so run your scripts.

A blind read still leaks when the change shows in the text (a table), when one version always says the same thing, or when a check points one way ("shorter").

Flags: `gbench show --help`, `gbench grade --help`.
