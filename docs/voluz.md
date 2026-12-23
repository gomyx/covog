# voluz

voluz is a linter that detects trailing commas and comments in files named `.json` that strict JSON parsers reject.

## Why
Editors that understand JSONC happily accept trailing commas and comments in any `.json` file. The same file then breaks `jq`, Python's json module or a deployment tool. The linter separates true JSON from JSONC so the mistake is caught early.

## Install
```sh
pnpm add -D voluz
```

## Usage
```sh
voluz "**/*.json"
voluz --allow tsconfig.json --allow ".vscode/*" .
```
```javascript
import { strictJson } from "voluz";

const report = await strictJson(".");
process.exitCode = report.findings.length ? 1 : 0;
```
When voluz detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
When `voluz "**/*.json"` meets this mistake, the report reads:
```
config/flags.json:23:5  trailing comma after last property; strict JSON parsers reject this
```

## Options
| Flag | What it does |
|---|---|
| `--allow GLOB` | files allowed to use JSONC syntax |
| `--fix` | remove trailing commas and strip comments |
| `--quiet` | show only the file count |

## In CI
Because it only parses the files, voluz gives the same answer on a laptop and on a build server. voluz is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- repo: local
  hooks:
    - id: voluz
      name: voluz
      entry: voluz "**/*.json"
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.voluzrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "allow": "tsconfig.json",
  "fix": true,
  "quiet": true
}
```

## Limits
It does not validate against any schema. Files with a BOM are reported but not rewritten.
