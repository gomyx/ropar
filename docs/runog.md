# runog

runog checks cloud credential files like `~/.aws/credentials` for long-lived access keys older than a limit.

## Why
Static keys that never rotate are a common cause of cloud breaches. Developers often forget which ones still exist. The check reads the file and the key creation dates if available.

## Install
```sh
pip install runog
```

## Usage
```sh
runog ~/.aws/credentials
runog --max-age 90 --profile ci
```
```python
from runog import old_keys

for f in old_keys("~/.aws/credentials"):
    print(f"{f.path}:{f.line} {f.message}")
```
When runog detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
A run of `runog ~/.aws/credentials` that catches the mistake shows:
```
profile "ci": access key AKIA...F3QZ is 412 days old
```

## Options
| Flag | What it does |
|---|---|
| `--max-age DAYS` | age limit |
| `--profile NAME` | only check one profile |
| `--json` | output findings as JSON |

## In CI
runog is quick enough to run on every push, and it only reads files, so it never changes what it audits. Most teams run runog as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: runog
  run: runog ~/.aws/credentials
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.runog]`, so local runs and CI use the same settings.
```toml
[tool.runog]
max_age = 90
profile = "ci"
json = true
```

## Limits
Key age needs API access; without it, only the presence of static keys is reported.
