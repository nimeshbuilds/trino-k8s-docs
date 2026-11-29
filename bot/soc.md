# Trino on Kubernetes SOC guide

This repository publishes configuration guidance for Trino 484 with Helm chart 1.45.0 and Trino Gateway 22 with chart 1.22.0. It ships original examples, source-derived property references and snapshots of upstream documentation and defaults. The SOC lead assigns issues in authored content to the repository maintainer and tracks any affected deployment separately. Start with the [agent instructions](../AGENTS.md), [snapshot provenance](../PROVENANCE.md) and [organization SOC guide](https://github.com/nimeshbuilds/.github/blob/main/bot/soc.md).

## Review paths

| Change or signal | Questions for the analyst |
| --- | --- |
| TLS, forwarded headers or management endpoints | Which clients can reach the coordinator? The secured overlay assumes a trusted TLS proxy. Check the ingress and monitoring namespace selectors, management user privileges and Secret-backed internal shared secret together. [Secured values](../guides/examples/values-secured.yaml) · [Networking](../guides/10-networking-and-access.md) |
| Authorization rules | File-based access control uses the first matching rule. Review the rule order for an analyst accessing the restricted schema, a pipeline writing to staging and the monitoring identity. Check the standalone example and any inline rules changed by the patch. [Example rules](../guides/examples/access-control-rules.json) · [Security](../guides/11-security.md) |
| Catalog or exchange storage | Trace the ServiceAccount and IAM role to the intended Glue catalog, data buckets and exchange storage. Distinguish example account numbers and environment references from an actual credential. [Lake values](../guides/examples/values-eks-glue-s3.yaml) · [Fault-tolerant execution values](../guides/examples/values-fault-tolerant.yaml) |

## Intake and remediation

Record the repository SHA, example or guide, component version and specific configuration outcome. Identify whether a report concerns an authored example, a generated reference, a copied source or a downstream cluster. An advisory about the engine needs the affected release range and the deployment owner's version evidence. Preserve upstream copies as recorded. Check behavior against upstream docs and use the source-derived reference for property names and defaults. Route any discrepancy to the maintainer with both references. [Property reference](../guides/reference/config-properties/README.md) · [Template behavior](../guides/reference/chart-templates.md)

## Local verification

From the repository root, validate the standalone rules with `python -m json.tool guides/examples/access-control-rules.json`. Inspect rule precedence with a small table of expected allow and deny decisions. When reviewing values, use a locally available official chart package matching version 1.45.0. With its path in `TRINO_CHART`, run:

```sh
helm template review "$TRINO_CHART" -f guides/examples/values-minimal.yaml -f guides/examples/values-secured.yaml
```

Use example values only. Inspect the rendered coordinator and worker ConfigMaps, NetworkPolicy and secret references. Helm replaces lists during overlays, so verify existing security properties survive. Chart templates are omitted from the snapshot. Record the chart version and exactly which checks ran.

## Recovery and handoff

If a published example was adopted, the deployment owner confirms exposure using redacted configuration and available events, then plans correction or rollback. An affected coordinator or catalog ConfigMap can restart the coordinator and fail in-flight queries. A gateway can route new work while the owner drains a backend. The lead records the corrected documentation SHA, downstream owner, validation evidence and any unresolved adoption questions. [Observability](../guides/13-observability.md) · [Gateway operations](../guides/15-trino-gateway.md)
