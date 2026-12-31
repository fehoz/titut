# hopol

hopol is a Python utility that inspects TOML files for minint count issues and returns a precise exit code.

hopol - minint count for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hopol sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
hopol [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
hopol [note] table #2: inline tables cannot span multiple lines in TOML 1.0
hopol [repair] table #3: dotted keys and table headers can define the same table in c
hopol [pass] table #4: integers are 64-bit, so larger values must be strings
hopol [note] table #5: a table cannot be defined twice, even with the same keys
hopol [repair] table #6: local date-times carry no offset and are easy to misread as 
hopol [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
hopol [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
