# buzul

buzul detects CSV files saved with a UTF-8 BOM that breaks the first header name.

## Why
Excel writes a BOM, and many CSV readers then see the first column as `\ufeffid` instead of `id`. Lookups by name fail for that one column only. The check reports files with a BOM and the affected header.

## Install
```sh
pip install buzul
```

## Usage
```sh
buzul data/
buzul --fix exports/*.csv
```
```python
from pathlib import Path
from buzul import bom_headers

problems = list(bom_headers(Path("data")))
print(len(problems), "problems")
```
A non-zero exit from buzul means it detected at least one problem, so a CI step fails without extra glue. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `buzul data/` reports:
```
customers.csv: starts with a UTF-8 BOM; first header reads as "\ufeffid"
```

## Options
| Flag | What it does |
|---|---|
| `--fix` | strip the BOM in place |
| `--json` | output findings as JSON |
| `--encodings` | also report files that are not UTF-8 |

## In CI
A first run of buzul on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. buzul needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: buzul
  run: buzul data/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.buzul]`, so local runs and CI use the same settings.
```toml
[tool.buzul]
fix = true
json = true
encodings = true
```

## Limits
It does not change any other bytes.
