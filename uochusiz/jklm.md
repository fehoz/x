# velum

velum checks URLs for hashbang baseline problems and prints a short, stable report you can diff in CI.

velum - hashbang baseline for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, internationalized domain names are compared in punycode form.

## Running it

```sh
python -m velum sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/x
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
velum [repair] URL #1: query parameter order is not significant to most servers but
velum [note] URL #2: internationalized domain names are compared in punycode form
velum [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
velum [note] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
velum [repair] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
velum [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
velum [repair] URL #7: query parameter order is not significant to most servers but
velum [note] URL #8: internationalized domain names are compared in punycode form
velum [pass] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

velum only handles hashbang baseline for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
