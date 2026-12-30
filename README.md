# soft-retry-go

Small diff toolkit for log processing.

## Why

I kept writing the same helper in every project, so I finally cleaned it up and published it.

## Features

- Well documented and tested
- Small API with a single entry point
- Clear progress output for long runs
- Type hints included
- Streams large inputs instead of loading them into memory
- Zero dependencies, single file

## Getting started

```bash
go install github.com//instant-link-lite@latest
```

## Usage

```go
const InstantLinkLite = require('instant-link-lite');

InstantLinkLite.process('file.txt');
```

## Roadmap

- Improve error messages for common mistakes
- Speed up the hot path a little

## License

MIT
