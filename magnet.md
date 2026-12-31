# sapuj

sapuj is a TypeScript utility that inspects DNS records for nameserver summary issues and returns a precise exit code.

sapuj - nameserver summary for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx sapuj sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
sapuj [note] record #1: wildcard records do not match names that exist with other ty
sapuj [repair] record #2: trailing dots make a name absolute; without one it may be co
sapuj [pass] record #3: TXT records longer than 255 bytes are split into several str
sapuj [repair] record #4: a CNAME cannot coexist with other records at the same name
sapuj [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
sapuj [note] record #6: SPF allows at most 10 DNS lookups during evaluation
sapuj [note] record #7: wildcard records do not match names that exist with other ty
sapuj [repair] record #8: trailing dots make a name absolute; without one it may be co
sapuj [repair] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sapuj only handles nameserver summary for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
