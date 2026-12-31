# haqak

haqak is a Python utility that inspects TOML files for keylen report issues and returns a precise exit code.

haqak - keylen report for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m haqak sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings.

## Sample output

```
haqak [note] table #1: a table cannot be defined twice, even with the same keys
haqak [note] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
haqak [repair] table #3: local date-times carry no offset and are easy to misread as 
haqak [repair] table #4: dotted keys and table headers can define the same table in c
haqak [pass] table #5: inline tables cannot span multiple lines in TOML 1.0
haqak [note] table #6: integers are 64-bit, so larger values must be strings
haqak [note] table #7: a table cannot be defined twice, even with the same keys
haqak [repair] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
haqak [pass] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
