# topep

topep grew out of a script I kept copying between projects to handle slow query in log files.

topep: compact log utility for slow query (python)


## Links

- [Releases](https://github.com/fehoz/topep/releases) and [wiki](https://github.com/fehoz/topep/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/topep
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m topep input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: log rotation can split one event across two files, and multi-line stack traces break line-oriented tools.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written.

## Example report

```
topep: line 1: fix - log rotation can split one event across two files
topep: line 2: warn - multi-line stack traces break line-oriented tools
topep: line 3: fix - timestamps come in several formats in the same file once ser
topep: line 4: ok - ANSI colour codes end up in files when a TTY is detected wro
topep: line 5: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
topep: line 6: fix - time zones are often implied rather than written
topep: line 7: warn - log rotation can split one event across two files
topep: line 8: ok - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
