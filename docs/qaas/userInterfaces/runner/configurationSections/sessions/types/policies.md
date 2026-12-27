---
id: qaas.userinterfaces.runner.configurationsections.sessions.types.policies
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-22
applies_to: [runner]
keywords: [qaas, userinterfaces, runner, configurationsections, sessions, types]
summary: "Policies control communication action pace, retries, limits, and phased traffic patterns."
---
# Policies

> TL;DR — Policies control communication action pace, retries, limits, and phased traffic patterns.

Policies shape how [communication actions](../overview.md) behave while a session is running. They let you control pace, retries, limits, and phased traffic patterns without rewriting the action itself, which makes them the main lever for turning a simple functional check into a realistic workload profile.

Use them when the same [Publisher](publishers.md), [Consumer](consumers.md), [Transaction](transactions.md), or [Mocker Command](mockerCommands.md) needs to behave differently under smoke, load, soak, or ramp scenarios. In practice, policies are what let you keep one test definition and still express "send slowly", "burst in stages", "stop after this limit", or "keep pushing until timeout" in a clear, reusable way.

In order to see all the available policies visit [QaaS.Framework.Policies](../../../../../../framework/projects/policies.md).

## Fixed rate and catch-up {: #fixed-rate}

Set `LoadBalance.Rate` to the number of policy calls per `TimeIntervalMs`. Start with one publisher. Runner applies this policy after each successful send, or once per chunk on a chunk publisher. Parallel workers can already have sends in progress.

When supported by the installed Framework, a positive `MaxBurstSize` on `LoadBalance` keeps a fixed schedule and limits overdue calls that can proceed together. The current call counts toward the limit. Set it to 1 to drop missed slots. Omit it to retain the existing per-call timing. See the [fixed rate comparison](../../../../../quickStart/stressTesting.md#fixed-rate) for an example and the trade-offs after a pause.

## See also {: #see-also}

- [Sessions](../overview.md)
