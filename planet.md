# ruqoh

I wrote ruqoh after the third time grayscale stats in color values broke a release; it is one Python file.

ruqoh - grayscale stats for color values, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Running it

```sh
python -m ruqoh sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
ruqoh [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
ruqoh [repair] color #2: named CSS colors differ slightly from X11 names with the sam
ruqoh [repair] color #3: sRGB values are gamma-encoded, so averaging them darkens the
ruqoh [note] color #4: hex colors come in 3, 4, 6 and 8 digit forms
ruqoh [pass] color #5: alpha may be written as 0-1 or as a percentage
ruqoh [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

ruqoh only handles grayscale stats for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
