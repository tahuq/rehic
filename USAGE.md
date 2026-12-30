# Using walur

This usage guide shows how to run walur on network identifiers, from a one-off cidr sort check to a step in a CI job.

```sh
python -m walur input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
