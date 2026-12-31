# xapig

I wrote xapig after the third time tildes audit in YAML documents broke a release; it is one TypeScript file.

xapig - tildes audit for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: a document can hold several streams separated by ---. Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xapig sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
xapig [pass] document #1: a document can hold several streams separated by ---
xapig [note] document #2: anchors and aliases can expand exponentially (the billion la
xapig [note] document #3: the Norway problem: unquoted NO, off and y become booleans u
xapig [note] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xapig [note] document #5: tabs are not allowed for indentation, only spaces
xapig [repair] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xapig [note] document #7: a document can hold several streams separated by ---
xapig [repair] document #8: anchors and aliases can expand exponentially (the billion la
xapig [note] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
