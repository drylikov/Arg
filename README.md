# Arg


[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![types: TypeScript](https://img.shields.io/badge/types-TypeScript-3178C6?logo=typescript&logoColor=white)](index.d.ts)
[![Zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](package.json)
<a href="https://github.com/drylikov/Arg/actions/workflows/ci.yml"><img src="https://github.com/drylikov/Arg/actions/workflows/ci.yml/badge.svg" alt="CI"></a>


Unopinionated, no-frills CLI argument parser with zero dependencies and built-in TypeScript declarations.

## Installation

```bash
npm install arg
# or
pnpm add arg
```

## Usage

```js
const arg = require('arg');

const args = arg({
  // Types
  '--help': Boolean,
  '--version': Boolean,
  '--verbose': arg.COUNT, // Counts the number of times --verbose is passed
  '--port': Number, // --port <number> or --port=<number>
  '--name': String, // --name <string> or --name=<string>
  '--tag': [String], // --tag <string> (can be passed multiple times)

  // Aliases
  '-v': '--verbose',
  '-p': '--port',
  '-n': '--name'
});

console.log(args);
```

Positional arguments (and everything after `--`) are returned in `args._`.

## API

### `arg(spec, options?)`

Parses CLI arguments according to the `spec` object and returns the parsed result object with a `_` array for positional arguments.

#### `options`

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `string[]` | `process.argv.slice(2)` | Argument list to parse. |
| `permissive` | `boolean` | `false` | Push unknown options into `result._` instead of throwing `ArgError`. |
| `stopAtPositional` | `boolean` | `false` | Stop parsing options once the first positional argument is encountered. |

### Helpers

- `arg.COUNT` — Built-in flag handler that counts how many times an option appears.
- `arg.flag(fn)` — Marks a custom handler function as a flag (does not consume the next argument).
- `arg.ArgError` — Custom error class with a `code` property thrown for invalid specs or arguments.

## Errors

Common `ArgError` codes:

- `ARG_UNKNOWN_OPTION` — Unknown option passed when `permissive` is `false`.
- `ARG_MISSING_REQUIRED_LONGARG` — Option requires a value, but none was provided.
- `ARG_MISSING_REQUIRED_SHORTARG` — Short option requiring a value was followed by another short flag.
- `ARG_CONFIG_NO_SPEC` / `ARG_CONFIG_EMPTY_KEY` / `ARG_CONFIG_NONOPT_KEY` / `ARG_CONFIG_NONAME_KEY` / `ARG_CONFIG_SHORTOPT_TOOLONG` / `ARG_CONFIG_VAD_TYPE` — Invalid specification object.

## Testing

```bash
pnpm test
```

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
