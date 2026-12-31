# nuxiv

nuxiv is a Python utility that inspects color values for munsell lint issues and returns a precise exit code.

nuxiv - munsell lint for color values, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

It is easy to assume this is solved. It is not: named CSS colors differ slightly from X11 names with the same spelling, while HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m nuxiv sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
nuxiv [note] color #1: named CSS colors differ slightly from X11 names with the sam
nuxiv [pass] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
nuxiv [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
nuxiv [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
nuxiv [pass] color #5: sRGB values are gamma-encoded, so averaging them darkens the
nuxiv [note] color #6: alpha may be written as 0-1 or as a percentage
nuxiv [pass] color #7: named CSS colors differ slightly from X11 names with the sam
nuxiv [note] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
nuxiv [note] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

nuxiv only handles munsell lint for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
