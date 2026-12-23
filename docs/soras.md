# soras

soras is a linter that checks SPF records for too many DNS lookups or more than one SPF record.

## Why
SPF allows ten DNS lookups, and nested includes add up fast. Past the limit, receivers treat the record as an error and mail may bounce. Two SPF records also count as a permanent error.

## Install
```sh
pip install soras
```

## Usage
```sh
soras example.com
soras --record "v=spf1 include:_spf.google.com ~all"
```
```python
from pathlib import Path
from soras import spf_problems

problems = list(spf_problems(Path("example.com")))
print(len(problems), "problems")
```
A non-zero exit from soras means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `soras example.com` on a project that has the mistake:
```
example.com: SPF needs 13 DNS lookups (limit 10) via include:mailer.example.net
```

## Options
| Flag | What it does |
|---|---|
| `--record TEXT` | check a record string |
| `--json` | output findings as JSON |
| `--flatten` | suggest a flattened record |

## In CI
soras works well as one step among other linters, because it checks a single thing and says exactly where. soras needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- repo: local
  hooks:
    - id: soras
      name: soras
      entry: soras example.com
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.soras]`, so local runs and CI use the same settings.
```toml
[tool.soras]
record = "v=spf1 include:_spf.google.com ~all"
json = true
flatten = true
```

## Limits
Lookups are counted live, so results change when included records change.
