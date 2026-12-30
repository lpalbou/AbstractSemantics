# FAQ

## What is `abstractsemantics`?

`abstractsemantics` is a small Python package that:

- ships a YAML semantics registry with three vocabularies: `predicates` and `entity_types` (CURIEs, feeding the KG-extraction structured-output enums) and `memory_relations` (plain words, the validation set for memory-record edge writes)
- provides helpers to build a compact JSON Schema dict for knowledge-graph (KG) assertion structured outputs, plus `normalize_kg_predicate()` for the ingestion boundary

Start with [Getting started](getting-started.md).

## How does this relate to AbstractFramework / AbstractCore / AbstractRuntime?

This repo is intended to be a shared “definitions” component inside the AbstractFramework ecosystem:

- AbstractFramework: https://github.com/lpalbou/AbstractFramework
- AbstractCore: https://github.com/lpalbou/abstractcore
- AbstractRuntime: https://github.com/lpalbou/abstractruntime

`abstractsemantics` provides the allowed ids (predicates, entity types, and memory relations) and a small JSON Schema helper. Downstream systems (for example, at the ingestion boundary) can use those definitions to validate and normalize structured outputs.

See [Architecture](architecture.md).

## Does this package store/query a knowledge graph?

No. It only provides **definitions** (allowlists and prefixes) and helper utilities. Storage, indexing, and querying belong in downstream systems.

See [Architecture](architecture.md).

## Where is the default semantics registry? How is it loaded?

The default registry is packaged next to the module as `abstractsemantics/semantics.yaml` (in this repo: `src/abstractsemantics/semantics.yaml`).

The loader resolves it via `resolve_semantics_registry_path()` in `src/abstractsemantics/registry.py`:
- if an explicit `path` is passed to `load_semantics_registry()`, it loads that path
- if the deprecated `ABSTRACTSEMANTICS_REGISTRY_PATH` env var is set (and no explicit path was passed), it loads that path with a `DeprecationWarning`
- otherwise it loads `semantics.yaml` next to `registry.py`

See [Registry format](registry.md).

## How do I use a custom registry file?

Pass an explicit `path`:

```python
from pathlib import Path
from abstractsemantics import load_semantics_registry

reg = load_semantics_registry(Path("/absolute/path/to/semantics.yaml"))
```

The `ABSTRACTSEMANTICS_REGISTRY_PATH` environment variable still works when no
explicit path is passed, but it is **deprecated** (env vars are for
credentials, not configuration) and emits a `DeprecationWarning`.

See [Getting started](getting-started.md).

## What does the registry loader validate?

`load_semantics_registry()` applies two standards (see `src/abstractsemantics/registry.py`):

- duplicate YAML mapping keys fail the load (a pasted second `predicates:` block would otherwise silently replace the vocabulary)
- `predicates` / `entity_types` are lenient: malformed items are skipped with one warning per section, and duplicate ids keep the first occurrence with a warning
- `memory_relations` is strict: a malformed item, a CURIE-shaped id, a collision with a `predicates` id, a missing `subject_role`/`object_role`, or a duplicate id fails the load
- it requires **at least one** valid predicate id (otherwise it raises `ValueError`)
- it does **not** validate cross-references (`inverse`, `parent`)
- it does **not** expand CURIEs into full IRIs (prefixes are loaded but not applied)

A valid registry loads with no warnings. See [Registry format](registry.md).

## Why does `build_kg_assertion_schema_v0()` raise “no entity type ids”?

`build_kg_assertion_schema_v0()` requires both:

- at least one predicate id (`predicates[*].id`)
- at least one entity-type id (`entity_types[*].id`)

If your registry has an empty or missing `entity_types` list, the schema builder raises `ValueError` (see `src/abstractsemantics/schema.py`).

See [KG assertion JSON Schema](schema.md).

## What are “predicate aliases” and should I enable them?

`src/abstractsemantics/schema.py` defines a small alias→canonical map
(`KG_PREDICATE_ALIAS_MAP_V0`) for predicate spellings that LLMs often emit by
default; the offered alias list (`KG_PREDICATE_ALIASES_V0`) is derived from
its keys.

- aliases are **not** part of the canonical registry YAML
- enabling aliases (`include_predicate_aliases=True`) makes the schema accept those additional spellings
- if you enable aliases, you **must** normalize at your ingestion boundary
  with `normalize_kg_predicate()` before persisting — one spelling per
  predicate at rest; it passes canonical ids through, maps known aliases,
  and returns `None` for anything else (refuse or label; never guess)
- only aliases with a determinate canonical mapping are offered — ambiguous
  or invented spellings are deliberately absent

See [KG assertion JSON Schema](schema.md).

## Why doesn’t `$ref` resolution include predicate aliases?

`resolve_schema_ref()` resolves `KG_ASSERTION_SCHEMA_REF_V0` by calling `build_kg_assertion_schema_v0()` with default arguments, where `include_predicate_aliases` defaults to `False`.

If you need aliases or custom bounds, build the schema directly.

See [Getting started](getting-started.md) and [KG assertion JSON Schema](schema.md).

## How do I tune schema limits (max assertions, evidence length)?

Use the builder arguments in `build_kg_assertion_schema_v0()`:

```python
from abstractsemantics import build_kg_assertion_schema_v0

schema = build_kg_assertion_schema_v0(
    max_assertions=20,
    min_assertions_when_nonempty=1,
    max_evidence_quote_len=200,
    max_original_context_len=400,
)
```

See [KG assertion JSON Schema](schema.md).

## How do I quickly validate a custom registry in CI?

One simple check is to load the registry and build the KG schema:

```python
from pathlib import Path
from abstractsemantics import load_semantics_registry, build_kg_assertion_schema_v0

reg = load_semantics_registry(Path("path/to/semantics.yaml"))
build_kg_assertion_schema_v0(registry=reg)
```

This will fail fast if required ids are missing.

## Why does `pytest` fail with `ModuleNotFoundError: abstractsemantics`?

If you’re running tests against the source tree, install the package in your environment first:

```bash
pip install -e ".[dev]"
pytest
```

See [Development](development.md).

## How do I regenerate `llms-full.txt`?

`llms-full.txt` is generated from `llms.txt` by `scripts/generate_llms_full.py` (it embeds the contents of all repository-local links in the manifest; external links are not embedded):

```bash
python scripts/generate_llms_full.py
```

See [Development](development.md).

## Where should I report security vulnerabilities?

Please follow the responsible disclosure guidance in [`SECURITY.md`](../SECURITY.md).
