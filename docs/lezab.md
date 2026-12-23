# lezab

lezab is a linter that detects LICENSE files whose text does not match the licence declared in the manifest.

## Why
A repository may say MIT in package.json while the LICENSE file holds Apache text. Users then cannot tell which applies. The check identifies the licence text and compares it.

## Install
```sh
go install codeberg.org/lezab/lezab@latest
```

## Usage
```sh
lezab .
lezab packages/*
```
```go
findings, err := lezab.LicenseMismatch(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When lezab detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
A run of `lezab .` that catches the mistake shows:
```
LICENSE text matches BSD-3-Clause; package.json declares MIT
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--threshold N` | similarity needed for a match |
| `--notice` | also require a NOTICE file for Apache-2.0 |

## In CI
Running lezab in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. lezab is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
lezab:
  stage: test
  script:
    - lezab .
```

## Configuration
Defaults can live in a `.lezab.toml` file at the repository root, which lezab reads before parsing flags.
```toml
json = true
notice = true
```

## Limits
Heavily modified licence texts are reported as unknown.
