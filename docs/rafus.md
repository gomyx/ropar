# rafus

rafus detects `package.json` lifecycle scripts like `postinstall` in dependencies that run code on install.

## Why
Install scripts run with the developer's permissions as soon as a package is installed. Many supply chain attacks use them. The check lists every dependency with such a script so you can review or block it.

## Install
```sh
npm install --save-dev rafus
```

## Usage
```sh
rafus .
rafus --lock package-lock.json
```
```typescript
import { installScripts } from "rafus";

for (const f of await installScripts(".")) {
  console.warn(f.rule, f.location, f.message);
}
```
A non-zero exit from rafus means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `rafus .` on a project that has the mistake:
```
node_modules/fancy-logger/package.json: postinstall "node setup.js"
```

## Options
| Flag | What it does |
|---|---|
| `--lock FILE` | read package metadata from the lockfile |
| `--allow NAME` | trust a package |
| `--json` | output findings as JSON |

## In CI
rafus works well as one step among other linters, because it checks a single thing and says exactly where. Because it only parses the files, rafus gives the same answer on a laptop and on a build server.
```yaml
rafus:
  stage: test
  script:
    - rafus .
```

## Configuration
Defaults can live in a `.rafusrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "lock": "package-lock.json",
  "json": true
}
```

## Limits
It reads installed packages or the lockfile; it does not run scripts.
