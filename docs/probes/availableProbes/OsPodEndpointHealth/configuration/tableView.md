---
id: probes.availableProbes.OsPodEndpointHealth.configuration.tableView
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-27
applies_to: [probes]
keywords: [probes, reference]
summary: "Reference page for OsPodEndpointHealth Configurations Table View."
---
<!-- Verified-against: QaaS.PackageMirror/schemas/runner-family/latest/schema.json -->

# OsPodEndpointHealth Configurations Table View

> TL;DR — Use this generated field table to check property paths, types, required status, defaults, and descriptions.

## When to use {: #when-to-use}

Use this page when you need the exact field path or value type for a hook configuration before editing YAML.

## YAML configuration {: #yaml-configuration}

The table below mirrors the schema used by the YAML scaffold page. Nested rows use dotted paths and `[]` for list items.

| Property Path | Type | Required | Default | Description |
| ------------- | ---- | -------- | ------- | ----------- |
| `ProbeConfiguration` | `object or string` | &#10006 |  |  |
| `ProbeConfiguration.IntervalBetweenDesiredStateChecksMs` | `integer or string` | &#10006 | `1000` | Polling interval in milliseconds for label-based discovery when Probes is omitted. |
| `ProbeConfiguration.SuccessMode` | `one of [SameRound / Independent]` | &#10006 |  | SameRound (default) requires all endpoints to pass in one round, using the shortest deadline and longest interval. Independent polls each endpoint on its own schedule until its first success. With ApplicationLabels, a replacement pod must pass its own checks. Both modes require every endpoint to pass. |
| `ProbeConfiguration.TimeoutWaitForDesiredStateSeconds` | `integer or string` | &#10006 | `60` | Deadline in seconds for label-based discovery when Probes is omitted. Explicit endpoint entries use their own TimeoutSeconds. |
| `ProbeConfiguration.UseGlobalDict` | `string or true/false` | &#10006 | `False` | When true, missing probe configuration keys may be resolved from the shared global dictionary before local YAML/code values are applied. |
| `ProbeConfiguration.ApplicationLabels` | `list or string or null` | &#10006 |  | Pod label selectors in Openshift.Namespace. Matches any selector and checks each matching pod once. Omit PodName from endpoint entries; omit Probes to discover readiness and liveness checks (HTTP 200 or TCP). |
| `ProbeConfiguration.ApplicationLabels[]` | `string` | &#10006 |  |  |
| `ProbeConfiguration.Probes` | `list or string or null` | &#10006 |  | Explicit endpoints to check on each target. With ApplicationLabels, omit Probes to discover HTTP(S) and TCP readiness and liveness checks on containers and restartable init containers. Discovery requires at least one supported check per pod. |
| `ProbeConfiguration.Probes[]` | `object or string` | &#10006 |  |  |
| `ProbeConfiguration.Probes[].ContainerName` | `string or null` | &#10006 |  | Optional application container to verify. All containers share the pod IP. |
| `ProbeConfiguration.Probes[].PodName` | `string or null` | &#10006 |  | Without ApplicationLabels, specify the name of the pod in Openshift.Namespace. |
| `ProbeConfiguration.Probes[].PollIntervalMs` | `integer or string` | &#10006 | `1000` | Delay in milliseconds between unsuccessful attempts. SameRound uses the longest interval. |
| `ProbeConfiguration.Probes[].RequestTimeoutSeconds` | `integer or string` | &#10006 | `1` | Seconds allowed for one HTTP request or TCP connection, bounded by the polling deadline. |
| `ProbeConfiguration.Probes[].TimeoutSeconds` | `integer or string` | &#10006 | `60` | Polling deadline in seconds after authentication. SameRound uses the shortest deadline. |
| `ProbeConfiguration.Probes[].Scheme` | `object or string` | &#10004 |  | Configure exactly one endpoint, Http or Tcp. |
| `ProbeConfiguration.Probes[].Scheme.Http` | `object or string` | &#10006 |  | Send an HTTP GET to the pod IP. Enable UseTls for HTTPS with server certificate validation. |
| `ProbeConfiguration.Probes[].Scheme.Http.Port` | `integer or string` | &#10004 |  | Numeric port on the pod IP, from 1 to 65535. |
| `ProbeConfiguration.Probes[].Scheme.Http.Path` | `string or null` | &#10006 | `/` | HTTP request path and optional query string. Defaults to /. |
| `ProbeConfiguration.Probes[].Scheme.Http.UseTls` | `string or true/false` | &#10006 | `False` | Use HTTPS and validate the application certificate for the pod IP. |
| `ProbeConfiguration.Probes[].Scheme.Http.ExpectedStatusCodes` | `list or string or null` | &#10006 |  | HTTP response codes (100–599) that pass. Omit to accept any 2xx. An explicit list replaces this range. |
| `ProbeConfiguration.Probes[].Scheme.Http.ExpectedStatusCodes[]` | `integer or string` | &#10006 |  |  |
| `ProbeConfiguration.Probes[].Scheme.Tcp` | `object or string` | &#10006 |  | Open a TCP connection to the pod IP. A successful connect passes the check. |
| `ProbeConfiguration.Probes[].Scheme.Tcp.Port` | `integer or string` | &#10004 |  | Numeric port on the pod IP, from 1 to 65535. |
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
