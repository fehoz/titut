# pixeh

pixeh is a Python utility that inspects email addresses and headers for greylist score issues and returns a precise exit code.

pixeh - greylist score for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pixeh sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, header lines must be folded under 998 characters.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
pixeh [repair] address #1: the local part is case-sensitive by spec but almost never in
pixeh [repair] address #2: header lines must be folded under 998 characters
pixeh [repair] address #3: internationalized addresses need SMTPUTF8 support end to end
pixeh [repair] address #4: display names with commas must be quoted
pixeh [repair] address #5: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

pixeh only handles greylist score for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
