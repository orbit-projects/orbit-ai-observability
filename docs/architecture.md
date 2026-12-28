# Architecture

## Current implementation

The package currently exports only its version string. It has no instrumentation, telemetry
contracts, exporters, or integration with the `orbit-ai` contracts. Runtime dependencies are not
declared because no runtime implementation uses them.

## Intended boundary

Future instrumentation should be opt-in and avoid recording prompts, completions, tool arguments,
credentials, or raw provider errors by default. Metric attributes must be bounded to avoid sensitive
data exposure and unbounded cardinality. Provider and exporter adapters should remain optional.

No telemetry or privacy behavior is currently provided by this package.
