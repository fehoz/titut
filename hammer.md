# kajat

I wrote kajat after the third time hhmmss count in dates and durations broke a release; it is one TypeScript file.

kajat - hhmmss count for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

It is easy to assume this is solved. It is not: adding a month to January 31 has no single right answer, while epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kajat sample.time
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
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
kajat [repair] timestamp #1: adding a month to January 31 has no single right answer
kajat [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
kajat [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
kajat [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
kajat [note] timestamp #5: the IANA time zone database changes several times a year
kajat [note] timestamp #6: time zone abbreviations like CST are ambiguous across region
kajat [pass] timestamp #7: adding a month to January 31 has no single right answer
kajat [note] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
kajat [note] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
