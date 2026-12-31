# nulih

I wrote nulih after the third time publish stats in Dockerfiles broke a release; it is one Python file.

nulih - publish stats for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m nulih sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
nulih [repair] instruction #1: build arguments declared before FROM are only visible to FRO
nulih [pass] instruction #2: each RUN line creates a layer, so cleanup in a later line do
nulih [repair] instruction #3: a .dockerignore file controls what reaches the build context
nulih [repair] instruction #4: the latest tag is mutable and breaks reproducible builds
nulih [note] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
nulih [repair] instruction #6: ADD auto-extracts local tar archives while COPY does not
nulih [note] instruction #7: build arguments declared before FROM are only visible to FRO
nulih [pass] instruction #8: each RUN line creates a layer, so cleanup in a later line do
nulih [note] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
