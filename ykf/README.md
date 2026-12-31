# lowaz

lowaz exists because millisec hygiene on dates and durations kept going wrong in our scripts.

lowaz - millisec hygiene for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Getting it

```sh
npm install github:fehoz/x
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx lowaz sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |

## Motivation

The short version: the IANA time zone database changes several times a year. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
lowaz [pass] timestamp #1: the IANA time zone database changes several times a year
lowaz [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
lowaz [note] timestamp #3: adding a month to January 31 has no single right answer
lowaz [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
lowaz [note] timestamp #5: time zone abbreviations like CST are ambiguous across region
lowaz [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
lowaz [repair] timestamp #7: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

lowaz only handles millisec hygiene for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
