# api-events-proto

Protocol Buffer (`.proto`) definitions and generated language bindings for API observability events and telemetry schemas used by [KubeArmor](https://github.com/kubearmor/KubeArmor) and related ecosystem components.

## Repository Layout

```text
.
├── api_events.proto          # Core APIEvent, DNS, APIEventsService, and APIObserverService gRPC definitions
├── api_events_metrics.proto  # APIClassifier gRPC definitions
├── golang/                   # Generated Go bindings (module: github.com/kubearmor/api-events-proto/golang)
├── python/                   # Generated Python bindings and type stubs (.py, .pyi)
└── Makefile                  # Code generation and verification targets
```

## Usage

### Go

```bash
go get github.com/kubearmor/api-events-proto/golang@latest
```

```go
import (
    pb "github.com/kubearmor/api-events-proto/golang"
)
```

## Development

### Prerequisites

- [`protoc`](https://grpc.io/docs/protoc-installation/) (Protocol Buffer Compiler)
- Go 1.24+
- Python 3 (for verifying Python bindings)

### Regenerating Bindings

After editing any `.proto` file, regenerate the bindings and verify them:

```bash
make all
make verify
```

Other useful targets:

```bash
make golang   # Generate Go bindings only
make python   # Generate Python bindings only
make clean    # Remove generated files
make help     # List available targets
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) and our [Code of Conduct](./CODE_OF_CONDUCT.md) before opening a pull request. All commits must include a DCO sign-off (`git commit -s`).

## Security

To report a security vulnerability, please follow the process described in [SECURITY.md](./SECURITY.md).

## License

Licensed under the [Apache License, Version 2.0](./LICENSE).
