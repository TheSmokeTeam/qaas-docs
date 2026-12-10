---
id: probes.availableProbes.OsPodEndpointHealth.configuration.yamlView
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-27
applies_to: [probes]
keywords: [probes, reference]
summary: "Reference page for OsPodEndpointHealth Configurations Yaml View."
---
<!-- Verified-against: QaaS.PackageMirror/schemas/runner-family/latest/schema.json -->

# OsPodEndpointHealth Configurations Yaml View

> TL;DR — Copy this schema-derived YAML scaffold, replace placeholder values, and use the table view for field descriptions.

## When to use {: #when-to-use}

Use this page when you need a starting YAML shape for this hook configuration and want all generated fields in one block.

## YAML configuration {: #yaml-configuration}

The scaffold follows the generated schema order. String placeholders are quoted, optional lists render as `[]`, and numeric placeholders use schema minimums when they exist.

## Minimal example {: #minimal-example}

```yaml
ProbeConfiguration:
  IntervalBetweenDesiredStateChecksMs: 1000
  SuccessMode: 'SameRound'
  TimeoutWaitForDesiredStateSeconds: 60
  UseGlobalDict: False
  ApplicationLabels:
    - 'value'
  Probes:
    - ContainerName: 'value'
      PodName: 'value'
      PollIntervalMs: 1000
      RequestTimeoutSeconds: 1
      TimeoutSeconds: 60
      Scheme:
        Http:
          Port: 1
          Path: '/'
          UseTls: False
          ExpectedStatusCodes:
            - 0
        Tcp:
          Port: 1
  Openshift:
    Cluster: 'value'
    Namespace: 'value'
    Password: 'value'
    Username: 'value'
    AllowInvalidServerCertificates: True
```

## Realistic example {: #realistic-example}

Start with the minimal scaffold, replace placeholder values with project values, and combine it with the surrounding hook entry shown on the overview page.

## Edge cases {: #edge-cases}

- Optional arrays are emitted as `[]`; add entries only when the hook needs that collection.
- Placeholder-style strings are quoted so YAML parsers keep them as scalar values.

## See also {: #see-also}

- [Configuration table](tableView.md)
- [Overview](../overview.md)
