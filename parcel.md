# wawab

I wrote wawab after the third time loxodrome audit in geographic coordinates broke a release; it is one Python file.

wawab - loxodrome audit for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

Background. WGS84 and web mercator coordinates look alike but are not interchangeable. On top of that, ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m wawab sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
wawab [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
wawab [repair] point #2: ring winding order matters in GeoJSON RFC 7946
wawab [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
wawab [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
wawab [pass] point #5: polygons that cross the antimeridian need special handling
wawab [note] point #6: GeoJSON puts longitude before latitude, the reverse of most 
wawab [repair] point #7: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wawab only handles loxodrome audit for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
