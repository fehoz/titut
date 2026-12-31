# wiceb

I wrote wiceb after the third time factor audit in measured quantities broke a release; it is one TypeScript file.

wiceb - factor audit for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wiceb sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
wiceb [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
wiceb [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
wiceb [note] quantity #3: US customary and imperial gallons differ by about 20 percent
wiceb [note] quantity #4: dimensionless ratios still need a stated base to compare
wiceb [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
wiceb [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
wiceb [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
