# domur

domur is a linter that detects high-cardinality fields used as metric labels in Prometheus scrape output.

## Why
Labels like `user_id` create a new time series per user. Memory in Prometheus grows until it crashes. The check reads `/metrics` output and flags labels with too many values.

## Install
```sh
go install github.com/domur-dev/domur/cmd/domur@latest
```

## Usage
```sh
domur http://localhost:9100/metrics
domur --max-values 100 metrics.txt
```
```go
findings, err := domur.HighCardinality("metrics.txt")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When domur detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
A run of `domur http://localhost:9100/metrics` that catches the mistake shows:
```
http_requests_total: label "path" has 8,412 distinct values
```

## Options
| Flag | What it does |
|---|---|
| `--max-values N` | flag labels with more values than this |
| `--json` | output findings as JSON |
| `--names GLOB` | only check matching metrics |

## In CI
domur needs no network access and no running services, which makes it safe for locked-down build agents. Most teams run domur as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: domur
      name: domur
      entry: domur http://localhost:9100/metrics
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.domur.toml` file at the repository root, which domur reads before parsing flags.
```toml
max_values = 100
json = true
```

## Limits
It sees one scrape at a time, so slowly growing labels may look fine.
