# Architecture and Safety

## Design goal

The module adds semantic and lexical hybrid ranking without making the encoder or the hybrid index a single point of storefront failure. Native OpenSearch remains the safe state during installation, generation work, maintenance, configuration drift, and incidents.

Selecting `mageos_opensearch_hybrid` as the global search engine installs a wrapper. It does not activate hybrid routing for every store. Routing is decided per store and per request.

## Catalog search request path

```mermaid
flowchart LR
    R[Catalog search request] --> E{Hybrid eligible?}
    E -- No --> N[Native OpenSearch adapter]
    E -- Yes --> C[Native candidate retrieval]
    C --> Q[Query encoder]
    Q --> H[Active hybrid generation and pipeline]
    H --> M[Magento result mapping]
    M --> O[Storefront or GraphQL response]
    Q -. Timeout, identity, or availability failure .-> N
    H -. Deadline, mapping, pipeline, or index failure .-> N
```

The accepted WANDS result contract is `native-candidate-score-rerank-v4`. Native search first establishes a bounded candidate set and Magento-compatible catalog semantics. The query encoder and active hybrid OpenSearch generation then rerank eligible relevance requests.

## Store eligibility

A store can route an eligible search through the hybrid path only when all of these conditions hold:

- The module is enabled globally.
- The store ID is included in the configured build and routing scope.
- The store activation mode is `HYBRID`.
- An active generation exists for that store.
- The generation was built with a production-eligible encoder identity.
- Coverage and generation validation passed.
- The result contract digest was explicitly accepted.
- Native, hybrid, and required correctness watermarks have caught up.
- The readiness latch is open.
- The request shape is inside the supported contract.
- The query encoder and hybrid OpenSearch operations finish inside their configured deadlines.

If any of these checks fails, the catalog request uses native OpenSearch.

## Requests that intentionally stay native

The hybrid path is intentionally narrow. Native routing is correct behavior for at least these cases:

- Exact SKU and other known-item searches.
- Explicit price or name sorts.
- Aggregation-shaped requests that are outside the hybrid request contract.
- Pages outside the bounded top-100 contract.
- Unsupported Magento request names.
- Stores that are disabled, excluded, not activated, or not ready.
- Requests made while the query-encoder circuit is open.

Native fallback is part of the design, not a degraded result that should be hidden from monitoring.

## Generation isolation

Every production build creates a new physical index and a new immutable generation record. Building a candidate does not replace the active generation. The candidate remains inactive while documents are encoded, indexed, reconciled, validated, and reviewed.

The generation binds these identities:

- Store scope digest.
- Encoder endpoint and sealed encoder identity digest.
- Encoder model revision and rendering recipe.
- Mapping digest.
- Search pipeline digest.
- Result contract digest.
- Captured catalog journal boundary.
- Physical OpenSearch index.

Changing a bound value requires a replacement generation. It is not safe to edit a generation in place.

## Correctness and work isolation

Document embeddings and correctness updates use separate processing lanes. The correctness consumer must have independent process capacity so a large embedding backlog cannot block native or hybrid watermark acknowledgements.

OpenSearch document revisions prevent replayed or out-of-order priority work from overwriting a newer document. Failed jobs progress through bounded retry to durable dead work. Replaying dead work is an explicit, audited action against one job UUID.

## Approval boundaries

The module deliberately separates these decisions:

1. Configure services and store scope.
2. Reconcile the module-owned Async Events subscription.
3. Preview and create an inactive production generation.
4. Complete and validate the generation.
5. Review and accept the exact result contract digest.
6. Preview and activate one generation for one store.
7. Verify storefront behavior and monitoring.
8. Roll back routing if required.
9. Clean up a retained generation after its protection window.

A confirmation token is bound to the state shown by its preview. Catalog count, scope, generation set, activation state, contract, configuration, or encoder drift invalidates the token. Always run a new preview after drift. Never treat an old token as standing approval.

## Privacy boundary

The dedicated query telemetry contains controlled labels, store and generation identifiers, timings, outcomes, and bounded error classes. It does not contain raw query text, response documents, exception messages, generation IDs in exported OpenMetrics, or unbounded labels.

Raw query logging is disabled by default. Enabling it requires a reviewed retention and deletion policy.
