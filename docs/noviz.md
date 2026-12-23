# noviz

noviz is a linter that checks JSON Schema files for keywords that the declared draft does not support.

## Why
Writing `dependentRequired` in a draft-07 schema does nothing, because draft-07 calls it `dependencies`. The validator skips unknown keywords without warning, so the rule is never enforced. This tool compares every keyword with the `$schema` version.

## Install
```sh
pipx install noviz
```

## Usage
```sh
noviz schemas/*.json
noviz --draft 2019-09 payload.schema.json
```
```python
from noviz import unknown_keywords

for f in unknown_keywords("schemas"):
    print(f"{f.path}:{f.line} {f.message}")
```
noviz returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
A run of `noviz schemas/*.json` that catches the mistake shows:
```
user.schema.json:17  "dependentRequired" is not a draft-07 keyword; it will be ignored
```

## Options
| Flag | What it does |
|---|---|
| `--draft NAME` | assume a draft when `$schema` is missing |
| `--vocab FILE` | add custom vocabulary keywords |
| `--format json` | machine-readable output |

## In CI
noviz works well as one step among other linters, because it checks a single thing and says exactly where. Point noviz at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- name: noviz
  run: noviz schemas/*.json
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.noviz]`, so local runs and CI use the same settings.
```toml
[tool.noviz]
draft = "2019-09"
```

## Limits
Custom vocabularies need to be listed with --vocab. It does not check whether the schema matches real data.
