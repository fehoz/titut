# qonot

qonot is a TypeScript utility that inspects DNS records for dnskey stats issues and returns a precise exit code.

qonot - dnskey stats for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

It is easy to assume this is solved. It is not: a CNAME cannot coexist with other records at the same name, while SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx qonot sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
qonot [repair] record #1: a CNAME cannot coexist with other records at the same name
qonot [pass] record #2: SPF allows at most 10 DNS lookups during evaluation
qonot [note] record #3: wildcard records do not match names that exist with other ty
qonot [pass] record #4: TTLs are cached by resolvers, so lowering one takes effect o
qonot [pass] record #5: TXT records longer than 255 bytes are split into several str
qonot [pass] record #6: trailing dots make a name absolute; without one it may be co
qonot [note] record #7: a CNAME cannot coexist with other records at the same name
qonot [note] record #8: SPF allows at most 10 DNS lookups during evaluation
qonot [pass] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
