# kugis

kugis checks Helm `Chart.yaml` files for dependencies whose version range allows a new major release.

## Why
A range like `>=12.0.0` pulls in version 13 on the next `helm dependency update`. Major releases of charts often rename values, so the deploy breaks quietly. Caret or tilde ranges keep updates safe.

## Install
```sh
pipx install kugis
```

## Usage
```sh
kugis charts/web/Chart.yaml
kugis charts/
```
```python
import kugis

report = kugis.open_ranges("charts")
if report.findings:
    raise SystemExit(report.summary())
```
Problems make kugis exit with 1, and the summary line at the end counts them by rule. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
When `kugis charts/web/Chart.yaml` meets this mistake, the report reads:
```
charts/web/Chart.yaml:19  dependency postgresql version ">=12.1.0" allows 13.x and above
```

## Options
| Flag | What it does |
|---|---|
| `--lock` | compare with Chart.lock and show the resolved version |
| `--allow NAME` | skip a dependency you track by hand |
| `--json` | output findings as JSON |

## In CI
A first run of kugis on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. kugis is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
kugis:
  stage: test
  script:
    - kugis charts/web/Chart.yaml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.kugis]`, so local runs and CI use the same settings.
```toml
[tool.kugis]
lock = true
json = true
```

## Limits
It does not contact chart repositories. OCI dependencies are handled the same as HTTP ones.
