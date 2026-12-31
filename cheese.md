# pulor

I wrote pulor after the third time tick lint in dates and durations broke a release; it is one TypeScript file.

pulor - tick lint for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pulor sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
pulor [note] timestamp #1: adding a month to January 31 has no single right answer
pulor [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
pulor [repair] timestamp #3: the IANA time zone database changes several times a year
pulor [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
pulor [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
pulor [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
pulor [repair] timestamp #7: adding a month to January 31 has no single right answer
pulor [note] timestamp #8: time zone abbreviations like CST are ambiguous across region
pulor [note] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
