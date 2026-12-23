# vened

vened checks shell scripts for `read` without `-r` and loops over `ls` output.

## Why
`read` without `-r` eats backslashes, and `for f in $(ls)` breaks on spaces in file names. Both cause bugs only with unusual input. The check points at each case.

## Install
```sh
go install github.com/vened-dev/vened/cmd/vened@latest
```

## Usage
```sh
vened scripts/
vened bin/*.sh
```
```go
findings, err := vened.ReadLoops("scripts")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When vened detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `vened scripts/` that catches the mistake shows:
```
scripts/rename.sh:5  for f in $(ls *.jpg) splits names on spaces; use a glob
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--fix` | add -r to read calls |
| `--quiet` | only counts |

## In CI
vened needs no network access and no running services, which makes it safe for locked-down build agents. vened works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
vened:
  stage: test
  script:
    - vened scripts/
```

## Configuration
Defaults can live in a `.vened.toml` file at the repository root, which vened reads before parsing flags.
```toml
json = true
fix = true
quiet = true
```

The report only names locations and rules; vened never prints file contents beyond the short excerpt shown.

## Limits
It covers common patterns, not every way to parse output.
