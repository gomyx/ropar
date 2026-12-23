# nazaf

nazaf audits Java code for `SimpleDateFormat` instances stored in static fields.

## Why
SimpleDateFormat is not thread-safe. Sharing it across threads produces wrong dates now and then, with no error. Using `DateTimeFormatter` avoids the problem.

## Install
```sh
sdk install nazaf
```

## Usage
```sh
nazaf src/main/java
nazaf src/
```
```java
var report = Nazaf.sharedFormatters(Path.of("src/main/java"));
for (var f : report.findings()) {
    System.out.println(f.file() + ":" + f.line() + " " + f.message());
}
```
A non-zero exit from nazaf means it detected at least one problem, so a CI step fails without extra glue. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
When `nazaf src/main/java` meets this mistake, the report reads:
```
DateUtil.java:9  static SimpleDateFormat FORMAT is shared between threads
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--include-instance` | also flag instance fields in singletons |
| `--quiet` | only counts |

## In CI
nazaf is quick enough to run on every push, and it only reads files, so it never changes what it audits. A first run of nazaf on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: nazaf
  run: nazaf src/main/java
```

## Configuration
Defaults can live in a `.nazaf.toml` file at the repository root, which nazaf reads before parsing flags.
```toml
json = true
include_instance = true
quiet = true
```

## Limits
It does not prove concurrent use. Fields in classes used by one thread are still flagged.
