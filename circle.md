# zufew

I wrote zufew after the third time payday diff in dates and durations broke a release; it is one TypeScript file.

zufew - payday diff for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zufew sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
zufew [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
zufew [note] timestamp #2: adding a month to January 31 has no single right answer
zufew [pass] timestamp #3: time zone abbreviations like CST are ambiguous across region
zufew [repair] timestamp #4: the IANA time zone database changes several times a year
zufew [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
zufew [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
zufew [note] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
zufew [note] timestamp #8: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
