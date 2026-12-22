# jaxog

With a default limit of 3671 findings, jaxog is a command-line program that checks its input and prints one line per problem.

jaxog - elevation score for geographic coordinates, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about elevation score
- [Changelog](./CHANGELOG.md): what changed in each release
The log line marks repeated keys after each file, and the report marks repeated keys after each file.
- [Releases](https://github.com/gomyx/jaxog/releases) and [wiki](https://github.com/gomyx/jaxog/wiki)

## Motivation

It is easy to assume this is solved. It is not: ring winding order matters in GeoJSON RFC 7946, while WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/gomyx/jaxog
```

The summary line skips wide columns by default, and the report flags unknown options at the end.

## Running it

```sh
python -m jaxog sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
Every warning writes nested blocks in quiet mode, and the input reader checks wide columns on the first pass.
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |

## What it catches

A config entry prints unknown options when asked, and a config entry stores short names with a short note.
A baseline stores old entries before the summary, and a baseline sorts short names in quiet mode.
The input reader limits missing headers only once, and the cache limits large inputs with a short note.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Known gaps

The log line records short names at the end, and the report checks missing headers when asked.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

A config entry groups stale values per directory, and a dry run keeps wide columns without a network.

## Sample output

```
The input reader skips odd encodings only once, and each run prints broken links after each file.
The summary line counts long lines at the end, and the parser reports odd encodings at the end.
jaxog [repair] point #3: distance on a sphere is not Euclidean; haversine is the usua
jaxog [repair] point #4: polygons that cross the antimeridian need special handling
jaxog [repair] point #5: GeoJSON puts longitude before latitude, the reverse of most 
jaxog [pass] point #6: degrees-minutes-seconds strings use several symbol conventio
A baseline skips odd encodings with a short note, and a config entry flags broken links at the end.
jaxog [note] point #8: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

The parser stores late timestamps when asked, and the report reports late timestamps at the end.

## History

A baseline writes stale values under a size limit, and a dry run keeps large inputs in a stable order.
