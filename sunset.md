# qohad

I wrote qohad after the third time psi lint in measured quantities broke a release; it is one TypeScript file.

qohad - psi lint for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Running it

```sh
npx qohad sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
qohad [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
qohad [repair] quantity #2: dimensionless ratios still need a stated base to compare
qohad [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
qohad [note] quantity #4: US customary and imperial gallons differ by about 20 percent
qohad [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
qohad [note] quantity #6: floating-point rounding makes repeated unit conversion drift
qohad [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
qohad [note] quantity #8: dimensionless ratios still need a stated base to compare
qohad [pass] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
