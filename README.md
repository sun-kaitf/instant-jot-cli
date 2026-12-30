# instant-jot-cli

Tiny queue library for local development.

## Why

Most tools in this space are large and pull in a lot of dependencies. This one does the common case and nothing else.

## Features

- Sensible defaults, everything configurable
- Fast startup time
- Works well with pipes
- No configuration required to get started
- Configurable via environment variables or flags
- Graceful fallback when a feature is unsupported

## Getting started

```bash
go install github.com//local-hub@latest
```

## Usage

```go
import local_hub

local_hub.process('file.txt', limit=10)
```

## Roadmap

- Add a Windows-specific test matrix
- Publish prebuilt binaries
- Add shell completions

## License

MIT
