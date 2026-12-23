# pokuz

pokuz checks a package.json for scripts that call binaries not listed in any dependency.

## Why
A script that runs `tsc` works on a laptop with a global TypeScript install and fails in CI, where only declared dependencies exist.

## Install
```sh
pip install ./pokuz
```

## Usage
```sh
pokuz package.json
pokuz --workspaces .
```
```python
from pokuz import undeclared_bins
print(undeclared_bins('package.json'))
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
scripts.build calls 'tsc' but no dependency provides that binary
```

## Options
| Flag | Function |
|---|---|
| `--workspaces` | check every workspace package |
| `--allow NAMES` | binaries allowed without a dependency |
| `--json` | report as JSON |

Binary names come from each dependency's own `bin` field, read from node_modules when present.

## Limits
Scripts that call npx are treated as declared, since npx may download the binary on demand.
