---
id: probes.availableProbes.OsUpdateStatefulSetResourcesAndRestart.overview
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-27
applies_to: [probes]
keywords: [probes, reference]
summary: "Reference page for OsUpdateStatefulSetResourcesAndRestart."
---
<!-- Verified-against: QaaS.Common.Probes/QaaS.Common.Probes/OsProbes/OsUpdateStatefulSetResourcesAndRestart.cs -->

# OsUpdateStatefulSetResourcesAndRestart

> TL;DR — Updates the selected container CPU and memory settings and forces a StatefulSet rollout in one update. Even when values already match, every owned pod must be replaced and Ready before the timeout. Set ReplicaSetName to the StatefulSet name. OnDelete requires pod delete access. RollingUpdate partitions that retain old replicas are rejected. Runner needs workload get/update and pod list access. Recovery is saved only after the rollout succeeds. WaitForPodEndpointHealth defaults to false. Set it to true to require every desired replica to pass its declared readiness and liveness checks in one polling round. HTTP(S) requires status 200 and TCP requires a connection to the pod IP. Each pod needs a supported check and Runner must reach its endpoints. TimeoutWaitForDesiredStateSeconds bounds the wait, including endpoint checks. Expiry fails the action.

## When to use {: #when-to-use}

Replace pods after changing CPU and memory settings for a container.

## YAML configuration {: #yaml-configuration}

Use the hook name in the matching runtime section, then place hook-specific fields under the configuration object shown in the examples below.

## Minimal example {: #minimal-example}

```yaml
Sessions:
  - Name: ConfigureOrders
    Probes:
      - Name: RestartOrders
        Probe: OsUpdateStatefulSetResourcesAndRestart
        ProbeConfiguration:
          ReplicaSetName: orders-worker
          ContainerName: worker
          DesiredResources:
            Requests:
              Cpu: 500m
              Memory: 512Mi
            Limits:
              Cpu: 1500m
              Memory: 2Gi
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

The worker container requests 500 millicores and 512 MiB. Its limits are 1.5 cores and 2 GiB. Allow enough schedulable capacity for the rollout.

With `WaitForPodEndpointHealth: true`, Runner checks all desired replicas every second within the 180-second deadline. Each pod must declare at least one supported readiness or liveness check. All checks must pass in the same round. Omit the flag to wait for Ready replacements without direct endpoint requests.

## Edge cases {: #edge-cases}

- Missing required configuration keys fail schema validation before the hook runs.
- Keep hook names and referenced session or data-source names aligned with the surrounding YAML.

## See also {: #see-also}

- [Configuration table](configuration/tableView.md)
- [YAML scaffold](configuration/yamlView.md)
- [Probes](../../index.md)
