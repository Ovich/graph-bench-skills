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
- **What code can tell is a script's** (`by: "script"`): pass or fail, filed with `gbench grade` (`grades.md`). Judges do not see it, so a version that breaks it can still win the picks: ask the judge too about what must be right, or read the script's count beside the verdict before you decide.
- **`judge`, optional:** a file of the project's own instructions: who reads, what they must know of the product. Not what you changed, nor what you hope for.
- The scale is the bench's, 1 to 10, the same for every project: 10 fully met, 8 one small thing, 6 does the job, 4 a clear fault, 2 not met.

Draft it from the human's words, show it to them, record their yes. Then check the judge before you trust it: `gbench compare original original`, two fresh judges. Its two orders should agree on about 7 pairs in 10; if it leans to a place or to the longer reply, reword the rubric.

## The judges' folder

`gbench compare` writes the judges' files under `~/.graph-bench/judges/`, which holds nothing else. If your session asks before it reads or writes there, ask the human **once**, at the first comparison, to allow that folder; without it every judge stops at a prompt. The rule, for their settings (`/permissions`, or `permissions.allow`):

```json
"Read(~/.graph-bench/judges/**)", "Edit(~/.graph-bench/judges/**)"
```

`--out <folder>` puts them elsewhere. A judge that may read and not write answers with its lines: hand them over, all judges' together, with `gbench compare v12 --picks -`.

## What a judge reads

The rubric, then pairs: what both replies answer, reply 1, reply 2. Never a version, its prompt or a name.

- **`--replies <file>`** when the reader sees something else than the API gives: a reply in JSON with thinking nobody reads, words and a question the app shows under them. One line a reply: `{"reply":"v:c7-2/t:1","text":"…"}`. One rule for both versions: you are the only one who can see to that.
- **`--sources <folder>`**, `<case>.txt`, for facts the judge needs. A message that differs between the two versions is kept from it, and the answer counts them: if one holds a fact, give it here.

## The numbers

- **The verdict is the picks':** each case counts once, whatever its answers; better or worse only when an even share lies outside the interval, and at least 6 cases are not even. With 21 cases and 3 answers each, certain from about 64 %.
- **The grades say where:** each criterion's difference and its interval. Read them to find what to fix; they decide nothing. A grade is worth something only beside the other of the same comparison.
- **A look** leans; it never says better. Enough to go on or drop, not to keep. With one answer a case, every comparison is a look.
- **Differences are never added up.** How far the best version is from the original is measured: `gbench compare v12 original --fresh`.
- **Not certain:** drop it, go on, or draw more answers and compare on those with `--fresh`. A finished comparison stands: only new answers open another, and it says how many came before it.
- **The more versions, the more luck:** about 1 in 40 looks better without being so. The line says how many were compared: tell the human when you ask for a keep. New answers on the same cases are what settles it: asked again until it says better, it says less each time.
- **What the human kept, only the human drops.** A version that lost to the original is kept by the human alone, whatever it beat since.

Who wrote a pick the bench cannot see: that is on you. Flags: `gbench compare --help`, `gbench decide --help`.
