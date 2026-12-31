# bukuz

I wrote bukuz after the third time smarthost score in email addresses and headers broke a release; it is one Python file.

bukuz - smarthost score for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

Background. Plus addressing (user+tag) is supported by many providers but not all. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m bukuz sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters.

## Sample output

```
bukuz [pass] address #1: plus addressing (user+tag) is supported by many providers bu
bukuz [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
bukuz [pass] address #3: display names with commas must be quoted
bukuz [repair] address #4: the local part is case-sensitive by spec but almost never in
bukuz [note] address #5: a valid syntax says nothing about whether the mailbox exists
bukuz [pass] address #6: header lines must be folded under 998 characters
bukuz [pass] address #7: plus addressing (user+tag) is supported by many providers bu
bukuz [repair] address #8: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

bukuz only handles smarthost score for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
