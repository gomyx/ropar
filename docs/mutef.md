# mutef

mutef checks web app manifests for missing icons, wrong sizes and bad `start_url` values.

## Why
Install prompts fail silently when the manifest lacks a 512 px icon or a valid start URL. Chrome logs a warning nobody reads. The check validates each field and opens each icon file.

## Install
```sh
pnpm add -D mutef
```

## Usage
```sh
mutef public/manifest.webmanifest
mutef --root public public/site.webmanifest
```
```javascript
const { manifestIssues } = require("mutef");

const findings = await manifestIssues("public/manifest.webmanifest");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
mutef exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Here is one finding from `mutef public/manifest.webmanifest` on a project that has the mistake:
```
manifest.webmanifest: no icon of 512x512; icons/192.png is actually 180x180
```

## Options
| Flag | What it does |
|---|---|
| `--root DIR` | folder for resolving icon paths |
| `--json` | output findings as JSON |
| `--maskable` | require a maskable icon |

## In CI
mutef needs no network access and no running services, which makes it safe for locked-down build agents. A first run of mutef on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: mutef
  run: mutef public/manifest.webmanifest
```

## Configuration
Defaults can live in a `.mutefrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "root": "public",
  "json": true,
  "maskable": true
}
```

## Limits
Browser-specific install criteria change over time; it uses current Chrome rules.
