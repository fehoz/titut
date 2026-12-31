# cirij

cirij is a Python utility that inspects email addresses and headers for eml watch issues and returns a precise exit code.

cirij - eml watch for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cirij sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## What it catches

- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters.

## Sample output

```
cirij [note] address #1: internationalized addresses need SMTPUTF8 support end to end
cirij [pass] address #2: plus addressing (user+tag) is supported by many providers bu
cirij [pass] address #3: display names with commas must be quoted
cirij [repair] address #4: the local part is case-sensitive by spec but almost never in
cirij [pass] address #5: a valid syntax says nothing about whether the mailbox exists
cirij [note] address #6: header lines must be folded under 998 characters
cirij [note] address #7: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cirij only handles eml watch for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
