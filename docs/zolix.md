# zolix

zolix checks Kubernetes Services whose selector matches no pod template in the same set of manifests.

## Why
A Service with a typo in its selector has no endpoints, so requests just time out. Nothing fails at apply time, which makes the problem slow to spot. Matching selectors against workload labels finds it in seconds.

## Install
```sh
go install github.com/zolix-dev/zolix/cmd/zolix@latest
```

## Usage
```sh
zolix manifests/
zolix --namespace shop rendered.yaml
```
```go
findings, err := zolix.OrphanServices("manifests")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from zolix means it detected at least one problem, so a CI step fails without extra glue. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
When `zolix manifests/` meets this mistake, the report reads:
```
rendered.yaml:211  Service "checkout" selects app=check-out; no pod template has that label
```

## Options
| Flag | What it does |
|---|---|
| `--namespace NS` | only consider this namespace |
| `--suggest` | print the closest label set found |
| `--json` | output findings as JSON |

## In CI
Running zolix in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. zolix needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: zolix
  run: zolix manifests/
```

## Configuration
Defaults can live in a `.zolix.toml` file at the repository root, which zolix reads before parsing flags.
```toml
namespace = "shop"
suggest = true
json = true
```

## Limits
Pods created outside the given manifests are not seen. Headless services without selectors are skipped.
