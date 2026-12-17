# Judging: the rubric, the judges, the numbers

Open this to write the rubric, and at the first comparison of an experiment. The loop itself is on the main page (*Is it better?*).

## The rubric

The comparisons' rubric, numbered 1, 2… as it changes; each comparison names the one it was judged by. The file, set on the draft with `--rubric <file> --why`:

```json
{
  "judged": [
    { "name": "facts", "asks": "Is every fact the human gave there, as given?" },
    { "name": "clear", "asks": "Is it understood on one reading?" }
  ],
  "checks": [
    { "name": "length", "passes_when": "45 to 120 words", "script": "words 45-120" },
    { "name": "numbers", "passes_when": "every number is in the sources", "script": "numbers-in-sources" }
  ],
  "judge": "judges/editor.md"
}
```

- **At most 5 criteria for the judge, 2 or more in all with the checks,** each one question asked of **one reply, read alone**. Not "shorter than today's": no judge sees today's. If three things matter, ask three.
- **Graders.** A criterion names its grader, and the page marks it: **LLM grader · pairwise**, **LLM grader · single** (both judgements, they can vary between runs), or a check's **programmatic grader** (deterministic: the same reply always gets the same result). "Judge" is the subagent that runs a judge file. Each judge gives, per criterion, its reason first, then its pick.
- **What code can tell is a script's** (`checks`), any number: pass or fail. Judges do not see it, so a version that breaks it can still win the picks: make it a guardrail, or read it beside the evidence before you decide.
  - **`"script"`: the bench runs it** on both sides of every pair as it draws a comparison, and the comparison says each side's pass rate, `length 27/30 vs 21/30`. Built-ins: `words <min>-<max>` (either end may be left open; `words 65` is at most 65), `numbers-in-sources` (every number of the reply is in the case's sources; `numbers-in-sources ignore <regex>` skips a number when the regex matches it with the up to 3 words after it, so `ignore (years?|ans)` skips `10 years of career` and `27 ans`). A computed figure (years summed from dates) is in no source: make a project script that computes it the guardrail, not this one.
  - **A project's own:** `<name>`, `<name>.mjs` in the scripts folder every draft prints (`scripts: <path>`), never the project's repository. Its default export takes `{ reply, sources, case, arg }` and returns `{ pass, why }`, or `null` when it has nothing to read. `reply` is a string, what the judges read: the `--replies` text when the comparison has it, else the answer as gbench reads it (a JSON answer pretty-printed); `sources` is the case's `--sources` text and the messages both sides were sent; `arg` is what follows the name in the rubric. It must not use the network nor import the project's code: the bench does not stop it, the evidence would rest on more than the reply. 10 seconds a reply at most. A throw, a timeout or another shape than `{ pass, why }` is reported with the count of replies it hit and grades nothing: "not checked", never a pass. The rubric is refused while the file is missing. A comparison records each script's hash.
  - **Try it first:** `gbench compare v7 --checks-only [--sources <folder>]` runs the scripts on the samples a comparison would read: each side's pass rate and failing examples, no judge, nothing recorded; a guardrail's line says `guardrail held` or `guardrail breached (v7 worse on 4 of 10 cases)`. With no sources it says so, `no sources: scripts see none`: a script reading them answers wrongly or nothing. It runs the rubric you proposed while it waits for the human's yes, else the one in force, and names which. In a draft it reads the samples its cases already hold, the versions of the experiment that last sent on them (`v7`, `original` as numbered there), and says so: try a script before the human agrees to make it a guardrail. The rubric step, once set with a script, offers this dry run as its first `next:`, before the person's ok.
  - **No `"script"`:** you run it, and file it with `gbench grade` (`grades.md`).
- **`"guardrail": true`, on any criterion or check:** the version must not be clearly worse on it. Paired by case, it is **breached** when the version's cases go down clearly more often than up (a sign test at 5 %), else **held**; one nothing could be read for (no sources, a script that failed) is **not checked**, never held. A breached guardrail counts against the version whatever its targets say; a confirm on one not checked says `guardrail not checked`, never confirmed. Make a guardrail of what must not regress, such as fact accuracy or a format; the rest is what the change tries to improve. A pairwise-graded guardrail is graded by the LLM that picks, so its grade can still sway the others', unless it has a single grader; a programmatic one cannot. The rubric's history and `show '@draft'` name each guardrail and script, and a change of either, so the human sees what they agree to.
- **`"threshold"`, optional, on any criterion or check:** a bar each side is read against, `{ "min": 4, "share": 0.9 }` (90 % of replies graded 4 or more), a check's `{ "share": 0.9 }` (its pass rate). The comparison says each side `meets bar` or `below bar`. It never blocks a keep and is no guardrail.
- **`judge`, optional:** a file of the project's own instructions: who reads, what they must know of the product. Not what you changed, nor what you hope for.
- **The pairwise judge picks, it does not grade:** per criterion, reply 1, reply 2 or a tie, reason first. A single grader and a script grade; the scale of a single grader is 1 to 10 (10 fully met, 8 one small thing, 6 does the job, 4 a clear fault, 2 not met), or 1 to 5 by its anchors.
- **`"scale"`, on a judged criterion: its anchors,** `{ "1": "<what a 1 is>", "2": …, "5": "…" }`, five lines, one line each. A single grader grades 1 to 5 by them instead of 1 to 10; the pairwise judge picks the reply that stands higher on them. Anchors that name what each grade looks like spread the grades where a free scale bunches them at 5 to 7. The page shows them folded under the criterion; `show '@draft' --md` lists them.
- **`"grader"`, on a judged criterion: `"pairwise"` (the default: the LLM that reads both replies picks on it) or `"single"`: an LLM of its own** grades it, each reply alone, never beside the other, against what its case gives (the sources too). The picking judge does not see it, so it cannot sway the picks: give a single grader to a criterion that sways the others (facts sway everything). Add `"brief"`, what that single grader is told beside the question: what to flag. It flags the passages that lower the grade, each with why; the pair shows them. As a guardrail its grades are compared by case like any other's. One such criterion costs one more set of judge files a comparison, not one judge a criterion: keep it for those that need it.

```json
{ "name": "no BS", "asks": "Is every claim backed by the sources, and nothing said for show?", "grader": "single", "guardrail": true,
  "brief": "Flag every claim the sources do not back, filler and buzzwords, vague or unfalsifiable claims, and sentences that add nothing for the posting.",
  "scale": { "1": "mostly unbacked claims or filler", "2": "several unbacked or vague claims", "3": "one or two unbacked claims, or filler",
             "4": "one vague phrase, every claim backed", "5": "every claim backed, nothing said for show" } }
```

Draft it from the human's words; it is agreed with the draft. Then the self-check, before any version: `gbench compare baseline baseline`, the baseline against itself, fresh judges, one a file, as the tool says. A rubric with a single grader adds its files, `single-<criterion>-1.txt`, to the same list: start them with the others, each a fresh agent told the same line, `Read <file>, whole, and do exactly what it says.`. Start the judges and wait: gbench records each judge's file as it comes in, and the page shows `k of N judges in`. Run the comparison's line once they are all done: it reads the evidence. A file that stopped half written says `judge file <file> failed: <why>`; start a fresh judge on that same file. Its win rate on every criterion should be near 50 %, the judge favouring no side; its consistency, the same pick when a pair is shown both ways round, 70 to 90 % as is usual; position and length bias near 50 %, which is none. If not, reword the rubric. Then calibrate (below).

### When it changes

The rubric is the human's. It changes in two ways and no third:

- **They ask for it:** `gbench experiment --rubric <file> --agreed '<their words>'`. It holds at once, no second yes. If you had to interpret what they said, show them the criterion first.
- **You propose it:** `gbench experiment --rubric <file> --why '<why>'`. Nothing changes and nothing stops before their yes. Show them old and new side by side in the chat, as the answer prints them, with your reason; then `gbench experiment --agreed '<their words>'`, or `--rubric keep --agreed '<their words>'` for their no.

The file is the same, whole: what it leaves out is dropped. A comparison already with its judges ends under the rubric it began with. `gbench compare --again` has the same samples judged by the new one, by fresh judges, nothing sent; never set its grades against the ones before. A keep, and what confirms it, rest on the rubric in force: judge again first, it costs no send.

A rubric for the next experiment is its draft's: `gbench experiment "<question>"`, then `--rubric <file> --why` on it, while the other runs.

## Calibrating the judges

After the self-check, `gbench calibrate` draws 30 baseline pairs, 15 by lot and 15 where the judges split, and the person labels them on the page, blind, as the judges saw them: A, tie or B on each criterion. Labels never reach a judge. While they label, say nothing of what the judges picked. Replies in a language they do not read: have a fresh subagent translate both sides, without telling it which is which, and give them with `gbench compare <a> <b> --translations <file>`; they alone see them. Run `gbench calibrate` again for how far they are (exit 7 while they label), then each criterion's agreement and Cohen's κ with its 95 % range: **trusted from 0.6**. A criterion not trusted is said beside its evidence wherever it shows.

- **How the person labels:** one criterion at a time, all its pairs, then the next; each screen one question and A, tie or B, the pairs in a new order per criterion. They can go back to any pair and change a label; after the last one comes a review, and the labels count only once they confirm it there. Until then calibration reads as waiting.
- **`--judge-model <name>`** with the draw: the judges' model. Another one later, or a change of a criterion's question, levels, grader or brief, asks that criterion again.
- **Across rubrics:** a criterion keeps its calibration while its definition is unchanged; only the changed ones are due, and a new draw or `--verify` asks only those. `--rubric <n>` reads an older rubric's labels.
- **A criterion not trusted:** `gbench calibrate --disagreements '<criterion>'` lists the pairs labelled otherwise, both replies, both picks and the judge's why, and prints the page link where the person sees them side by side, on a phone too. Give them the link, ask why in the chat, then propose the rubric fix (`gbench experiment --rubric <file> --why`). `--verify` is refused until that criterion is reworded: on their yes to the new wording, `gbench calibrate --verify '<criterion>'`, 20 fresh pairs on that criterion, none labelled before.
- **They choose not to:** `gbench calibrate --skip '<their words>'`; the rubric shows `not calibrated`.
- **Golden samples, the other check:** replies written to earn a known grade on a criterion, e.g. one story split over three lines (expected 1), over two (2), told in one line (5). Write them to a file, `[{ "id", "title", "text", "expect": { "<criterion>": <grade> }, "why" }]` (`heading` or `case` for what it answers, `sources` for its facts, `reply` for a raw answer the experiment's reader reads), and store them with `gbench golden <file> --why '<why>'`. It prints the list: show it to the person in the chat, then record their ok, `gbench golden --ok '<their words>'`. Then `gbench calibrate --golden`: start each file it names with a fresh judge, as for a comparison; they are shaped as real samples, so a judge cannot tell. Run it again: per criterion, `matched 11 of 12 · within one 12 of 12`, and the samples its judges split on; `--golden --misses '<criterion>'` gives them with the judges' whys. A change to a sample asks for the ok again; a reworded criterion is graded again. Fast and cheap: use it for rule-like criteria, and the person's labels for taste.
- **Examples in the rubric:** a judged criterion may carry `"examples": [{ "text", "grade", "why" }]`, replies its judges are shown as examples of a level. A golden sample that is also an example is never scored: `calibrate --golden` refuses it, naming it.

## Judged outside the bench

Verdicts the human already has, from their own judges: `gbench compare v12 original --import <file>`, a line a pair, a pick per criterion: `{"a":"v:<variant>/t:<n>","b":"v:<variant>/t:<n>","first":"a","criteria":{"clear":"a","fits the posting":"tie"},"why":"…","judge":"<who>","blind":true}`, grades optional. A line with one pick for the whole pair (`"pick"`) is refused. It is a finished comparison of its own, `imported` on every line: history beside the bench's, never what a keep rests on alone nor what confirms one. Each sample must be its version's; the same file twice is refused. Two lines for one pair, both ways round, give its consistency.

## The judges' folder

`gbench compare` writes the judges' files under `~/.graph-bench/judges/`, which holds nothing else. If your session asks before it reads or writes there, ask the human **once**, at the first comparison, to allow that folder; without it every judge stops at a prompt. The rule, for their settings (`/permissions`, or `permissions.allow`):

```json
"Read(~/.graph-bench/judges/**)", "Edit(~/.graph-bench/judges/**)"
```

`--out <folder>` puts them elsewhere. A picking judge answers a line a pair, `{"pair":"<id>","criteria":{"<name>":{"why":"…","pick":"A"|"B"|"tie"}}}`, A the reply shown first, its reason before its pick; a judge file in an older shape is failed, and its judge is run again on the same file. A judge that may read and not write answers with its lines: hand them over, all judges' together, with `gbench compare v12 --picks -`.

## What a judge reads

The rubric, then pairs: what both replies answer, reply 1, reply 2. Never a version, its prompt or a name.

- **`--replies <reader>`** when the reader sees something else than the API gives: a reply in JSON with thinking nobody reads, words and a question the app shows under them. Write the rule once, `<reader>.mjs` in the readers folder every draft prints (`readers: <path>`): `export default ({ reply, case }) => text`, `reply` a string (a JSON answer pretty-printed), or `{ leftOut: '<why>' }` for a reply no reader sees (a lone tool call). Give it once: in the draft (`gbench experiment --replies <reader> --sources <folder>`, or `"replies"` and `"sources"` in the mandate file), or on the first compare. The experiment keeps both; every later compare, `--fresh` and `--checks-only` too, reads them with no flag and says so in one line. A flag overrides. One rule for both versions, so a reader, not lines you write per sample. Its pair goes when left out, and the comparison says so beside it; over 1 in 10 of one side left out, its evidence is read with care, said why. A file of lines, `{"reply":"v:c7-2/t:1","text":"…"}` one a sample, still works, given again each compare. The same samples judged again under another reader are a pilot, named after it.
- **`--sources <folder>`**, `<case>.txt`, for facts the judge needs. A message that differs between the two versions is kept from it, and the answer counts them: if one holds a fact, give it here.
- **Forgot one?** Run the same line again with it: a comparison no judge has picked on yet is drawn again under its number, its old files removed. One with picks stays as it was. `--fresh` reads the sources the last comparison read; its replies it cannot, so it asks for `--replies` again, your file covering the new samples too.

## The numbers

- **Each criterion on its own:** its win rate on cases, a case counted once as the mean of its pairs, a tie as half, with its 95 % CI: `clear 68 % (95 % CI 55–79)  14 W · 3 T · 4 L on 21 cases`. Better or worse on it only when 50 lies outside the interval, else the same. There is no overall pick and no verdict.
- **The targets lead:** a version's `--targets` (`experiments.md`) open its evidence line, `better on clear 68 % (55–79) · same on plain · guardrails held`; a keep is measured, and confirmed, on them.
- **Grades explain, never decide:** a single grader's and a script's, case by case beside the picks.
- **A pilot** leans; enough to continue or drop, not to keep. With one sample a case, every comparison is a pilot.
- **Differences are never added up.** How far the best version is from the original is measured: `gbench compare v12 original --fresh`.
- **The same on a target:** this many samples cannot tell the two apart. Drop it, continue, or draw more samples and compare on those with `--fresh`. A finished comparison stands: only fresh samples open another, and it says how many came before it.
- **The more versions, the more luck:** some look better without being so. The block says how many were tested; fresh samples on the same cases settle it.
- **What the human kept, only the human drops.**

Who wrote a pick the bench cannot see: that is on you. Flags: `gbench compare --help`, `gbench decide --help`.
