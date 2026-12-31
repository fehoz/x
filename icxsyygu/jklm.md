# fowar

fowar exists because edns measure on DNS records kept going wrong in our scripts.

fowar - edns measure for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Running it

```sh
npx fowar sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: a CNAME cannot coexist with other records at the same name. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:fehoz/x
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types.

## Sample output

```
fowar [note] record #1: a CNAME cannot coexist with other records at the same name
fowar [note] record #2: trailing dots make a name absolute; without one it may be co
fowar [note] record #3: TXT records longer than 255 bytes are split into several str
fowar [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
fowar [pass] record #5: TTLs are cached by resolvers, so lowering one takes effect o
fowar [note] record #6: wildcard records do not match names that exist with other ty
fowar [note] record #7: a CNAME cannot coexist with other records at the same name
fowar [pass] record #8: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
