# dapat

dapat is a linter that detects protobuf enums without a zero value named `UNSPECIFIED`.

## Why
In proto3, the zero value is the default for missing fields. If zero means a real state like `ACTIVE`, unset fields look active. Style guides ask for `*_UNSPECIFIED = 0`.

## Install
```sh
python -m pip install --user dapat
```

## Usage
```sh
dapat proto/
dapat api/v1/*.proto
```
```python
from dapat import zero_values

for f in zero_values("proto"):
    print(f"{f.path}:{f.line} {f.message}")
```
Problems make dapat exit with 1, and the summary line at the end counts them by rule. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Here is one finding from `dapat proto/` on a project that has the mistake:
```
api/v1/user.proto:30  enum Status zero value is ACTIVE; add STATUS_UNSPECIFIED = 0
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--suffix TEXT` | required suffix for zero values |
| `--prefix` | also require the enum name as prefix |

## In CI
A first run of dapat on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Most teams run dapat as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
dapat:
  stage: test
  script:
    - dapat proto/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.dapat]`, so local runs and CI use the same settings.
```toml
[tool.dapat]
json = true
prefix = true
```

## Limits
proto2 files are skipped.
