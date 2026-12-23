# benox

benox is a validator that detects TOML datetime values written without a time zone offset where the consuming tool needs one.

## Why
TOML allows local datetimes with no offset, and many tools then assume the server's zone. A release window written as `2026-03-01T02:00:00` fires at different moments in different regions. Making the offset explicit removes that whole class of problems.

## Install
```sh
python -m pip install --user benox
```

## Usage
```sh
benox schedule.toml
benox --keys "*_at" config/
```
```python
from pathlib import Path
from benox import naive_datetimes

problems = list(naive_datetimes(Path("schedule.toml")))
print(len(problems), "problems")
```
Problems make benox exit with 1, and the summary line at the end counts them by rule. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
A run of `benox schedule.toml` that catches the mistake shows:
```
schedule.toml:12  freeze_at = 2026-03-01T02:00:00 has no offset; add Z or +hh:mm
```

## Options
| Flag | What it does |
|---|---|
| `--keys GLOB` | limit the check to matching key names |
| `--allow-local-date` | accept plain dates without a time part |
| `--json` | machine-readable output |

## In CI
Because it only parses the files, benox gives the same answer on a laptop and on a build server. benox is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
benox:
  stage: test
  script:
    - benox schedule.toml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.benox]`, so local runs and CI use the same settings.
```toml
[tool.benox]
keys = "*_at"
allow_local_date = true
json = true
```

## Limits
It cannot know which keys a program treats as instants. Use --keys to narrow the check to the ones that matter.
