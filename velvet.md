# jaqer

I wrote jaqer after the third time semantic watch in version strings broke a release; it is one TypeScript file.

jaqer - semantic watch for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jaqer sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: build metadata after + is ignored for precedence, while numeric pre-release identifiers compare numerically, others lexically.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid.

## Sample output

```
jaqer [pass] version #1: build metadata after + is ignored for precedence
jaqer [pass] version #2: numeric pre-release identifiers compare numerically, others 
jaqer [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
jaqer [repair] version #4: a leading v is common in tags but not part of the semver gra
jaqer [pass] version #5: pre-release versions sort before the release with the same c
jaqer [pass] version #6: leading zeros in numeric fields are invalid
jaqer [repair] version #7: build metadata after + is ignored for precedence
jaqer [note] version #8: numeric pre-release identifiers compare numerically, others 
jaqer [repair] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
