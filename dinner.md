# jovat

jovat is a TypeScript utility that inspects YAML documents for chomp guard issues and returns a precise exit code.

jovat - chomp guard for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jovat sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---.

## Sample output

```
jovat [note] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
jovat [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
jovat [note] document #3: anchors and aliases can expand exponentially (the billion la
jovat [pass] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
jovat [repair] document #5: tabs are not allowed for indentation, only spaces
jovat [pass] document #6: a document can hold several streams separated by ---
jovat [note] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
jovat [repair] document #8: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
