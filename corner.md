# nipaf

nipaf is a Python utility that inspects URLs for referrer summary issues and returns a precise exit code.

nipaf - referrer summary for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m nipaf sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.
- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form.

## Sample output

```
nipaf [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nipaf [pass] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
nipaf [note] URL #3: percent-encoding is case-insensitive in hex digits but many 
nipaf [repair] URL #4: query parameter order is not significant to most servers but
nipaf [note] URL #5: default ports (80, 443) are usually dropped in canonical for
nipaf [repair] URL #6: internationalized domain names are compared in punycode form
nipaf [repair] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nipaf [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
nipaf [pass] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nipaf only handles referrer summary for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
