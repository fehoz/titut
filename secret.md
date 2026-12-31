# vuvad

vuvad is a TypeScript utility that inspects measured quantities for calorie watch issues and returns a precise exit code.

vuvad - calorie watch for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

Background. US customary and imperial gallons differ by about 20 percent. On top of that, the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vuvad sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
vuvad [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
vuvad [pass] quantity #2: the abbreviation m can mean metre or minute depending on con
vuvad [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
vuvad [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
vuvad [pass] quantity #5: dimensionless ratios still need a stated base to compare
vuvad [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
vuvad [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
