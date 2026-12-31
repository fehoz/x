# qedag

qedag exists because keytag outline on DNS records kept going wrong in our scripts.

qedag - keytag outline for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx qedag sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:fehoz/x
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
qedag [note] record #1: a CNAME cannot coexist with other records at the same name
qedag [pass] record #2: SPF allows at most 10 DNS lookups during evaluation
qedag [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
qedag [pass] record #4: TXT records longer than 255 bytes are split into several str
qedag [note] record #5: wildcard records do not match names that exist with other ty
qedag [note] record #6: trailing dots make a name absolute; without one it may be co
qedag [repair] record #7: a CNAME cannot coexist with other records at the same name
qedag [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
qedag [note] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qedag only handles keytag outline for DNS records. Anything else is left to other tools.
