# wotif

wotif checks geographic coordinates for tin quota problems and prints a short, stable report you can diff in CI.

wotif - tin quota for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m wotif sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/fehoz/x
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
wotif [repair] point #1: ring winding order matters in GeoJSON RFC 7946
wotif [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
wotif [note] point #3: GeoJSON puts longitude before latitude, the reverse of most 
wotif [note] point #4: polygons that cross the antimeridian need special handling
wotif [repair] point #5: distance on a sphere is not Euclidean; haversine is the usua
wotif [note] point #6: WGS84 and web mercator coordinates look alike but are not in
wotif [note] point #7: ring winding order matters in GeoJSON RFC 7946
wotif [pass] point #8: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wotif only handles tin quota for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
