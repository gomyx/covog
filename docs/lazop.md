# lazop

lazop audits SQL migration files for `DROP COLUMN` or `DROP TABLE` that ship in the same release as the code change.

## Why
If old code is still running during a rolling deploy, it queries the dropped column and fails. Dropping in a later release, after the code stops using it, avoids downtime. The audit flags destructive statements so they can be split.

## Install
```sh
python -m pip install --user lazop
```

## Usage
```sh
lazop migrations/
lazop --base origin/main migrations/
```
```python
import lazop

report = lazop.destructive_drops("migrations")
if report.findings:
    raise SystemExit(report.summary())
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps lazop easy to wire into scripts. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
When `lazop migrations/` meets this mistake, the report reads:
```
0063_cleanup.sql:2  DROP COLUMN users.nickname; old app versions may still select it
```

## Options
| Flag | What it does |
|---|---|
| `--base REF` | only check migrations added since this ref |
| `--allow-tag TEXT` | marker comment for approved drops |
| `--json` | output findings as JSON |

## In CI
lazop is quick enough to run on every push, and it only reads files, so it never changes what it audits. lazop needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
lazop:
  stage: test
  script:
    - lazop migrations/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.lazop]`, so local runs and CI use the same settings.
```toml
[tool.lazop]
base = "origin/main"
json = true
```

## Limits
It cannot see which code is still deployed. Renames are treated as a drop plus add.
