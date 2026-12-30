# xivus

This repository holds xivus, a dependency-free TypeScript helper that makes req scan on environment files predictable.

xivus: compact env utility for req scan (typescript)


## Links

- [Releases](https://github.com/gomyx/xanez/releases) and [wiki](https://github.com/gomyx/xanez/wiki)

## Usage

```sh
npx xivus input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, secrets end up in .env files that get committed. Second, duplicate keys silently override earlier ones.

## Install

```sh
npm install github:gomyx/xanez
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- .env files have no single standard for quoting or escaping.
- Variable expansion like ${VAR} is loader-specific.
- Export prefixes are accepted by some loaders and not others.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others.

## Example report

```
xivus: variable 1: warn - secrets end up in .env files that get committed
xivus: variable 2: fix - duplicate keys silently override earlier ones
xivus: variable 3: fix - multi-line values need quotes and are often mishandled
xivus: variable 4: fix - .env files have no single standard for quoting or escaping
xivus: variable 5: ok - variable expansion like ${VAR} is loader-specific
xivus: variable 6: fix - export prefixes are accepted by some loaders and not others
xivus: variable 7: warn - secrets end up in .env files that get committed
xivus: variable 8: ok - duplicate keys silently override earlier ones
xivus: variable 9: warn - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
