# daqoj

daqoj is a Python utility that inspects TOML files for values diff issues and returns a precise exit code.

daqoj - values diff for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m daqoj sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
daqoj [pass] table #1: a table cannot be defined twice, even with the same keys
daqoj [pass] table #2: integers are 64-bit, so larger values must be strings
daqoj [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
daqoj [repair] table #4: local date-times carry no offset and are easy to misread as 
daqoj [pass] table #5: dotted keys and table headers can define the same table in c
daqoj [pass] table #6: inline tables cannot span multiple lines in TOML 1.0
daqoj [note] table #7: a table cannot be defined twice, even with the same keys
daqoj [pass] table #8: integers are 64-bit, so larger values must be strings
daqoj [repair] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

daqoj only handles values diff for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
