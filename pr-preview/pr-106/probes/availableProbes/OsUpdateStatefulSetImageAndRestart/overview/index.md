# OsUpdateStatefulSetImageAndRestart

> TL;DR — Sets the selected container image and forces a StatefulSet rollout in one update. Even when values already match, every owned pod must be replaced and Ready before the timeout. Set ReplicaSetName to the StatefulSet name. OnDelete requires pod delete access. RollingUpdate partitions that retain old replicas are rejected. Runner needs workload get/update and pod list access. Recovery is saved only after the rollout succeeds. WaitForPodEndpointHealth defaults to false. Set it to true to require every desired replica to pass its declared readiness and liveness checks in one polling round. HTTP(S) requires status 200 and TCP requires a connection to the pod IP. Each pod needs a supported check and Runner must reach its endpoints. TimeoutWaitForDesiredStateSeconds bounds the wait, including endpoint checks. Expiry fails the action.

## When to use

Roll out a container image and verify that every replica was replaced, even when reusing a tag.

## YAML configuration

Use the hook name in the matching runtime section, then place hook-specific fields under the configuration object shown in the examples below.

## Minimal example

```yaml
Sessions:
  - Name: ConfigureOrders
    Probes:
      - Name: RestartOrders
        Probe: OsUpdateStatefulSetImageAndRestart
        ProbeConfiguration:
          ReplicaSetName: orders-worker
          ContainerName: worker
          DesiredImage: registry.local/orders-worker:2.1.0
          WaitForPodEndpointHealth: true
          TimeoutWaitForDesiredStateSeconds: 180
          IntervalBetweenDesiredStateChecksMs: 1000
          Openshift:
            Cluster: https://api.cluster.local:6443
            Namespace: docs
            Username: docs-user
            Password: docs-password
```

## Realistic example

The worker container uses version 2.1.0. To guarantee a particular build, supply an immutable image digest or a unique tag.

With `WaitForPodEndpointHealth: true`, Runner checks all desired replicas every second within the 180-second deadline. Each pod must declare at least one supported readiness or liveness check. All checks must pass in the same round. Omit the flag to wait for Ready replacements without direct endpoint requests.

## Edge cases

- Missing required configuration keys fail schema validation before the hook runs.
- Keep hook names and referenced session or data-source names aligned with the surrounding YAML.

## See also

- [Configuration table](https://TheSmokeTeam.github.io/qaas-docs/probes/availableProbes/OsUpdateStatefulSetImageAndRestart/configuration/tableView/index.md)
- [YAML scaffold](https://TheSmokeTeam.github.io/qaas-docs/probes/availableProbes/OsUpdateStatefulSetImageAndRestart/configuration/yamlView/index.md)
- [Probes](https://TheSmokeTeam.github.io/qaas-docs/probes/index.md)
