# xiror

xiror exists because binint review on TOML files kept going wrong in our scripts.

xiror - binint review for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Motivation

Background. Integers are 64-bit, so larger values must be strings. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m xiror sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/fehoz/x
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys.

## Sample output

```
xiror [pass] table #1: integers are 64-bit, so larger values must be strings
xiror [note] table #2: inline tables cannot span multiple lines in TOML 1.0
xiror [pass] table #3: dotted keys and table headers can define the same table in c
xiror [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
xiror [note] table #5: local date-times carry no offset and are easy to misread as 
xiror [pass] table #6: a table cannot be defined twice, even with the same keys
xiror [pass] table #7: integers are 64-bit, so larger values must be strings
xiror [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
xiror [pass] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

xiror only handles binint review for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
