# rakip

rakip lists git commits in a range whose author email does not match an allowed domain.

## Why
Commits made with a personal address on a work repository break attribution and sometimes licence agreements; catching them before push is easier than rewriting history.

## Install
```sh
pip install ./rakip
```

## Usage
```sh
rakip --allow example.com origin/main..HEAD
rakip --allow example.com,users.noreply.github.com
```
```python
from rakip import foreign_authors
print(foreign_authors('origin/main..HEAD', ['example.com']))
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
9c41e07  author dev@gmail.example  not in allowed domains
```

## Options
| Flag | Function |
|---|---|
| `--allow DOMAINS` | comma-separated allowed email domains |
| `--committer` | check committer emails too |
| `--format FMT` | output format: text or json |

As a pre-push hook it checks only the commits about to be pushed.
