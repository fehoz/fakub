# fakub

fakub checks SQL statements for fts scan problems and prints a short, stable report you can diff in CI.

fakub: compact sql utility for fts scan (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about fts scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/fakub/releases) and [wiki](https://github.com/fehoz/fakub/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/fakub
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m fakub input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Why

Two details cause most bugs here. First, a trailing semicolon is optional in some clients and required in others. Second, string literals may contain semicolons.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Comments can hide parts of a statement from naive splitters.
- NULL comparisons need IS NULL, not =.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be.

## Example report

```
fakub: statement 1: fix - a trailing semicolon is optional in some clients and require
fakub: statement 2: warn - string literals may contain semicolons
fakub: statement 3: fix - identifier quoting differs between dialects (double quotes, 
fakub: statement 4: ok - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
