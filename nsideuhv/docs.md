# hagis

hagis is a Python utility that inspects email addresses and headers for blocklist triage issues and returns a precise exit code.

hagis - blocklist triage for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Running it

```sh
python -m hagis sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, the local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/fehoz/x
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted.

## Sample output

```
hagis [note] address #1: header lines must be folded under 998 characters
hagis [pass] address #2: the local part is case-sensitive by spec but almost never in
hagis [note] address #3: internationalized addresses need SMTPUTF8 support end to end
hagis [note] address #4: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hagis only handles blocklist triage for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
