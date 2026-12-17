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
- **Graders.** A criterion names its grader, and the page marks it: **LLM grader · pairwise**, **LLM grader · single** (both judgements, they can vary between runs), or a check's **programmatic grader** (deterministic: the same reply always gets the same result). "Judge" is the subagent that runs a judge file. Each judge gives its reason first, then the grades.
- **What code can tell is a script's** (`checks`), any number: pass or fail. Judges do not see it, so a version that breaks it can still win the picks: make it a guardrail, or read it beside the verdict before you decide.
  - **`"script"`: the bench runs it** on both sides of every pair as it draws a comparison, and the verdict says each side's pass rate, `length 27/30 vs 21/30`. Built-ins: `words <min>-<max>` (either end may be left open; `words 65` is at most 65), `numbers-in-sources` (every number of the reply is in the case's sources; `numbers-in-sources ignore <regex>` skips a number when the regex matches it with the up to 3 words after it, so `ignore (years?|ans)` skips `10 years of career` and `27 ans`). A computed figure (years summed from dates) is in no source: make a project script that computes it the guardrail, not this one.
  - **A project's own:** `<name>`, `<name>.mjs` in the scripts folder every draft prints (`scripts: <path>`), never the project's repository. Its default export takes `{ reply, sources, case, arg }` and returns `{ pass, why }`, or `null` when it has nothing to read. `reply` is a string, what the judges read: the `--replies` text when the comparison has it, else the answer as gbench reads it (a JSON answer pretty-printed); `sources` is the case's `--sources` text and the messages both sides were sent; `arg` is what follows the name in the rubric. It must not use the network nor import the project's code: the bench does not stop it, the verdict would rest on more than the reply. 10 seconds a reply at most. A throw, a timeout or another shape than `{ pass, why }` is reported with the count of replies it hit and grades nothing: "not checked", never a pass. The rubric is refused while the file is missing. A comparison records each script's hash.
  - **Try it first:** `gbench compare v7 --checks-only [--sources <folder>]` runs the scripts on the samples a comparison would read: each side's pass rate and failing examples, no judge, nothing recorded; a guardrail's line says `guardrail held` or `guardrail breached (v7 worse on 4 of 10 cases)`. With no sources it says so, `no sources: scripts see none`: a script reading them answers wrongly or nothing. It runs the rubric you proposed while it waits for the human's yes, else the one in force, and names which. In a draft it reads the samples its cases already hold, the versions of the experiment that last sent on them (`v7`, `original` as numbered there), and says so: try a script before the human agrees to make it a guardrail. The rubric step, once set with a script, offers this dry run as its first `next:`, before the person's ok.
  - **No `"script"`:** you run it, and file it with `gbench grade` (`grades.md`).
- **`"guardrail": true`, on any criterion or check:** the winner must not be clearly worse on it. Paired by case, a side is worse on a guardrail when its cases go down clearly more often than up (a sign test at 5 %); a winner worse on a guardrail is no verdict, "inconclusive because the winner is worse on a guardrail". A guardrail nothing could be read for (no sources) is "not checked", never held. Make a guardrail of what must not regress, such as fact accuracy or a format; the rest is what the change tries to improve. A pairwise-graded guardrail is graded by the LLM that picks, so its grade can still sway the others', unless it has a single grader; a programmatic one cannot. The rubric's history and `show '@draft'` name each guardrail and script, and a change of either, so the human sees what they agree to.
- **`"threshold"`, optional, on any criterion or check:** a bar each side is read against, `{ "min": 4, "share": 0.9 }` (90 % of replies graded 4 or more), a check's `{ "share": 0.9 }` (its pass rate). The verdict says each side `meets bar` or `below bar`. It never blocks a keep and is no guardrail.
- **`judge`, optional:** a file of the project's own instructions: who reads, what they must know of the product. Not what you changed, nor what you hope for.
- The scale is the bench's, 1 to 10, the same for every project: 10 fully met, 8 one small thing, 6 does the job, 4 a clear fault, 2 not met.
- **`"scale"`, on a judged criterion: its anchors,** `{ "1": "<what a 1 is>", "2": …, "5": "…" }`, five lines, one line each. It is graded 1 to 5 by them instead of 1 to 10: anchors that name what each grade looks like for this criterion spread the grades where a free scale bunches them at 5 to 7. The page shows them folded under the criterion; `show '@draft' --md` lists them.
- **`"grader"`, on a judged criterion: `"pairwise"` (the default: the LLM that reads both replies and picks grades it) or `"single"`: an LLM of its own** grades it, each reply alone, never beside the other, against what its case gives (the sources too). The judge that picks no longer grades it, so its grade cannot lean on the pick, nor the pick on it: give a single grader to a criterion that sways the others (facts sway everything). Add `"brief"`, what that single grader is told beside the question: what to flag. It flags the passages that lower the grade, each with why; the pair shows them. As a gate its grades are compared by case like any other's. One such criterion costs one more set of judge files a comparison, not one judge a criterion: keep it for those that need it.

```json
{ "name": "no BS", "asks": "Is every claim backed by the sources, and nothing said for show?", "grader": "single", "guardrail": true,
  "brief": "Flag every claim the sources do not back, filler and buzzwords, vague or unfalsifiable claims, and sentences that add nothing for the posting.",
  "scale": { "1": "mostly unbacked claims or filler", "2": "several unbacked or vague claims", "3": "one or two unbacked claims, or filler",
             "4": "one vague phrase, every claim backed", "5": "every claim backed, nothing said for show" } }
```

Draft it from the human's words; it is agreed with the draft. Then the self-check, before any version: `gbench compare baseline baseline`, the baseline against itself, fresh judges, one a file, as the tool says. A rubric with a single grader adds its files, `own-<criterion>-1.txt`, to the same list: start them with the others, each a fresh agent told the same line, `Read <file>, whole, and do exactly what it says.`. Start the judges and wait: gbench records each judge's file as it comes in, and the page shows `k of N judges in`. Run the comparison's line once they are all done: it reads the verdict. A file that stopped half written says `judge file <file> failed: <why>`; start a fresh judge on that same file. Its win rate should be near 50 %, the judge favouring no side; its consistency, the same pick when a pair is shown both ways round, 70 to 90 % as is usual; position and length bias near 50 %, which is none. If not, reword the rubric.

### When it changes

The rubric is the human's. It changes in two ways and no third:

- **They ask for it:** `gbench experiment --rubric <file> --agreed '<their words>'`. It holds at once, no second yes. If you had to interpret what they said, show them the criterion first.
- **You propose it:** `gbench experiment --rubric <file> --why '<why>'`. Nothing changes and nothing stops before their yes. Show them old and new side by side in the chat, as the answer prints them, with your reason; then `gbench experiment --agreed '<their words>'`, or `--rubric keep --agreed '<their words>'` for their no.

The file is the same, whole: what it leaves out is dropped. A comparison already with its judges ends under the rubric it began with. `gbench compare --again` has the same samples judged by the new one, by fresh judges, nothing sent; never set its grades against the ones before. A keep, and what confirms it, rest on the rubric in force: judge again first, it costs no send.

A rubric for the next experiment is its draft's: `gbench experiment "<question>"`, then `--rubric <file> --why` on it, while the other runs.

## Correcting the judges

On the page the human can correct the judges on a comparison (`correct the judges`): 18 pairs, blind, as the judges saw them, mostly close calls (judges split, a pick against its own grades, grades within 1) and 4 clear ones; all of them when fewer. While they judge, say nothing of what it found. Their picks stand beside the judges', never in a judge's file, and a keep may rest on them (`--on human`). Replies in a language they do not read: have a fresh subagent translate both sides, without telling it which version is which, and give them with `gbench compare v12 --translations <file>`; they alone see them.

The loop, when they finished and picked otherwise somewhere (`next:` leads it):

1. `gbench show compare:<n> --disagreements`: only the pairs the judge picked otherwise, both replies whole, both picks and whys, the grades, the facts; then where the judge fails: the longer reply, the one shown first, a criterion graded against their pick.
2. Propose the revision that fixes that failure, in the rubric or the judges' brief: `gbench experiment --rubric <file> --why '<why>'`. Theirs to approve.
3. On their yes: `gbench compare v12 original --again`, the same pairs by the new rubric; it says the agreement under both (`8/18 under rubric 1, 13/18 under rubric 2`).

Under 2/3 agreement on decided pairs the verdict says `judges not trusted on this rubric yet`: revise the rubric before a keep rests on it. A warning, not a lock.

## Judged outside the bench

Verdicts the human already has, from their own judges: `gbench compare v12 original --import <file>`, a line a pair, `{"a":"v:<variant>/t:<n>","b":"v:<variant>/t:<n>","pick":"a","first":"a","why":"…","judge":"<who>","blind":true}`, grades optional. It is a finished comparison of its own, `imported` on every line: history beside the bench's, never what a keep rests on alone nor what confirms one. Each sample must be its version's; the same file twice is refused. Two lines for one pair, both ways round, give its consistency.

## The judges' folder

`gbench compare` writes the judges' files under `~/.graph-bench/judges/`, which holds nothing else. If your session asks before it reads or writes there, ask the human **once**, at the first comparison, to allow that folder; without it every judge stops at a prompt. The rule, for their settings (`/permissions`, or `permissions.allow`):

```json
"Read(~/.graph-bench/judges/**)", "Edit(~/.graph-bench/judges/**)"
```

`--out <folder>` puts them elsewhere. A judge that may read and not write answers with its lines: hand them over, all judges' together, with `gbench compare v12 --picks -`.

## What a judge reads

The rubric, then pairs: what both replies answer, reply 1, reply 2. Never a version, its prompt or a name.

- **`--replies <reader>`** when the reader sees something else than the API gives: a reply in JSON with thinking nobody reads, words and a question the app shows under them. Write the rule once, `<reader>.mjs` in the readers folder every draft prints (`readers: <path>`): `export default ({ reply, case }) => text`, `reply` a string (a JSON answer pretty-printed), or `{ leftOut: '<why>' }` for a reply no reader sees (a lone tool call). Give it once: in the draft (`gbench experiment --replies <reader> --sources <folder>`, or `"replies"` and `"sources"` in the mandate file), or on the first compare. The experiment keeps both; every later compare, `--fresh` and `--checks-only` too, reads them with no flag and says so in one line. A flag overrides. One rule for both versions, so a reader, not lines you write per sample. Its pair goes when left out, and the verdict says so beside it; over 1 in 10 of one side left out, there is no verdict. A file of lines, `{"reply":"v:c7-2/t:1","text":"…"}` one a sample, still works, given again each compare. The same samples judged again under another reader are a pilot, named after it.
- **`--sources <folder>`**, `<case>.txt`, for facts the judge needs. A message that differs between the two versions is kept from it, and the answer counts them: if one holds a fact, give it here.
- **Forgot one?** Run the same line again with it: a comparison no judge has picked on yet is drawn again under its number, its old files removed. One with picks stays as it was. `--fresh` reads the sources the last comparison read; its replies it cannot, so it asks for `--replies` again, your file covering the new samples too.

## The numbers

- **The verdict is the picks':** the win rate, by case, a tie as half; improved or regressed only when 50 lies outside its 95 % CI, and at least 6 cases are not even. With 21 cases and 3 samples each, a verdict from about 64 %.
- **The grades say where:** each criterion's Δ and its interval. Read them to find what to fix; they decide nothing. A grade is worth something only beside the other of the same comparison.
- **A pilot** leans; it gives no verdict. Enough to continue or drop, not to keep. With one sample a case, every comparison is a pilot.
- **Differences are never added up.** How far the best version is from the original is measured: `gbench compare v12 original --fresh`.
- **Inconclusive:** this many samples cannot tell the two apart. Drop it, continue, or draw more samples and compare on those with `--fresh`. A finished comparison stands: only fresh samples open another, and it says how many came before it.
- **The more versions, the more luck:** about 1 in 40 looks improved without being so. The block says how many were tested. Fresh samples on the same cases settle it: asked again until it says improved, it says less each time.
- **What the human kept, only the human drops.** A version that lost to the original is kept by the human alone, whatever it beat since.

Who wrote a pick the bench cannot see: that is on you. Flags: `gbench compare --help`, `gbench decide --help`.
