# goper

goper detects Debian package `control` files with missing or malformed fields.

## Why
A missing `Maintainer` or a badly wrapped `Description` makes `dpkg-deb` fail or produce a package that `lintian` rejects. Errors in continuation lines are especially easy to make. The check reports each field problem with a line number.

## Install
```sh
python -m pip install --user goper
```

## Usage
```sh
goper debian/control
goper --binary pkg/DEBIAN/control
```
```python
from pathlib import Path
from goper import control_fields

problems = list(control_fields(Path("debian/control")))
print(len(problems), "problems")
```
Problems make goper exit with 1, and the summary line at the end counts them by rule. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
When `goper debian/control` meets this mistake, the report reads:
```
debian/control:14  Description continuation line must start with a space
```

## Options
| Flag | What it does |
|---|---|
| `--binary` | check a binary package control file |
| `--json` | output findings as JSON |
| `--depends` | validate the Depends syntax |

## In CI
goper works well as one step among other linters, because it checks a single thing and says exactly where. goper needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- repo: local
  hooks:
    - id: goper
      name: goper
      entry: goper debian/control
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.goper]`, so local runs and CI use the same settings.
```toml
[tool.goper]
binary = true
json = true
depends = true
```

## Limits
It does not replace lintian. It focuses on parse errors that stop a build.
