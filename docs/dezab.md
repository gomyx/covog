# dezab

dezab checks GraphQL operations in client code against the server schema for unknown fields.

## Why
A field removed from the schema breaks every client query that asks for it, but only at run time. Clients built from many repos miss the change. The check validates each query document against the schema.

## Install
```sh
npm install --save-dev dezab
```

## Usage
```sh
dezab src/ --schema schema.graphql
dezab --schema https://api.example.test/graphql src/
```
```javascript
const { unknownFields } = require("dezab");

const findings = await unknownFields("src");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
dezab returns 1 whenever it detects problems, so shell pipelines can stop on its findings. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Here is one finding from `dezab src/ --schema schema.graphql` on a project that has the mistake:
```
src/queries/user.ts:12  field "avatarUrl" does not exist on type User
```

## Options
| Flag | What it does |
|---|---|
| `--schema SOURCE` | schema file or endpoint |
| `--json` | output findings as JSON |
| `--tags` | also extract gql template literals |

## In CI
Running dezab in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. A first run of dezab on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: dezab
  run: dezab src/ --schema schema.graphql
```

## Configuration
Defaults can live in a `.dezabrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "schema": "schema.graphql",
  "json": true,
  "tags": true
}
```

## Limits
Queries built from strings at run time are not found.
