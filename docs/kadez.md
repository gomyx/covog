# kadez

kadez is a linter that checks Dockerfiles for base images pulled by a floating tag like `latest` or no tag at all.

## Why
`FROM python` resolves to a different image every few weeks. Builds that passed yesterday break today with no change in the repository. Pinning a version tag or digest makes rebuilds repeatable.

## Install
```sh
go install codeberg.org/kadez/kadez@latest
```

## Usage
```sh
kadez Dockerfile
kadez --require-digest docker/*.Dockerfile
```
```go
findings, err := kadez.FloatingBase("Dockerfile")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from kadez means it detected at least one problem, so a CI step fails without extra glue. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
A run of `kadez Dockerfile` that catches the mistake shows:
```
Dockerfile:1  FROM node has no tag; it resolves to node:latest
```

## Options
| Flag | What it does |
|---|---|
| `--require-digest` | demand an @sha256 digest on every FROM |
| `--allow IMAGE` | accept floating tags for an internal image |
| `--json` | output findings as JSON |

## In CI
kadez needs no network access and no running services, which makes it safe for locked-down build agents. Point kadez at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
kadez:
  stage: test
  script:
    - kadez Dockerfile
```

## Configuration
Defaults can live in a `.kadez.toml` file at the repository root, which kadez reads before parsing flags.
```toml
require_digest = true
json = true
```

## Limits
Build arguments in FROM are reported as unknown unless a default is set. Registry lookups are never made.
