# dunog

I wrote dunog after the third time ampersand scan in YAML documents broke a release; it is one TypeScript file.

dunog - ampersand scan for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dunog sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: tabs are not allowed for indentation, only spaces, while YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## What it catches

- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
dunog [note] document #1: tabs are not allowed for indentation, only spaces
dunog [pass] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
dunog [note] document #3: a document can hold several streams separated by ---
dunog [repair] document #4: anchors and aliases can expand exponentially (the billion la
dunog [repair] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
dunog [note] document #6: the Norway problem: unquoted NO, off and y become booleans u
dunog [pass] document #7: tabs are not allowed for indentation, only spaces
dunog [pass] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
dunog [repair] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
