# vitos

vitos is a validator that detects ICU MessageFormat strings with syntax errors in translation files.

## Why
An unbalanced brace in one translation breaks the whole page in that language. The error appears only when someone opens that page. The check parses every message.

## Install
```sh
pnpm add -D vitos
```

## Usage
```sh
vitos locales/
vitos --locale ja locales/
```
```javascript
const { icuSyntax } = require("vitos");

const findings = await icuSyntax("locales");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
A non-zero exit from vitos means it detected at least one problem, so a CI step fails without extra glue. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Given a file with the mistake, `vitos locales/` reports:
```
locales/ja.json "checkout.total": unexpected "}" at position 18
```

## Options
| Flag | What it does |
|---|---|
| `--locale LANG` | only check one locale |
| `--json` | output findings as JSON |
| `--plural-rules` | check plural categories against the locale's CLDR rules |

## In CI
Because it only parses the files, vitos gives the same answer on a laptop and on a build server. Most teams run vitos as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: vitos
  run: vitos locales/
```

## Configuration
Defaults can live in a `.vitosrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "locale": "ja",
  "json": true,
  "plural_rules": true
}
```

## Limits
It uses ICU4J-compatible syntax rules.
