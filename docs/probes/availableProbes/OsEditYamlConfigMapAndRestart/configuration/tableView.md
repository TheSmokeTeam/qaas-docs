---
id: probes.availableProbes.OsEditYamlConfigMapAndRestart.configuration.tableView
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-27
applies_to: [probes]
keywords: [probes, reference]
summary: "Reference page for OsEditYamlConfigMapAndRestart Configurations Table View."
---
<!-- Verified-against: QaaS.PackageMirror/schemas/runner-family/latest/schema.json -->

# OsEditYamlConfigMapAndRestart Configurations Table View

> TL;DR — Use this generated field table to check property paths, types, required status, defaults, and descriptions.

## When to use {: #when-to-use}

Use this page when you need the exact field path or value type for a hook configuration before editing YAML.

## YAML configuration {: #yaml-configuration}

The table below mirrors the schema used by the YAML scaffold page. Nested rows use dotted paths and `[]` for list items.

| Property Path | Type | Required | Default | Description |
| ------------- | ---- | -------- | ------- | ----------- |
| `ProbeConfiguration` | `object or string` | &#10006 |  |  |
| `ProbeConfiguration.ConfigMapName` | `string` | &#10004 |  | The config map to edit |
| `ProbeConfiguration.ConfigMapYamlFileName` | `string` | &#10006 | `ConfigMap.yml` | The name of the yaml file inside the config map data |
| `ProbeConfiguration.IntervalBetweenDesiredStateChecksMs` | `integer or string` | &#10006 | `1000` | Interval in milliseconds between replacement checks. |
| `ProbeConfiguration.TimeoutWaitForDesiredStateSeconds` | `integer or string` | &#10006 | `300` | Deadline in seconds for selection, update, deletion and readiness. Expiry fails the action. |
| `ProbeConfiguration.UseGlobalDict` | `string or true/false` | &#10006 | `False` | When true, missing probe configuration keys may be resolved from the shared global dictionary before local YAML/code values are applied. |
| `ProbeConfiguration.ValuesToEdit` | `object or string` | &#10006 |  | Existing JSONPath expressions mapped to replacement values. For example, path.to.yaml.value[0]: new value |
| `ProbeConfiguration.WaitForPodEndpointHealth` | `string or true/false` | &#10006 | `False` | Set true to wait for all desired, controller-owned replicas to be Ready and pass their declared HTTP(S) or TCP readiness and liveness probes in the same round. HTTP requires exactly 200. Discovered HTTPS uses the kubelet certificate policy. TCP requires a successful connection to the pod IP. Each pod needs at least one supported check. Exec, gRPC and explicit network hosts are unsupported. Runner needs access to pod IPs. TimeoutWaitForDesiredStateSeconds and IntervalBetweenDesiredStateChecksMs cover the rollout and checks together. The default is false. |
| `ProbeConfiguration.ApplicationLabels` | `list or string` | &#10004 |  | Restart pods matching any selector, for example app=orders. Select all consumers of the ConfigMap. |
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
