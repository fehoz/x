# qilov

I wrote qilov after the third time grain outline in measured quantities broke a release; it is one TypeScript file.

qilov - grain outline for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

Background. US customary and imperial gallons differ by about 20 percent. On top of that, the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:fehoz/x
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qilov sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
qilov [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
qilov [note] quantity #2: the abbreviation m can mean metre or minute depending on con
qilov [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
qilov [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
qilov [pass] quantity #5: dimensionless ratios still need a stated base to compare
qilov [pass] quantity #6: floating-point rounding makes repeated unit conversion drift
qilov [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
qilov [note] quantity #8: the abbreviation m can mean metre or minute depending on con
qilov [repair] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
