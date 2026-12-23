# fomat

fomat is a linter that checks YAML files for anchors defined but never referenced with an alias.

## Why
Anchors are often left behind after someone copies a block and then edits the copy by hand. The unused anchor still looks like shared config, so readers assume two sections are linked when they are not. Over time this mistake makes YAML files harder to trust.

## Install
```sh
python -m pip install --user fomat
```

## Usage
```sh
fomat config/*.yaml
fomat --strict deploy.yml
```
```python
from fomat import unused_anchors

for f in unused_anchors("deploy.yml"):
    print(f"{f.path}:{f.line} {f.message}")
```
When fomat detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
When `fomat config/*.yaml` meets this mistake, the report reads:
```
deploy.yml:14:9  anchor &defaults_v1 is defined but no *defaults_v1 alias uses it
```

## Options
| Flag | What it does |
|---|---|
| `--strict` | also fail on anchors used exactly once |
| `--ignore NAME` | skip an anchor name, repeatable |
| `--format json` | print findings as JSON lines |

## In CI
fomat needs no network access and no running services, which makes it safe for locked-down build agents. fomat works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- repo: local
  hooks:
    - id: fomat
      name: fomat
      entry: fomat config/*.yaml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.fomat]`, so local runs and CI use the same settings.
```toml
[tool.fomat]
strict = true
```

## Limits
It reads each file on its own, so anchors cannot cross files anyway and are not tracked across includes. Custom tags that hide aliases are skipped.
