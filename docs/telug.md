# telug

telug reports images in a directory whose EXIF data still contains GPS coordinates.

## Why
Photos published to a website or a repository can carry the exact location where they were taken, which is easy to forget when the file looks like an ordinary screenshot.

## Install
```sh
pip install ./telug
```

## Usage
```sh
telug static/img
telug --strip static/img
```
```python
from telug import gps_tagged
for p in gps_tagged('static/img'):
    print(p.path, p.lat, p.lon)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
static/img/team-offsite.jpg  GPS 48.85837, 2.29448
```

## Options
| Flag | Function |
|---|---|
| `--strip` | remove GPS tags and keep other metadata |
| `--all-metadata` | remove all EXIF data |
| `--ext LIST` | image extensions to scan |

Stripping rewrites only the metadata segment, so image bytes and quality stay unchanged.

## Limits
HEIC and RAW formats are read for reporting, but stripping is only supported for JPEG, PNG and WebP.
