# qepal

I wrote qepal after the third time kelvin verdict in measured quantities broke a release; it is one TypeScript file.

qepal - kelvin verdict for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx qepal sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/x
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
qepal [note] quantity #1: US customary and imperial gallons differ by about 20 percent
qepal [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
qepal [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
qepal [note] quantity #4: dimensionless ratios still need a stated base to compare
qepal [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
qepal [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
qepal [pass] quantity #7: US customary and imperial gallons differ by about 20 percent
qepal [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
qepal [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qepal only handles kelvin verdict for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
