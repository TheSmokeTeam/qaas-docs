---
id: probes.availableProbes.OsEditYamlConfigMapAndRestart.overview
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-27
applies_to: [probes]
keywords: [probes, reference]
summary: "Reference page for OsEditYamlConfigMapAndRestart."
---
<!-- Verified-against: QaaS.Common.Probes/QaaS.Common.Probes/OsProbes/OsEditYamlConfigMapAndRestart.cs -->

# OsEditYamlConfigMapAndRestart

> TL;DR — Edits existing YAML paths in a ConfigMap, then deletes pods matching any ApplicationLabels selector. Select only consumers of this map. All selected pods must belong to Deployments or StatefulSets. Runner needs ConfigMap get/update, pod list/delete and workload and ReplicaSet read access. The probe waits for replacement UIDs and all replicas to be Ready. A failed restart leaves the edit applied. Recovery is saved after success. WaitForPodEndpointHealth defaults to false. Set it to true to require every desired replica to pass its declared readiness and liveness checks in one polling round. HTTP(S) requires status 200 and TCP requires a connection to the pod IP. Each pod needs a supported check and Runner must reach its endpoints. TimeoutWaitForDesiredStateSeconds bounds the wait, including endpoint checks. Expiry fails the action.

## When to use {: #when-to-use}

Restart applications that read a YAML file from a ConfigMap at startup.

## YAML configuration {: #yaml-configuration}

Use the hook name in the matching runtime section, then place hook-specific fields under the configuration object shown in the examples below.

## Minimal example {: #minimal-example}

```yaml
Sessions:
  - Name: ConfigureOrders
    Probes:
      - Name: RestartOrders
        Probe: OsEditYamlConfigMapAndRestart
        ProbeConfiguration:
          ConfigMapName: orders-config
          ConfigMapYamlFileName: application.yaml
          ValuesToEdit:
            service.retries: 5
          ApplicationLabels:
            - app=orders-api
          WaitForPodEndpointHealth: true
          TimeoutWaitForDesiredStateSeconds: 180
          IntervalBetweenDesiredStateChecksMs: 1000
          Openshift:
            Cluster: https://api.cluster.local:6443
            Namespace: docs
            Username: docs-user
            Password: docs-password
```

## Realistic example {: #realistic-example}

The service.retries path must already exist in application.yaml. The probe checks pod ownership before writing. Include every consumer that needs to reload this file in ApplicationLabels.

With `WaitForPodEndpointHealth: true`, Runner checks all desired replicas every second within the 180-second deadline. Each pod must declare at least one supported readiness or liveness check. All checks must pass in the same round. Omit the flag to wait for Ready replacements without direct endpoint requests.

## Edge cases {: #edge-cases}

- Missing required configuration keys fail schema validation before the hook runs.
- Keep hook names and referenced session or data-source names aligned with the surrounding YAML.

## See also {: #see-also}

- [Configuration table](configuration/tableView.md)
- [YAML scaffold](configuration/yamlView.md)
- [Probes](../../index.md)
