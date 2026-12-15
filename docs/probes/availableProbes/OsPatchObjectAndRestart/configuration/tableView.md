---
id: probes.availableProbes.OsPatchObjectAndRestart.configuration.tableView
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-27
applies_to: [probes]
keywords: [probes, reference]
summary: "Reference page for OsPatchObjectAndRestart Configurations Table View."
---
<!-- Verified-against: QaaS.PackageMirror/schemas/runner-family/latest/schema.json -->

# OsPatchObjectAndRestart Configurations Table View

> TL;DR — Use this generated field table to check property paths, types, required status, defaults, and descriptions.

## When to use {: #when-to-use}

Use this page when you need the exact field path or value type for a hook configuration before editing YAML.

## YAML configuration {: #yaml-configuration}

The table below mirrors the schema used by the YAML scaffold page. Nested rows use dotted paths and `[]` for list items.

| Property Path | Type | Required | Default | Description |
| ------------- | ---- | -------- | ------- | ----------- |
| `ProbeConfiguration` | `object or string` | &#10006 |  |  |
| `ProbeConfiguration.MergePatch` | `string` | &#10004 |  | JSON Merge Patch object as a string. Arrays are replaced in full and null removes a field. Example: {"data":{"mode":"test"}}. |
| `ProbeConfiguration.Name` | `string` | &#10004 |  | Object name in the configured OpenShift namespace. |
| `ProbeConfiguration.Resource` | `string` | &#10004 |  | Plural API resource name, for example configmaps or routes. |
| `ProbeConfiguration.Version` | `string` | &#10004 | `v1` | Resource API version within the group, for example v1. |
| `ProbeConfiguration.Group` | `string or null` | &#10006 |  | API group, for example apps or route.openshift.io. Omit for core resources such as ConfigMaps. |
| `ProbeConfiguration.IntervalBetweenDesiredStateChecksMs` | `integer or string` | &#10006 | `1000` | The interval in milliseconds between every check of the pod's state (if they are ready yet) |
| `ProbeConfiguration.TimeoutWaitForDesiredStateSeconds` | `integer or string` | &#10006 | `300` | Restart deadline in seconds. Expiry fails the action except for OsRestartPods with WaitForPodEndpointHealth disabled, which logs an error and continues. |
| `ProbeConfiguration.UseGlobalDict` | `string or true/false` | &#10006 | `False` | When true, missing probe configuration keys may be resolved from the shared global dictionary before local YAML/code values are applied. |
| `ProbeConfiguration.WaitForPodEndpointHealth` | `string or true/false` | &#10006 | `False` | Set true to wait for all desired, controller-owned replicas to be Ready and pass their declared HTTP(S) or TCP readiness and liveness probes in the same round. HTTP requires exactly 200. Discovered HTTPS uses the kubelet certificate policy. TCP requires a successful connection to the pod IP. Each pod needs at least one supported check. Exec, gRPC and explicit network hosts are unsupported. Runner needs access to pod IPs. TimeoutWaitForDesiredStateSeconds and IntervalBetweenDesiredStateChecksMs cover the rollout and checks together. The default is false. |
| `ProbeConfiguration.ApplicationLabels` | `list or string` | &#10004 |  | Pod label selectors in the configured OpenShift namespace, for example app=orders. Each pod matching any selector is restarted once. |
| `ProbeConfiguration.ApplicationLabels[]` | `string` | &#10006 |  |  |
| `ProbeConfiguration.Openshift` | `object or string` | &#10004 |  | The openshift environment to perform action in |
| `ProbeConfiguration.Openshift.Cluster` | `string` | &#10004 |  | The openshift cluster api |
| `ProbeConfiguration.Openshift.Namespace` | `string` | &#10004 |  | The openshift namespace the application is at |
| `ProbeConfiguration.Openshift.Password` | `string` | &#10004 |  | Password of the username with access to the openshift namespace and application |
| `ProbeConfiguration.Openshift.Username` | `string` | &#10004 |  | Username with access to the openshift namespace and application |
| `ProbeConfiguration.Openshift.AllowInvalidServerCertificates` | `string or true/false` | &#10006 | `True` | Allow invalid TLS certificates when connecting to the OpenShift API. Defaults to true to preserve the historical OpenShift probe behavior for local and self-signed clusters unless callers explicitly opt into strict validation. |

## Edge cases {: #edge-cases}

- Empty default cells mean the schema does not define a default value for that field.
- Required status applies to the immediate parent object shown by the property path.

## See also {: #see-also}

- [YAML scaffold](yamlView.md)
- [Overview](../overview.md)
