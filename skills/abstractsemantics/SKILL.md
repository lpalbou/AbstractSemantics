---
name: abstractsemantics
description: Use AbstractSemantics (import abstractsemantics), the AbstractFramework vocabulary registry, to load the shared predicate/entity-type/memory-relation ids, build the bounded KG-assertion JSON Schema for LLM structured outputs, and normalize extractor-emitted predicates at an ingestion boundary. Use when validating knowledge-graph assertions, building extraction schemas, checking memory-record edge predicates or their direction roles, or resolving the abstractsemantics:kg_assertion_schema_v0 $ref.
license: MIT
compatibility: Python 3.10+. No network, no storage; only dependency is PyYAML.
metadata:
  package-version: "0.0.6"
---

# Use AbstractSemantics

Purpose: the single vocabulary authority for AbstractFramework knowledge graphs and memory
records. It ships **definitions only** — allowed ids and a JSON Schema builder. It does not
store or query triples, run models, expand CURIEs into IRIs, or make network calls; storage
and querying belong to consumers such as AbstractMemory and AbstractRuntime.

## Install and verify

```bash
python -m pip install abstractsemantics
```

```python
from importlib.metadata import version
from abstractsemantics import load_semantics_registry
print(version("abstractsemantics"))
reg = load_semantics_registry()
assert reg.predicate_ids() and reg.entity_type_ids() and reg.memory_relation_ids()
```

Compare the printed version with `metadata.package-version` above; if they differ, the
installed version's docs win. A `ModuleNotFoundError` means the environment shadows or lacks
the package — install it (editable in a source checkout: `pip install -e ".[dev]"`).

## Mental model

- The registry declares **three disjoint vocabularies**: `predicates` and `entity_types`
  (CURIEs like `dcterms:hasPart`, feeding the KG-extraction structured-output enums) and
  `memory_relations` (plain words like `derived_from`, the validation set for memory-record
  edge writes). Memory words never appear in the KG enum, and vice versa.
- **One spelling per predicate at rest.** Aliases exist only at the model boundary: the schema
  builder may OFFER them (`include_predicate_aliases=True`), and `normalize_kg_predicate()`
  ACCEPTS them back to the canonical id before anything persists.
- `normalize_kg_predicate()` returns the canonical id, or **`None` for anything unknown** —
  refuse or label a `None`; never guess a meaning.
- Each memory relation carries `subject_role`/`object_role` (e.g. `supports`: `evidence` →
  `claim`) — the machine-readable edge direction writers validate against.
- The registry loads from packaged YAML by default, or from an explicit
  `load_semantics_registry(path)`. The `ABSTRACTSEMANTICS_REGISTRY_PATH` env var is
  deprecated (still honored, emits `DeprecationWarning`).
- Error contract: loading and schema building raise `ValueError` with the file named
  (`FileNotFoundError` for a bad env-var path); a valid registry loads with zero warnings.

## Capability map

- Load the registry: `load_semantics_registry(path=None) -> SemanticsRegistry` (fields
  `version`, `prefixes`, `predicates`, `entity_types`, `memory_relations`).
- Id sets: `reg.predicate_ids()`, `reg.entity_type_ids()`, `reg.memory_relation_ids()`,
  `reg.memory_record_predicate_ids()` (relations + `MEMORY_DIGEST_PREDICATE =
  "dcterms:abstract"` — the validation set for memory-record writes).
- Build the extraction schema: `build_kg_assertion_schema_v0(registry=None, *,
  include_predicate_aliases=False, max_assertions=12, min_assertions_when_nonempty=3,
  max_evidence_quote_len=160, max_original_context_len=280) -> dict`.
- Resolve the stable ref: `resolve_schema_ref({"$ref": KG_ASSERTION_SCHEMA_REF_V0})`
  (`"abstractsemantics:kg_assertion_schema_v0"`; returns `None` for unknown refs; always
  default arguments).
- Normalize a predicate: `normalize_kg_predicate(predicate, registry=None) -> str | None`;
  alias map `KG_PREDICATE_ALIAS_MAP_V0`, offered aliases `KG_PREDICATE_ALIASES_V0`.
- Not provided: triple storage or queries, CURIE→IRI expansion, cross-reference validation
  (`inverse`/`parent` are navigational hints), provider or model configuration. It writes no
  files and makes no network calls.

## Recipes

End-to-end extraction boundary (the main job):

```python
from abstractsemantics import build_kg_assertion_schema_v0, load_semantics_registry, normalize_kg_predicate

reg = load_semantics_registry()          # load ONCE; registry=None re-reads YAML per call
schema = build_kg_assertion_schema_v0(registry=reg, include_predicate_aliases=True)
# ... hand `schema` to the LLM as the structured-output contract, get `assertions` back ...
for a in assertions:
    canonical = normalize_kg_predicate(a["predicate"], reg)
    if canonical is None:
        continue                          # refuse or label unknown — never guess
    a["predicate"] = canonical            # one spelling at rest
```

Validate a memory-record edge and its direction:

```python
from abstractsemantics import load_semantics_registry

reg = load_semantics_registry()
allowed = reg.memory_record_predicate_ids()
rel = next(r for r in reg.memory_relations if r.id == "supports")
# rel.subject_role == "evidence", rel.object_role == "claim": subject supports object
assert "supports" in allowed and "dcterms:abstract" in allowed
```

Load a custom registry (held to the same validation rules as the shipped one):

```python
from pathlib import Path
from abstractsemantics import load_semantics_registry

reg = load_semantics_registry(Path("<ABSOLUTE_PATH>/semantics.yaml"))
```

## Rules and sharp edges

- Enabling `include_predicate_aliases=True` **obligates** calling
  `normalize_kg_predicate()` before persisting; skipping it silently mints a second spelling
  at rest. Keep aliases off unless you control the ingestion boundary.
- Build the schema and normalize against the **same registry object** — mixing a custom
  registry with the default one makes offered spellings fail normalization.
- Matching is whitespace-stripped then exact and case-sensitive (`Dcterms:hasPart` ≠
  `dcterms:hasPart`).
- In per-assertion loops always pass `registry=reg`; omitting it reloads the YAML from disk
  on every call.
- `memory_relations` validation is strict at load: malformed items, CURIE-shaped ids,
  collisions with `predicates` ids, missing roles, or duplicates all raise. Relation ids are
  additive-only (append-only journals record them permanently) — never rename or remove one.
- `max_assertions=0` means unbounded; negative bounds raise `ValueError`.

## When things fail

- `ValueError: Semantics registry has no predicates` — the `predicates` section is missing,
  empty, or every item was skipped as malformed (a `UserWarning` names the skip count).
- `ValueError: ... duplicate mapping key` — the YAML declares a section twice; merge the
  blocks.
- `ValueError: Semantics registry provided no entity type ids` — the schema builder needs
  entity types even though the loader does not; add an `entity_types` section.
- `normalize_kg_predicate()` returns `None` unexpectedly — check case/spelling, whether it is
  in `KG_PREDICATE_ALIAS_MAP_V0`, and that the canonical target exists in *your* registry.
- More: the troubleshooting page linked below.

## Go deeper

- [Getting started](https://raw.githubusercontent.com/lpalbou/AbstractSemantics/v0.0.6/docs/getting-started.md) — install, load, build, normalize.
- [Registry format](https://raw.githubusercontent.com/lpalbou/AbstractSemantics/v0.0.6/docs/registry.md) — YAML shape and every validation rule.
- [KG assertion JSON Schema](https://raw.githubusercontent.com/lpalbou/AbstractSemantics/v0.0.6/docs/schema.md) — builder contract and `$ref`.
- [API reference](https://raw.githubusercontent.com/lpalbou/AbstractSemantics/v0.0.6/docs/api.md) — the full public surface.
- [Troubleshooting](https://raw.githubusercontent.com/lpalbou/AbstractSemantics/v0.0.6/docs/troubleshooting.md) — every error message with cause and fix.
- [llms-full.txt](https://raw.githubusercontent.com/lpalbou/AbstractSemantics/v0.0.6/llms-full.txt) — the whole documentation corpus in one file.
