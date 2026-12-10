---
id: probes.availableProbes.OsPodEndpointHealth.overview
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-27
applies_to: [probes]
keywords: [probes, reference]
summary: "Reference page for OsPodEndpointHealth."
---
<!-- Verified-against: QaaS.Common.Probes/QaaS.Common.Probes/OsProbes/OsPodEndpointHealth.cs -->

# OsPodEndpointHealth

> TL;DR — Waits for configured HTTP, HTTPS or TCP endpoints on OpenShift pods using the shared OpenShift login. Configure one Http or Tcp record per endpoint. HTTP accepts any 2xx response by default. TCP passes when the connection opens. SameRound requires every endpoint to pass in one concurrent round. Independent stops each endpoint on its first success. A missed deadline fails the session action. Runner needs permission to get the pods and network access to their IPs and ports. Choose one branch from the YAML scaffold for each entry, for example Scheme: { Http: { Port: 8080, Path: /ready } } or Scheme: { Tcp: { Port: 6379 } }.

## When to use {: #when-to-use}

Waits for HTTP, HTTPS or TCP endpoints on named pods. Runner uses its shared OpenShift login to read the pod IP, then connects directly to each configured port. Grant the account permission to get pods in the namespace and allow Runner network access to those IPs and ports.

## YAML configuration {: #yaml-configuration}

Use the hook name in the matching runtime section, then place hook-specific fields under the configuration object shown in the examples below.

## Minimal example {: #minimal-example}

```yaml
Sessions:
  - Name: CheckOrders
    Probes:
      - Name: WaitForReadiness
        Probe: OsPodEndpointHealth
        ProbeConfiguration:
          Openshift:
            Cluster: https://api.cluster.local:6443
            Namespace: orders
            Username: docs-user
            Password: docs-password
          Probes:
            - PodName: orders-0
              Scheme:
                Http:
                  Port: 8081
                  Path: /ready
```

## Realistic example {: #realistic-example}

The example waits up to 60 seconds for a 2xx response on the readiness port. For a separate health path or TCP listener, add a list entry with its own port and exactly one of `Scheme.Http` or `Scheme.Tcp`. An explicit `ExpectedStatusCodes` list replaces the HTTP default. A TCP check passes when the connection opens.

Use `SameRound` (the default) to require all checks to pass together. It uses the shortest deadline and longest polling interval among the entries. Use `Independent` to stop polling each endpoint when it first passes. Both modes fail the action if an endpoint misses its deadline.

## Edge cases {: #edge-cases}

- Missing required configuration keys fail schema validation before the hook runs.
- Keep hook names and referenced session or data-source names aligned with the surrounding YAML.

## See also {: #see-also}

- [Configuration table](configuration/tableView.md)
- [YAML scaffold](configuration/yamlView.md)
- [Probes](../../index.md)
