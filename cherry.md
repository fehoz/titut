# huzuv

I wrote huzuv after the third time mtasts summary in email addresses and headers broke a release; it is one Python file.

huzuv - mtasts summary for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Running it

```sh
python -m huzuv sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Plus addressing (user+tag) is supported by many providers but not all. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Header lines must be folded under 998 characters.

## Sample output

```
huzuv [pass] address #1: plus addressing (user+tag) is supported by many providers bu
huzuv [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
huzuv [repair] address #3: a valid syntax says nothing about whether the mailbox exists
huzuv [repair] address #4: the local part is case-sensitive by spec but almost never in
huzuv [note] address #5: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

huzuv only handles mtasts summary for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

huzuv only handles mtasts summary for email addresses and headers. Anything else is left to other tools.
