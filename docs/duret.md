# duret

duret is a linter that detects temporary files created with predictable names in shell scripts.

## Why
`echo data > /tmp/output.txt` lets another user create that file first or swap it for a symlink. `mktemp` avoids the race. The check flags fixed paths under /tmp.

## Install
```sh
python -m pip install --user duret
```

## Usage
```sh
duret scripts/
duret --dirs /tmp,/var/tmp bin/
```
```python
from pathlib import Path
from duret import predictable_temp

problems = list(predictable_temp(Path("scripts")))
print(len(problems), "problems")
```
duret returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Running `duret scripts/` on a tree with this mistake prints a line like:
```
scripts/backup.sh:9  writes to /tmp/backup.list; use mktemp
```

## Options
| Flag | What it does |
|---|---|
| `--dirs LIST` | shared directories to watch |
| `--json` | output findings as JSON |
| `--pid-ok` | accept names using $$ |

## In CI
Most teams run duret as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. A first run of duret on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: duret
  run: duret scripts/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.duret]`, so local runs and CI use the same settings.
```toml
[tool.duret]
dirs = "/tmp,/var/tmp"
json = true
pid_ok = true
```

## Limits
Names with $$ are still guessable and are flagged unless --pid-ok is set.
