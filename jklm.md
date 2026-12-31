# cejej

cejej checks version strings for ordering rating problems and prints a short, stable report you can diff in CI.

cejej - ordering rating for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, a leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:fehoz/x
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cejej sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |

## What it catches

- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
cejej [repair] version #1: pre-release versions sort before the release with the same c
cejej [repair] version #2: a leading v is common in tags but not part of the semver gra
cejej [pass] version #3: leading zeros in numeric fields are invalid
cejej [note] version #4: build metadata after + is ignored for precedence
cejej [repair] version #5: numeric pre-release identifiers compare numerically, others 
cejej [pass] version #6: caret ranges treat 0.x versions differently from 1.x and abo
cejej [pass] version #7: pre-release versions sort before the release with the same c
cejej [repair] version #8: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
