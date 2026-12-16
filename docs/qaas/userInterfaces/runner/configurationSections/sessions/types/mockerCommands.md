---
id: qaas.userinterfaces.runner.configurationsections.sessions.types.mockercommands
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-22
applies_to: [runner]
keywords: [qaas, userinterfaces, runner, configurationsections, sessions, types]
summary: "Mocker commands let Runner sessions control a Redis-backed QaaS.Mocker Controller."
---
# Mocker Commands

> TL;DR — Mocker commands let Runner sessions control a Redis-backed QaaS.Mocker Controller.

Mocker commands connect [QaaS.Runner](../../../../../../qaas/index.md) tests to [QaaS.Mocker](../../../../../../mocker/index.md) servers through the Redis-backed Mocker controller. They let a test dynamically change mock behavior, trigger mock-side actions, or consume mock activity during the execution of a test session.

For the transport-side configuration, see [QaaS.Mocker Servers](../../../../../../mocker/userInterfaces/mocker/configurationSections/server/overview.md).

At runtime the Runner connects to Redis, publishes ping requests to discover live Mocker server instances for `ServerName`, sends the configured `Command` to each discovered instance, waits for acknowledgements, and fails if any expected instance does not report success within the retry window.

Use this page for behavior and YAML shape. The same action can be built in C# with the [MockerCommandBuilder API](../../../../../../qaas/functions/builders/mocker-commands.md); that page is the function reference for the code-first surface.

**Table Property Path** - `Sessions[].MockerCommands[]`

## ChangeActionStub {: #changeactionstub}

Changes the transaction stub used by a named mock action. The command updates Mocker runtime state and does not create session `Input` or `Output`.

**Table Property Path** - `Sessions[].MockerCommands[].Command.ChangeActionStub`

```yaml
ChangeActionStub:
  ActionName: Checkout
  StubName: FastResponse
```

## TriggerAction {: #triggeraction}

Triggers a named mock action on the Mocker side. The command asks the selected Mocker instances to execute the action and does not create session `Input` or `Output`.

**Table Property Path** - `Sessions[].MockerCommands[].Command.TriggerAction`

```yaml
TriggerAction:
  ActionName: SendUpdate
  TimeoutMs: 5000
```

## Consume {: #consume}

Consumes data captured by the Mocker. After the Redis command succeeds, the Runner reads the Mocker input and/or output Redis queues selected by the server's reported `InputOutputState`. It pops queue items until the consume timeout elapses without another item, applies input and output filters, optionally deserializes the bodies, and stores the consumed values as session `Input` and `Output`.

**Table Property Path** - `Sessions[].MockerCommands[].Command.Consume`

```yaml
Consume:
  TimeoutMs: 5000
```

???- info "Data Structure"
    === ":octicons-file-code-16: `Input`"
        ```yaml
        Body: <byte[]>
        MetaData:
          Http:
            Uri: <Uri>
            RequestHeaders: <IDictionary<string, string>>
        ```
    === ":octicons-file-code-16: `Output`"
        ```yaml
        Body: <byte[]>
        ```

## Tune discovery and replay {: #discovery-and-replay}

Measure instance discovery and data transfer separately during a [stress test](../../../../../quickStart/stressTesting.md). Use these options only when your Runner schema includes them.

- Set `DiscoveryDurationMs` alongside `Command` to bound the wait for instance announcements on each attempt. It defaults to `RequestDurationMs`. Shortening discovery can miss slower instances even when the command timeout is long. Verify the full expected set of instances.
- `Consume.PopBatchSize` defaults to 1. On Redis 6.2 or later, try 16 or 32 for many small entries. The entire batch leaves Redis before filtering and deserialization. An error can leave later entries in that batch unavailable for replay. Keep 1 when you need single-entry removal or large payloads would exceed your memory budget.
- For sparse traffic, try `Consume.PollIntervalMs: 1`. The default of 0 polls continuously. A positive value pauses only when Redis returns no items. It reduces idle traffic at the cost of extra pickup latency. Keep it well below `Consume.TimeoutMs` and verify the last capture after a quiet period. Scheduling delays can cause the reader to miss an item close to the idle deadline.

### Redis control and capture {: #tune-redis}

Merge this into a `Sessions[].MockerCommands[]` item with a working `Redis` connection and `ServerName`. Use exactly one command. For a controlled comparison, keep `RequestDurationMs` at 3,000 ms and `RequestRetries` at 3 (the defaults). The latter is the maximum number of attempts **in each phase**, discovery and command delivery. Shorten the discovery window only after measuring the slowest instance under load.

```yaml
DiscoveryDurationMs: 1000
RequestDurationMs: 3000
RequestRetries: 3
Command:
  Consume:
    TimeoutMs: 5000
    PopBatchSize: 16
    PollIntervalMs: 1
```

- For [Consume](mockerCommands.md#consume), compare one pop with 16 at the default poll interval, then test a 1 ms idle pause separately. Check counts on every instance and direction. Batch removal is destructive. Keep capture queues separate from other runs.
- For [ChangeActionStub](mockerCommands.md#changeactionstub), replace the mapping under `Command` with the named stub example. Switch once per phase and check acknowledgements from every intended instance before measuring traffic. Concurrent changes can race. A missing reply can leave an instance already switched.
- For [TriggerAction](mockerCommands.md#triggeraction), use the named action example under `Command`. The socket action's `TimeoutMs` controls its active window. The default of zero gives no sustained window. A new trigger can restart the timer. Check unique events at the receiver before repeating a trigger.

## See also {: #see-also}

- [Sessions](../overview.md)
