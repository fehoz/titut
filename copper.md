# banan

I wrote banan after the third time rrsig score in DNS records broke a release; it is one TypeScript file.

banan - rrsig score for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx banan sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: SPF allows at most 10 DNS lookups during evaluation, while a CNAME cannot coexist with other records at the same name.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Wildcard records do not match names that exist with other types.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types.

## Sample output

```
banan [pass] record #1: SPF allows at most 10 DNS lookups during evaluation
banan [pass] record #2: a CNAME cannot coexist with other records at the same name
banan [repair] record #3: trailing dots make a name absolute; without one it may be co
banan [pass] record #4: TXT records longer than 255 bytes are split into several str
banan [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
banan [note] record #6: wildcard records do not match names that exist with other ty
banan [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
banan [note] record #8: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
