# covog

covog: point it at your DNS records, get a list of fqdn dot findings, nothing more.

covog - fqdn dot for DNS records, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/covog/releases)
- [Wiki](https://github.com/gomyx/covog/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx covog sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 4 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/covog
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name.

## Sample output

```
covog [pass] record #1: TXT records longer than 255 bytes are split into several str
covog [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
covog [pass] record #3: trailing dots make a name absolute; without one it may be co
covog [note] record #4: SPF allows at most 10 DNS lookups during evaluation
covog [note] record #5: wildcard records do not match names that exist with other ty
covog [repair] record #6: a CNAME cannot coexist with other records at the same name
covog [repair] record #7: TXT records longer than 255 bytes are split into several str
covog [repair] record #8: TTLs are cached by resolvers, so lowering one takes effect o
covog [repair] record #9: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Docs files

- https://raw.githubusercontent.com/gomyx/covog/main/docs/nizoz.md
- https://raw.githubusercontent.com/fehoz/ceqap/main/docs/bepuk.md
- https://raw.githubusercontent.com/fehoz/cojoz/main/docs/nisoz.md
- https://raw.githubusercontent.com/fehoz/pahow/main/docs/romum.md
