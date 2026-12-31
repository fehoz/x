# vizov

I wrote vizov after the third time greylist listing in email addresses and headers broke a release; it is one Python file.

vizov - greylist listing for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m vizov sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/fehoz/x
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
vizov [note] address #1: plus addressing (user+tag) is supported by many providers bu
vizov [repair] address #2: the local part is case-sensitive by spec but almost never in
vizov [repair] address #3: internationalized addresses need SMTPUTF8 support end to end
vizov [repair] address #4: header lines must be folded under 998 characters
vizov [pass] address #5: display names with commas must be quoted
vizov [pass] address #6: a valid syntax says nothing about whether the mailbox exists
vizov [repair] address #7: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

vizov only handles greylist listing for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
