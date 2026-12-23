# zefev

zefev detects shell scripts without `set -euo pipefail` or an equivalent error policy.

## Why
Without `-e`, a failed command is ignored and the script keeps going. Without pipefail, `curl | tar` hides download failures. Deploy scripts then report success after a failure.

## Install
```sh
go install github.com/zefev-dev/zefev/cmd/zefev@latest
```

## Usage
```sh
zefev scripts/
zefev --require e,pipefail ci/
```
```go
findings, err := zefev.ErrorPolicy("scripts")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
zefev returns 1 whenever it detects problems, so shell pipelines can stop on its findings. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Running `zefev scripts/` on a tree with this mistake prints a line like:
```
scripts/deploy.sh:1  no "set -e" or "set -o pipefail" before first command
```

## Options
| Flag | What it does |
|---|---|
| `--require LIST` | options that must be set |
| `--json` | output findings as JSON |
| `--sourced-ok` | skip files meant to be sourced |

## In CI
zefev works well as one step among other linters, because it checks a single thing and says exactly where. A first run of zefev on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: zefev
      name: zefev
      entry: zefev scripts/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.zefev.toml` file at the repository root, which zefev reads before parsing flags.
```toml
require = "e,pipefail"
json = true
sourced_ok = true
```

## Limits
Scripts that handle errors by hand are flagged too; mark them to skip.
