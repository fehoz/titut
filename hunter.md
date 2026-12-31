# koxem

I wrote koxem after the third time newline diff in YAML documents broke a release; it is one TypeScript file.

koxem - newline diff for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: anchors and aliases can expand exponentially (the billion laughs pattern). Also, tabs are not allowed for indentation, only spaces.

## Running it

```sh
npx koxem sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---.

## Sample output

```
koxem [note] document #1: anchors and aliases can expand exponentially (the billion la
koxem [repair] document #2: tabs are not allowed for indentation, only spaces
koxem [note] document #3: the Norway problem: unquoted NO, off and y become booleans u
koxem [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
koxem [note] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
koxem [repair] document #6: a document can hold several streams separated by ---
koxem [pass] document #7: anchors and aliases can expand exponentially (the billion la
koxem [pass] document #8: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

koxem only handles newline diff for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
