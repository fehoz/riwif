# riwif

riwif is a small TypeScript tool for multiline report on environment files: it reads input, reports what it finds, and exits with a clear status code.

riwif: compact env utility for multiline report (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about multiline report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/riwif/releases) and [wiki](https://github.com/fehoz/riwif/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: duplicate keys silently override earlier ones, and variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/riwif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx riwif input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping.

## Example report

```
riwif: variable 1: ok - duplicate keys silently override earlier ones
riwif: variable 2: ok - variable expansion like ${VAR} is loader-specific
riwif: variable 3: warn - multi-line values need quotes and are often mishandled
riwif: variable 4: ok - secrets end up in .env files that get committed
riwif: variable 5: warn - export prefixes are accepted by some loaders and not others
riwif: variable 6: ok - .env files have no single standard for quoting or escaping
riwif: variable 7: fix - duplicate keys silently override earlier ones
riwif: variable 8: warn - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
