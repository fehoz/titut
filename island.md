# julaw

julaw is a TypeScript utility that inspects measured quantities for conversion lint issues and returns a precise exit code.

julaw - conversion lint for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx julaw sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
julaw [note] quantity #1: dimensionless ratios still need a stated base to compare
julaw [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
julaw [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
julaw [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
julaw [pass] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
julaw [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
julaw [pass] quantity #7: dimensionless ratios still need a stated base to compare
julaw [note] quantity #8: floating-point rounding makes repeated unit conversion drift
julaw [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
