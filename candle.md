# nedeh

nedeh is a Python utility that inspects TOML files for leadzero audit issues and returns a precise exit code.

nedeh - leadzero audit for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m nedeh sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
nedeh [repair] table #1: inline tables cannot span multiple lines in TOML 1.0
nedeh [pass] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
nedeh [repair] table #3: integers are 64-bit, so larger values must be strings
nedeh [pass] table #4: a table cannot be defined twice, even with the same keys
nedeh [note] table #5: dotted keys and table headers can define the same table in c
nedeh [pass] table #6: local date-times carry no offset and are easy to misread as 
nedeh [note] table #7: inline tables cannot span multiple lines in TOML 1.0
nedeh [pass] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
nedeh [repair] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nedeh only handles leadzero audit for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
