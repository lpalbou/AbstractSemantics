# Documentation

> This folder documents the `abstractsemantics` Python package: what it is, how the registry works, and how to use the v0 JSON Schema helpers.

## Quick links

- [Project README](../README.md): install + quickstart
- [Getting started](getting-started.md): install, load registry, build schema, `$ref` resolution
- [API reference](api.md): public API surface (what `abstractsemantics.__init__` exports)
- [Architecture](architecture.md): components, data flow, and diagrams
- [Registry format](registry.md): YAML shape, section rules, and loader behavior
- [KG assertion JSON Schema](schema.md): schema builder and `$ref` resolver
- [FAQ](faq.md): common questions and design boundaries
- [Troubleshooting](troubleshooting.md): symptoms, causes, and fixes
- [Development](development.md): tests, builds, release checklist
- [Agent skill](../skills/abstractsemantics/SKILL.md): installable operating guide that teaches AI agents to use this package

## I want to…

- **Load the default registry** or a custom one via `load_semantics_registry(path)`: see [Getting started](getting-started.md).
- **Edit/extend the YAML registry** (ids, labels, inverses, parents): see [Registry format](registry.md).
- **Use the memory-relation vocabulary** (plain-word edge ids and their direction roles): see [Registry format](registry.md) and [Getting started](getting-started.md).
- **Build a bounded “KG assertion” JSON Schema** for structured outputs: see [KG assertion JSON Schema](schema.md).
- **Normalize an extractor-emitted predicate** before persisting it: see [Getting started](getting-started.md) and [API reference](api.md).
- **Resolve a stable `$ref`** like `abstractsemantics:kg_assertion_schema_v0`: see [Getting started](getting-started.md) and [KG assertion JSON Schema](schema.md).
- **Understand how this fits in AbstractFramework** (and what it does *not* do): see [Architecture](architecture.md).
- **Fix a registry that will not load**: see [Troubleshooting](troubleshooting.md).

## AbstractFramework ecosystem

`abstractsemantics` is designed to be a small, reusable component within AbstractFramework:

- AbstractFramework: https://github.com/lpalbou/AbstractFramework
- AbstractCore: https://github.com/lpalbou/abstractcore
- AbstractRuntime: https://github.com/lpalbou/abstractruntime

This repo ships the definitions (registry ids) and a schema helper; integration happens in downstream systems (runtimes, UIs, ingestion pipelines).

## Project docs

- [Changelog](../CHANGELOG.md)
- [Contributing](../CONTRIBUTING.md)
- [Code of conduct](../CODE_OF_CONDUCT.md)
- [Security policy](../SECURITY.md)
- [Acknowledgments](../ACKNOWLEDGMENTS.md)
- [License](../LICENSE)

## Source of truth (code)

- Default registry: [`src/abstractsemantics/semantics.yaml`](../src/abstractsemantics/semantics.yaml)
- Loader implementation: [`src/abstractsemantics/registry.py`](../src/abstractsemantics/registry.py)
- Schema builder: [`src/abstractsemantics/schema.py`](../src/abstractsemantics/schema.py)
