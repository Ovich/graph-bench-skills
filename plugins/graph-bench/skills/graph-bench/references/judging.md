# Judging: the rubric, readers and checks, the judges, the numbers

Open this to write the rubric, at the first comparison, and to calibrate the judges.

## The rubric

The wizard's step 3, `gbench experiment --rubric <file> --why '<why>'`. Draft it from the person's words; it is agreed with the draft, and changes later only with the person's yes ([experiments.md](experiments.md), *Running*).

```json
{
  "criteria": [
    { "name": "tone", "asks": "Which reads warmer?", "nodes": ["write"] },
    { "name": "plain", "asks": "Would a new customer understand every sentence?", "grader": "single", "nodes": ["write"],
      "scale": ["mostly lost", "several unclear", "one or two unclear", "one clumsy phrase", "every sentence clear"],
      "brief": "Flag every word or step a new customer would not know.", "threshold": { "min": 4, "share": 0.9 }, "guardrail": true },
    { "name": "length", "asks": "45 to 65 words?", "grader": "programmatic", "check": "words 45-65 --node write", "guardrail": true }
  ],
  "judge": "judges/editor.md"
}
```

- **At most 5 criteria graded by an LLM**, any number of checks. Each asks one question of one output read alone: not "shorter than today's", no judge sees today's.
- **`nodes`**: the nodes whose output the criterion reads, `["<node>", …]` or `"*"` (the default). Each must be a node of the cases' graph; a fault names the graph's nodes.
- **`grader`**: `"pairwise"` (the default: an LLM reads both outputs and picks A, B or tie, each pair shown both ways round), `"single"` (an LLM grades each output alone, 1 to 5 by the anchors, against what its case gives; it cannot sway the picks, so give it to what sways everything, such as facts), or `"programmatic"` (a check, pass or fail, deterministic).
- **`scale`**: five anchors, grade 1 first, one line each (a list, or `{ "1": …, "5": … }`). Anchors that say what each grade looks like spread the grades; the pairwise judge picks the output that stands higher on them.
- **`brief`**: a single grader's, what to flag beside the question.
- **`threshold`**: a bar each side is read against, `{ "min": 4, "share": 0.9 }` (a check: `{ "share": 0.9 }`). It says `meets bar` or `below bar`; it never blocks a keep.
- **`guardrail`**: `true` (on the nodes it reads) or `["<node>", …]`. The version must not be clearly worse on it, case by case; a breached guardrail counts against the version whatever else it won, and such a version is kept only on the person's own words (`--ok`). Make a guardrail of what must not regress.
- **`judge`**: a file of the project's own instructions for every judge, relative to the project's folder: who reads the output, what they must know of the product. Never what you changed, nor what you hope for.

## Readers: what a judge reads of a sample

A sample is each node's output and the node's input (its **sources**). A judge reads the outputs only: by default a node whose output holds messages reads as its last AI message's text, any other output as its JSON pretty-printed, and several nodes each under `### <node>`. What the node was given never shows to a judge unless a reader brings it in.

The project's readers and checks live in two folders of its bench folder; the draft (`gbench show '@draft'`), the rubric step and every `compare` answer name them, `readers: <path>` and `checks: <path>`.

**A criterion that needs the input** (does the answer fit the question, follow the request, use the sources) cannot be judged on the outputs alone: add a reader that names those sources and shows them beside the output. `compare` warns when a criterion's words mention the input, the request, the question, the prompt or the sources and no reader is set.

When the person reads something else (a field of a dict, the text the app shows), or a judge needs the input beside the output, write a reader: `<name>.mjs` in the readers folder, then `gbench compare original v2 --reader <name>`:

```js
// nodes: [{ node, output }], each node's output as recorded (its state update); sources: the node's input
export default ({ nodes, sources }) => {
  const out = nodes.find((each) => each.node === "write")?.output;
  if (!out?.summary) return { leftOut: "no summary" };
  return out.summary;
};
```

It returns the text, or `{ leftOut: '<why>' }` for a sample nobody would read; the comparison counts what was left out and why. One reader for both versions; it must not use the network nor import the project's code.

## Checks: what code can tell

A programmatic criterion's `check` is a built-in or a file:

- `words <range> [--node <n>]`: `45-65`, `45-`, `-65`, or one number for at most it.
- `numbers-in-sources [ignore <regex>] [--node <n>]`: every number of the output is in the node's input; `ignore` skips a number the regex matches with up to 3 words after it (`ignore (years?|days)`).
- `<name>`: `<name>.mjs` in the checks folder, declaring the nodes it reads:

```js
export const nodes = ["write"];       // or "*"
export default ({ nodes, sources, arg }) => {
  const summary = nodes.find((each) => each.node === "write")?.output?.summary ?? "";
  return /\bI\b/.test(summary) ? { pass: false, why: "written in the first person" } : { pass: true, why: "no first person" };
};
```

`arg` is what follows the name in the rubric. A check that throws or answers another shape is reported as failed, never a pass. Try the checks alone, no judge: `gbench compare original v2 --checks-only`.

## A comparison

```sh
gbench compare original v2 [--targets <criterion>[,..]] [--reader <name>]
```

1. The first line draws the pairs from the rounds' samples and writes the judges' files (per criterion two for every 20 pairs, each pair the other way round in the second, or one for every 30 outputs), under the bench home's `judges/<project>/compare-<n>/`; it lists them as `judge files waiting`.
2. Start one fresh `graph-bench:judge` per file, together, in the background, each told only `Read <file>, whole, and do exactly what it says.` A judge writes its answers beside its file (`.jsonl`), read as they come; the page shows how many are in. A judge that may not write there answers with its lines: hand them over unchanged, all judges' together, `gbench compare original v2 --picks -` (or `--picks <file>`); each line goes to the file holding its id, the first answer on an item stands, and a line set aside is named (exit 1).
3. The same line again reads the answers: per criterion a verdict with its interval, per case its paired difference.

- `--targets`: only these criteria. `--checks-only`: only the programmatic ones. `--judge-anyway`: judges asked though no verdict can come of it (*Too few cases*). `--again`: the same samples judged again as a new comparison, the old kept; each judging of the same samples under one rubric is read stricter for a "better" (95 %, 97.5 %, 98.75 %), while a "worse" is read at 95 % and stands: it is no way to a better answer. A comparison whose judges answered is never drawn again: new samples are judged with `--again`.
- `gbench show compare:<n>` the whole comparison; `compare:<n>/p<k>` one pair with every answer on it.
- **The judges' folder**: if your session asks before it reads or writes there, ask the person once, at the first comparison, to allow it, e.g. `"Read(~/.graph-bench/judges/**)", "Edit(~/.graph-bench/judges/**)"` (or under their `GBENCH_HOME`). Without it every judge stops at a prompt.

## The numbers

- **Each criterion on its own**: a pairwise criterion's win rate on cases, a single grader's difference in grades, each with its interval, read from how far the cases differ; better or worse only when the interval leaves no difference out. There is no overall winner.
- **`no clear difference` never means "the same"**: the cases could not tell. The line gives what they could have missed, `44 %: 24 % to 64 % would look the same`; say it so to the person, with the figure, and never as "unchanged". `better` comes with how many cases it lost: read those.
- **A guardrail says what was seen, not that it held**: `no drop seen in 10 cases, 6 down would breach it`; `3 of 10 cases down, not clear`; `cannot break on 5 cases`, where even every case down would not show. For a check every case is listed that `passed before, fails now`, `3/3 → 0/3`: read each one before you call a version good, and tell the person.
- **How sure**: the interval is at 95 %; stricter at each later look at the test cases, and, in an experiment with no test cases, over the versions tried (four tried: 98.75 %). A comparison marked `drawn under older rules` keeps the verdicts it was shown with, `better by older rules`, on the page a neutral ◦: never give one to the person as a verdict of today, judge it again; one with the wider win-rate interval missed most real gains under 25 cases, so `--again` before you drop a version on it.
- **Too few cases**: a verdict needs cases from 6 threads at 95 %, 7 at 97.5 %, 8 at 98.75 %; below, a criterion reads `too few cases` and decides nothing. Cases of one thread or of one recorded input count as one, `9 cases from 2 threads` are 2: record more conversations, not more samples or more turns of the same ones. Below the fewest, `compare` asks no judge: it says what it counted and how many to record, and you record those first. The cases step, `resend --dry` and `confirm --dry` say how many are needed and how many there are.
- **`judge unchecked`, `agrees`, `disagrees`**: how that criterion's judge stands against the person's own labels (*Calibrating the judges*). It blocks nothing; say it when a decision rests on an unchecked or doubted one.
- **Per case**: `gbench rates exp:<n>` gives each case's paired delta, lowest first: read the worst cases' samples before you decide.
- Differences are never added up across criteria or comparisons.
- **Identical pairs**: a pair whose two outputs are the same is tied without a judge. When every pair of a criterion is identical it reads `<n> pairs identical · tied`, with no win rate and no interval: the versions do not differ there, and no judge was asked.

## The self-check

Before any version is judged: `gbench compare original original`, fresh judges. Pairwise: the same pick when a pair is shown both ways round (position consistency, 70 to 90 % is usual); single: the same grade twice (test–retest). A criterion that could not be measured is never failed. If one fails, propose a reworded rubric to the person; once agreed, the self-check again with `--again`.

## Calibrating the judges

`gbench calibrate` draws 30 pairs its comparisons judged (half where the judges split, half by lot, spread over the cases, each two texts asked once, never the test set); the person labels them on the page's Calibration screen, blind and shuffled, A, tie or B, one criterion per pass, editable until they confirm. Say nothing of the judges' picks while they label. `gbench calibrate` again: how far they are (exit 7 while they label), then per criterion the agreement and Cohen's κ with its 95 % range, **trusted from 0.6** on 20 pairs or more. Fewer distinct pairs are drawn when there are no more, and it says how many: under 20 no grader reads trusted (`too few pairs`), and it is due again after the next comparison. A draw of older rules that nobody labelled yet is drawn again by itself; one they began loses only its pairs of one text on both sides, and `--again` fills it up, their labels kept. With the original alone the pairs come from its self-check; when they are few, spare the person and calibrate after the first version's comparison.

- Outputs in a language they do not read: have a fresh subagent translate both sides without telling it which is which, then `gbench compare --translations <file>`, one line a sample `{"sample":"exp:<n>/<case>/<version>/<k>","text":"…"}`; only the person sees them.
- `--judge-model <model>` with the draw: the judges' model; another later makes every criterion due again.
- A criterion not trusted: `gbench calibrate --disagreements <criterion>` lists the pairs labelled otherwise, both outputs and the judge's reason; ask the person why, propose a reworded criterion (`gbench experiment --rubric <file> --why '<why>'`), and once it is agreed and compared again, `gbench calibrate --verify <criterion>`, 20 fresh pairs.
- They choose not to: `gbench calibrate --skip '<their words>'`; the rubric shows not calibrated.
- Labels carry to a later rubric that left a criterion's words alone.

## Golden samples

Outputs written to earn a known grade on a criterion, in the sample shape:

```json
[{ "id": "short-1", "case": "t-r4-s2", "nodes": [{ "node": "write", "output": "…" }], "sources": "…",
   "expect": { "plain": 5 }, "why": "every sentence clear to a newcomer" }]
```

`gbench golden <file> --why '<why>'` stores them (a sample of the same id is replaced) and prints the list: show it to the person, then `gbench golden --ok '<their words>'`. A recorded sample as a golden one: `gbench golden exp:3/t-r4-s2/v2/1 --expect '{"plain":5}' --why '<why>'`. `gbench golden --drop <id> --why '<why>'` removes one; any change asks for the ok again. Then `gbench calibrate --golden [<criterion>]`: hand each file it names to a fresh judge, as for a comparison; they read as real samples. Run it again for each criterion's matched and within-one counts. Fast and cheap: golden samples for rule-like criteria, the person's labels for taste.

Flags: `gbench compare --help`, `gbench calibrate --help`, `gbench golden --help`.
