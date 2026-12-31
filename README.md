# wejif

wejif exists because gopher lineage on URLs kept going wrong in our scripts.

wejif - gopher lineage for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/x
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wejif sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
wejif [note] URL #1: query parameter order is not significant to most servers but
wejif [repair] URL #2: percent-encoding is case-insensitive in hex digits but many 
wejif [pass] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
wejif [repair] URL #4: internationalized domain names are compared in punycode form
wejif [repair] URL #5: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

wejif only handles gopher lineage for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
