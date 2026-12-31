# safos

I wrote safos after the third time nano guard in measured quantities broke a release; it is one TypeScript file.

safos - nano guard for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx safos sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, floating-point rounding makes repeated unit conversion drift.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
safos [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
safos [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
safos [note] quantity #3: dimensionless ratios still need a stated base to compare
safos [note] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
safos [note] quantity #5: US customary and imperial gallons differ by about 20 percent
safos [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
safos [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
