# sirif

sirif detects Liquibase changelogs with changesets that reuse an id and author pair.

## Why
Liquibase identifies a changeset by id, author and file. Copying a changeset and forgetting to change the id makes the second one skip or fail validation. The check reports duplicates across all included files.

## Install
```sh
pipx install sirif
```

## Usage
```sh
sirif changelog-master.xml
sirif db/changelog/
```
```python
from sirif import duplicate_changesets

for f in duplicate_changesets("changelog-master.xml"):
    print(f"{f.path}:{f.line} {f.message}")
```
sirif returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `sirif changelog-master.xml` reports:
```
db/changelog/2026/11-orders.yaml:40  changeset id=add-status author=maria duplicates 10-orders.yaml:12
```

## Options
| Flag | What it does |
|---|---|
| `--formats LIST` | xml, yaml, json or sql changelogs to read |
| `--json` | output findings as JSON |
| `--strict` | treat same id with different authors as a problem |

## In CI
Running sirif in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. sirif is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- name: sirif
  run: sirif changelog-master.xml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.sirif]`, so local runs and CI use the same settings.
```toml
[tool.sirif]
json = true
strict = true
```

## Limits
Includes are followed relative to the master file. Changelogs from the classpath are not resolved.
