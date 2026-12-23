# midor

midor audits GitHub Actions workflows for jobs that run without an explicit `permissions:` block.

## Why
Without a permissions block, the job token gets the repository default, which is often read-write on everything. A compromised dependency in a lint job could then push code or edit releases. Declaring the minimum per job limits the damage.

## Install
```sh
pip install midor
```

## Usage
```sh
midor .github/workflows
midor --workflow-level-ok .github/workflows/ci.yml
```
```python
import midor

report = midor.missing_permissions(".github/workflows")
if report.findings:
    raise SystemExit(report.summary())
```
A non-zero exit from midor means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `midor .github/workflows` reports:
```
ci.yml:12  job "lint" has no permissions block and the workflow sets none; token defaults apply
```

## Options
| Flag | What it does |
|---|---|
| `--workflow-level-ok` | accept a workflow-wide block instead of per-job ones |
| `--deny-write-all` | flag `permissions: write-all` |
| `--json` | machine-readable report |

## In CI
midor works well as one step among other linters, because it checks a single thing and says exactly where. midor needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: midor
  run: midor .github/workflows
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.midor]`, so local runs and CI use the same settings.
```toml
[tool.midor]
workflow_level_ok = true
deny_write_all = true
json = true
```

## Limits
It cannot read the repository's default token setting. Reusable workflows called from elsewhere are checked only when local.
