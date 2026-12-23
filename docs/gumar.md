# gumar

gumar checks Ruby on Rails models for `has_many` associations without a `dependent` option.

## Why
Without `dependent`, deleting a parent leaves orphaned child rows or fails on a foreign key. The behaviour then depends on the database, not the model. Being explicit avoids surprises.

## Install
```sh
gem install gumar
```

## Usage
```sh
gumar app/models
gumar --require-explicit app/
```
```ruby
require "gumar"

Gumar.missing_dependent("app/models").each do |f|
  puts "#{f.path}:#{f.line} #{f.message}"
end
```
A non-zero exit from gumar means it detected at least one problem, so a CI step fails without extra glue. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `gumar app/models` on a tree with this mistake prints a line like:
```
app/models/account.rb:5  has_many :invoices has no dependent option
```

## Options
| Flag | What it does |
|---|---|
| `--require-explicit` | flag even when a foreign key exists |
| `--json` | output findings as JSON |
| `--through-ok` | skip has_many :through |

## In CI
gumar works well as one step among other linters, because it checks a single thing and says exactly where. Most teams run gumar as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
gumar:
  stage: test
  script:
    - gumar app/models
```

## Configuration
Defaults can live in a `.gumar.toml` file at the repository root, which gumar reads before parsing flags.
```toml
require_explicit = true
json = true
through_ok = true
```

## Limits
Callbacks that delete children by hand are not detected.
