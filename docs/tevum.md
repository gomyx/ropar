# tevum

tevum detects Postgres migrations that create indexes without `CONCURRENTLY` on existing tables.

## Why
A plain `CREATE INDEX` blocks writes for the whole build. On large tables that can mean minutes of failed requests. `CONCURRENTLY` keeps writes flowing, with the catch that it cannot run in a transaction.

## Install
```sh
go install github.com/tevum-dev/tevum/cmd/tevum@latest
```

## Usage
```sh
tevum migrations/
tevum --check-transaction db/
```
```go
findings, err := tevum.BlockingIndexes("migrations")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Problems make tevum exit with 1, and the summary line at the end counts them by rule. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
When `tevum migrations/` meets this mistake, the report reads:
```
0057_add_email_idx.sql:1  CREATE INDEX on users without CONCURRENTLY; writes block during the build
```

## Options
| Flag | What it does |
|---|---|
| `--check-transaction` | also flag CONCURRENTLY inside a transaction block |
| `--new-tables-ok` | skip tables created earlier in the same file |
| `--json` | output findings as JSON |

## In CI
Point tevum at a single file while editing, or at the repository root in CI to audit everything at once. tevum needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: tevum
  run: tevum migrations/
```

## Configuration
Defaults can live in a `.tevum.toml` file at the repository root, which tevum reads before parsing flags.
```toml
check_transaction = true
new_tables_ok = true
json = true
```

## Limits
Framework migrations that wrap files in transactions need --check-transaction to be useful. Partial indexes are treated the same.
