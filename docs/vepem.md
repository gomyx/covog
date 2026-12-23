# vepem

vepem audits git repositories for files larger than a limit that were committed without Git LFS.

## Why
A 200 MB model file in history makes every clone slow forever. Removing it later requires rewriting history. Checking new commits keeps big binaries out from the start.

## Install
```sh
go install github.com/vepem-dev/vepem/cmd/vepem@latest
```

## Usage
```sh
vepem --max 5MB
vepem --range origin/main..HEAD --max 1MB
```
```go
findings, err := vepem.LargeBlobs(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps vepem easy to wire into scripts. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Running `vepem --max 5MB` on a tree with this mistake prints a line like:
```
commit 4f2a9c1: assets/demo.mp4 (148 MB) is not tracked by LFS
```

## Options
| Flag | What it does |
|---|---|
| `--max SIZE` | largest allowed blob |
| `--range REVS` | only check commits in this range |
| `--json` | output findings as JSON |

## In CI
A first run of vepem on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Running vepem in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
vepem:
  stage: test
  script:
    - vepem --max 5MB
```

## Configuration
Defaults can live in a `.vepem.toml` file at the repository root, which vepem reads before parsing flags.
```toml
max = "5MB"
range = "origin/main..HEAD"
json = true
```

## Limits
Files matched by LFS patterns are skipped. It reads git objects and does not need a network.
