## Installation

```bash
npm i -D knockout-lint
```

## API

```typescript
import * as kolint from 'knockout-lint';

// Creates a new program, can be used with multiple files.
const program = kolint.createProgram();

// Parsing a document
const document = program.parse(/* document text */);

// Compiling the document with built-in TypeScript compiler
const tsOut = program.compile(/* document path */, document);

// Getting diagnostics from program and built-in TypeScript compiler
const diagnostics = program.diagnostics.concat(tsOut.getDiagnostics());
```

## CLI

KOLint's package name `knockout-lint` is not to be confused with the cli name `kolint`.

## Usage
`kolint` is used with one or more arguments as glob patterns to the view files.

```sh
kolint views/**/*.html
```

## Help

See all the available argument flags and help by using:

```
kolint --help
```

## Config

Create a new file called `.kolint.js` (preferably), `.kolint.json` or `.kolint.yml`. The file will be automatically used by `kolint` if the config flag is not used.

Use can specify a custom filename with the argument flag `--config`, or the shorthand `-c` or disable automatic config import by using `--no-config`.
