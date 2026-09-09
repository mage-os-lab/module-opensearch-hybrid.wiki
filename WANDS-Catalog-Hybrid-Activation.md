# WANDS Catalog Hybrid Activation

## Scope of this record

This page records the internal-lab build and activation of hybrid catalog search for the WANDS dataset on store 2 at `relevance.comtom.lab` on 2026-09-03.

It is a point-in-time acceptance record for one Mage-OS host, one catalog, one encoder deployment, and one module revision. It is not evidence of customer production traffic, universal latency, a public release, or million-product capacity.

## Accepted final state

| Field | Accepted value |
| --- | --- |
| Environment | Internal qualification lab |
| Mage-OS store | Store 2, code `wands` |
| Catalog products | 43,044 |
| Module source commit | `c239969b414a4520fb48f1c6139667d839583b7d` |
| Deployed package SHA-256 | `73e62df31bc740f880d372c4c5148ace5fccd4d7498b38b70cf445a5b2e3414b` |
| OpenSearch | 3.8.0 |
| Generation | 2, `ACTIVE` |
| Physical index | `mageos-opensearch-hybrid-s2-g2-5409c286777aec7b` |
| Physical index documents | 43,044 |
| Search pipeline | `mageos-opensearch-hybrid-c0a075a2ab2f2edcbc84d05e` |
| Result contract | `native-candidate-score-rerank-v4` |
| Activation audit | ID 2 |
| Activated at | 2026-09-03 09:17:03 UTC |
| Store route | `HYBRID` |
| Readiness latch | Open |
| Radial product similarity | Disabled by design |

The OpenSearch cluster was green with one node, 25 active shards, and zero unassigned shards at acceptance.

A fresh read-only status check at 2026-09-03 09:47:35 UTC still reported store 2 in `HYBRID`, generation 2 active and ready, coverage at 43,044 of 43,044, zero journal lag, the `1s` refresh interval restored, no operational alerts, and `doctor` healthy. It also confirmed both store 1 generation 1 and store 2 generation 2 remained current and ready.

## Bound identities

| Identity | Digest |
| --- | --- |
| Encoder | `e8f22b8ff5e4d499898c3be6b3655b14cb95f2b6d4d527f1946ad61968177fb8` |
| Deployment artifact | `sha256:3d55a785fcb9b4998182af654f5535fa3ed0408c6a4bf511e65e9a7b8634c06d` |
| Generation contract | `5409c286777aec7b625dea48acd89c0c07737031c06b2f6fe87652fabd2cba02` |
| Mapping | `eb2629416d834d9c56bfb657a3b5d50e7df3d483b5eddf5969181620226ab0b0` |
| Pipeline | `c0a075a2ab2f2edcbc84d05e43775bb8233aa705736d9faa26c7c645002f7d8f` |
| Store scope | `d1167ae83d1cdf0e199d9321e51ec1902b0d5fd54265810e09bb6c46de6ab906` |
| Accepted result contract | `3a5de2d9cc64ca6ba67e6f7cf580d7e1a8dc1665d311e8990f61245c67b9dc5b` |

The encoder used `Snowflake/snowflake-arctic-embed-m-v2.0` at revision `95c2741480856aa9666782eb4afe11959938017f`, 256 dimensions, and recipe `mageos-v1`.

## Change preparation

Before building store 2:

- A pre-change database and generated-configuration backup was created at `[BACKUP LOCATION]`.
- `mageos_opensearch_hybrid/general/included_stores` changed from `1` to `1,2` through the reviewed configuration boundary.
- Store 1 remained active and ready throughout the store 2 work.
- The store 2 module-owned subscription was reconciled and confirmed healthy.
- Encoder identity, OpenSearch version, queue state, and native storefront search were checked.
- The production build preview reported 43,044 eligible products before creating state.

Historical preview tokens are intentionally omitted from this page. They were bound to a past state and must never be reused.

## Generation build

Generation 2 was created inactive at 2026-09-03 01:50:19 UTC.

| Build measurement | Value |
| --- | ---: |
| Products | 43,044 |
| Document batch size | 16 |
| Maximum outstanding batches | 8 |
| Expected jobs | 2,691 |
| Completed jobs | 2,691 |
| Jobs completed on first attempt | 2,691 |
| Manual replays | 0 |
| Failed or dead work | 0 |
| Completed and validated | About 2026-09-03 04:21:20 UTC |
| Total wall time | About 2 hours 31 minutes |

The first single embedding worker sustained about two products per second and projected a roughly six-hour build. The encoder reported a concurrency ceiling of four, so the embedding pool was temporarily increased.

Four sustained embedding workers were not stable for control-plane operations. They occupied all four encoder slots, and the build resume identity recheck became a fifth request. It failed with:

```text
Operation timed out after 353 milliseconds with 0 bytes received
```

No embedding job failed and no dead work was created. The pool was reduced to three workers, reserving one encoder slot for identity verification. The build then completed safely. After completion, the embedding pool returned to its original steady-state count of one.

Operational rule from this run: with this four-concurrency encoder, use at most three sustained embedding consumers when build monitor or resume operations can run. A different encoder or host needs its own measured setting.

## Validation and acceptance

Final validation showed:

- Coverage 43,044 of 43,044.
- Coverage failures 0.
- Native, hybrid, and required correctness watermarks all at 0 lag.
- Catalog journal lag 0.
- Normal OpenSearch refresh interval restored to `1s`.
- Result contract accepted.
- Readiness latch open.
- Generation active for store 2 after activation.
- Module doctor healthy.

The result-contract acceptance used the exact digest shown in the identity table. Result acceptance did not activate the store. Activation was reviewed and applied as a separate state change.

## Subscription and queue evidence

Store 2 subscription ID 2 was enabled and healthy.

| Async Events evidence | Value |
| --- | ---: |
| Traces | 2,692 |
| Successful traces | 2,692 |
| Failed traces | 0 |
| Unresolved failures | 0 |

The live deployment had one process for each required lane: event delivery, failed-event retry, embedding, and correctness processing.

All required queues had zero ready and zero unacknowledged messages. The module's embedding and correctness dead-letter queues were empty.

Use the canonical Magento consumer names in [[Installation and Configuration|Installation-and-Configuration]] when configuring these lanes.

## Storefront and GraphQL acceptance

### Storefront

The Hyva storefront search for `table lamp` rendered product results, filters, and pagination. The browser reported no page error and no console error.

The corresponding `quick_search_container` telemetry showed:

| Component | Duration |
| --- | ---: |
| Route | `hybrid / eligible` |
| Generation | 2 |
| End to end | 208.465 ms |
| Native candidates | 154.928 ms |
| Query encoder | 22.560 ms |
| Hybrid OpenSearch | 23.869 ms |

### GraphQL relevance search

A request with the `Store: wands` header and `products(search: "table lamp", pageSize: 3)` returned `total_count: 7176` and these first three products:

1. `WANDS-025311`, `3031 Table Lamp 2-Way Adjustable Table Lamp`
2. `WANDS-015486`, `19 '' Table Lamp`
3. `WANDS-009304`, `Ashton 30.25 '' Table Lamp`

The route was `hybrid / eligible`, generation 2:

| Component | Duration |
| --- | ---: |
| End to end | 49.730 ms |
| Native candidates | 14.530 ms |
| Query encoder | 21.015 ms |
| Hybrid OpenSearch | 9.638 ms |

A separate 100-result hybrid request completed in 48.243 ms, including 17.126 ms for native candidates, 20.623 ms for the encoder, and 6.059 ms for hybrid OpenSearch.

All top 100 returned products were `IN_STOCK`. No in-stock result followed an out-of-stock result.

### Native routing contracts

An explicit GraphQL price sort succeeded through `native / unsupported_sort` in 18.384 ms.

Exact SKU search for `WANDS-025311` returned that SKU first through `native / known_item` in 26.504 ms. The native total count was 43,044, so the acceptance assertion was exact-item priority, not a one-result total.

An aggregation-shaped search returned the same 7,176 total and these nine aggregation groups:

- `price`
- `category_uid`
- `color`
- `wands_size`
- `wands_finish`
- `wands_material`
- `wands_length`
- `wands_seating_capacity`
- `wands_piece_count`

It correctly used `native / unsupported_request` in 44.394 ms.

## Monitoring acceptance

A bounded five-minute OpenMetrics query snapshot reported the query log available and the requested window complete. It contained the hybrid and native route records described above without raw query text.

The active physical index count was exactly 43,044, matching the eligible catalog count. OpenSearch remained green and the module doctor remained healthy after live storefront and GraphQL checks.

## Deliberate limits of this acceptance

- The controlled encoder-outage drill was not repeated on active store 2 because the activation approval did not authorize stopping a live service. Earlier store 1 acceptance had qualified native fallback during a controlled outage.
- Radial product similarity remained disabled. Catalog hybrid search and radial similarity have separate readiness and acceptance contracts.
- The measurements reflect an internal lab with one OpenSearch node. They are not production capacity or service-level objectives.
- The run did not qualify 100,000-product or 1,000,000-product operation.
- The qualified encoder image and evidence bundle were not publicly published by this activation.

## Rollback

If store 2 correctness or availability becomes uncertain, preview native rollback:

```bash
bin/magento mage-os:opensearch-hybrid:rollback \
  --store=2 \
  --dry-run
```

Review the exact source and target state, then apply only the current preview token:

```bash
bin/magento mage-os:opensearch-hybrid:rollback \
  --store=2 \
  --confirm=<preview-token>
```

Expected result:

- Store 2 activation mode becomes `NATIVE`.
- Hybrid readiness closes for routing.
- Storefront and GraphQL search continue through native OpenSearch.
- Generation 2 and its physical index remain retained for evidence, diagnosis, and possible reviewed restoration.

Generation cleanup is a different approval boundary. Do not delete the index or module rows as part of incident rollback.

## Evidence locations

Host-specific paths and deployment labels are omitted from this record. `[MAGE ROOT]`
is the Mage-OS installation directory. `[BACKUP LOCATION]` and `[COMPOSE CONFIGURATION]`
refer to operator-managed backup storage and deployment configuration; their locations
and directory relationships are intentionally unspecified.

- Module code: commit `c239969b414a4520fb48f1c6139667d839583b7d`
- Pre-change backup: `[BACKUP LOCATION]`
- Magento root: `[MAGE ROOT]`
- Compose project configuration: `[COMPOSE CONFIGURATION]`
- Dedicated query log: `var/log/opensearch-hybrid-query.log` under the Magento root

Host credentials, encoder API tokens, registry credentials, and historical confirmation tokens are not part of this evidence record.
