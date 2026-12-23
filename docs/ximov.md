# ximov

ximov detects duplicated translation keys across locale files that hold different source texts.

## Why
When two features reuse the same key for different sentences, one of them shows the wrong text in every language except the one where it was written.

## Install
```sh
pip install ./ximov
```

## Usage
```sh
ximov locales/
ximov --base en locales/
```
```python
from ximov import conflicting_keys
for k in conflicting_keys('locales/'):
    print(k.key, k.sources)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
checkout.title  en: 'Checkout'  vs  'Pay now' in billing/en.json
```

## Options
| Flag | Function |
|---|---|
| `--base LANG` | source language to compare |
| `--format NAME` | json, yaml or po |
| `--json` | report as JSON |

Nested keys are flattened with dots before comparison, so `a.b` and `{a: {b}}` count as the same key.

## Limits
Plural forms are compared as a group, so a key differs only if one of its forms differs.
