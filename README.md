# walur

walur is a small Python tool for cidr sort on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

walur: compact net utility for cidr sort (python)


## Links

- [Releases](https://github.com/tahuq/rehic/releases) and [wiki](https://github.com/tahuq/rehic/wiki)

## Usage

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

## Why

The tool exists because zone identifiers such as %eth0 are part of link-local IPv6 text. A related trap is that IPv6 addresses have several valid textual forms for the same value.

## Install

```sh
pip install git+https://github.com/tahuq/rehic
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value. Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
walur: record 1: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
walur: record 2: warn - IPv6 addresses have several valid textual forms for the same
walur: record 3: warn - leading zeros in dotted IPv4 are octal to some libraries
walur: record 4: fix - CIDR blocks with host bits set are accepted by some tools an
walur: record 5: fix - 4-byte ASNs can be written as plain integers or in asdot not
walur: record 6: fix - private and reserved ranges change slowly but do change (RFC
walur: record 7: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
walur: record 8: fix - IPv6 addresses have several valid textual forms for the same
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
