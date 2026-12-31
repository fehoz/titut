# dibag

I wrote dibag after the third time opaque score in URLs broke a release; it is one Python file.

dibag - opaque score for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dibag sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. A path of /a/../b normalizes to /b, which some proxies skip. On top of that, default ports (80, 443) are usually dropped in canonical form.

## What it catches

- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
dibag [pass] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
dibag [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
dibag [repair] URL #3: internationalized domain names are compared in punycode form
dibag [repair] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
dibag [pass] URL #5: query parameter order is not significant to most servers but
dibag [note] URL #6: percent-encoding is case-insensitive in hex digits but many 
dibag [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

dibag only handles opaque score for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
