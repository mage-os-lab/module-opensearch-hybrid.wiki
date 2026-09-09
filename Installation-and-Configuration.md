# Installation and Configuration

## Release target

The release target is:

| Component | Release target |
| --- | --- |
| Mage-OS | 3.5.x |
| PHP | 8.4 or 8.5 |
| OpenSearch | 3.8.x, enforced as `>=3.8.0,<3.9.0` |
| Mage-OS Async Events | 4.0.8 or newer within major version 4 |
| RabbitMQ | 4.1 |
| Encoder runtime | Sealed Linux amd64 production identity |

Mage-OS 3.5.x compatibility qualification is pending. The current Composer constraints and CI fixtures still target the existing evaluation baseline. Check the [current installation requirements](https://github.com/mage-os-lab/module-opensearch-hybrid/blob/main/README.md#requirements) before choosing an evaluation platform.

OpenSearch 2.x and earlier 3.x versions are outside the first support contract. Generation creation stops before writing generation state if the active cluster is outside the supported range. Native Magento search remains available.

## Distribution status

There is no public Composer release or qualified public encoder image yet. Install development builds from a reviewed source checkout or from the verified ZIP and external manifest produced by this repository. GHCR is optional transport and is not required by the module.

Replace `[MAGE ROOT]` with your Mage-OS installation directory and `[MODULE SOURCE]`
with the absolute path to the module directory containing `composer.json`. Run the
Magento and Composer commands from `[MAGE ROOT]`.

For a disposable checkout that satisfies the current Composer constraints, a local path installation is:

```bash
composer config repositories.mageos-opensearch-hybrid \
  path "[MODULE SOURCE]"
composer require \
  mage-os/module-opensearch-hybrid:@dev \
  mage-os/mageos-async-events:^4.0.8
```

Do not use this development form as evidence of a published or supported package release.

## Install while disabled

Keep hybrid routing disabled during installation and compilation:

```bash
bin/magento module:enable MageOS_AsyncEvents MageOS_OpenSearchHybrid
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento setup:db:status
bin/magento cache:clean config
```

Confirm that native catalog search still works before proceeding.

## Required process lanes

Run these Magento consumers under the deployment process supervisor:

```text
event.trigger.consumer
event.retry.consumer
mageos.opensearch_hybrid.correctness.consumer
mageos.opensearch_hybrid.embedding.consumer
```

The process labels in a specific supervisor or Compose project may differ. Verify the underlying Magento consumer names, not only container names. Give the correctness consumer independent capacity.

## Configuration groups

The Admin configuration is under **Catalog > OpenSearch Hybrid**. The global Catalog Search engine selection and the module's `Enabled` flag are separate settings.

### General

| Setting | Purpose |
| --- | --- |
| Enabled | Enables eligibility checks. It does not activate any store. |
| Included Store IDs | Comma-separated store IDs eligible for builds and routing. An empty value includes every store for build eligibility. |

Adding or removing an existing store can invalidate generation scope. Use the Admin impact preview and typed confirmation, or follow the equivalent reviewed noninteractive procedure. Do not change store scope casually on an active installation.

### Encoder deployment

| Setting | Default | Notes |
| --- | ---: | --- |
| Endpoint | empty | Private base URL without a path. |
| Explicitly Allowed Hosts | empty | Exact comma-separated hosts. Loopback requires an exact entry. |
| API Token | empty | Encrypted Magento field. Never print or commit it. |
| Connect Timeout | 100 ms | Bounds connection setup. |
| Query Timeout | 350 ms | Bounds storefront query encoding. |
| Document Timeout | 30 seconds | Bounds background document encoding. |
| Document Batch Size | 16 | Must remain within the sealed encoder contract. |
| Maximum Outstanding Batches | 8 | Backpressure cap for generation work. |

Link-local, cloud metadata, unspecified, and multicast destinations are always rejected, even if supplied in configuration.

### Hybrid OpenSearch transport

| Setting | Default |
| --- | ---: |
| Connect Timeout | 100 ms |
| Read Timeout | 750 ms |

### Reliability

| Setting | Default | Purpose |
| --- | ---: | --- |
| Maximum Automated Job Attempts | 5 | Final failure becomes durable dead work. |
| Failures Before Circuit Opens | 3 | Protects storefront latency during encoder failure. |
| Circuit Open Duration | 30 seconds | Native routing interval after the circuit opens. |
| Previous Generation Retention | 14 days | Protects the rollback generation from cleanup. |

### Privacy and similarity

- Raw query logging defaults to off.
- Product similarity defaults to off and has an independent readiness contract.
- Enabling catalog hybrid search does not enable radial product similarity.

## Async Events trace retention

Enable bounded trace cleanup. The module reports an operational alert when cleanup is disabled or retention exceeds 90 days. A 30-day starting point is:

```bash
bin/magento config:set system/async_events/subscriber_log_cleanup_cron 1
bin/magento config:set system/async_events/subscriber_log_cron_delete_period 30
bin/magento cache:clean config
```

## Reconcile one store's subscription

Subscription installation and repair is an approval-gated two-step operation:

```bash
bin/magento mage-os:opensearch-hybrid:events:install \
  --store=<store-id> \
  --dry-run

bin/magento mage-os:opensearch-hybrid:events:install \
  --store=<store-id> \
  --confirm=<preview-token>

bin/magento mage-os:opensearch-hybrid:reconcile --store=<store-id>
```

The preview identifies canonical fields and duplicate rows without exposing verification tokens. Apply locks and re-reads the state, then refuses a stale confirmation.

## Disabled baseline acceptance

Before the first production build, capture:

```bash
bin/magento mage-os:opensearch-hybrid:status --store=<store-id>
bin/magento mage-os:opensearch-hybrid:metrics --store=<store-id>
bin/magento mage-os:opensearch-hybrid:doctor
```

Also verify:

- Native storefront and GraphQL product search work.
- OpenSearch is green and on a supported 3.8.x version.
- Each required consumer has a live process.
- Required queues have no unexplained ready or unacknowledged work.
- The encoder endpoint is private, authenticated, and identity-addressed.
- A pre-change database and generated-configuration backup exists.
- The deployment can return the store to native search without deleting a generation.
