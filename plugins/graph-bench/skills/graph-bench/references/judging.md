# Judging: the rubric, the judges, the numbers

Open this to write the rubric, and at the first comparison of an experiment. The loop itself is on the main page (*Is it better?*).

## The rubric

`good` in the mandate, what the human agrees to:

```json
"good": [
  { "name": "facts", "asks": "Is every fact the human gave there, as given?" },
  { "name": "clear", "asks": "Is it understood on one reading?" },
  { "name": "length", "passes_when": "at most 120 words", "by": "script" }
],
"judge": "judges/editor.md"
```

- **2 to 5 criteria for the judge,** each one question asked of **one reply, read alone**. Not "shorter than today's": no judge sees today's. If three things matter, ask three.
- **What code can tell is a script's** (`by: "script"`): pass or fail, filed with `gbench grade` (`grades.md`). Judges do not see it, so a version that breaks it can still win the picks: ask the judge too about what must be right, or read the check beside the verdict before you decide.
- **`judge`, optional:** a file of the project's own instructions: who reads, what they must know of the product. Not what you changed, nor what you hope for.
- The scale is the bench's, 1 to 10, the same for every project: 10 fully met, 8 one small thing, 6 does the job, 4 a clear fault, 2 not met.

Draft it from the human's words, show it to them, record their yes. Then run a self-check before you trust the judge: `gbench compare original original`, a version against itself, two fresh judges. Its win rate should be near 50 %, the judge favouring no side; its consistency, the same pick when a pair is shown both ways round, 70 to 90 % as is usual; position and length bias near 50 %, which is none. If not, reword the rubric.

### When it changes

The rubric is the human's. It changes in two ways and no third:

- **They ask for it:** `gbench experiment --rubric <file> --agreed '<their words>'`. It holds at once, no second yes. If you had to interpret what they said, show them the criterion first.
- **You propose it:** `gbench experiment --rubric <file> --why '<why>'`. Nothing changes and nothing stops before their yes. Show them old and new side by side in the chat, as the answer prints them, with your reason; then `gbench experiment --agreed '<their words>'`, or `--rubric keep --agreed '<their words>'` for their no.

The file is `{ "good": [ … ], "judge": "<path>" }`, as in the mandate, whole: what it leaves out is dropped. A comparison already with its judges ends under the rubric it began with. `gbench compare --again` has the same samples judged by the new one, by fresh judges, nothing sent; never set its grades against the ones before. A keep, and what confirms it, rest on the rubric in force: judge again first, it costs no send.

`good` in one sentence is no rubric: no judge can grade by it, and a keep is then the human's alone. Propose criteria.

## Calibration

On the page the human can calibrate on a comparison: one pair a case, blind, as the judges saw them (21 cases, `Calibrate: 21 pairs`); the answer then says `judge agreement 15/21`. While they calibrate, say nothing of what it found. Their picks stand beside the judges', and a keep may rest on them (`--on human`). Replies in a language they do not read: have a fresh subagent translate both sides, without telling it which version is which, and give them with `gbench compare v12 --translations <file>`; they alone see them.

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

- **`--replies <file>`** when the reader sees something else than the API gives: a reply in JSON with thinking nobody reads, words and a question the app shows under them. One line a reply: `{"reply":"v:c7-2/t:1","text":"…"}`. One rule for both versions: you are the only one who can see to that. A reply no reader sees (a lone tool call): `"leftOut":"<why>"` in place of the text; its pair goes, and the verdict says so beside it. Over 1 in 10 of one side left out, there is no verdict.
- **`--sources <folder>`**, `<case>.txt`, for facts the judge needs. A message that differs between the two versions is kept from it, and the answer counts them: if one holds a fact, give it here.

## The numbers

- **The verdict is the picks':** the win rate, by case, a tie as half; improved or regressed only when 50 lies outside its 95 % CI, and at least 6 cases are not even. With 21 cases and 3 samples each, a verdict from about 64 %.
- **The grades say where:** each criterion's Δ and its interval. Read them to find what to fix; they decide nothing. A grade is worth something only beside the other of the same comparison.
- **A pilot** leans; it gives no verdict. Enough to continue or drop, not to keep. With one sample a case, every comparison is a pilot.
- **Differences are never added up.** How far the best version is from the original is measured: `gbench compare v12 original --fresh`.
- **Inconclusive:** this many samples cannot tell the two apart. Drop it, continue, or draw more samples and compare on those with `--fresh`. A finished comparison stands: only fresh samples open another, and it says how many came before it.
- **The more versions, the more luck:** about 1 in 40 looks improved without being so. The block says how many were tested. Fresh samples on the same cases settle it: asked again until it says improved, it says less each time.
- **What the human kept, only the human drops.** A version that lost to the original is kept by the human alone, whatever it beat since.

Who wrote a pick the bench cannot see: that is on you. Flags: `gbench compare --help`, `gbench decide --help`.
