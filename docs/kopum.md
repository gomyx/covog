# kopum

kopum is a linter that checks GitLab CI files for jobs that `extends` a template which does not exist.

## Why
GitLab merges hidden jobs like `.deploy-base` into the jobs that extend them. A renamed template breaks every job that used it, but only when the pipeline is created. Local checking shows the problem before you push to the shared branch.

## Install
```sh
npm install -g kopum
```

## Usage
```sh
kopum .gitlab-ci.yml
kopum --include-dir ci/ .gitlab-ci.yml
```
```typescript
import { missingExtends } from "kopum";

for (const f of await missingExtends(".gitlab-ci.yml")) {
  console.warn(f.rule, f.location, f.message);
}
```
kopum returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Here is one finding from `kopum .gitlab-ci.yml` on a project that has the mistake:
```
.gitlab-ci.yml:88  job "deploy-prod" extends ".deploy_base", which is not defined in this file or local includes
```

## Options
| Flag | What it does |
|---|---|
| `--include-dir DIR` | resolve local includes from this directory |
| `--remote` | also fetch project includes using a token |
| `--json` | machine-readable findings |

## In CI
kopum needs no network access and no running services, which makes it safe for locked-down build agents. Because it only parses the files, kopum gives the same answer on a laptop and on a build server.
```yaml
- repo: local
  hooks:
    - id: kopum
      name: kopum
      entry: kopum .gitlab-ci.yml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.kopumrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "include_dir": "ci/",
  "remote": true,
  "json": true
}
```

## Limits
Remote and project includes are not fetched unless allowed. Component inputs are not evaluated.
