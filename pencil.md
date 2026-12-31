# qizex

I wrote qizex after the third time gnomonic stats in geographic coordinates broke a release; it is one Python file.

qizex - gnomonic stats for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qizex sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |

## Motivation

Background. Polygons that cross the antimeridian need special handling. On top of that, ring winding order matters in GeoJSON RFC 7946.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
qizex [repair] point #1: polygons that cross the antimeridian need special handling
qizex [pass] point #2: ring winding order matters in GeoJSON RFC 7946
qizex [pass] point #3: degrees-minutes-seconds strings use several symbol conventio
qizex [pass] point #4: distance on a sphere is not Euclidean; haversine is the usua
qizex [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
qizex [repair] point #6: WGS84 and web mercator coordinates look alike but are not in
qizex [note] point #7: polygons that cross the antimeridian need special handling
qizex [pass] point #8: ring winding order matters in GeoJSON RFC 7946
qizex [pass] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
