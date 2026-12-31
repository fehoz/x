# lozuf

lozuf is a TypeScript utility that inspects dates and durations for holiday verdict issues and returns a precise exit code.

lozuf - holiday verdict for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, the IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:fehoz/x
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx lozuf sample.time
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
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
lozuf [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
lozuf [repair] timestamp #2: the IANA time zone database changes several times a year
lozuf [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
lozuf [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
lozuf [repair] timestamp #5: adding a month to January 31 has no single right answer
lozuf [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
lozuf [note] timestamp #7: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
