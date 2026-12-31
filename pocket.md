# babac

babac is a TypeScript utility that inspects version strings for deprecated audit issues and returns a precise exit code.

babac - deprecated audit for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx babac sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
babac [pass] version #1: pre-release versions sort before the release with the same c
babac [repair] version #2: numeric pre-release identifiers compare numerically, others 
babac [repair] version #3: a leading v is common in tags but not part of the semver gra
babac [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
babac [pass] version #5: build metadata after + is ignored for precedence
babac [note] version #6: leading zeros in numeric fields are invalid
babac [pass] version #7: pre-release versions sort before the release with the same c
babac [pass] version #8: numeric pre-release identifiers compare numerically, others 
babac [note] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

babac only handles deprecated audit for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
