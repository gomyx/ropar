# sibum

sibum validates YAML front matter in content files and reports blocks that fail to parse or never close.

## Why
Static site generators skip a page or render raw YAML when the closing `---` is missing. A colon inside an unquoted title breaks parsing just as quietly. The page then ships with the wrong layout and nobody notices until a reader does.

## Install
```sh
pip install sibum
```

## Usage
```sh
sibum content/
sibum --require title,date posts/
```
```python
import sibum

report = sibum.front_matter("content")
if report.findings:
    raise SystemExit(report.summary())
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps sibum easy to wire into scripts. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
When `sibum content/` meets this mistake, the report reads:
```
content/posts/launch.md:3  title: Release 2: what changed — unquoted colon makes this a mapping
```

## Options
| Flag | What it does |
|---|---|
| `--require KEYS` | keys every file must define |
| `--delimiter TEXT` | front matter fence (default ---) |
| `--json` | output problems as JSON |

## In CI
Because it only parses the files, sibum gives the same answer on a laptop and on a build server. Running sibum in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: sibum
  run: sibum content/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.sibum]`, so local runs and CI use the same settings.
```toml
[tool.sibum]
require = "title,date"
json = true
```

## Limits
TOML front matter with `+++` fences needs the --delimiter flag. Body content is never parsed.
