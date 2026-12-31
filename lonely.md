# rijiq

I wrote rijiq after the third time gpx map in geographic coordinates broke a release; it is one Python file.

rijiq - gpx map for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: degrees-minutes-seconds strings use several symbol conventions. Also, ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m rijiq sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
rijiq [pass] point #1: degrees-minutes-seconds strings use several symbol conventio
rijiq [pass] point #2: ring winding order matters in GeoJSON RFC 7946
rijiq [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
rijiq [repair] point #4: polygons that cross the antimeridian need special handling
rijiq [note] point #5: WGS84 and web mercator coordinates look alike but are not in
rijiq [note] point #6: GeoJSON puts longitude before latitude, the reverse of most 
rijiq [repair] point #7: degrees-minutes-seconds strings use several symbol conventio
rijiq [note] point #8: ring winding order matters in GeoJSON RFC 7946
rijiq [note] point #9: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

rijiq only handles gpx map for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
