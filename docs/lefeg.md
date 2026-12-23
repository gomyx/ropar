# lefeg

lefeg is a linter that checks crontab files for jobs whose output is neither redirected nor mailed anywhere useful.

## Why
Cron mails output to the local user, which nobody reads on most servers. Errors from nightly jobs then vanish. The check flags jobs with no redirect and no MAILTO.

## Install
```sh
go install codeberg.org/lefeg/lefeg@latest
```

## Usage
```sh
lefeg /etc/crontab
lefeg --user deploy
```
```go
findings, err := lefeg.SilentJobs("/etc/crontab")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps lefeg easy to wire into scripts. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
A run of `lefeg /etc/crontab` that catches the mistake shows:
```
crontab:12  "0 2 * * * /opt/backup.sh" has no output redirect and MAILTO is unset
```

## Options
| Flag | What it does |
|---|---|
| `--user NAME` | read a user's crontab |
| `--json` | output findings as JSON |
| `--devnull` | also flag jobs that send everything to /dev/null |

## In CI
Running lefeg in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. lefeg works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: lefeg
  run: lefeg /etc/crontab
```

## Configuration
Defaults can live in a `.lefeg.toml` file at the repository root, which lefeg reads before parsing flags.
```toml
user = "deploy"
json = true
devnull = true
```

## Limits
Mail settings outside the crontab are not read.
