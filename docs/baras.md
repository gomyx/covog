# baras

baras detects `browserslist` targets that disagree between `package.json`, Babel and the CSS tooling in one project.

## Why
Babel may compile for old browsers while autoprefixer targets only new ones. The bundle then has modern CSS with old JavaScript or the other way around. The check resolves every target source and compares them.

## Install
```sh
pnpm add -D baras
```

## Usage
```sh
baras .
baras --workspaces packages/
```
```javascript
const { targetSplits } = require("baras");

const findings = await targetSplits(".");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
A non-zero exit from baras means it detected at least one problem, so a CI step fails without extra glue. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Running `baras .` on a tree with this mistake prints a line like:
```
package.json browserslist "defaults" vs babel.config.js targets "chrome 100": Safari 15 covered by one only
```

## Options
| Flag | What it does |
|---|---|
| `--workspaces DIR` | check each workspace |
| `--json` | output findings as JSON |
| `--show` | print the resolved browser list per tool |

## In CI
baras works well as one step among other linters, because it checks a single thing and says exactly where. Most teams run baras as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: baras
  run: baras .
```

## Configuration
Defaults can live in a `.barasrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "workspaces": "packages/",
  "json": true,
  "show": true
}
```

## Limits
Tools that read browserslist implicitly are assumed to use the package.json value.
