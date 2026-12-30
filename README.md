# AbstractSemantics (`abstractsemantics`)

[![PyPI](https://img.shields.io/pypi/v/abstractsemantics)](https://pypi.org/project/abstractsemantics/)
[![CI](https://github.com/lpalbou/AbstractSemantics/actions/workflows/ci.yml/badge.svg)](https://github.com/lpalbou/AbstractSemantics/actions/workflows/ci.yml)
[![Python](https://img.shields.io/pypi/pyversions/abstractsemantics)](https://pypi.org/project/abstractsemantics/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Central, editable semantics registry (predicates + entity types) for AbstractFramework, with helpers to build a compact JSON Schema for knowledge-graph (KG) assertion structured outputs.

**What's new in 0.0.6:** stricter `memory_relations` validation, clearer loader errors, deprecation of the registry-path environment variable, and an installable agent skill — see [CHANGELOG.md](CHANGELOG.md).

This package intentionally contains **definitions**, not storage:
- prefix mappings (CURIE namespaces)
- predicate allowlists (optional inverse pointers)
- entity-type allowlists
- memory-relation declarations (plain-word edge vocabulary with direction roles)

## AbstractFramework ecosystem

`abstractsemantics` is a small, standalone building block within the wider AbstractFramework ecosystem:

- **AbstractFramework** (umbrella): https://github.com/lpalbou/AbstractFramework
- **AbstractCore** (core primitives/contracts): https://github.com/lpalbou/abstractcore
- **AbstractRuntime** (execution + ingestion boundary): https://github.com/lpalbou/abstractruntime

In practice, this repo provides the shared **allowed ids** (predicates, entity types, and memory relations) and a small JSON Schema helper that downstream components (including runtimes) can use for validation and structured outputs.

## Status

Small, dependency-light package (only PyYAML) with a tiny public API:
- the default registry is shipped as package data (`abstractsemantics/semantics.yaml`; in this repo: `src/abstractsemantics/semantics.yaml`)
- the loader returns immutable dataclasses (`SemanticsRegistry`)
- the v0 schema builder produces a deterministic JSON Schema dict
- `normalize_kg_predicate()` maps extractor-emitted predicates to canonical ids at your ingestion boundary

This package makes no network calls and does not store/query data (see `src/abstractsemantics/registry.py` and `src/abstractsemantics/schema.py`).

## Install

From PyPI:

```bash
pip install abstractsemantics
```

From source (editable, with test deps):

```bash
pip install -e ".[dev]"
```

Requires Python `>=3.10` (see `pyproject.toml`).

For framework-wide dependency manifests, the no-op compatibility extras
`abstractsemantics[apple]`, `abstractsemantics[gpu]`,
`abstractsemantics[all-apple]`, and `abstractsemantics[all-gpu]` are available.
They do not add dependencies because this package owns semantics definitions,
not hardware runtimes.

## Quickstart

Load the default registry and build the v0 structured-output schema:

```python
from abstractsemantics import load_semantics_registry, build_kg_assertion_schema_v0

reg = load_semantics_registry()
print(len(reg.predicates), len(reg.entity_types))

schema = build_kg_assertion_schema_v0(registry=reg, include_predicate_aliases=True)
```

Read the memory-relation vocabulary and the validation set for memory-record writes:

```python
from abstractsemantics import load_semantics_registry

reg = load_semantics_registry()
print(sorted(reg.memory_relation_ids()))
print(sorted(reg.memory_record_predicate_ids()))

supports = next(r for r in reg.memory_relations if r.id == "supports")
print(supports.subject_role, "->", supports.object_role)  # evidence -> claim
```

Normalize an extractor-emitted predicate before persisting it:

```python
from abstractsemantics import normalize_kg_predicate

normalize_kg_predicate("schema:hasPart", registry=reg)  # 'dcterms:hasPart'
normalize_kg_predicate("something:invented", registry=reg)  # None
```

Resolve a stable `$ref` (useful when a downstream system stores schema references rather than full dicts):

```python
from abstractsemantics import KG_ASSERTION_SCHEMA_REF_V0, resolve_schema_ref

schema = resolve_schema_ref({"$ref": KG_ASSERTION_SCHEMA_REF_V0})
assert isinstance(schema, dict)
```

Use a custom registry YAML (must exist on disk):

```python
from pathlib import Path
from abstractsemantics import load_semantics_registry

reg = load_semantics_registry(Path("/absolute/path/to/semantics.yaml"))
```

The `ABSTRACTSEMANTICS_REGISTRY_PATH` environment variable is still honored
when no explicit path is passed, but it is **deprecated** and emits a
`DeprecationWarning`: pass the path explicitly — environment variables are
for credentials, not configuration.

Note: `load_semantics_registry()` only requires at least 1 predicate, but `build_kg_assertion_schema_v0()` requires both predicate ids **and** entity-type ids (it raises `ValueError` if `entity_types` is empty).

## Diagram (registry → schema → consumers)

```mermaid
flowchart LR
  YAML["src/abstractsemantics/semantics.yaml"] --> Loader["load_semantics_registry()"]
  Loader --> Reg["SemanticsRegistry"]
  Reg --> Builder["build_kg_assertion_schema_v0()"]
  Builder --> Schema["JSON Schema dict"]
  Schema --> Consumers["AbstractRuntime / other consumers"]
```

## Intended consumers (external)

Typical consumers include:
- AbstractRuntime (ingestion-boundary validation and structured-output contracts)
- authoring tools/UIs (dropdowns and semantic pickers backed by the registry)
- ingestion pipelines and storage/query layers that want a shared, explicit allowlist of ids

## For AI agents

If you are an AI agent, you can register and use our agent skill
[`abstractsemantics`](https://github.com/lpalbou/AbstractSemantics/tree/v0.0.6/skills/abstractsemantics)
to become an expert on this package. Install it by copying the
`skills/abstractsemantics/` folder of the version you use into your agent's skills directory
(for example `~/.claude/skills` for Claude Code; see your agent's documentation for its skills
directory):

```bash
SKILLS_DIR=~/.claude/skills
tmp="$(mktemp -d)"
git clone --depth 1 --branch v0.0.6 https://github.com/lpalbou/AbstractSemantics.git "$tmp" \
  && mkdir -p "$SKILLS_DIR" && cp -R "$tmp/skills/abstractsemantics" "$SKILLS_DIR/" \
  && echo "installed: $SKILLS_DIR/abstractsemantics"
rm -rf "$tmp"
```

## Documentation

Start with:
- `docs/getting-started.md` (recommended entrypoint)
- `docs/README.md` (documentation index)
- `docs/architecture.md` (what exists in this repo, with diagrams)
- `docs/registry.md` (registry YAML format)
- `docs/schema.md` (KG assertion JSON Schema + `$ref`)
- `docs/api.md` (public API surface)
- `docs/faq.md` (common questions)
- `docs/troubleshooting.md` (symptoms, causes, and fixes)

## Project

- Changelog: `CHANGELOG.md`
- Contributing: `CONTRIBUTING.md`
- Code of conduct: `CODE_OF_CONDUCT.md`
- Security: `SECURITY.md`
- Acknowledgments: `ACKNOWLEDGMENTS.md`

## License

MIT (see `LICENSE`).
