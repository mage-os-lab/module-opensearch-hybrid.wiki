# Mage-OS OpenSearch Hybrid

Mage-OS OpenSearch Hybrid adds a store-scoped hybrid relevance layer to Mage-OS, with 3.5 as the release target, while preserving native OpenSearch as the safe fallback. A store does not use hybrid search merely because the module is installed or enabled. It must have a production encoder identity, a complete generation, an accepted result contract, an open readiness latch, and an explicit activation record.

The current implementation targets OpenSearch 3.8.x, Mage-OS Async Events 4.0.8 or newer within major version 4, RabbitMQ 4.1, and PHP 8.4 or 8.5.

> **Project status:** active development and internal-lab qualification. The module is not yet a public release and must not be represented as generally production-ready. The WANDS deployment described in this Wiki is evidence from one controlled lab environment, not a universal performance claim.

## What the module does

- Wraps the native Magento OpenSearch adapter without removing the native path.
- Builds immutable, store-scoped hybrid index generations in the background.
- Uses a sealed encoder identity so model, revision, vector recipe, runtime, and deployment artifact cannot drift silently.
- Keeps full builds inactive until coverage, correctness watermarks, live index checks, and the result contract pass validation.
- Requires state-bound previews and exact confirmation tokens for production builds, subscription repair, activation, rollback, retry, and cleanup.
- Routes unsupported or unsafe requests to native OpenSearch.
- Exposes durable status, health, queue, audit, and privacy-safe query telemetry.
- Includes a separate product-similarity feature that remains disabled until its own threshold calibration is accepted.

## Read this first

1. [[Architecture and Safety|Architecture-and-Safety]] explains the request path and fail-closed design.
2. [[Installation and Configuration|Installation-and-Configuration]] covers software, services, configuration, and the disabled baseline.
3. [[Encoder Deployment and Identity|Encoder-Deployment-and-Identity]] defines what makes an encoder production-eligible.
4. [[Generation Lifecycle|Generation-Lifecycle]] is the build, validate, accept, activate, rollback, and cleanup runbook.
5. [[Operations and Incident Response|Operations-and-Incident-Response]] covers consumers, monitoring, scaling, and failure handling.
6. [[WANDS Catalog Hybrid Activation|WANDS-Catalog-Hybrid-Activation]] records the 43,044-product store 2 rollout at `relevance.comtom.lab`.
7. [[Verification and Known Limits|Verification-and-Known-Limits]] separates proven behavior from remaining release work.

## Primary source documents

The Wiki is the operator-oriented entry point. The versioned source documents remain authoritative for implementation details:

- [Module README](https://github.com/mage-os-lab/module-opensearch-hybrid/blob/main/README.md)
- [Operations and incident response](https://github.com/mage-os-lab/module-opensearch-hybrid/blob/main/docs/OPERATIONS.md)
- [Production encoder generation](https://github.com/mage-os-lab/module-opensearch-hybrid/blob/main/docs/ENCODER-GENERATION.md)
- [Upgrade and rollback](https://github.com/mage-os-lab/module-opensearch-hybrid/blob/main/docs/UPGRADE.md)
- [Vector ingestion qualification](https://github.com/mage-os-lab/module-opensearch-hybrid/blob/main/docs/VECTOR-INGESTION-QUALIFICATION.md)
- [Radial similarity](https://github.com/mage-os-lab/module-opensearch-hybrid/blob/main/docs/RADIAL-SIMILARITY.md)

When the Wiki and code disagree, use the documentation from the exact code revision being deployed.
