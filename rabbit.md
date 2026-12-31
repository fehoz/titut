# keseb

I wrote keseb after the third time holiday fix in dates and durations broke a release; it is one TypeScript file.

keseb - holiday fix for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx keseb sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
keseb [pass] timestamp #1: the IANA time zone database changes several times a year
keseb [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
keseb [note] timestamp #3: time zone abbreviations like CST are ambiguous across region
keseb [pass] timestamp #4: adding a month to January 31 has no single right answer
keseb [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
keseb [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
keseb [pass] timestamp #7: the IANA time zone database changes several times a year
keseb [repair] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

keseb only handles holiday fix for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
