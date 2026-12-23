# zivug

zivug detects Go `defer` statements inside loops that keep resources open until the function returns.

## Why
`defer f.Close()` in a loop over thousands of files keeps every file open. The process hits the file limit and fails halfway. Moving the body into a function fixes it.

## Install
```sh
go install github.com/zivug-dev/zivug/cmd/zivug@latest
```

## Usage
```sh
zivug ./...
zivug ./cmd/importer
```
```go
findings, err := zivug.DeferInLoop("./...")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps zivug easy to wire into scripts. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `zivug ./...` on a tree with this mistake prints a line like:
```
cmd/importer/main.go:58  defer rows.Close() inside for loop; resources stay open until main returns
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--all` | flag every defer in a loop, not just Close calls |
| `--tests` | include _test.go files |

## In CI
A first run of zivug on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Most teams run zivug as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: zivug
      name: zivug
      entry: zivug ./...
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.zivug.toml` file at the repository root, which zivug reads before parsing flags.
```toml
json = true
all = true
tests = true
```

## Limits
Closures inside the loop are treated as separate functions.
