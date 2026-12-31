# tisid

I wrote tisid after the third time compare report in version strings broke a release; it is one TypeScript file.

tisid - compare report for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tisid sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence.

## Sample output

```
tisid [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
tisid [note] version #2: pre-release versions sort before the release with the same c
tisid [repair] version #3: numeric pre-release identifiers compare numerically, others 
tisid [repair] version #4: leading zeros in numeric fields are invalid
tisid [repair] version #5: a leading v is common in tags but not part of the semver gra
tisid [repair] version #6: build metadata after + is ignored for precedence
tisid [pass] version #7: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
