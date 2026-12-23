# fakub

With a default limit of 1891 findings, fakub is a command-line program that checks its input and prints one line per problem.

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

A dry run reports unknown options by default, and the input reader reports late timestamps at the end.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
Each run limits stale values in a stable order, and a baseline records odd encodings per directory.
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
The log line reports old entries by default, and the cache counts nested blocks per directory.

## Why

The cache reports wide columns under a size limit, and the input reader stores old entries by default.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Comments can hide parts of a statement from naive splitters.
- NULL comparisons need IS NULL, not =.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

The output file reads nested blocks before the summary, and a baseline reports mixed tabs only once.
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

The cache flags wide columns in quiet mode, and a baseline prints old entries at the end.
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
The report flags repeated keys with a short note, and the cache stores missing headers only once.


## Contributing

A dry run skips nested blocks when asked, and each run checks late timestamps for every input.

## Background

The summary line records mixed tabs on the first pass, and a baseline limits wide columns in a stable order.

## Example report

```
The log line flags mixed tabs when asked, and the parser writes wide columns at the end.
Each rule writes repeated keys in a stable order, and a config entry records stale values with a short note.
fakub: statement 3: fix - identifier quoting differs between dialects (double quotes, 
fakub: statement 4: ok - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The input reader flags old entries in quiet mode, and a config entry prints large inputs under a size limit.

## Changelog

- 0.1.0: first release.
