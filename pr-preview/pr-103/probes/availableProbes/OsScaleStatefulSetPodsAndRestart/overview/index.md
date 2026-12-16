# OsScaleStatefulSetPodsAndRestart

> TL;DR — Sets the replica count and forces a StatefulSet rollout in one update. Even when values already match, every owned pod must be replaced and Ready before the timeout. Set ReplicaSetName to the StatefulSet name. OnDelete requires pod delete access. RollingUpdate partitions that retain old replicas are rejected. Scaling to zero waits for all owned pods to disappear. Runner needs workload get/update and pod list access. Recovery is saved only after the rollout succeeds. WaitForPodEndpointHealth defaults to false. Set it to true to require every desired replica to pass its declared readiness and liveness checks in one polling round. HTTP(S) requires status 200 and TCP requires a connection to the pod IP. Each pod needs a supported check and Runner must reach its endpoints. TimeoutWaitForDesiredStateSeconds bounds the wait, including endpoint checks. Expiry fails the action.

## When to use

Set the replica count and replace pods that would otherwise survive a scale operation.

## YAML configuration

Use the hook name in the matching runtime section, then place hook-specific fields under the configuration object shown in the examples below.

## Minimal example

```yaml
Sessions:
  - Name: ConfigureOrders
    Probes:
      - Name: RestartOrders
        Probe: OsScaleStatefulSetPodsAndRestart
        ProbeConfiguration:
          ReplicaSetName: orders-worker
          DesiredNumberOfPods: 3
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

All three replicas must come from this rollout. Setting DesiredNumberOfPods to zero waits for the owned pods to disappear and skips endpoint checks.

With `WaitForPodEndpointHealth: true`, Runner checks all desired replicas every second within the 180-second deadline. Each pod must declare at least one supported readiness or liveness check. All checks must pass in the same round. Omit the flag to wait for Ready replacements without direct endpoint requests.

## Edge cases

- Missing required configuration keys fail schema validation before the hook runs.
- Keep hook names and referenced session or data-source names aligned with the surrounding YAML.

## See also

- [Configuration table](https://TheSmokeTeam.github.io/qaas-docs/probes/availableProbes/OsScaleStatefulSetPodsAndRestart/configuration/tableView/index.md)
- [YAML scaffold](https://TheSmokeTeam.github.io/qaas-docs/probes/availableProbes/OsScaleStatefulSetPodsAndRestart/configuration/yamlView/index.md)
- [Probes](https://TheSmokeTeam.github.io/qaas-docs/probes/index.md)
