# fafiv

fafiv is a Python utility that inspects email addresses and headers for ccaddr report issues and returns a precise exit code.

fafiv - ccaddr report for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## Running it

```sh
python -m fafiv sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N addresss |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters.

## Sample output

```
fafiv [repair] address #1: a valid syntax says nothing about whether the mailbox exists
fafiv [repair] address #2: plus addressing (user+tag) is supported by many providers bu
fafiv [repair] address #3: the local part is case-sensitive by spec but almost never in
fafiv [repair] address #4: display names with commas must be quoted
fafiv [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
fafiv [pass] address #6: header lines must be folded under 998 characters
fafiv [repair] address #7: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fafiv only handles ccaddr report for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
