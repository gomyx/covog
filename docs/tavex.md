# tavex

tavex finds cron expressions in a crontab that will never fire, such as February 30 or a day-of-month that no listed month has.

## Why
A schedule like `0 3 31 4,6 *` is accepted by cron and silently never runs. These entries survive reviews because the syntax is valid; only the calendar is wrong.

## Install
```sh
pip install ./tavex
```

## Usage
```sh
tavex /etc/crontab
tavex --user deploy
```
```python
from tavex import dead_entries
for e in dead_entries(open('crontab').read()):
    print(e.line, e.reason)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
crontab:7  0 3 31 4,6 *  never fires: April and June have 30 days
```

## Options
| Flag | Function |
|---|---|
| `--user NAME` | read that user's crontab via crontab -l |
| `--horizon YEARS` | how far ahead to search for a firing time (default 8) |
| `--json` | machine-readable report |

Run it in CI on any repository that ships crontab files; a non-zero exit means at least one line can never fire within the horizon.
