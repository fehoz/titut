# hadiz

hadiz is a Python utility that inspects TOML files for nestedarr report issues and returns a precise exit code.

hadiz - nestedarr report for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

It is easy to assume this is solved. It is not: local date-times carry no offset and are easy to misread as UTC, while integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m hadiz sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys.

## Sample output

```
hadiz [repair] table #1: local date-times carry no offset and are easy to misread as 
hadiz [note] table #2: integers are 64-bit, so larger values must be strings
hadiz [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
hadiz [pass] table #4: dotted keys and table headers can define the same table in c
hadiz [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
hadiz [note] table #6: a table cannot be defined twice, even with the same keys
hadiz [note] table #7: local date-times carry no offset and are easy to misread as 
hadiz [repair] table #8: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

hadiz only handles nestedarr report for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
