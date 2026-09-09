# Operations and Incident Response

## Routine health commands

Run these during deployment verification and on a schedule:

```bash
bin/magento mage-os:opensearch-hybrid:status
bin/magento mage-os:opensearch-hybrid:metrics
bin/magento mage-os:opensearch-hybrid:doctor
```

Use `--store=<store-id>` where supported to isolate one store. `doctor` returns a failing exit code for unhealthy dependencies, high or critical operational alerts, incompatible active generations, unsafe trace retention, and similarity states that cannot fail closed.

The durable snapshot covers:

- Activation mode and active generation.
- Coverage and failed document work.
- Readiness latch and correctness watermarks.
- Catalog journal lag.
- Outbox age and dead work.
- Module-owned Async Events subscription drift.
- Delivery traces and unresolved terminal failures.
- Encoder, contract, mapping, pipeline, and scope identities.
- Build and normal refresh intervals.
- Activation and cleanup audit history.

## OpenMetrics query window

JSON is the default metrics format. Export a bounded, fixed-cardinality query window with:

```bash
bin/magento mage-os:opensearch-hybrid:metrics \
  --store=<store-id> \
  --format=openmetrics \
  --query-window=300
```

The collector reads a bounded tail of the dedicated query log. `--query-max-bytes` defaults to 5 MiB and must remain between 64 KiB and 50 MiB. Check the `window_complete` signal before treating the result as a complete five-minute sample.

The exported query metrics include controlled route counts, fallback ratios, and p95 latency values. They do not export raw query text, generation IDs, or error classes.

## Consumer and queue health

At least one live process is required for each lane:

```text
event.trigger.consumer
event.retry.consumer
mageos.opensearch_hybrid.correctness.consumer
mageos.opensearch_hybrid.embedding.consumer
```

Check all required queues for:

- Consumer count.
- Ready messages.
- Unacknowledged messages.
- Oldest-message age.
- Redeliveries.
- Dead-letter work.

Keep correctness capacity independent from embedding capacity. A generation build can create a large embedding backlog, but it must not starve price, stock, category, or other correctness acknowledgements needed to keep routing safe.

## External monitoring

The repository includes a same-host node-exporter textfile collector, Prometheus rule examples, and a review-only Grafana dashboard import. The environment still owns installation, credentials, network routes, scrape configuration, dashboard provisioning, and alert delivery.

Monitor these service-level signals in addition to Magento durable state:

- Encoder availability, identity, latency, runtime errors, and saturation.
- Query encoder, hybrid OpenSearch, native candidate, and end-to-end search latency.
- Hybrid route count and lexical fallback rate.
- OpenSearch cluster health, heap, disk, circuit breakers, and shard allocation.
- RabbitMQ target health, queue depth, oldest work, consumer count, dead letters, and redelivery bursts.
- Document encoding throughput and source-hash mismatch count.
- Reconciliation repairs.

An empty dashboard panel is missing evidence until the exact target and series are visible in Prometheus.

## Worker scaling

Scale background embedding workers against measured encoder capacity, not only host CPU or memory.

Reserve at least one encoder slot for control-plane identity verification when build monitoring or resume can run concurrently. On the four-concurrency WANDS encoder, three sustained embedding consumers were stable. Four consumers saturated the encoder and caused a fifth identity request to time out.

After a full build, return the embedding pool to the normal steady-state size unless a reviewed capacity plan calls for a different value.

## Query telemetry interpretation

Each catalog search writes one structured `OpenSearch Hybrid query telemetry.` event to `var/log/opensearch-hybrid-query.log`.

Important route and reason combinations include:

| Route | Reason | Meaning |
| --- | --- | --- |
| `hybrid` | `eligible` | The supported request completed through the active generation. |
| `native` | `known_item` | Exact SKU or another known-item request intentionally stayed native. |
| `native` | `unsupported_sort` | An explicit sort is outside the hybrid contract. |
| `native` | `unsupported_request` | The Magento request shape is outside the hybrid contract. |
| `native` | readiness, identity, deadline, or circuit reason | Native fallback protected the request. Investigate if unexpected. |

Monitoring export failures are isolated from storefront behavior.

## Incident response

When search correctness or availability is uncertain, return only the affected store to native search first:

```bash
bin/magento mage-os:opensearch-hybrid:rollback \
  --store=<store-id> \
  --dry-run

bin/magento mage-os:opensearch-hybrid:rollback \
  --store=<store-id> \
  --confirm=<preview-token>
```

Then:

1. Verify `activation_mode=NATIVE` and confirm a real storefront request uses native search.
2. Capture status, metrics, doctor, queue health, encoder identity, and OpenSearch health.
3. Stop or reduce embedding workers if they amplify the incident.
4. Keep correctness processing running when its dependencies are healthy.
5. Reconcile one store if the module-owned subscription or work is stale.
6. Inspect dead work and replay only one reviewed UUID at a time.
7. Build a replacement generation when scope, contract, encoder, mapping, or pipeline identity changed.
8. Revalidate and obtain a new result-contract acceptance before activation.

Manual replay is explicit and audited:

```bash
bin/magento mage-os:opensearch-hybrid:retry \
  --job=<job-uuid> \
  --confirm=<job-uuid>
```

## Common failure patterns

### Encoder identity check times out during a build

Likely cause: sustained document workers are using every encoder concurrency slot.

Response:

1. Check live encoder concurrency and request latency.
2. Reduce embedding consumers by one.
3. Leave correctness capacity unchanged.
4. Rerun the identity verification or generation resume command.
5. Confirm no failed or dead jobs appeared.

Do not increase the query timeout merely to hide saturation without measuring storefront impact.

### Build is complete but activation preview refuses the generation

Check:

- Coverage and failed work.
- Native, hybrid, and required watermarks.
- Result-contract acceptance.
- Refresh interval restoration.
- Current scope, encoder, mapping, and pipeline digests.
- OpenSearch live index count and health.

### Eligible relevance request routes native

Read the bounded route reason first. Then check module enablement, included store IDs, activation mode, readiness, active generation, circuit state, request name, page boundary, sort, and the encoder or OpenSearch deadline.

### Confirmation token is rejected

The current state no longer matches the preview. This is expected protection. Generate a new dry run, review the new impact, and obtain approval for the new token.

### Queue has historical failures but doctor is healthy

Retained failed attempts are audit history. Page on `trace_unresolved_failure_count`, where the latest attempt for a trace is still failed, rather than treating every historical failure as current outage evidence.
