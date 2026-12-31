# lewus

lewus is a TypeScript utility that inspects measured quantities for liter diff issues and returns a precise exit code.

lewus - liter diff for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

Background. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. On top of that, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx lewus sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
lewus [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
lewus [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
lewus [repair] quantity #3: dimensionless ratios still need a stated base to compare
lewus [note] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
lewus [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
lewus [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
lewus [pass] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
lewus [repair] quantity #8: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

lewus only handles liter diff for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
