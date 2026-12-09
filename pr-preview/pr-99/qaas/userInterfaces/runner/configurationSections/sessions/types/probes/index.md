# Probes

> TL;DR — Probes run infrastructure actions in a session without adding interaction data to SessionData.

Probes are based on the `IProbe` hook contract and are actions that affect the system or its underlying infrastructure without saving interaction data, which means they do not modify the `SessionData` object at all.

Probes can use `SessionData` and [DataSources](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/dataSources/overview/index.md) in order to get relevant information to perform their action.

In order to see all of the available probes visit [QaaS.Common.Probes](https://TheSmokeTeam.github.io/qaas-docs/probes/index.md).

## Concurrency

A Runner probe action invokes `IProbe.Run` once. It has no `Parallel` field or `.WithParallelism` method. Separate probe actions in the same `Stage` can overlap with each other and other staged actions. Their hook implementations must tolerate any shared infrastructure they modify. A hook may expose its own concurrency setting in its `Configuration`; consult that hook's reference rather than adding publisher-style fields to the probe action.

Use probes for setup, checks and cleanup that match the hook's contract. Use [publishers](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#parallel-publishing) or [transactions](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/transactions/#parallel-requests) for paced traffic. Action stages determine launch order and delays, not completion barriers; a setup probe in an earlier stage is not by itself a guarantee that it has completed before traffic starts. See [action concurrency](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/overview/#action-concurrency).

## Check pod health over HTTP and TCP

`OsPodEndpointHealth` in QaaS.Common.Probes 1.6.0 uses one OpenShift login to look up the named pods. Runner needs permission to get pods in the namespace and network access to their pod IPs and ports. Supply the login placeholders from your runtime environment.

This session checks a health endpoint on port 8080, a readiness endpoint on port 8081 and a TCP listener on port 9000. Set `PodName` to the actual pod name. Each list entry selects one protocol.

```yaml
Sessions:
  - Name: CheckOrders
    Probes:
      - Name: WaitForOrders
        Probe: OsPodEndpointHealth
        ProbeConfiguration:
          Openshift:
            Cluster: ${OPENSHIFT_API}
            Namespace: orders
            Username: ${OPENSHIFT_USER}
            Password: ${OPENSHIFT_PASSWORD}
            AllowInvalidServerCertificates: false
          SuccessMode: SameRound
          Probes:
            - PodName: orders-0
              ContainerName: api
              Scheme:
                Http:
                  Port: 8080
                  Path: /health
            - PodName: orders-0
              Scheme:
                Http:
                  Port: 8081
                  Path: /ready
                  ExpectedStatusCodes: [200]
            - PodName: orders-0
              Scheme:
                Tcp:
                  Port: 9000
```

The health check accepts any 2xx response. The readiness check requires exactly 200. The TCP check passes when the connection opens. With `SameRound` (the default), all three must pass in one polling round. Use `Independent` to stop checking each endpoint after its first success.

Each entry defaults to a 60-second deadline after login, a one-second request timeout and a 1,000 ms polling interval. If entries have different settings, `SameRound` uses the shortest deadline and the longest interval. `Independent` uses each entry’s own schedule. A missed deadline fails the probe action. See the [endpoint configuration table](https://TheSmokeTeam.github.io/qaas-docs/probes/availableProbes/OsPodEndpointHealth/configuration/tableView/index.md) for HTTPS and all per-entry options.

## See also

- [Sessions](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/overview/index.md)
