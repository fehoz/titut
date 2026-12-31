# cunez

I wrote cunez after the third time spec lint in TOML files broke a release; it is one Python file.

cunez - spec lint for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

It is easy to assume this is solved. It is not: a table cannot be defined twice, even with the same keys, while local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m cunez sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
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
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
cunez [repair] table #1: a table cannot be defined twice, even with the same keys
cunez [pass] table #2: local date-times carry no offset and are easy to misread as 
cunez [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
cunez [repair] table #4: integers are 64-bit, so larger values must be strings
cunez [repair] table #5: inline tables cannot span multiple lines in TOML 1.0
cunez [note] table #6: dotted keys and table headers can define the same table in c
cunez [pass] table #7: a table cannot be defined twice, even with the same keys
cunez [repair] table #8: local date-times carry no offset and are easy to misread as 
cunez [pass] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cunez only handles spec lint for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
