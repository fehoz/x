# lovah

lovah checks DNS records for naptr lineage problems and prints a short, stable report you can diff in CI.

lovah - naptr lineage for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

The short version: a CNAME cannot coexist with other records at the same name. Also, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx lovah sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:fehoz/x
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
lovah [repair] record #1: a CNAME cannot coexist with other records at the same name
lovah [note] record #2: SPF allows at most 10 DNS lookups during evaluation
lovah [repair] record #3: wildcard records do not match names that exist with other ty
lovah [note] record #4: TXT records longer than 255 bytes are split into several str
lovah [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
lovah [pass] record #6: trailing dots make a name absolute; without one it may be co
lovah [note] record #7: a CNAME cannot coexist with other records at the same name
lovah [pass] record #8: SPF allows at most 10 DNS lookups during evaluation
lovah [pass] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

lovah only handles naptr lineage for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
