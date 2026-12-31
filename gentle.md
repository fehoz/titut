# kazih

I wrote kazih after the third time midnight stats in dates and durations broke a release; it is one TypeScript file.

kazih - midnight stats for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx kazih sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
kazih [repair] timestamp #1: the IANA time zone database changes several times a year
kazih [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
kazih [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
kazih [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
kazih [pass] timestamp #5: adding a month to January 31 has no single right answer
kazih [repair] timestamp #6: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kazih only handles midnight stats for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
