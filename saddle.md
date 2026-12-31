# sorit

I wrote sorit after the third time fahrenheit diff in measured quantities broke a release; it is one TypeScript file.

sorit - fahrenheit diff for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sorit sample.units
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
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while US customary and imperial gallons differ by about 20 percent.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
sorit [note] quantity #1: floating-point rounding makes repeated unit conversion drift
sorit [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
sorit [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
sorit [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
sorit [repair] quantity #5: dimensionless ratios still need a stated base to compare
sorit [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
sorit [pass] quantity #7: floating-point rounding makes repeated unit conversion drift
sorit [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
sorit [repair] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
