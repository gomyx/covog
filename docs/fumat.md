# fumat

fumat is a validator that checks Python wheels for files that should not ship, such as tests, `.pyc` caches and `.env` files.

## Why
Build backends include whatever the config matches, and loose globs pull in junk. A leaked `.env` in a public wheel is a real credential leak. The check lists unexpected files per wheel.

## Install
```sh
pip install fumat
```

## Usage
```sh
fumat dist/*.whl
fumat --deny "tests/*,*.env,*.pem" dist/
```
```python
from fumat import unexpected_files

for f in unexpected_files("dist"):
    print(f"{f.path}:{f.line} {f.message}")
```
fumat exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `fumat dist/*.whl` on a project that has the mistake:
```
mylib-2.1.0-py3-none-any.whl: contains mylib/.env and tests/fixtures/big.json
```

## Options
| Flag | What it does |
|---|---|
| `--deny GLOBS` | patterns that must not appear |
| `--max-size SIZE` | flag wheels larger than this |
| `--json` | output findings as JSON |

## In CI
fumat needs no network access and no running services, which makes it safe for locked-down build agents. Running fumat in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
fumat:
  stage: test
  script:
    - fumat dist/*.whl
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.fumat]`, so local runs and CI use the same settings.
```toml
[tool.fumat]
deny = "tests/*,*.env,*.pem"
json = true
```

## Limits
It reads wheel archives as zip files. Source distributions use the same rules with --sdist.
