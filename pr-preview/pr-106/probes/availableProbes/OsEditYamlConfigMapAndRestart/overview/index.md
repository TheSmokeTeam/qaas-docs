# OsEditYamlConfigMapAndRestart

> TL;DR — Edits existing YAML paths in a ConfigMap, then deletes pods matching any ApplicationLabels selector. Select only consumers of this map. All selected pods must belong to Deployments or StatefulSets. Runner needs ConfigMap get/update, pod list/delete and workload and ReplicaSet read access. The probe waits for replacement UIDs and all replicas to be Ready. A failed restart leaves the edit applied. Recovery is saved after success. WaitForPodEndpointHealth defaults to false. Set it to true to require every desired replica to pass its declared readiness and liveness checks in one polling round. HTTP(S) requires status 200 and TCP requires a connection to the pod IP. Each pod needs a supported check and Runner must reach its endpoints. TimeoutWaitForDesiredStateSeconds bounds the wait, including endpoint checks. Expiry fails the action.

## When to use

Restart applications that read a YAML file from a ConfigMap at startup.

## YAML configuration

Use the hook name in the matching runtime section, then place hook-specific fields under the configuration object shown in the examples below.

## Minimal example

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

## Realistic example

The service.retries path must already exist in application.yaml. The probe checks pod ownership before writing. Include every consumer that needs to reload this file in ApplicationLabels.

With `WaitForPodEndpointHealth: true`, Runner checks all desired replicas every second within the 180-second deadline. Each pod must declare at least one supported readiness or liveness check. All checks must pass in the same round. Omit the flag to wait for Ready replacements without direct endpoint requests.

## Edge cases

- Missing required configuration keys fail schema validation before the hook runs.
- Keep hook names and referenced session or data-source names aligned with the surrounding YAML.

## See also

- [Configuration table](https://TheSmokeTeam.github.io/qaas-docs/probes/availableProbes/OsEditYamlConfigMapAndRestart/configuration/tableView/index.md)
- [YAML scaffold](https://TheSmokeTeam.github.io/qaas-docs/probes/availableProbes/OsEditYamlConfigMapAndRestart/configuration/yamlView/index.md)
- [Probes](https://TheSmokeTeam.github.io/qaas-docs/probes/index.md)
