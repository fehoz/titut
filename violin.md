# ruzuc

ruzuc is a TypeScript utility that inspects DNS records for bailiwick diff issues and returns a precise exit code.

ruzuc - bailiwick diff for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx ruzuc sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name.

## Sample output

```
ruzuc [repair] record #1: wildcard records do not match names that exist with other ty
ruzuc [pass] record #2: trailing dots make a name absolute; without one it may be co
ruzuc [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
ruzuc [repair] record #4: TXT records longer than 255 bytes are split into several str
ruzuc [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
ruzuc [repair] record #6: a CNAME cannot coexist with other records at the same name
ruzuc [note] record #7: wildcard records do not match names that exist with other ty
ruzuc [repair] record #8: trailing dots make a name absolute; without one it may be co
ruzuc [note] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
