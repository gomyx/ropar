# davul

davul detects Rust `Cargo.toml` features that are never used in `cfg(feature = ...)` checks.

## Why
Features that nothing checks for do nothing when enabled. Users turn them on and see no change. Listing them helps clean up the manifest.

## Install
```sh
cargo install --locked davul
```

## Usage
```sh
davul .
davul --workspace
```
```rust
let findings = davul::dead_features(".")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
davul exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
When `davul .` meets this mistake, the report reads:
```
Cargo.toml:31  feature "simd" is declared but no cfg(feature = "simd") exists in the crate
```

## Options
| Flag | What it does |
|---|---|
| `--workspace` | check every member crate |
| `--json` | output findings as JSON |
| `--missing` | also report cfg checks for undeclared features |

## In CI
davul works well as one step among other linters, because it checks a single thing and says exactly where. Point davul at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
davul:
  stage: test
  script:
    - davul .
```

## Configuration
Defaults can live in a `.davul.toml` file at the repository root, which davul reads before parsing flags.
```toml
workspace = true
json = true
missing = true
```

davul is a single small binary or package with no plugins, which keeps upgrades simple.

## Limits
Features that only enable dependencies are counted as used.
