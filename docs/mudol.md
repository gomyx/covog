# mudol

mudol checks that every heading anchor linked within a Markdown file exists in that file.

## Why
Renaming a heading changes its slug and breaks in-page links such as `#configuration`. Renderers show no error; the link just scrolls nowhere.

## Install
```sh
pip install ./mudol
```

## Usage
```sh
mudol README.md docs/*.md
mudol --slugger github docs/
```
```python
from mudol import broken_anchors
for a in broken_anchors('README.md'):
    print(a.line, a.anchor)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
README.md:57  link #configuring-workers has no matching heading
```

## Options
| Flag | Function |
|---|---|
| `--slugger NAME` | slug rules: github, gitlab or mkdocs |
| `--cross-file` | also check links to anchors in other files |
| `--quiet` | print only the count |

Slug rules differ between hosts, so set `--slugger` to match where the docs are rendered.

## Limits
Anchors created by raw HTML id attributes count as valid targets.
