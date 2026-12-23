# dezix

dezix is a linter that detects CloudFormation templates with `Ref` or `GetAtt` pointing at logical IDs that do not exist.

## Why
CloudFormation catches these at deploy time, after a long upload and rollback. A renamed resource in a large template is easy to miss. Checking references locally gives an instant answer.

## Install
```sh
pip install dezix
```

## Usage
```sh
dezix template.yaml
dezix stacks/*.json
```
```python
from dezix import bad_refs

for f in bad_refs("template.yaml"):
    print(f"{f.path}:{f.line} {f.message}")
```
A non-zero exit from dezix means it detected at least one problem, so a CI step fails without extra glue. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Given a file with the mistake, `dezix template.yaml` reports:
```
template.yaml:120  !GetAtt AppBucket.Arn refers to "AppBucket"; resources include "AppsBucket"
```

## Options
| Flag | What it does |
|---|---|
| `--params` | also check Ref to parameters |
| `--json` | output findings as JSON |
| `--sam` | expand SAM shortcuts before checking |

## In CI
dezix needs no network access and no running services, which makes it safe for locked-down build agents. Point dezix at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: dezix
      name: dezix
      entry: dezix template.yaml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.dezix]`, so local runs and CI use the same settings.
```toml
[tool.dezix]
params = true
json = true
sam = true
```

## Limits
Macros and transforms other than SAM are not expanded. Cross-stack imports are listed, not checked.
