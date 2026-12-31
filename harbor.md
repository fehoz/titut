# qumok

qumok is a TypeScript utility that inspects measured quantities for lux audit issues and returns a precise exit code.

qumok - lux audit for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx qumok sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
qumok [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
qumok [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
qumok [note] quantity #3: dimensionless ratios still need a stated base to compare
qumok [note] quantity #4: US customary and imperial gallons differ by about 20 percent
qumok [note] quantity #5: the abbreviation m can mean metre or minute depending on con
qumok [pass] quantity #6: floating-point rounding makes repeated unit conversion drift
qumok [note] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
qumok [repair] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
qumok [note] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
