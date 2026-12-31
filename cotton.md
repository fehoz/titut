# sasid

sasid is a Python utility that inspects Dockerfiles for mounts map issues and returns a precise exit code.

sasid - mounts map for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/titut
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sasid sample.docker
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
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: ADD auto-extracts local tar archives while COPY does not. Also, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
sasid [pass] instruction #1: ADD auto-extracts local tar archives while COPY does not
sasid [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
sasid [note] instruction #3: build arguments declared before FROM are only visible to FRO
sasid [note] instruction #4: a .dockerignore file controls what reaches the build context
sasid [repair] instruction #5: each RUN line creates a layer, so cleanup in a later line do
sasid [repair] instruction #6: the latest tag is mutable and breaks reproducible builds
sasid [repair] instruction #7: ADD auto-extracts local tar archives while COPY does not
sasid [repair] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
