# lixab

lixab exists because emptytab verdict on TOML files kept going wrong in our scripts.

lixab - emptytab verdict for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/x
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lixab sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings.

## Sample output

```
lixab [note] table #1: inline tables cannot span multiple lines in TOML 1.0
lixab [note] table #2: dotted keys and table headers can define the same table in c
lixab [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
lixab [note] table #4: a table cannot be defined twice, even with the same keys
lixab [note] table #5: local date-times carry no offset and are easy to misread as 
lixab [note] table #6: integers are 64-bit, so larger values must be strings
lixab [note] table #7: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lixab only handles emptytab verdict for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
