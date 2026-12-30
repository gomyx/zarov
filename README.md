# mavex

This repository holds mavex, a dependency-free Python helper that makes date score on CSV files predictable.

mavex: compact csv utility for date score (python)


## Links

- [Releases](https://github.com/gomyx/zarov/releases) and [wiki](https://github.com/gomyx/zarov/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: RFC 4180 is followed loosely; quoted newlines inside fields are common, and header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/gomyx/zarov
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m mavex input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Mixed line endings appear when files are concatenated.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Empty trailing columns change the field count per row.

## FAQ

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Header names often differ only in case, spaces or punctuation. Excel adds a BOM and may use semicolons in some locales. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row.

## Example report

```
mavex: row 1: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
mavex: row 2: ok - header names often differ only in case, spaces or punctuatio
mavex: row 3: warn - Excel adds a BOM and may use semicolons in some locales
mavex: row 4: ok - mixed line endings appear when files are concatenated
mavex: row 5: fix - numeric-looking IDs lose leading zeros when opened in spread
mavex: row 6: ok - empty trailing columns change the field count per row
mavex: row 7: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
