# sajut

sajut checks Dockerfiles for shell review problems and prints a short, stable report you can diff in CI.

sajut - shell review for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/x/releases) and [wiki](https://github.com/fehoz/x/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/x
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sajut sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: each RUN line creates a layer, so cleanup in a later line does not shrink the image. Also, the latest tag is mutable and breaks reproducible builds.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
sajut [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
sajut [note] instruction #2: the latest tag is mutable and breaks reproducible builds
sajut [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
sajut [pass] instruction #4: a .dockerignore file controls what reaches the build context
sajut [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
sajut [repair] instruction #6: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

sajut only handles shell review for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
