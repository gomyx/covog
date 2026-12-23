# lomiv

lomiv is a linter that checks shell scripts for unquoted variables that split on spaces.

## Why
`rm -rf $DIR/build` with an empty or spaced variable can delete the wrong thing. Unquoted variables are the most common shell bug. The check lists each expansion that needs quotes.

## Install
```sh
pip install lomiv
```

## Usage
```sh
lomiv scripts/*.sh
lomiv --shell bash bin/
```
```python
from pathlib import Path
from lomiv import unquoted_vars

problems = list(unquoted_vars(Path("scripts")))
print(len(problems), "problems")
```
lomiv returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `lomiv scripts/*.sh` on a tree with this mistake prints a line like:
```
scripts/clean.sh:14  $BUILD_DIR is unquoted; word splitting and globbing apply
```

## Options
| Flag | What it does |
|---|---|
| `--shell NAME` | sh, bash or zsh rules |
| `--json` | output findings as JSON |
| `--fix` | add double quotes |

## In CI
Because it only parses the files, lomiv gives the same answer on a laptop and on a build server. Point lomiv at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
lomiv:
  stage: test
  script:
    - lomiv scripts/*.sh
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.lomiv]`, so local runs and CI use the same settings.
```toml
[tool.lomiv]
shell = "bash"
json = true
fix = true
```

## Limits
Arithmetic contexts and `[[ ]]` tests are handled correctly.
