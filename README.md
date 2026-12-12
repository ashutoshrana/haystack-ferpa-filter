# ferpa-haystack

> Authorization behavior and upgrade guidance: see [migration and verification notes](MIGRATION.md).

[![PyPI](https://img.shields.io/pypi/v/ferpa-haystack.svg)](https://pypi.org/project/ferpa-haystack/)
[![Python](https://img.shields.io/pypi/pyversions/ferpa-haystack.svg)](https://pypi.org/project/ferpa-haystack/)
[![Tests](https://github.com/ashutoshrana/haystack-ferpa-filter/actions/workflows/ci.yml/badge.svg)](https://github.com/ashutoshrana/haystack-ferpa-filter/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Downloads](https://img.shields.io/pypi/dm/ferpa-haystack.svg)](https://pypi.org/project/ferpa-haystack/)

**Haystack components that filter retrieved documents by student identity, institution and authorized category before prompt construction.**

Use this package when building a Haystack advising or student-services assistant that needs to restrict retrieved records. `FERPAMetadataFilter` accepts a list of Haystack `Document` objects and returns `documents` plus a `disclosure_record`; your application forwards the documents and persists the audit record. The [quick start](#quick-start) needs no model API key.

**Repository and package names:** this is the maintained source repository, `haystack-ferpa-filter`; install the PyPI distribution `ferpa-haystack`. The older [ferpa-haystack repository](https://github.com/ashutoshrana/ferpa-haystack) is a legacy migration pointer. For framework-independent policies and a wider adapter collection, see [enterprise-rag-patterns](https://github.com/ashutoshrana/enterprise-rag-patterns). The [portfolio guide](https://github.com/ashutoshrana/ashutoshrana/blob/main/PROJECT_GUIDE.md) helps choose between them.

**Limits:** the application must authenticate users, supply trusted scopes and metadata, and connect only filtered documents to its prompt builder. Public classification must come from trusted ingestion. Audit output must be stored by the caller. These components implement retrieval controls; they do not establish legal compliance, authenticate users or erase source records from a document store.

**Not using Haystack?** Use [enterprise-rag-patterns](https://github.com/ashutoshrana/enterprise-rag-patterns) instead. Its framework-independent `FERPAContextPolicy.filter_retrieved_documents` filters plain document dictionaries by the same student, institution and category scope, so it can sit after any retriever whose results you can map to dictionaries (see its [quick start](https://github.com/ashutoshrana/enterprise-rag-patterns#quick-start)).

## Why import a tested gate instead of hand-rolling one

The [retrieval-boundary benchmark](benchmarks/retrieval_boundary.py) runs a real in-memory BM25 retriever → filter → prompt builder → recording generator over a [9-record synthetic fixture](benchmarks/retrieval_cases.json) for one student scope: 2 records are permitted (`allowed`, `public`) and 7 are seeded canaries (wrong student, wrong institution, wrong category, missing metadata, malformed ID, conflicting public label, null identity with a public label). Synchronous results, Haystack 3.6.0 / Python 3.13:

| Path | Records reaching the prompt | Unauthorized records | Authorized recall |
|------|----------------------------:|---------------------:|------------------:|
| Retriever only (deliberate bypass) | 9 | 7 | 1.0 |
| Haystack native attribute filter only | 3 | 1 (`null-public`) | 1.0 |
| `FERPAMetadataFilter` | 2 | 0 | 1.0 |
| Native filter + `FERPAMetadataFilter` | 2 | 0 | 1.0 |

The native-filter row reflects the chosen baseline predicate (null comparisons also match absent identity fields); it does not claim Haystack cannot implement authorization. A gate placed after a tight `top_k` can also leave the prompt empty: in the [fixed-budget utility benchmark](benchmarks/retrieval_utility.py), the gate alone returned 0.0 end-to-end authorized recall at `top_k` 1 and 2 and 1.0 at 4, so combine it with a native pre-filter (0.5, 1.0 and 1.0). Both studies are synthetic single-fixture diagnostics, not production recall or performance evidence; [reproduce them](#run-the-tutorial-and-boundary-benchmark) from a checkout.

---

## The Problem

Standard Haystack pipelines retrieve documents and pass them directly to the LLM with no enforcement of who is allowed to see what. In higher-education deployments, this creates a structural FERPA compliance gap: a student advising chatbot may return another student's academic record, financial aid details, or disciplinary history in response to a query.

This component adds identity and category checks between your retriever and prompt builder; bypassing that path bypasses its protection.

---

## Architecture

```
Haystack Pipeline
     │
     ▼
InMemoryEmbeddingRetriever (or any retriever)
     │  documents (all retrieved)
     ▼
FERPAMetadataFilter
     │  Layer 1: Identity pre-filter (student_id + institution_id)
     │  Layer 2: Category authorization (academic_record, financial_aid, ...)
     │
     ├── documents ──────────────► LLM (only authorized records)
     └── disclosure_record ──────► Audit log (34 CFR § 99.32)
```

**Missing private metadata is denied.** Shared documents must explicitly carry `classification="public"` and omit both identity keys. See [migration notes](MIGRATION.md) before upgrading older pipelines.

---

## Installation

```bash
pip install 'ferpa-haystack>=0.4.0'
```

---

Development tooling requires Python 3.11+; the core install remains Python 3.10+. Use the release floor to prevent backtracking to an older package with different support/security contracts:

```bash
pip install 'ferpa-haystack[dev]>=0.4.0'
```

**Python support:** core Python 3.10+; the `dev` extra requires Python 3.11+ for patched development tooling. See [migration notes](MIGRATION.md).

**Runtime qualification:** core Python 3.10 compatibility is separate from security maintenance and optional SDK coverage. For production, use a security-maintained Python release at its latest patch level (3.11+) within the qualified SDK matrix. Native SDK jobs qualify Python 3.10/3.12 separately from newer-interpreter core tests. The component minimum is Haystack 2.3.1; full native asynchronous prompt pipelines are qualified from 2.20.0. See [0.4.0 release notes](CHANGELOG.md#040--2026-11-02) and [CI configuration](.github/workflows/ci.yml).

**Boundary upgrade:** omitted/None/empty category grants deny private categories; intentionally unrestricted access requires `unrestricted_categories=True`. Review [migration guidance](MIGRATION.md) before loading legacy pipelines or upgrading caller policy mappings.

## Quick Start

```python
from haystack import Document
from haystack_integrations.components.filters.ferpa_filter import FERPAMetadataFilter

ferpa_filter = FERPAMetadataFilter(
    student_id="stu_001",
    institution_id="univ_abc",
    authorized_categories=["academic_record"],
    requesting_user_id="advisor_007",
)
documents = [
    Document(content="GPA: 3.85", meta={"student_id": "stu_001",
        "institution_id": "univ_abc", "category": "academic_record"}),
    Document(content="Another student's record", meta={"student_id": "stu_002",
        "institution_id": "univ_abc", "category": "academic_record"}),
    Document(content="Graduation requires 120 credits",
        meta={"classification": "public"}),
]
result = ferpa_filter.run(documents=documents)
assert [doc.content for doc in result["documents"]] == [
    "GPA: 3.85", "Graduation requires 120 credits",
]
audit_record = result["disclosure_record"]  # Persist in your audit system.
```

For a full pipeline, connect `retriever.documents` → `ferpa_filter.documents` → `prompt.documents`, then `prompt.prompt` → `llm.prompt`. A text generator consumes the built prompt, not a `documents` input. The [real SDK authorization tests](integration_tests/test_authorization.py) demonstrate pipeline wiring, async execution and serialization without live model calls. See [configuration](#configuration), [component summary](#component-summary) and [migration notes](MIGRATION.md) for additional components and scope rules.

---

## Run the tutorial and boundary benchmark

From a checkout of this repository, install the package with `pip install -e .` and run:

```bash
HAYSTACK_TELEMETRY_ENABLED=false python examples/basic_usage.py
HAYSTACK_TELEMETRY_ENABLED=false python -m benchmarks.retrieval_boundary --repeats 5 > boundary-results.json
# Optional corpus-size experiments; these use actual in-memory BM25 retrieval.
HAYSTACK_TELEMETRY_ENABLED=false python -m benchmarks.retrieval_boundary --corpus-size 1000 --repeats 5
HAYSTACK_TELEMETRY_ENABLED=false python -m benchmarks.retrieval_boundary --corpus-size 10000 --repeats 5
```

The [no-key tutorial](examples/basic_usage.py) runs retrieval → optional filter → prompt builder → recording generator. It records model input, without calling a model or claiming answer quality. The [synthetic fixture](benchmarks/retrieval_cases.json) supplies explicit permitted IDs and unauthorized canaries.

Four paths compare native attribute filters, this package's final gate, both together, and a deliberate bypass. The native baseline's null comparisons also match absent identity fields, so its `null-public` record exposes a documented difference from this package's stricter public-classification rule. This is a property of the chosen baseline predicate, not a claim that Haystack cannot implement authorization. Both protected paths must exclude unauthorized IDs **and content**; every bypass run must expose a seeded canary or the benchmark fails.

JSON reports fixture hash, dependency versions, environment, corpus size, candidate counts, authorized recall, unauthorized IDs/counts, raw timings and p50/p95. Timings cover pipeline execution after one warm-up; async timings include event-loop startup. Small synthetic samples are diagnostics, not production performance evidence. Store/pipeline construction is excluded. Keep the report's versions and fixture hash when comparing runs.

The [pipeline tests](integration_tests/test_pipeline_boundary.py) cover sync/async prompts and rechecking a reused candidate list after an application supplies a new grant snapshot. They do not claim provider-cache invalidation, external permission synchronization or immediate distributed revocation. Haystack 2.20 uses `AsyncPipeline`; Haystack 3.1 uses `Pipeline.run_async`, selected by capability.

### Fixed-budget retrieval utility

Run the separate [utility benchmark](benchmarks/retrieval_utility.py) to see how a policy gate can keep a prompt clean while a tight retrieval budget leaves it with no authorized relevant material:

```bash
HAYSTACK_TELEMETRY_ENABLED=false python -m benchmarks.retrieval_utility --top-k 1 2 4
```

The same synthetic corpus, query and candidate budget apply to each path. End-to-end authorized recall divides the number of authorized relevant IDs in the actual prompt by the total eligible relevant IDs in the corpus. Candidate retention uses the eligible relevant IDs returned by the retriever as its denominator; it is reported as `null` when no eligible candidates were returned. Restricted prompt IDs or content are checked separately. This is an offline, sync-only BM25 study of one fixture, not a measurement of production recall or model output. The original boundary benchmark remains the full-fixture safety check.

---

## Filtering Layers

### Layer 1 — Identity Pre-Filter

Documents are matched against `student_id` and `institution_id` metadata fields.

| Document metadata | Outcome |
|-------------------|---------|
| Explicit `classification="public"`, neither identity key present | **Pass** — trusted shared content |
| Both identity fields match configured scope | **Continue to Layer 2** |
| Missing, malformed or mismatched private identity fields | **Blocked** |

### Layer 2 — Category Authorization

Private documents must carry a non-empty category string. The document's `category` must be in the trusted grant collection unless `unrestricted_categories=True` is explicit. Omitted, None and empty collections deny private records.

```python
# Only academic records and financial aid — disciplinary records are blocked
FERPAMetadataFilter(
    student_id="stu_001",
    institution_id="univ_abc",
    authorized_categories=["academic_record", "financial_aid"],
    # "disciplinary" is blocked even if identity matches
)
```

---

## Audit Record (34 CFR § 99.32)

Every call to `run()` produces a `FERPADisclosureRecord` regardless of how many documents are authorized:

```python
@dataclass
class FERPADisclosureRecord:
    student_id: str
    institution_id: str
    requesting_user_id: str
    disclosed_at: datetime          # UTC timestamp
    total_retrieved: int            # documents from retriever
    total_disclosed: int            # documents that passed filtering
    categories_disclosed: list[str] # record categories in result
    pipeline_context: str           # pipeline/workflow label
```

The returned record contains identifiers and is intended for a restricted audit
store. Ordinary component logs contain counts and an opaque correlation ID,
not the audit record. Configure access control, retention and a dedicated
non-propagating handler before explicitly logging the sensitive record:

```python
import logging
compliance_logger = logging.getLogger("ferpa.audit")
compliance_logger.propagate = False
# Attach your restricted audit handler before emitting this record.
compliance_logger.info(result["ferpa_filter"]["disclosure_record"].to_log_entry())
```

---

## Configuration

```python
FERPAMetadataFilter(
    student_id="stu_001",
    institution_id="univ_abc",
    authorized_categories=["academic_record"],   # empty denies private categories
    requesting_user_id="advisor_007",            # recorded in audit log
    student_id_field="student_id",               # custom meta key
    institution_id_field="institution_id",       # custom meta key
    category_field="category",                   # custom meta key
    pipeline_context="advising_pipeline",        # audit label
    raise_on_violation=False,                    # True = raise PermissionError
)
```

---

## Custom Field Names

If your document store uses different metadata keys:

```python
FERPAMetadataFilter(
    student_id="stu_001",
    institution_id="univ_abc",
    student_id_field="learner_id",        # your custom key
    institution_id_field="campus_code",   # your custom key
    category_field="record_type",         # your custom key
)
```

---

## Pipeline Serialization

The component is fully serializable for YAML/JSON pipeline storage:

```python
pipeline.to_yaml("advising_pipeline.yaml")
pipeline_restored = Pipeline.from_yaml("advising_pipeline.yaml")
```

---

## GDPR Art. 17 Right-to-Erasure Filter

The `GDPRRightToErasureFilter` component intercepts documents from data subjects who have exercised their GDPR Article 17 right to erasure. Because embedding vectors are not trivially invertible, full deletion requires a vector store re-index — this filter enforces erasure **during the gap** between the erasure request and the completed rebuild.

```python
from haystack import Pipeline
from haystack_integrations.components.filters.ferpa_filter import (
    GDPRRightToErasureFilter,
    ErasureTombstone,
)

tombstone = ErasureTombstone(initial_subjects={"subject_789"})

erasure_filter = GDPRRightToErasureFilter(
    subject_id_field="data_subject_id",
    tombstone=tombstone,
    pipeline_context="student_rag",
)

pipeline = Pipeline()
pipeline.add_component("retriever", my_retriever)
pipeline.add_component("erasure_filter", erasure_filter)
pipeline.connect("retriever.documents", "erasure_filter.documents")

result = pipeline.run({"retriever": {"query_embedding": emb}})

# Erased subject's documents removed from context
docs = result["erasure_filter"]["documents"]

# GDPR Art. 17(3) audit records — log to compliance system
for record in result["erasure_filter"]["erasure_audit"]:
    print(record.to_log_entry())
    # "[GDPR_ERASURE_FILTER] Intercepted 2 document(s) for erased subject='subject_789' ..."
```

When an Art. 17(3) exception applies (legal obligation, legal claims, public interest, freedom of expression), pass it via `erasure_exception`:

```python
from haystack_integrations.components.filters.ferpa_filter import ErasureException

GDPRRightToErasureFilter(
    subject_id_field="data_subject_id",
    tombstone=tombstone,
    erasure_exception=ErasureException.LEGAL_CLAIMS,  # Art. 17(3)(e)
)
```

---

## Multi-Institution FERPA Filter (§ 99.34)

The `MultiTenantFERPAFilter` supports consortium RAG pipelines where a single retrieval spans documents from multiple institutions. Each institution's documents are filtered independently against that institution's authorization scope.

Cross-institution disclosure requires an explicit FERPA basis: § 99.31(a)(6)(i) (directory information to other schools) or § 99.34 (officials of other schools).

```python
from haystack import Pipeline
from haystack_integrations.components.filters.ferpa_filter import (
    MultiTenantFERPAFilter,
    TenantAuthorization,
)

multi_filter = MultiTenantFERPAFilter(
    student_id="stu_001",
    tenant_authorizations={
        "inst_abc": TenantAuthorization(
            institution_id="inst_abc",
            authorized_categories=frozenset(["academic_record"]),
            requestor_id="advisor_007",
        ),
        "inst_xyz": TenantAuthorization(
            institution_id="inst_xyz",
            authorized_categories=frozenset(["transcript"]),
            requestor_id="transfer_office",
            cross_institution_basis="§99.34",  # FERPA cross-institution basis required
        ),
    },
    cross_institution_mode=True,
    home_institution_id="inst_abc",
    pipeline_context="transfer_evaluation",
)

pipeline = Pipeline()
pipeline.add_component("retriever", my_retriever)
pipeline.add_component("ferpa_filter", multi_filter)
pipeline.connect("retriever.documents", "ferpa_filter.documents")

result = pipeline.run({"retriever": {"query_embedding": emb}})

# Per-institution §99.32 disclosure record
record = result["ferpa_filter"]["disclosure_record"]
print(record.to_log_entry())
# "[FERPA_MULTI_TENANT] student='stu_001' disclosed=3/7 institutions=['inst_abc', 'inst_xyz'] ..."
```

---

## Component Summary

| Component | Class | Regulation | Install |
|-----------|-------|-----------|---------|
| Identity + category filter | `FERPAMetadataFilter` | FERPA 34 CFR § 99.31/§ 99.32 | `pip install 'ferpa-haystack>=0.4.0'` |
| Right-to-erasure filter | `GDPRRightToErasureFilter` | GDPR Art. 17(1)/17(3)/Art. 5(1)(e) | `pip install 'ferpa-haystack>=0.4.0'` |
| Multi-institution filter | `MultiTenantFERPAFilter` | FERPA § 99.31(a)(6)(i)/§ 99.34 | `pip install 'ferpa-haystack>=0.4.0'` |

---

## Regulatory Basis

| Regulation | Section | What this component enforces |
|-----------|---------|------------------------------|
| FERPA | 34 CFR § 99.31(a)(1) | Legitimate educational interest — only authorized roles access records |
| FERPA | 34 CFR § 99.32 | Record of disclosures — structured audit entry on every access |
| FERPA | 34 CFR § 99.31(a)(6)(i) | Directory information disclosure to other schools (multi-tenant) |
| FERPA | 34 CFR § 99.34 | Cross-institution disclosure to officials of other schools |
| GDPR | Art. 17(1) | Right to erasure — erased subjects' documents blocked from LLM context |
| GDPR | Art. 17(3) | Exceptions: legal obligation, legal claims, public interest, freedom of expression |
| GDPR | Art. 5(1)(e) | Storage limitation — data not retained beyond erasure request |

---

## Related governance libraries

Six independent libraries by the same author; adopt any one on its own.

| Library | Focus | Use it when |
|---------|-------|-------------|
| **ferpa-haystack** (this repo: `haystack-ferpa-filter`) | Haystack-native FERPA filter | Haystack pipelines that need identity, institution and category checks on retrieved `Document`s |
| [enterprise-rag-patterns](https://github.com/ashutoshrana/enterprise-rag-patterns) | What to retrieve | Framework-independent retrieval policies and adapters for regulated RAG |
| [regulated-ai-governance](https://github.com/ashutoshrana/regulated-ai-governance) | What agents may do | Action policies, audit records and SDK adapters for AI agents |
| [confidence-escalation](https://github.com/ashutoshrana/confidence-escalation) | When an agent should stop | Confidence-gated escalation and pre-action gates for LLM agents |
| [integration-automation-patterns](https://github.com/ashutoshrana/integration-automation-patterns) | How data flows | Idempotent events, outbox, sagas and an authenticated MCP resource server |
| [voice-ai-governance](https://github.com/ashutoshrana/voice-ai-governance) | Voice and SMS | Warm-transfer state, PII scrubbing and consent checks for voice/SMS AI |

Not sure which one you need? The [portfolio guide](https://github.com/ashutoshrana/ashutoshrana/blob/main/PROJECT_GUIDE.md) compares them.

---

## License

Apache License 2.0 — see [LICENSE](LICENSE)
