# Verification and Known Limits

## What is proven

The implementation and internal-lab work establish these behaviors:

- Installation and DI compilation with the module package on the current Mage-OS evaluation fixtures. Mage-OS 3.5 compatibility qualification remains pending.
- OpenSearch 3.8.x support and fail-closed rejection outside the first supported range.
- Store-scoped immutable generations with production encoder identity pins.
- Durable embedding and correctness processing through Mage-OS Async Events 4 and RabbitMQ.
- Bounded full builds, pause and resume, retry and dead work, validation, explicit activation, native rollback, retained-generation restoration, and protected cleanup.
- State-bound previews that reject drift before production mutations.
- Native fallback for unsupported requests and hybrid dependency failures.
- Real Luma, Hyva, and GraphQL request-path checks in the available fixtures and lab deployments.
- Privacy-safe route and latency telemetry.
- Prometheus integration templates for Magento, the encoder, OpenSearch, and RabbitMQ.
- A complete 43,044-product WANDS generation on store 2 with no failed jobs and exact index-count parity.

## What the WANDS rollout does not prove

The WANDS activation is not evidence of:

- General customer production readiness.
- A service-level objective for latency or availability.
- Performance on a multi-node OpenSearch cluster.
- Capacity at 100,000 or 1,000,000 products.
- Representative relevance across every commerce catalog.
- A public package, image, evidence bundle, signature, or release.
- Product-similarity threshold quality.

## Open release gates

The module must not be described as V1 or generally production-ready while these gates remain open:

### Public encoder distribution

Publish and review the qualified immutable Linux amd64 Arctic encoder image and complete query and document evidence bundle. The current lab has local qualification and deployment evidence, but no public image or public evidence bundle.

### Radial similarity qualification

Complete representative development and held-out judgments, score-blinded human threshold selection, registered-host latency, unsafe-result review, and exact capture verification for the product-similarity feature. Until then, keep it disabled.

### Environment monitoring

Finish environment-owned installation and live validation of:

- The packaged OpenMetrics collector.
- Authenticated encoder metrics.
- An OpenSearch 3.8-compatible exporter.
- RabbitMQ 4.1 metrics with bounded queue detail.
- Grafana dashboard import.
- Alert routing and delivery.

Templates in the repository do not prove that a deployment is scraped or alerted.

### Supply-chain evidence

Run and review the hosted resolved Mage-OS fixture SBOM and production encoder image gate. The target gate includes a locked CycloneDX 1.6 SBOM, current vulnerability-database provenance, zero suppressed findings, zero High or Critical findings, and a detached Sigstore binding contract.

No hosted production image scan, approved signing identity, or signature bundle is accepted yet.

### Relevance and scale requalification

Requalify relevance, significance, robustness, ANN recall, and end-to-end latency through the exact production request builder. Execute and review the 100,000-product and 1,000,000-product disposable characterization modes. Fake vectors cannot establish encoder or infrastructure capacity.

### Rollback drills

Repeat environment-backed native rollback and retained-generation restoration drills using qualified production inference. Disposable fixture coverage is valuable, but it is not a substitute for repeated operational practice on the intended deployment shape.

### License, trademark, and release destination

Complete final license, trademark, affiliation, repository destination, package name, and public-release review. The current package carries the existing Mage-OS OSL 3.0 and AFL 3.0 notices, but the current Mage-OS product and package identity still requires Association approval or an approved rename before publication.

## Acceptance standard for another store

Do not copy the store 2 activation record and treat it as approval for another store. For every store:

1. Verify the exact installed source and package digest.
2. Back up module tables and generated configuration.
3. Reconcile and verify the store-scoped subscription.
4. Verify the sealed encoder identity and supported OpenSearch version.
5. Review the current build preview and eligible-product count.
6. Build an inactive generation.
7. Confirm complete coverage, zero unresolved failures, caught-up watermarks, restored refresh interval, and exact index count.
8. Review and accept the exact result-contract digest.
9. Review a fresh activation preview.
10. Activate one generation on one store.
11. Verify storefront, GraphQL, native routing contracts, queues, metrics, and OpenSearch health.
12. Preserve rollback evidence and retain the previous generation for the configured window.

This sequence is the minimum trustworthy boundary. A green build command by itself is not activation acceptance.
