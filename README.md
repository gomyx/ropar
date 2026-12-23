# ropar

I wrote ropar after the third time literal string in TOML files broke a release; it is one Python file.

ropar - literal string for TOML files, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
pip install git+https://github.com/gomyx/ropar
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m ropar sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 4 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, integers are 64-bit, so larger values must be strings.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
ropar [repair] table #1: a table cannot be defined twice, even with the same keys
ropar [pass] table #2: integers are 64-bit, so larger values must be strings
ropar [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
ropar [pass] table #4: inline tables cannot span multiple lines in TOML 1.0
ropar [repair] table #5: dotted keys and table headers can define the same table in c
ropar [pass] table #6: local date-times carry no offset and are easy to misread as 
ropar [note] table #7: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Docs files

- https://raw.githubusercontent.com/gomyx/ropar/main/docs/sibum.md
- https://raw.githubusercontent.com/fehoz/ceqap/main/docs/digon.md
- https://raw.githubusercontent.com/fehoz/pahow/main/docs/mamev.md
- https://raw.githubusercontent.com/fehoz/vajaw/main/docs/vakad.md
