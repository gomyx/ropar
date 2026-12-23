# kubif

kubif lists Kubernetes Deployments whose readiness probe points at a port the container does not expose.

## Why
A probe on an undeclared port still works when the app listens there, until someone renames the port or a NetworkPolicy starts matching on declared ports. Then pods never become ready.

## Install
```sh
pip install ./kubif
```

## Usage
```sh
kubif manifests/
kubif --context staging --namespace web
```
```python
from kubif import probe_mismatches
for d in probe_mismatches('manifests/'):
    print(d.name, d.probe_port)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
deployment/web  readinessProbe port 8081 not in container ports [8080]
```

## Options
| Flag | Function |
|---|---|
| `--context NAME` | read live objects from this kube context |
| `--namespace NS` | limit to one namespace |
| `--named-only` | require named ports in probes |

Reading manifests offline needs no cluster access, so it fits a pre-merge check.
