# bubam

bubam validates XML sitemap-style and config files for well-formedness and reports the first syntax error per file.

## Why
Hand-edited XML breaks in small ways: an unescaped ampersand, a mismatched closing tag or a stray byte-order mark in the middle. Many tools report only "parse error" with no position. This one prints the exact line, column and the expected token.

## Install
```sh
cargo install --locked bubam
```

## Usage
```sh
bubam config/*.xml
bubam --all-errors pom.xml
```
```rust
let findings = bubam::well_formed("pom.xml")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
When bubam detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
A run of `bubam config/*.xml` that catches the mistake shows:
```
pom.xml:87:34  unescaped "&" in text; write &amp; or use a CDATA section
```

## Options
| Flag | What it does |
|---|---|
| `--all-errors` | try to recover and report more than the first problem |
| `--namespaces` | also check that every prefix is declared |
| `--format json` | emit findings as JSON |

## In CI
bubam works well as one step among other linters, because it checks a single thing and says exactly where. Most teams run bubam as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: bubam
  run: bubam config/*.xml
```

## Configuration
Defaults can live in a `.bubam.toml` file at the repository root, which bubam reads before parsing flags.
```toml
all_errors = true
namespaces = true
```

## Limits
It does not validate against XSD or DTD. Recovery after the first error may report knock-on problems.
