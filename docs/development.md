# Development guide

This repository is pre-alpha. Its README and architecture guide describe intended observability
contracts; they do not establish that tracing, metrics, logging, or exporter integrations are
implemented. Check source, tests, and the changelog before documenting available behavior.

## Environment and checks

Use Python 3.11 through 3.14. From the Orbit workspace root, install sibling AI contracts and this
package's development tools:

```bash
python -m pip install --upgrade pip
python -m pip install 'setuptools>=84.1,<85'
python -m pip install -e ./orbit-ai -e './orbit-ai-observability[dev]'
```

Run the same checks as CI from `orbit-ai-observability`:

```bash
python -m pytest -q
python -m ruff check src tests
python -m ruff format --check src tests
python -m mypy
python -m build
pip-audit --skip-editable --progress-spinner off
```

CI runs these checks on Python 3.11, 3.12, 3.13, and 3.14. Dependency auditing excludes editable
workspace packages and audits installed non-editable dependencies.

## Telemetry contracts and privacy

- Keep instrumentation provider-neutral and keep exporters and vendor SDKs behind optional
  adapters. Do not make tracing or telemetry backends mandatory for contract consumers.
- Make instrumentation opt-in at data boundaries. Default telemetry must not contain prompts,
  completions, tool arguments/results, credentials, or raw provider errors.
- Prefer bounded attributes such as operation type and outcome. Never use user content, request
  identifiers, or other unbounded values as metric labels; they can cause cardinality growth and
  expose sensitive data.
- Document token and cost measurements as provider-reported or estimated, with units and known
  limits. Do not imply exact billing or complete token visibility without evidence.
- Keep context propagation and cancellation explicit. Avoid changing application behavior when
  exporters fail; specify whether export is synchronous, bounded, or best-effort.
- Test with in-memory/fake spans, metrics, and exporters. Live collectors and provider calls must
  remain opt-in. Include checks for redaction, bounded attributes, and exporter failure handling
  when those features are implemented.
- State which signals and attributes are actually emitted. A local in-memory assertion does not
  establish interoperability with a production collector.

## Release readiness

The project has not been published to PyPI. Before a release, compare documented signals to actual
implementation, run the full Python matrix, build and inspect wheel and source archive contents,
and review telemetry privacy and exporter compatibility. Do not advertise PyPI installation until
a published artifact is verified there.
