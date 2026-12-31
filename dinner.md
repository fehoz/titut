# dacoz

dacoz is a Python utility that inspects TOML files for dupetable scan issues and returns a precise exit code.

dacoz - dupetable scan for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Running it

```sh
python -m dacoz sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, a table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed tables are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
dacoz [pass] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
dacoz [pass] table #2: a table cannot be defined twice, even with the same keys
dacoz [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
dacoz [pass] table #4: integers are 64-bit, so larger values must be strings
dacoz [note] table #5: local date-times carry no offset and are easy to misread as 
dacoz [repair] table #6: dotted keys and table headers can define the same table in c
dacoz [note] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
dacoz [pass] table #8: a table cannot be defined twice, even with the same keys
dacoz [pass] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
