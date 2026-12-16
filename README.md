# xehum-blake-tree

This repository holds xehum-blake-tree, a dependency-free TypeScript helper that makes blake tree on checksums and digests predictable.

xehum-blake-tree: compact hash utility for blake tree (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about blake tree
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/xehum-blake-tree/releases) and [wiki](https://github.com/fehoz/xehum-blake-tree/wiki)

## Why

Two details cause most bugs here. First, hex digests may be upper or lower case for the same value. Second, base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/xehum-blake-tree
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx xehum-blake-tree input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- SRI strings prefix the algorithm name, which plain digests lack.
- Truncated digests are common in UIs but weaker.
- The same file hashed in text mode on Windows can differ.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ.

## Example report

```
xehum-blake-tree: digest 1: ok - hex digests may be upper or lower case for the same value
xehum-blake-tree: digest 2: fix - base64 and base64url encodings differ in two characters and 
xehum-blake-tree: digest 3: fix - line-ending conversion changes the hash of a text file
xehum-blake-tree: digest 4: ok - SRI strings prefix the algorithm name, which plain digests l
xehum-blake-tree: digest 5: ok - truncated digests are common in UIs but weaker
xehum-blake-tree: digest 6: fix - the same file hashed in text mode on Windows can differ
xehum-blake-tree: digest 7: ok - hex digests may be upper or lower case for the same value
xehum-blake-tree: digest 8: ok - base64 and base64url encodings differ in two characters and 
xehum-blake-tree: digest 9: ok - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
