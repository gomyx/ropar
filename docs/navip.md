# navip

navip lists Python functions whose default argument is a mutable list, dict or set.

## Why
A mutable default is created once and shared across calls, so state leaks between calls in ways that only show up under specific call orders.

## Install
```sh
pip install ./navip
```

## Usage
```sh
navip src/
navip --fix src/module.py
```
```python
from navip import mutable_defaults
for f in mutable_defaults('src/'):
    print(f.file, f.lineno, f.name)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
src/cache.py:14  def get(key, seen=[])  mutable default list
```

## Options
| Flag | Function |
|---|---|
| `--fix` | rewrite to a None default with an in-body assignment |
| `--include-calls` | also flag defaults built by function calls |
| `--exclude GLOB` | skip matching paths |

The fixer keeps the original type in a comment so reviewers can see the intent.

## Limits
Dataclass field defaults are left alone, because dataclasses already reject mutable defaults.
