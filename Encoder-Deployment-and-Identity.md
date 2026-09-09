# Encoder Deployment and Identity

## Why identity is separate from an endpoint

An endpoint proves only that a service answered. Production eligibility requires the exact approved model, revision, vector dimensions, rendering recipe, runtime, artifacts, and qualification evidence. The module therefore pins a canonical encoder identity digest before it creates any production generation state.

The repository contains the identity contract, ONNX runtime, same-host Compose package, verification logic, and deterministic fake mode. A fake encoder is never activation-eligible.

## Frozen first identity contract

The current production identity uses:

| Field | Required value |
| --- | --- |
| Model | `Snowflake/snowflake-arctic-embed-m-v2.0` |
| Model revision | `95c2741480856aa9666782eb4afe11959938017f` |
| Dimensions | 256 |
| Similarity | Cosine |
| Normalization | L2 after truncation |
| Recipe | `mageos-v1` |
| Runtime | Linux amd64, `CPUExecutionProvider` |
| Query batch size | 1 |
| Maximum document batch | 64 |
| Numeric format | Canonical float32 |

The query and document paths use one shared model artifact. Changing any frozen value requires a reviewed contract change and full requalification.

## Deployment model

The settled starting point is a same-host Linux amd64 container next to Magento and OpenSearch:

- Start qualification with 8 CPUs and a 16 GiB memory limit.
- Use one Compose project and network alias per encoder identity.
- For Docker-hosted Magento, attach the encoder to Magento's existing network with an identity-specific alias.
- For bare-metal Magento, bind an identity-specific loopback port.
- Bind the public service port only where Magento needs it. Do not expose the encoder directly to the Internet.
- Mount a random API token from a root-owned host file.
- Store the Magento-side token through the encrypted configuration field.
- Retain the release evidence under `[ENCODER EVIDENCE ROOT]/<identity>`, where `[ENCODER EVIDENCE ROOT]` is an operator-selected durable directory outside the public web root.

A separately hosted private encoder endpoint is supported. Same-host Compose is the default installation path, not a hard dependency.

## Registry choice

GHCR is not required. The deployment can use:

- Any registry that supports immutable digest pulls.
- A local OCI archive loaded directly on the Magento host.
- A future public registry chosen at release time.

Registry hostname and repository name are transport details. The canonical identity is the verified deployment artifact and evidence digest, so development does not need to commit to a public namespace.

Never place registry credentials or encoder API tokens in source control, issue text, Wiki pages, build logs, Compose manifests, or CLI output.

## Required evidence

Start from `services/opensearch-hybrid-encoder/identity-manifest.example.json`. The artifact set must include exact byte hashes and sizes for the model, tokenizer, configuration, reference vectors, parity results, quality guards, self-retrieval evidence, and latency or concurrency evidence required by the contract.

The production image and evidence must be bound to immutable SHA-256 digests. The Linux amd64 qualification runner should be protected from public pull-request execution.

The full source procedure is in [Production encoder generation](https://github.com/mage-os-lab/module-opensearch-hybrid/blob/main/docs/ENCODER-GENERATION.md).

## Verify before building

The operator supplies the reviewed digest. Do not discover a digest from the endpoint and treat it as approval.

```bash
bin/magento mage-os:opensearch-hybrid:encoder:identity \
  --expect=<sealed-encoder-identity-sha256>
```

The command is read-only and fail-closed. It authenticates to `/v1/identity`, recomputes the canonical digest, and checks the frozen model and recipe, Linux amd64 runtime, immutable image claims, artifact set, and qualification evidence.

Production build preview, build apply, resume, and reconciliation recheck the stored endpoint against the stored pin before sending additional document work.

## WANDS encoder identity

The accepted lab deployment used:

| Field | Value |
| --- | --- |
| Encoder identity digest | `e8f22b8ff5e4d499898c3be6b3655b14cb95f2b6d4d527f1946ad61968177fb8` |
| Deployment artifact digest | `sha256:3d55a785fcb9b4998182af654f5535fa3ed0408c6a4bf511e65e9a7b8634c06d` |
| Model revision | `95c2741480856aa9666782eb4afe11959938017f` |
| Dimensions | 256 |
| Recipe | `mageos-v1` |
| Reported concurrency ceiling | 4 |

These values document one accepted lab generation. They do not authorize a new deployment. A new build must verify the current endpoint and use a freshly reviewed build preview.

## Capacity rule learned from WANDS

Do not fill every encoder slot with sustained document workers if the build monitor or resume path must also call the identity endpoint.

On the WANDS host, four embedding consumers filled a four-request encoder ceiling. The build resume identity recheck became a fifth request and timed out after 353 ms. No job failed and no dead work was created, but the control plane could not verify identity while the data plane held every slot.

The stable setting was three embedding consumers, leaving one encoder slot for identity verification and control-plane work. Treat this as a measured operating rule for that deployment, not a universal worker count. Size other deployments from their own concurrency and latency evidence.
