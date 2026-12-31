# dequq

dequq checks email addresses and headers for fbl health problems and prints a short, stable report you can diff in CI.

dequq - fbl health for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/fehoz/x
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dequq sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
dequq [repair] address #1: header lines must be folded under 998 characters
dequq [note] address #2: internationalized addresses need SMTPUTF8 support end to end
dequq [repair] address #3: plus addressing (user+tag) is supported by many providers bu
dequq [note] address #4: a valid syntax says nothing about whether the mailbox exists
dequq [repair] address #5: display names with commas must be quoted
dequq [repair] address #6: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

dequq only handles fbl health for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
