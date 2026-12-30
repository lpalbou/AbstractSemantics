# KG assertion JSON Schema (v0)

> `abstractsemantics` includes a small helper to build a compact JSON Schema dict intended for LLM structured outputs in knowledge-extraction workflows (knowledge-graph “assertions”).

## Stable schema reference (`$ref`)

`src/abstractsemantics/schema.py` defines a stable reference string:

- `KG_ASSERTION_SCHEMA_REF_V0 = "abstractsemantics:kg_assertion_schema_v0"`

`resolve_schema_ref()` accepts a dict like `{"$ref": KG_ASSERTION_SCHEMA_REF_V0}` and returns the concrete JSON Schema dict (or `None` if unsupported).

Note: `resolve_schema_ref()` resolves to `build_kg_assertion_schema_v0()` with its **default arguments** (so predicate aliases are disabled unless you build the schema directly).

## Building the schema directly

```python
from abstractsemantics import build_kg_assertion_schema_v0, load_semantics_registry

reg = load_semantics_registry()
schema = build_kg_assertion_schema_v0(registry=reg, include_predicate_aliases=True)
```

## Tuning output constraints

The schema is designed to be bounded by default. You can tune limits via function arguments:

```python
from abstractsemantics import build_kg_assertion_schema_v0

schema = build_kg_assertion_schema_v0(
    include_predicate_aliases=False,
    max_assertions=20,
    min_assertions_when_nonempty=1,
    max_evidence_quote_len=200,
    max_original_context_len=400,
)
```

### What it enforces (grounded in code)

`build_kg_assertion_schema_v0()`:

- restricts `predicate` to `registry.predicates[*].id` (and optionally a small alias list: `KG_PREDICATE_ALIASES_V0`, derived from the keys of the alias→canonical map `KG_PREDICATE_ALIAS_MAP_V0`)
- restricts `attributes.subject_type` and `attributes.object_type` to `registry.entity_types[*].id`
- requires each assertion to include:
  - `subject`, `predicate`, `object`
  - `attributes.evidence_quote` (short verbatim snippet)
- bounds evidence fields with `maxLength` (see `max_evidence_quote_len` and `max_original_context_len`)
- optionally bounds the number of assertions:
  - `max_assertions` via `maxItems` — `max_assertions=0` means **unbounded** (no `maxItems` is emitted)
  - if `min_assertions_when_nonempty > 0`, the schema allows either an empty list OR at least N assertions (an `anyOf` guard)
- rejects **negative** bounds with `ValueError` — a negative cap silently becoming "no cap" is the dangerous coercion direction, and negative `maxLength` is invalid JSON Schema

If the registry has no predicate ids or no entity-type ids, it raises `ValueError`.

## Normalizing aliases at the ingestion boundary

If you enable `include_predicate_aliases=True`, normalize every
extractor-emitted predicate before persisting (one spelling per predicate at
rest):

```python
from abstractsemantics import load_semantics_registry, normalize_kg_predicate

reg = load_semantics_registry()  # load ONCE — registry=None re-reads the YAML per call
for assertion in assertions:
    canonical = normalize_kg_predicate(assertion["predicate"], reg)
    if canonical is None:
        ...  # refuse loudly or store as labeled-unknown — never guess a meaning
    else:
        assertion["predicate"] = canonical
```

`normalize_kg_predicate()` passes canonical registry ids through, maps known
aliases via `KG_PREDICATE_ALIAS_MAP_V0`, and returns `None` for everything
else. Matching is whitespace-stripped then exact (case-sensitive — CURIEs
are case-sensitive; folding would guess). Only aliases with a determinate
canonical mapping are offered in the enum, so every spelling the schema
offers is guaranteed to normalize.

## Schema shape (high level)

The returned object schema has the shape:

- `{ "assertions": [ { subject, predicate, object, confidence?, valid_from?, ... , attributes: {...} } ] }`

## Example outputs

Empty (no high-confidence facts):

```json
{ "assertions": [] }
```

Non-empty (default schema requires at least 3 assertions when not empty):

```json
{
  "assertions": [
    {
      "subject": "Alice",
      "predicate": "schema:knowsAbout",
      "object": "Linear algebra",
      "confidence": 0.8,
      "attributes": {
        "subject_type": "schema:Person",
        "object_type": "skos:Concept",
        "evidence_quote": "Alice knows about linear algebra."
      }
    },
    {
      "subject": "Paper X",
      "predicate": "dcterms:creator",
      "object": "Alice",
      "attributes": { "evidence_quote": "Alice wrote Paper X." }
    },
    {
      "subject": "Paper X",
      "predicate": "dcterms:title",
      "object": "Paper X",
      "attributes": { "evidence_quote": "The title is Paper X." }
    }
  ]
}
```

See `src/abstractsemantics/schema.py` for the authoritative dict.

## Related docs

- [Getting started](getting-started.md)
- [Registry format](registry.md)
- [FAQ](faq.md)
- [API reference](api.md)
