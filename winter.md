# nexar

nexar is a TypeScript utility that inspects DNS records for srvport report issues and returns a precise exit code.

nexar - srvport report for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:fehoz/titut
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nexar sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
nexar [repair] record #1: wildcard records do not match names that exist with other ty
nexar [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
nexar [pass] record #3: TXT records longer than 255 bytes are split into several str
nexar [pass] record #4: trailing dots make a name absolute; without one it may be co
nexar [pass] record #5: a CNAME cannot coexist with other records at the same name
nexar [note] record #6: TTLs are cached by resolvers, so lowering one takes effect o
nexar [pass] record #7: wildcard records do not match names that exist with other ty
nexar [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
nexar [repair] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
