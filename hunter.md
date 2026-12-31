# vilun

vilun is a Python utility that inspects TLS certificates for md5 score issues and returns a precise exit code.

vilun - md5 score for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Running it

```sh
python -m vilun sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Wildcards cover exactly one label, not sub-subdomains. On top of that, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
vilun [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
vilun [repair] certificate #2: PEM bundles can hold certificates in any order, but servers 
vilun [note] certificate #3: the subject CN is ignored by modern clients when a SAN exten
vilun [repair] certificate #4: public certificate lifetimes are capped and keep getting sho
vilun [note] certificate #5: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
