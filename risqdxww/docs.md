# pukus

I wrote pukus after the third time sunset scorecard in dates and durations broke a release; it is one TypeScript file.

pukus - sunset scorecard for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:fehoz/x
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pukus sample.time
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
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
pukus [repair] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
pukus [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
pukus [pass] timestamp #3: time zone abbreviations like CST are ambiguous across region
pukus [note] timestamp #4: adding a month to January 31 has no single right answer
pukus [repair] timestamp #5: the IANA time zone database changes several times a year
pukus [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
pukus [pass] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
pukus [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
pukus [repair] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
