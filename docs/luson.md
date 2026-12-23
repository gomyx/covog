# luson

luson is a validator that detects Homebrew formula files with a `sha256` that does not match the downloaded archive.

## Why
When a release is re-uploaded, the old checksum stops matching. Users then see a checksum error on install. Verifying the hash before merge avoids the broken release.

## Install
```sh
npm install --save-dev luson
```

## Usage
```sh
luson Formula/mytool.rb
luson --offline Formula/
```
```javascript
import { checksumMismatch } from "luson";

const report = await checksumMismatch("Formula/mytool.rb");
process.exitCode = report.findings.length ? 1 : 0;
```
luson returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
A run of `luson Formula/mytool.rb` that catches the mistake shows:
```
Formula/mytool.rb:5  sha256 does not match https://.../mytool-1.4.0.tar.gz (got 9b1f...)
```

## Options
| Flag | What it does |
|---|---|
| `--offline` | only check format, not download |
| `--json` | output findings as JSON |
| `--head` | also check head blocks |

## In CI
luson is quick enough to run on every push, and it only reads files, so it never changes what it audits. Point luson at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
luson:
  stage: test
  script:
    - luson Formula/mytool.rb
```

## Configuration
Defaults can live in a `.lusonrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "offline": true,
  "json": true,
  "head": true
}
```

## Limits
It downloads every URL unless --offline is set.
