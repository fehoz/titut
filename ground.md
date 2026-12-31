# piwiz

piwiz is a Python utility that inspects TOML files for bracket scan issues and returns a precise exit code.

piwiz - bracket scan for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m piwiz sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, inline tables cannot span multiple lines in TOML 1.0.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings.

## Sample output

```
piwiz [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
piwiz [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
piwiz [repair] table #3: a table cannot be defined twice, even with the same keys
piwiz [note] table #4: local date-times carry no offset and are easy to misread as 
piwiz [pass] table #5: dotted keys and table headers can define the same table in c
piwiz [pass] table #6: integers are 64-bit, so larger values must be strings
piwiz [repair] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
piwiz [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
piwiz [pass] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
