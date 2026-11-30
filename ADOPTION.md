# Usage and download metrics

## PyPI downloads

Historical download figures recorded from [PyPI Stats](https://pypistats.org/packages/ferpa-haystack).

| Week of | Downloads |
|---------|-----------|
| 2026-04-20 | ~110 |

These are download events, not counts of unique users, independent adopters,
or production installations. [PyPI Stats](https://pypistats.org/faqs) includes
automated CI/CD downloads.

## What the component is designed to do

Install the `ferpa-haystack` distribution from PyPI. The filter runs **after
retrieval and before prompt construction**, so the application can keep
documents outside the configured identity and category scope out of the
generator input.

1. **Check student and institution scope.** Private documents need complete,
   matching identity metadata and an allowed category.
2. **Handle public content explicitly.** Only records with a trusted
   `classification="public"` label and no identity fields take the public
   path. Missing identity metadata alone does not mark a document as public.
3. **Return a structured audit result.** The caller is responsible for
   protecting and persisting the record and for applying the filter on every
   relevant path.

See the [native Haystack pipeline tests](integration_tests/test_pipeline_boundary.py)
for the synthetic retrieval-to-prompt checks. These checks demonstrate the
configured filter behavior, not deployment at any institution or FERPA
compliance on their own.

## Related packages

- [enterprise-rag-patterns](https://pypi.org/project/enterprise-rag-patterns/) — Broader compliance-aware RAG patterns
- [regulated-ai-governance](https://pypi.org/project/regulated-ai-governance/) — Policy enforcement for AI agent frameworks
