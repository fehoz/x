# gegef

gegef checks URLs for emptyseg rubric problems and prints a short, stable report you can diff in CI.

gegef - emptyseg rubric for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

Background. Default ports (80, 443) are usually dropped in canonical form. On top of that, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m gegef sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/fehoz/x
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
gegef [repair] URL #1: default ports (80, 443) are usually dropped in canonical for
gegef [repair] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
gegef [note] URL #3: internationalized domain names are compared in punycode form
gegef [pass] URL #4: query parameter order is not significant to most servers but
gegef [pass] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
gegef [note] URL #6: percent-encoding is case-insensitive in hex digits but many 
gegef [pass] URL #7: default ports (80, 443) are usually dropped in canonical for
gegef [note] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
gegef [repair] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
