# Orbit AI Observability

Orbit AI Observability is an unimplemented pre-alpha package scaffold.

## Scope

The intended responsibility is opt-in telemetry for AI workloads. The current package does not
instrument model calls, emit traces or metrics, or provide exporters and adapters.

## Architecture

See [the architecture guide](docs/architecture.md) for the implementation status and deferred
boundary.

## Status

This repository is in pre-alpha development. Its only runtime export is `__version__`; it currently
provides no observability behavior and should not be selected as a telemetry integration.

## Installation

The package is not currently published to PyPI and targets Python 3.11 through 3.14. From the Orbit
workspace root, install the local projects in editable mode:

```bash
python -m pip install -e './orbit-ai-observability[dev]'
```

## Development

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [development guide](docs/development.md) before
making changes. Use deterministic local tests by default. Provider calls, model downloads, paid
APIs, and external services must remain opt-in.

## Security and license

Report vulnerabilities using [SECURITY.md](SECURITY.md). This project is licensed under Apache-2.0; see [LICENSE](LICENSE).
