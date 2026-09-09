# Generation Lifecycle

## Lifecycle overview

```mermaid
flowchart LR
    P[Read-only build preview] --> B[Inactive production generation]
    B --> W[Background embedding and correctness work]
    W --> V[Validation]
    V --> A[Result contract acceptance]
    A --> X[Read-only activation preview]
    X --> H[HYBRID activation]
    H --> R[Native rollback]
    R --> S[Optional retained-generation restoration]
    S --> H
    R --> C[Approval-gated cleanup after retention]
```

Creating, accepting, activating, rolling back, restoring, and cleaning a generation are separate boundaries. Do not collapse them into one unattended command sequence.

## 1. Verify the sealed encoder

```bash
bin/magento mage-os:opensearch-hybrid:encoder:identity \
  --expect=<sealed-encoder-identity-sha256>
```

Stop if the endpoint cannot prove the operator-supplied identity.

## 2. Preview the production build

```bash
bin/magento mage-os:opensearch-hybrid:build \
  --store=<store-id> \
  --encoder-identity=<sealed-encoder-identity-sha256> \
  --dry-run
```

Review at least:

- Exact store and included-store scope.
- Eligible product count.
- Batch size, expected batches, and outstanding-work cap.
- Current generation and activation route.
- Planned physical index count.
- Encoder, mapping, pipeline, scope, and result-contract identities.
- Raw vector and Base64 estimates, while remembering they are not disk forecasts.
- Supported OpenSearch version.
- Confirmation token from the current preview.

The preview writes no generation state.

## 3. Create the inactive generation

After exact approval of the previewed impact:

```bash
bin/magento mage-os:opensearch-hybrid:build \
  --store=<store-id> \
  --encoder-identity=<sealed-encoder-identity-sha256> \
  --confirm=<preview-token>
```

Apply recomputes the preview and refuses a stale token before creating database or OpenSearch state. The store's current route does not change.

## 4. Monitor, pause, or resume

```bash
bin/magento mage-os:opensearch-hybrid:status --store=<store-id>
bin/magento mage-os:opensearch-hybrid:metrics --store=<store-id>
bin/magento mage-os:opensearch-hybrid:doctor
```

If seeding must stop:

```bash
bin/magento mage-os:opensearch-hybrid:build --pause=<generation-id>
bin/magento mage-os:opensearch-hybrid:build --resume=<generation-id>
```

Full builds disable periodic OpenSearch refresh while document work is incomplete. The generation records both the build interval and the normal interval. Validation restores the normal interval before refreshing and running live checks. A failed restore makes the generation ineligible for activation.

Do not increase embedding consumers without reserving encoder capacity for identity and health calls. Monitor throughput, encoder saturation, queue depth, redelivery, and dead work together.

## 5. Validate and accept the result contract

Run validation without acceptance first:

```bash
bin/magento mage-os:opensearch-hybrid:validate \
  --generation=<generation-id>
```

Review the returned coverage, failure count, watermarks, refresh state, live index checks, and exact result-contract digest. After the digest is approved:

```bash
bin/magento mage-os:opensearch-hybrid:validate \
  --generation=<generation-id> \
  --accept-result-contract=<result-contract-sha256>
```

Acceptance applies to the exact digest, not a contract name in prose.

## 6. Preview and apply activation

```bash
bin/magento mage-os:opensearch-hybrid:activate \
  --store=<store-id> \
  --generation=<generation-id> \
  --dry-run
```

Review the source and target state, coverage, validation result, physical index, watermarks, encoder identity, contract identity, and cache version. Then apply the exact current preview token:

```bash
bin/magento mage-os:opensearch-hybrid:activate \
  --store=<store-id> \
  --generation=<generation-id> \
  --confirm=<preview-token>
```

Activation writes an audit record and changes the store routing state. It does not prove storefront acceptance. Verify the real request paths immediately after activation.

## 7. Post-activation acceptance

Capture:

- Store-scoped status, metrics, and doctor output.
- OpenSearch cluster health and exact physical-index document count.
- Consumer count and queue depth for every required processing lane.
- A real storefront relevance search.
- A GraphQL `products(search: ...)` request.
- Query telemetry proving the eligible requests used `hybrid`.
- Explicit price or name sort telemetry proving `native / unsupported_sort`.
- Exact SKU telemetry proving `native / known_item` and exact-item priority.
- Aggregation behavior and corresponding safe native routing where required.
- Salable-before-out-of-stock ordering in the bounded result set.
- Browser console and page error state.
- A bounded OpenMetrics query window.

## 8. Roll back to native

Rollback is always a fresh two-step operation:

```bash
bin/magento mage-os:opensearch-hybrid:rollback \
  --store=<store-id> \
  --dry-run

bin/magento mage-os:opensearch-hybrid:rollback \
  --store=<store-id> \
  --confirm=<preview-token>
```

Verify that `activation_mode` is `NATIVE`, the readiness latch is closed for routing, and storefront search uses native OpenSearch. The generation and its physical index remain retained for investigation and possible restoration.

## 9. Restore a retained generation

Only restore a retained generation if current code still accepts its contract, scope, encoder identity, coverage, and readiness state:

```bash
bin/magento mage-os:opensearch-hybrid:rollback \
  --store=<store-id> \
  --generation=<generation-id> \
  --dry-run

bin/magento mage-os:opensearch-hybrid:rollback \
  --store=<store-id> \
  --generation=<generation-id> \
  --confirm=<preview-token>
```

## 10. Clean up an old generation

Never delete module generations directly from MySQL or OpenSearch.

```bash
bin/magento mage-os:opensearch-hybrid:cleanup \
  --store=<store-id> \
  --generation=<generation-id> \
  --dry-run
```

The preview lists exact cascading database rows, the physical index, shared resources that remain, preserved activation history, and external encoder identity. Active, ready, building, catching-up, and rollback-protected generations do not receive a confirmation token.

After the protection window and separate cleanup approval:

```bash
bin/magento mage-os:opensearch-hybrid:cleanup \
  --store=<store-id> \
  --generation=<generation-id> \
  --confirm=<preview-token>
```

Keep encoder artifacts and evidence at least as long as any retained generation references them.
