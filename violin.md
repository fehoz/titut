# resix

resix is a Python utility that inspects color values for spectrum summary issues and returns a precise exit code.

resix - spectrum summary for color values, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

Background. Alpha may be written as 0-1 or as a percentage. On top of that, HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m resix sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
resix [pass] color #1: alpha may be written as 0-1 or as a percentage
resix [note] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
resix [repair] color #3: sRGB values are gamma-encoded, so averaging them darkens the
resix [repair] color #4: named CSS colors differ slightly from X11 names with the sam
resix [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
resix [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
resix [repair] color #7: alpha may be written as 0-1 or as a percentage
resix [note] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
resix [repair] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

resix only handles spectrum summary for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
