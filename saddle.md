# xadaj

xadaj is a TypeScript utility that inspects dates and durations for rfc2822 watch issues and returns a precise exit code.

xadaj - rfc2822 watch for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

Background. Epoch timestamps can be seconds, milliseconds or microseconds. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xadaj sample.time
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
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
xadaj [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
xadaj [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
xadaj [note] timestamp #3: the IANA time zone database changes several times a year
xadaj [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
xadaj [note] timestamp #5: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xadaj only handles rfc2822 watch for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
