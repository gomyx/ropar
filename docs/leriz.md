# leriz

leriz audits PHP projects for `error_reporting` and `display_errors` turned on in production entry points.

## Why
Errors shown to users leak paths, queries and sometimes credentials. Debug settings are often left on after troubleshooting. The audit reads entry files and ini files for these settings.

## Install
```sh
composer global require leriz/leriz
```

## Usage
```sh
leriz public/
leriz --ini php.ini public/index.php
```
```php
$report = \Leriz\Checker::debug_display("public");
foreach ($report->findings() as $f) {
    echo $f->line(), " ", $f->message(), PHP_EOL;
}
```
leriz exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Running `leriz public/` on a tree with this mistake prints a line like:
```
public/index.php:3  ini_set('display_errors', '1') in a production entry point
```

## Options
| Flag | What it does |
|---|---|
| `--ini FILE` | also read a php.ini |
| `--json` | output findings as JSON |
| `--env-aware` | accept settings inside a debug environment check |

## In CI
leriz needs no network access and no running services, which makes it safe for locked-down build agents. Most teams run leriz as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: leriz
      name: leriz
      entry: leriz public/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.leriz.toml` file at the repository root, which leriz reads before parsing flags.
```toml
ini = "php.ini"
json = true
env_aware = true
```

## Limits
Settings from the web server config are not read.
