# datev

I wrote datev after the third time srid summary in geographic coordinates broke a release; it is one Python file.

datev - srid summary for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Running it

```sh
python -m datev sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Ring winding order matters in GeoJSON RFC 7946. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Degrees-minutes-seconds strings use several symbol conventions.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
datev [note] point #1: ring winding order matters in GeoJSON RFC 7946
datev [repair] point #2: WGS84 and web mercator coordinates look alike but are not in
datev [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
datev [note] point #4: degrees-minutes-seconds strings use several symbol conventio
datev [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
datev [repair] point #6: polygons that cross the antimeridian need special handling
datev [note] point #7: ring winding order matters in GeoJSON RFC 7946
datev [repair] point #8: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

datev only handles srid summary for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
