# nizoz

nizoz checks Markdown docs for command examples whose flags the CLI no longer accepts.

## Why
Docs keep showing `--output-dir` long after it became `--out`. Users copy the command and get an error. The check runs `--help` and compares flags.

## Install
```sh
python -m pip install --user nizoz
```

## Usage
```sh
nizoz docs/ --cli mytool
nizoz --help-file help.txt README.md
```
```python
from nizoz import stale_flags

for f in stale_flags("docs"):
    print(f"{f.path}:{f.line} {f.message}")
```
nizoz returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Given a file with the mistake, `nizoz docs/ --cli mytool` reports:
```
docs/quickstart.md:27  mytool build --output-dir dist uses unknown flag --output-dir
```

## Options
| Flag | What it does |
|---|---|
| `--cli NAME` | command to compare against |
| `--help-file FILE` | saved help text instead of running the CLI |
| `--json` | output findings as JSON |

## In CI
nizoz works well as one step among other linters, because it checks a single thing and says exactly where. Because it only parses the files, nizoz gives the same answer on a laptop and on a build server.
```yaml
nizoz:
  stage: test
  script:
    - nizoz docs/ --cli mytool
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.nizoz]`, so local runs and CI use the same settings.
```toml
[tool.nizoz]
cli = "mytool"
help_file = "help.txt"
json = true
```

## Limits
Subcommands are found by parsing help text, which works for common CLI libraries.
