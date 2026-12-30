# gofad

gofad checks checksums and digests for etag report problems and prints a short, stable report you can diff in CI.

gofad: compact hash utility for etag report (typescript)


## Links

- [Releases](https://github.com/gomyx/zarov/releases) and [wiki](https://github.com/gomyx/zarov/wiki)

## Usage

```sh
npx gofad input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because base64 and base64url encodings differ in two characters and padding. A related trap is that the same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:gomyx/zarov
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- Line-ending conversion changes the hash of a text file.
- SRI strings prefix the algorithm name, which plain digests lack.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker.

## Example report

```
gofad: digest 1: warn - base64 and base64url encodings differ in two characters and 
gofad: digest 2: fix - the same file hashed in text mode on Windows can differ
gofad: digest 3: warn - hex digests may be upper or lower case for the same value
gofad: digest 4: warn - line-ending conversion changes the hash of a text file
gofad: digest 5: fix - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
