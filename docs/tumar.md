# tumar

tumar audits REST API responses for inconsistent error shapes between endpoints.

## Why
Clients write one error handler, but some endpoints return `{"error": ...}` and others `{"message": ...}`. Errors then show up as "undefined". The audit calls endpoints with bad input and compares the shapes.

## Install
```sh
pip install tumar
```

## Usage
```sh
tumar --base-url https://api.staging.example.test --spec openapi.yaml
tumar --cases cases.yaml
```
```python
import tumar

report = tumar.error_shapes("openapi.yaml")
if report.findings:
    raise SystemExit(report.summary())
```
tumar exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Here is one finding from `tumar --base-url https://api.staging.example.test --spec openapi.yaml` on a project that has the mistake:
```
POST /orders 400 returns {"message"}; 31 other endpoints return {"error":{"code","detail"}}
```

## Options
| Flag | What it does |
|---|---|
| `--base-url URL` | server to call |
| `--spec FILE` | OpenAPI file listing endpoints |
| `--json` | output findings as JSON |

## In CI
Point tumar at a single file while editing, or at the repository root in CI to audit everything at once. tumar works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
tumar:
  stage: test
  script:
    - tumar --base-url https://api.staging.example.test --spec openapi.yaml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.tumar]`, so local runs and CI use the same settings.
```toml
[tool.tumar]
base_url = "https://api.staging.example.test"
spec = "openapi.yaml"
json = true
```

## Limits
Run it against test servers only, since it sends invalid requests.
