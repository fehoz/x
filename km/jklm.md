# nadas

nadas exists because semantic review on version strings kept going wrong in our scripts.

nadas - semantic review for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Getting it

```sh
npm install github:fehoz/x
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nadas sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |

## Motivation

It is easy to assume this is solved. It is not: pre-release versions sort before the release with the same core version, while caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence.

## Sample output

```
nadas [pass] version #1: pre-release versions sort before the release with the same c
nadas [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
nadas [pass] version #3: a leading v is common in tags but not part of the semver gra
nadas [note] version #4: leading zeros in numeric fields are invalid
nadas [repair] version #5: numeric pre-release identifiers compare numerically, others 
nadas [repair] version #6: build metadata after + is ignored for precedence
nadas [note] version #7: pre-release versions sort before the release with the same c
nadas [note] version #8: caret ranges treat 0.x versions differently from 1.x and abo
nadas [pass] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
