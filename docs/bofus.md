# bofus

bofus is a linter that detects git commit messages that break the Conventional Commits format.

## Why
Release tools parse commit messages to bump versions and write changelogs. A message like `Fixed stuff` is skipped, so the fix never shows in release notes. Checking messages in CI keeps the history usable.

## Install
```sh
pipx install bofus
```

## Usage
```sh
bofus --range origin/main..HEAD
bofus --types feat,fix,docs,chore --message-file .git/COMMIT_EDITMSG
```
```python
import bofus

report = bofus.bad_messages("origin/main..HEAD")
if report.findings:
    raise SystemExit(report.summary())
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps bofus easy to wire into scripts. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Given a file with the mistake, `bofus --range origin/main..HEAD` reports:
```
a1c93e0  "Fix login bug" has no type prefix; expected e.g. "fix: login bug"
```

## Options
| Flag | What it does |
|---|---|
| `--types LIST` | allowed commit types |
| `--max-subject N` | maximum subject length |
| `--message-file FILE` | check one message, for commit-msg hooks |

## In CI
bofus works well as one step among other linters, because it checks a single thing and says exactly where. bofus is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- repo: local
  hooks:
    - id: bofus
      name: bofus
      entry: bofus --range origin/main..HEAD
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.bofus]`, so local runs and CI use the same settings.
```toml
[tool.bofus]
types = "feat,fix,docs,chore"
message_file = ".git/COMMIT_EDITMSG"
```

## Limits
Merge and revert commits are skipped by default. It does not judge whether the type is accurate.
