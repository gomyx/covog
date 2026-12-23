# zonuf

zonuf is a linter that detects `target="_blank"` links in HTML templates and JSX without `rel="noopener"` in old browser targets.

## Why
Older browsers let the opened page control the opener through `window.opener`. Projects that support those browsers still need the rel attribute. The check lists each link.

## Install
```sh
npm install -g zonuf
```

## Usage
```sh
zonuf src/
zonuf --targets "ie 11" dist/
```
```javascript
const { blankTargets } = require("zonuf");

const findings = await blankTargets("src");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
zonuf exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Here is one finding from `zonuf src/` on a project that has the mistake:
```
src/components/Footer.jsx:22  <a target="_blank"> without rel="noopener noreferrer"
```

## Options
| Flag | What it does |
|---|---|
| `--targets QUERY` | browserslist query of supported browsers |
| `--json` | output findings as JSON |
| `--fix` | add the rel attribute |

## In CI
zonuf works well as one step among other linters, because it checks a single thing and says exactly where. zonuf needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
zonuf:
  stage: test
  script:
    - zonuf src/
```

## Configuration
Defaults can live in a `.zonufrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "targets": "ie 11",
  "json": true,
  "fix": true
}
```

## Limits
Modern-only targets make this check unnecessary, so it exits early for them.
