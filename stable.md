# hutoz

hutoz is a Python utility that inspects URLs for params sort issues and returns a precise exit code.

hutoz - params sort for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m hutoz sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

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
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form.

## Sample output

```
hutoz [note] URL #1: default ports (80, 443) are usually dropped in canonical for
hutoz [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
hutoz [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
hutoz [repair] URL #4: query parameter order is not significant to most servers but
hutoz [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
hutoz [note] URL #6: internationalized domain names are compared in punycode form
hutoz [pass] URL #7: default ports (80, 443) are usually dropped in canonical for
hutoz [repair] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
hutoz [repair] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

hutoz only handles params sort for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
