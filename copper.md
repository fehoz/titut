# jipum

jipum is a Python utility that inspects TOML files for superkey stats issues and returns a precise exit code.

jipum - superkey stats for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Running it

```sh
python -m jipum sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Dotted keys and table headers can define the same table in conflicting ways. On top of that, local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings.

## Sample output

```
jipum [note] table #1: dotted keys and table headers can define the same table in c
jipum [repair] table #2: local date-times carry no offset and are easy to misread as 
jipum [note] table #3: inline tables cannot span multiple lines in TOML 1.0
jipum [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
jipum [repair] table #5: a table cannot be defined twice, even with the same keys
jipum [pass] table #6: integers are 64-bit, so larger values must be strings
jipum [note] table #7: dotted keys and table headers can define the same table in c
jipum [note] table #8: local date-times carry no offset and are easy to misread as 
jipum [pass] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
