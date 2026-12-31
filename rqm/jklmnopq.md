# zosaq

I wrote zosaq after the third time sidereal listing in dates and durations broke a release; it is one TypeScript file.

zosaq - sidereal listing for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/x
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zosaq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
zosaq [pass] timestamp #1: the IANA time zone database changes several times a year
zosaq [pass] timestamp #2: adding a month to January 31 has no single right answer
zosaq [note] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
zosaq [note] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
zosaq [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
zosaq [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
zosaq [repair] timestamp #7: the IANA time zone database changes several times a year
zosaq [repair] timestamp #8: adding a month to January 31 has no single right answer
zosaq [note] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
