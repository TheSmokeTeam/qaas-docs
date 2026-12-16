# OsPatchObjectAndRestart

> TL;DR — Applies a JSON Merge Patch to one namespaced Kubernetes or OpenShift object, then deletes the pods selected by ApplicationLabels with UID preconditions. Select all consumers that should reload the object. Runner needs patch access to the object, pod list/delete and workload and ReplicaSet read access. A failed patch prevents deletion. A later failure leaves the patch applied. No automatic rollback is recorded. Replacement pods must be Ready. WaitForPodEndpointHealth defaults to false. Set it to true to require every desired replica to pass its declared readiness and liveness checks in one polling round. HTTP(S) requires status 200 and TCP requires a connection to the pod IP. Each pod needs a supported check and Runner must reach its endpoints. TimeoutWaitForDesiredStateSeconds bounds the wait, including endpoint checks. Expiry fails the action.

## When to use

Patch a namespaced resource and restart the pods that consume it.

## YAML configuration

Use the hook name in the matching runtime section, then place hook-specific fields under the configuration object shown in the examples below.

## Minimal example

```yaml
Sessions:
  - Name: ConfigureOrders
    Probes:
      - Name: RestartOrders
        Probe: OsPatchObjectAndRestart
        ProbeConfiguration:
          Resource: configmaps
          Name: orders-config
          Version: v1
          MergePatch: '{"data":{"mode":"test"}}'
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

## Realistic example

This example changes the mode key on a core ConfigMap. Omit Group for core resources. For a grouped resource, set Group to its API group and Resource to the plural resource name. A JSON Merge Patch replaces arrays in full and removes fields set to null. A successful patch persists if the restart later fails.

With `WaitForPodEndpointHealth: true`, Runner checks all desired replicas every second within the 180-second deadline. Each pod must declare at least one supported readiness or liveness check. All checks must pass in the same round. Omit the flag to wait for Ready replacements without direct endpoint requests.

## Edge cases

- Missing required configuration keys fail schema validation before the hook runs.
- Keep hook names and referenced session or data-source names aligned with the surrounding YAML.

## See also

- [Configuration table](https://TheSmokeTeam.github.io/qaas-docs/probes/availableProbes/OsPatchObjectAndRestart/configuration/tableView/index.md)
- [YAML scaffold](https://TheSmokeTeam.github.io/qaas-docs/probes/availableProbes/OsPatchObjectAndRestart/configuration/yamlView/index.md)
- [Probes](https://TheSmokeTeam.github.io/qaas-docs/probes/index.md)
