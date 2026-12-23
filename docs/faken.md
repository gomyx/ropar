# faken

faken checks Dockerfiles for secrets passed through `ARG` or `ENV`, which end up in the image history.

## Why
Values set with `ARG TOKEN` or `ENV API_KEY` stay visible through `docker history`. Anyone who pulls the image can read them. Build secrets mounts avoid the problem.

## Install
```sh
go install github.com/faken-dev/faken/cmd/faken@latest
```

## Usage
```sh
faken Dockerfile
faken --names "*TOKEN*,*KEY*,*PASSWORD*" build/Dockerfile
```
```go
findings, err := faken.SecretArgs("Dockerfile")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from faken means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `faken Dockerfile` on a project that has the mistake:
```
Dockerfile:4  ARG NPM_TOKEN will be stored in image history; use RUN --mount=type=secret
```

## Options
| Flag | What it does |
|---|---|
| `--names GLOBS` | variable names treated as secrets |
| `--allow NAME` | skip a variable you have reviewed |
| `--format sarif` | write a SARIF report |

## In CI
Most teams run faken as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. faken is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- name: faken
  run: faken Dockerfile
```

## Configuration
Defaults can live in a `.faken.toml` file at the repository root, which faken reads before parsing flags.
```toml
names = "*TOKEN*,*KEY*,*PASSWORD*"
```

## Limits
It goes by names only. A secret stored under an innocent name will be missed.
