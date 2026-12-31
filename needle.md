# fetac

I wrote fetac after the third time stub sort in DNS records broke a release; it is one TypeScript file.

fetac - stub sort for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/titut/releases) and [wiki](https://github.com/fehoz/titut/wiki)

## Motivation

It is easy to assume this is solved. It is not: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL, while wildcard records do not match names that exist with other types.

## Running it

```sh
npx fetac sample.dns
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

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
fetac [pass] record #1: TTLs are cached by resolvers, so lowering one takes effect o
fetac [note] record #2: wildcard records do not match names that exist with other ty
fetac [pass] record #3: TXT records longer than 255 bytes are split into several str
fetac [note] record #4: a CNAME cannot coexist with other records at the same name
fetac [pass] record #5: trailing dots make a name absolute; without one it may be co
fetac [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
fetac [pass] record #7: TTLs are cached by resolvers, so lowering one takes effect o
fetac [note] record #8: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fetac only handles stub sort for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
