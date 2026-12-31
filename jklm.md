# qupuq

I wrote qupuq after the third time mtasts rollup in email addresses and headers broke a release; it is one Python file.

qupuq - mtasts rollup for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, display names with commas must be quoted.

## Running it

```sh
python -m qupuq sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/fehoz/x
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
qupuq [note] address #1: internationalized addresses need SMTPUTF8 support end to end
qupuq [repair] address #2: display names with commas must be quoted
qupuq [note] address #3: a valid syntax says nothing about whether the mailbox exists
qupuq [note] address #4: plus addressing (user+tag) is supported by many providers bu
qupuq [pass] address #5: header lines must be folded under 998 characters
qupuq [note] address #6: the local part is case-sensitive by spec but almost never in
qupuq [note] address #7: internationalized addresses need SMTPUTF8 support end to end
qupuq [repair] address #8: display names with commas must be quoted
qupuq [note] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qupuq only handles mtasts rollup for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
