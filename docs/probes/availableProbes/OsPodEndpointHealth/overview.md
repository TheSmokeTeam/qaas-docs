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

> TL;DR — Waits for HTTP, HTTPS or TCP endpoints on named or label-selected pods using the shared OpenShift login. Set ApplicationLabels (for example [app=orders]) to list pods matching any selector. Omit PodName from entries to apply each endpoint to every match. Omit Probes as well to read each container's readiness and liveness checks from the pod spec. Discovery requires exactly HTTP 200 or a successful TCP connect. Discovered HTTPS probes skip server certificate verification, as kubelet does. Explicit HTTPS endpoints validate the certificate. Named container ports and HTTP headers are supported. Exec, gRPC and custom network hosts cannot verify HTTP/TCP health on the pod IP. At least one matching pod and one check per pod are required. Configure one Http or Tcp record per endpoint. HTTP accepts any 2xx response by default. TCP passes when the connection opens. SameRound requires every endpoint to pass in one concurrent round. Independent stops each endpoint after its first success. With ApplicationLabels, replacement pods must pass their own checks. A missed deadline fails the session action. Runner needs permission to get named pods or list pods by label, and network access to their IPs and ports. The YAML scaffold shows all options. Choose a targeting mode and one scheme per entry. Omit ExpectedStatusCodes to accept any 2xx, or supply codes from 100 through 599. Example schemes are Scheme: { Http: { Port: 8080, Path: /ready } } or Scheme: { Tcp: { Port: 6379 } }.

## When to use {: #when-to-use}

Use this probe when a later session step needs an application endpoint to accept traffic. The example checks one named pod through the shared OpenShift connection.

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
