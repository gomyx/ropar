# febem

febem is a linter that detects bare `except:` clauses and `except Exception: pass` blocks in Python code.

## Why
Bare excepts swallow KeyboardInterrupt and SystemExit as well as real errors. A silent pass hides bugs until the data is already wrong. The check reports each block with its function name.

## Install
```sh
pipx install febem
```

## Usage
```sh
febem src/
febem --allow-logged app/
```
```python
import febem

report = febem.swallowed_errors("src")
if report.findings:
    raise SystemExit(report.summary())
```
A non-zero exit from febem means it detected at least one problem, so a CI step fails without extra glue. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Given a file with the mistake, `febem src/` reports:
```
src/sync.py:88  except Exception: pass in fetch_batch() hides every error
```

## Options
| Flag | What it does |
|---|---|
| `--allow-logged` | accept handlers that log the exception |
| `--bare-only` | only flag bare except |
| `--json` | output findings as JSON |

## In CI
febem is quick enough to run on every push, and it only reads files, so it never changes what it audits. Most teams run febem as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: febem
  run: febem src/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.febem]`, so local runs and CI use the same settings.
```toml
[tool.febem]
allow_logged = true
bare_only = true
json = true
```

## Limits
It reads the syntax tree and does not run code. Handlers that re-raise are always accepted.
