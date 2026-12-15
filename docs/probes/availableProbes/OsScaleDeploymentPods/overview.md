---
id: probes.available.osscaledeploymentpods.overview
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-22
applies_to: [probes]
keywords: [probes, OsScaleDeploymentPods, ProbeConfiguration]
summary: "Probe that scales openshift deployments"
---
<!-- Verified-against: QaaS.Common.Probes\QaaS.Common.Probes\OsProbes\OsScaleDeploymentPods.cs -->

# OsScaleDeploymentPods

> TL;DR — Scales the named Deployment to DesiredNumberOfPods. WaitForPodEndpointHealth defaults to false, so the probe waits for the workload rollout. With WaitForPodEndpointHealth enabled, every desired replica, including surviving pods, must be Ready and pass its declared readiness and liveness checks in one round. HTTP(S) requires status 200 and TCP requires a connection to the pod IP. Scaling to zero waits for all owned pods to disappear. Runner must be able to get and update the Deployment, list its ReplicaSets and pods, and reach their endpoints. TimeoutWaitForDesiredStateSeconds bounds the wait after the update. Recovery data is saved only after success.

## When to use {: #when-to-use}

Scales a deployment to the configured replica count and waits until the desired state is reached.

This is useful when a scenario needs to increase or decrease deployment capacity as part of the setup.

## YAML configuration {: #yaml-configuration}

Use the hook name in the matching runtime section, then place hook-specific fields under the configuration object shown in the examples below.

## Minimal example {: #minimal-example}

```yaml
Sessions:
  - Name: ProbeSession
    Probes:
      - Name: OsScaleDeploymentPodsProbe
        Probe: OsScaleDeploymentPods
        ProbeConfiguration:
          UseGlobalDict: true
          ReplicaSetName: orders-api
          DesiredNumberOfPods: 3
          IntervalBetweenDesiredStateChecksMs: 1000
          TimeoutWaitForDesiredStateSeconds: 300
          Openshift:
            Cluster: https://api.cluster.local:6443
            Namespace: docs
            Username: docs-user
            Password: docs-password
```

## Realistic example {: #realistic-example}

This probe scales the `orders-api` deployment to three pods and waits until the deployment reports that desired state.

It is a controlled capacity-management step inside the scenario flow.

### Global Dictionary Behavior {: #global-dictionary-behavior}

With `UseGlobalDict: true`, missing shared cluster settings can be resolved from `Os/Defaults`, and missing `DesiredNumberOfPods` can be restored from `Os/Recovery/Scale/Deployment/<ReplicaSetName>` after an earlier probe in the same execution and session captured the pre-change state.

The probe writes its pre-change snapshot to the unique canonical scoped path for the current probe execution and then updates the recovery alias so a later rollback probe can reuse it. This is useful when you want to scale a deployment down and then restore its previous replica count later in the same session.

No additional per-probe recovery caveat applies beyond the execution and session scoping rules.

When `UseGlobalDict` is `false`, the probe keeps the current behavior: it uses only local YAML or code configuration and does not read or write probe-global-dictionary state.

## Edge cases {: #edge-cases}

- Missing required configuration keys fail schema validation before the hook runs.
- Keep hook names and referenced session or data-source names aligned with the surrounding YAML.

## See also {: #see-also}

- [Configuration table](configuration/tableView.md)
- [YAML scaffold](configuration/yamlView.md)
- [Probes](../../index.md)
