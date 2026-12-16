# kaluj

Need var default for environment files without pulling in a framework? kaluj does that one job in plain TypeScript.

kaluj: compact env utility for var default (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about var default
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/kaluj/releases) and [wiki](https://github.com/fehoz/kaluj/wiki)

## Usage

```sh
npx kaluj input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, duplicate keys silently override earlier ones. Second, .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/kaluj
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others.

## Example report

```
kaluj: variable 1: ok - duplicate keys silently override earlier ones
kaluj: variable 2: warn - .env files have no single standard for quoting or escaping
kaluj: variable 3: fix - secrets end up in .env files that get committed
kaluj: variable 4: warn - variable expansion like ${VAR} is loader-specific
kaluj: variable 5: fix - multi-line values need quotes and are often mishandled
kaluj: variable 6: ok - export prefixes are accepted by some loaders and not others
kaluj: variable 7: ok - duplicate keys silently override earlier ones
kaluj: variable 8: fix - .env files have no single standard for quoting or escaping
kaluj: variable 9: fix - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
