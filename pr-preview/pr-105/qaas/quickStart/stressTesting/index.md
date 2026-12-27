# Stress testing and throughput

> TL;DR — Start with a small run that proves delivery. Increase one setting at a time and keep the fastest configuration that still meets your latency, memory and delivery requirements.

Use this guide to find the highest **sustained** rate at which your system delivers complete, correct results. Set the maximum test duration, acceptable error rate, p99 latency and memory budget before starting. Run only against a test environment you control.

- [Tune a workload with a coding assistant](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#tuning-workflow).
- [Run a checked Kafka example](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#checked-example) or [switch it to RabbitMQ](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#rabbit-example).
- [Test HTTP request concurrency](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#http-example) against an echo endpoint.
- [Measure the load](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#measure-load), then [increase it](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#increase-load).
- [Compare 15 cases per action](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#compare-load) with a repeatable test plan.
- [Tune each action and protocol](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#protocol-recipes) with YAML for your target. For CPU-bound runs, [compare .NET garbage collectors](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#server-gc).
- [Locate the bottleneck](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#find-bottleneck) and [check a long run](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#sustained-run).
- [Record a reproducible result](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#result-contract) for review and automated comparisons.

## Tune a workload with a coding assistant

Give the assistant the current Runner YAML, installed Runner and Framework versions, a test destination and a performance target. Specify the maximum load, duration, p99 latency, error rate and memory use. If the destination or limits are missing, ask for them before generating traffic. When only configuration is available, return a proposed experiment and mark performance as unmeasured.

1. **Establish a baseline.** Check the installed schema and run the unchanged workload in isolation. [Verify delivery](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#verify-run) before increasing load. Keep the payload, delivery guarantees, assertions, host limits and measurement window fixed.
1. **Choose one change from the evidence.** Use the [bottleneck table](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#find-bottleneck) and [protocol recipes](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#protocol-recipes). For example, if Kafka consumer lag grows, check partition ownership and downstream capacity before adding consumers. Record the exact YAML path, old value, proposed value and expected effect.
1. **Compare like for like.** [Repeat both cases](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#compare-load) at the same offered rate. Stop at any agreed limit. Drain pending work and reconcile IDs. If both cases meet the target, [raise the rate](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#increase-load) within the approved ceiling to compare sustained capacity.
1. **Return the evidence.** Include the smallest YAML diff and a [result row](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#result-contract) for each trial. Compare verified messages per second, p99, peak memory and backlog growth. Recommend a change only when repeated passing runs improve the requested metric without violating another limit. Otherwise keep the baseline and name the next measurement.

### Example tuning request

> Review my Kafka test and propose one way to increase sustained delivery. Use the attached configuration and receiver counts. Keep acknowledgements and full ID checks enabled. Explain which measurement supports the change, show the YAML diff and list the conditions that would make you revert it. Wait for the test destination and load limits before running it.

## Run a checked example

This example sends 10,000 distinct 1 KiB messages, consumes them and checks every ID and byte. It accepts out-of-order delivery. It fails on missing, duplicate, unexpected or changed messages. It exercises the generator, Runner, the broker, storage and assertion replay. For a service test, send to the service's input, read its output and adapt the assertion to its contract.

### Prepare an isolated project

Use .NET 10 and a [configured package source](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/installation/index.md). In an empty directory create the following four files. If you already use the Runner template, keep its project and entry point and check that it copies the YAML into the application output. The example uses QaaS.Runner 4.12.0, which brings in QaaS.Framework 1.10.0. Make sure both versions are available on your feed.

`Stress.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="QaaS.Runner" Version="4.12.0" />
  </ItemGroup>

  <ItemGroup>
    <None Update="test.qaas.yaml">
      <CopyToOutputDirectory>Always</CopyToOutputDirectory>
    </None>
  </ItemGroup>

</Project>
```

`Program.cs`

```csharp
Directory.SetCurrentDirectory(AppContext.BaseDirectory);
QaaS.Runner.Bootstrap.New(args).Run();
```

`StressHooks.cs`

The generator writes a four-byte ID followed by repeatable test data. The assertion pairs records by that ID. A dictionary keeps verification linear in the number of messages for these integer keys.

```csharp
using System.Buffers.Binary;
using System.Collections.Immutable;
using System.ComponentModel.DataAnnotations;
using QaaS.Framework.SDK.DataSourceObjects;
using QaaS.Framework.SDK.Hooks.Assertion;
using QaaS.Framework.SDK.Hooks.Generator;
using QaaS.Framework.SDK.Session.DataObjects;
using QaaS.Framework.SDK.Session.SessionDataObjects;

namespace StressExample;

public sealed class LoadShape
{
    [Range(1, int.MaxValue)]
    public int Count { get; set; }

    [Range(4, int.MaxValue)]
    public int Bytes { get; set; }

    [Range(100, 599)]
    public int? ExpectedHttpStatus { get; set; }
}

public sealed class Frames : BaseGenerator<LoadShape>
{
    public override IEnumerable<Data<object>> Generate(
        IImmutableList<SessionData> sessions,
        IImmutableList<DataSource> sources
    )
    {
        var random = new Random(741);
        for (var id = 0; id < Configuration.Count; id++)
        {
            var body = new byte[Configuration.Bytes];
            random.NextBytes(body);
            BinaryPrimitives.WriteInt32LittleEndian(body, id);
            yield return new Data<object> { Body = body };
        }
    }
}

public sealed class VerifyFrames : BaseAssertion<LoadShape>
{
    public override bool Assert(
        IImmutableList<SessionData> sessions,
        IImmutableList<DataSource> sources
    )
    {
        var session = sessions.Single();
        if (session.SessionFailures.Count != 0)
            throw new InvalidOperationException("Check the failed actions in this session.");

        var sent = session.Inputs!.Single().Data;
        var received = session.Outputs!.Single().Data;
        AssertionMessage =
            $"Expected {Configuration.Count}, sent {sent.Count}, received {received.Count}.";
        if (sent.Count != Configuration.Count || received.Count != Configuration.Count)
            return false;

        var byId = sent.Select(item => (byte[])item.Body!)
            .ToDictionary(body => BinaryPrimitives.ReadInt32LittleEndian(body));
        foreach (var item in received)
        {
            var body = (byte[])item.Body!;
            if (body.Length != Configuration.Bytes)
                return false;
            var id = BinaryPrimitives.ReadInt32LittleEndian(body);
            if (
                Configuration.ExpectedHttpStatus is { } status
                && (item.MetaData?.Http?.StatusCode != status || item.MetaData?.IoMatchIndex != id)
            )
                return false;
            if (
                id < 0
                || id >= Configuration.Count
                || !byId.Remove(id, out var expected)
                || !body.AsSpan().SequenceEqual(expected)
            )
                return false;
        }
        return byId.Count == 0;
    }
}
```

### Configure Kafka

Create an empty test topic named `qaas-stress-001` on an isolated plaintext Kafka listener at `localhost:9092`. The example uses one consumer and works with multiple partitions. Use a new topic **and** group ID for every run. A new group with `Earliest` on a reused topic can replay old records. Adjust both broker addresses when Runner runs in a container. The placeholder credentials are for this local plaintext example only.

`test.qaas.yaml`

```yaml
MetaData:
  Team: LoadLab
  System: Broker
Storages:
  - FileSystem:
      Path: SessionDataStorage
DataSources:
  - Name: Events
    Lazy: true
    Generator: Frames
    GeneratorConfiguration: &shape
      Count: 10000
      Bytes: 1024
Sessions:
  - Name: RoundTrip
    SaveData: true
    Stages:
      - StageNumber: 1
        TimeoutAfter: 1000
      - StageNumber: 2
        TimeoutAfter: 0
    Consumers:
      - Name: Receive
        Stage: 1
        InitialTimeoutMs: 30000
        TimeoutMs: 5000
        KafkaTopic:
          HostNames: [localhost:9092]
          Username: unused
          Password: unused
          SecurityProtocol: Plaintext
          TopicName: qaas-stress-001
          GroupId: qaas-check-001
          AutoOffsetReset: Earliest
          CommitMode: Batched
          CommitBatchSize: 100
    Publishers:
      - Name: Send
        Stage: 2
        DataSourceNames: [Events]
        KafkaTopic:
          HostNames: [localhost:9092]
          Username: unused
          Password: unused
          SecurityProtocol: Plaintext
          TopicName: qaas-stress-001
          Acks: All
          EnableIdempotence: true
          ReportDeliveryErrors: true
          FlushTimeoutMs: 35000
          MessageTimeoutMs: 30000
Assertions:
  - Name: CheckDelivery
    Assertion: VerifyFrames
    SessionNames: [RoundTrip]
    AssertionConfiguration: *shape
```

Stage 1 starts the consumer. `TimeoutAfter` delays starting stage 2 by 1,000 ms. It does not check broker readiness. `Earliest` and a fresh topic allow the first consumer to join after sending starts. The consumer allows 30 seconds for the first message. After that, it stops on a 5-second idle read. Increase the read timeouts for longer pauses.

The publisher asks for all in-sync replica acknowledgements and checks delivery errors on the producer. The consumer commits in batches of 100 receipts. A crash can replay the last uncommitted records. A commit records receipt. Cleanup can commit a pending offset after an error, even if a downstream action never saw the message. Check final IDs as well as offsets and inspect the session for action failures. If you need a commit on every receipt, use `CommitMode: PerMessage` and keep that choice constant in all comparisons.

### Switch the example to RabbitMQ

Use an isolated RabbitMQ broker. Before starting Runner, declare an empty queue named `qaas-stress-001` in virtual host `/`. Use a non-durable, non-exclusive queue with auto-delete off. Grant the test identity permission to declare, read and write it. Set `RABBIT_USER` and `RABBIT_PASSWORD` in the Runner process environment. Use a fresh queue name on both sides each run.

Verify the queue exists in the intended virtual host and has no messages or other consumers. RabbitMQ binds it to the default exchange when it is declared. Under load, the publisher can start before the consumer finishes declaring the queue. A stage delay cannot guarantee readiness. If a publish returns `312 NO_ROUTE`, check the host, virtual host and exact queue name before retrying. Reconcile any IDs already delivered.

Keep the rest of the file unchanged. Replace `KafkaTopic` and its children under `Receive` with this block, indented at the same level as `TimeoutMs`.

```yaml
RabbitMq:
  Host: localhost
  Port: 5672
  Username: ${RABBIT_USER}
  Password: ${RABBIT_PASSWORD}
  QueueName: qaas-stress-001
  UseSubscription: true
  PrefetchCount: 32
```

Replace `KafkaTopic` and its children under `Send` with this block, indented at the same level as `DataSourceNames`.

```yaml
RabbitMq:
  Host: localhost
  Port: 5672
  Username: ${RABBIT_USER}
  Password: ${RABBIT_PASSWORD}
  QueueName: qaas-stress-001
  PublisherConfirms: true
```

`UseSubscription` enables push delivery with bounded prefetch. `PublisherConfirms` waits for broker confirmation. Queue durability, message persistence and successful processing by an application are separate guarantees.

### Build, act and verify

For a first run, use `-l Information` on `act` or `run` to see action initialization, session stages and final counts. Use `-l Debug` to trace individual action starts and finishes. Some protocols also log each message at this level. For live progress during long stages, monitor the receiver and broker lag. The timed examples use `-l Warning` to limit output. Keep the same logging level on both sides of a comparison and retain warnings and errors.

From the project directory run each command in order. Check the exit code before continuing. Treat the resolved template and logs as sensitive because they may contain credentials.

```bash
dotnet build -c Release
dotnet run -c Release --no-build -- template test.qaas.yaml
dotnet run -c Release --no-build -- act test.qaas.yaml -l Warning
dotnet run -c Release --no-build -- assert test.qaas.yaml -l Warning
```

Expect exit code zero and a passed `CheckDelivery` assertion in `allure-results`. With the entry point above, look under `bin/Release/net10.0` for the output. `act` stores the session in `SessionDataStorage`. Repeat `assert` against that storage without sending more messages. Use an isolated output directory per run so stale results cannot mask a failure.

To include assertions in the same invocation, start a **fresh** test and use this command in place of `act` and `assert`.

```bash
dotnet run -c Release --no-build -- run test.qaas.yaml -l Warning
```

Rebuild after each source or YAML change. For a negative control, make a copy of the YAML next to the **built** application. In the copy replace `AssertionConfiguration: *shape` with an explicit mapping containing `Count: 10001` and `Bytes: 1024`. Replay `assert` using the copy and the original stored data. Expect `CheckDelivery` to fail with a nonzero exit code. Restore the original assertion before measuring.

## Measure delivered load

Choose one window and one source of truth. At the receiving system, count distinct, validated IDs and their payload bytes during that window. Count errors, retries and duplicate deliveries separately. Compare broker backlog and outstanding sends at both boundaries. If they grow, the offered rate exceeds the observed completion rate.

| Metric               | Calculation or observation                                                                                                                        |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Delivered messages/s | Unique valid completions divided by elapsed seconds                                                                                               |
| Payload MB/s         | Sum of their payload bytes divided by seconds and 1,000,000                                                                                       |
| Payload Gbit/s       | Sum of their payload bytes multiplied by 8, divided by seconds and 1,000,000,000                                                                  |
| Whole-run rate       | Verified completions divided by wall time, including startup, idle waits, flush, storage and any assertions you timed                             |
| Latency              | Correlate start and completion by ID. Report median, p95, p99, maximum, timeouts and failures. Use one monotonic clock or verify clock alignment. |

For example, 10,000 valid messages of 1,024 bytes in a two-second delivery window equal 5,000 messages/s, 5.12 MB/s or 0.04096 Gbit/s. One decimal GB/s equals eight Gbit/s. Payload excludes protocol framing and replication. Do not add the sent and received bytes of the same one-way transfer.

Record rates per action as well as the aggregate. Count one request with its response as one transaction and state which payloads you include. For bulk operations, report both batches/s and rows/s.

Use a stopwatch around the commands for whole-run time. For a steady-state rate use independent application or broker counters over a fixed interval after warm-up, then reconcile the final IDs. The sample's idle timeout contributes to whole-run time. A Kafka enqueue timestamp alone cannot measure broker delivery latency. A consumer can receive a RabbitMQ message before the producer sees its confirmation. For end-to-end timing, start before sending and stop at the verified receiver. Avoid subtracting a publish completion timestamp from a receipt timestamp.

## Increase load in steps

1. Run a small correctness check, then a warm-up. Use the same Release build, process limits, delivery settings and logging level for each comparison.
1. Try 64 B, 1 KiB and 64 KiB bodies. Raise client and broker message limits only if appropriate. Reduce `Count` for large bodies so the fully captured sample fits memory.
1. For a paced test, add the policy below to `Send` alongside `DataSourceNames`. Try rates below and above the target. Remove the policy for an unpaced ceiling test. A target rate is a request. Measure what actually completed.
1. Try one, two, four and eight workers using `Parallel.Parallelism` on a publisher or transaction that supports parallel calls. Stop increasing it when latency or backlog grows without a useful gain. Multiple workers can change ordering.
1. Repeat each promising configuration at least three times, alternating baseline and candidate order. Report the median and range. Keep slow and failed runs visible.

```yaml
Policies:
  - LoadBalance:
      Rate: 2000
      TimeIntervalMs: 1000
```

At 2,000 messages per second this policy targets one message every 0.5 ms. Fine-grained pacing can consume CPU. If independent actions each have a rate policy, budget for their combined load.

### Keep a fixed rate after a pause

If your installed schema includes `MaxBurstSize`, compare the policy above with a second run that adds `MaxBurstSize: 64` alongside `TimeIntervalMs`. This opts into a fixed schedule. A late call can use an overdue slot. The limit includes the current call. Older slots are discarded. Omit the field for the original per-call delay.

At 2,000 calls/s a 20 ms pause costs about 40 slots. A limit of 64 lets those calls catch up quickly. A limit of 1 prevents catch-up. Use the smaller limit if a short spike would invalidate the test. Compare peak completions in 1 ms, p99 latency, CPU usage and the sustained rate. Tight spacing can use more CPU even when the average rate looks right.

Runner applies the publisher policy **after** each successful send. Parallel sends may already be in flight. A policy cannot guarantee a strict limit on the number of messages reaching the broker in an interval. For confirmed RabbitMQ chunks of 32, a target of 2,000 messages/s needs `Rate: 62.5` with `TimeIntervalMs: 1000` and full chunks. A burst size of 2 then allows up to two overdue chunks. Check how often a byte limit or the end of a batch produces shorter chunks.

### Compare 15 cases per action

Pick a target in **valid messages per second** for each payload size. For a byte-rate target, divide bytes per second by bytes per message and round up. To deliver 1 GB/s, the receiver needs 976,563 messages/s at 1 KiB or 15,259 messages/s at 64 KiB. These are capacity calculations. A particular broker, network or receiver may deliver much less.

1. Start with one action and a checked receiver. Try 64 B, 1 KiB and 64 KiB. At each size, offer 25%, 50%, 75%, 100% and 125% of the target, subject to the agreed safety limits. If the next step is unsafe, record the reason and stop.
1. For a single-message publisher use the rate policy above. For a reader, control the upstream feed. When a policy counts chunks, measure the actual number of records in each chunk. A byte limit can leave chunks partially filled.
1. Keep the same warm-up and measurement windows in each trial. For long tests use the [memory and verification checks](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#sustained-run) before increasing the count. Record the offered rate as well as the delivered rate. If the sender slows down while waiting for replies, a low p99 can hide overload.
1. Start tuning at the first rate where the delivered rate falls short or the backlog keeps growing. Change one setting and repeat the same case. Compare with a direct client using the same payloads, acknowledgements, concurrency and receipt checks to separate Runner overhead from service limits.
1. Repeat with the actual mix of actions. Divide a shared target among publishers and reconcile disjoint ID ranges at the receiver. End with a sustained run at the highest rate that repeatedly passes.

### Reuse data across actions

If several actions need the same finite set of expensive test records, select one [data source](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/dataSources/overview/index.md) by name and leave `Lazy` unset. The source keeps the materialized records in memory. Treat their payloads as read-only. With concurrent cache initialization support, simultaneous readers share one successful generation. A failed generation can run again on a later read. Keep generator dependencies acyclic and avoid waiting for another reader of the same source.

Use `Lazy: true` for a stream or when each action must invoke the generator separately. This does not make a generator thread-safe. For disjoint traffic, give each publisher a separate source with a distinct ID range. Verify the union of the ranges at the receiver.

### Compare .NET garbage collectors

If Runner uses most of a dedicated load generator's CPU and allocates heavily, compare workstation GC with server GC. Start with the unchanged project. Then run each command separately on .NET 10 using the [checked example](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#verify-run). Prepare fresh destinations and rebuild the copied YAML before **each** run. Keep the same inputs, CPU and memory limits, logging, delivery requirements and assertions.

```bash
dotnet run -c Release --no-build -e DOTNET_gcServer=0 -- run test.qaas.yaml -l Warning
```

```bash
dotnet run -c Release --no-build -e DOTNET_gcServer=1 -- run test.qaas.yaml -l Warning
```

The `-e` option before `--` applies to that process. These are runtime settings, outside Runner YAML. Check `System.Runtime.GCSettings.IsServerGC` in the running application. A host limited to one logical processor uses workstation GC. Omit `-e` to return to the project's normal configuration.

Alternate the order over several sustained runs. Server GC can increase throughput on a multicore machine but compete with co-located services for CPU and memory. Compare CPU per valid completion, working set, pauses, p99 latency and queue-full warnings. Reject a faster median if the slow runs violate your limits.

### Compare broker settings

Check the schema for the exact packages in the test project. Older packages may lack some of the optional fields below. Skip an experiment if any of its fields are unavailable. Run both sides with identical versions, independent fresh destinations and the full `CheckDelivery` assertion.

#### Kafka

The checked example already enables batched receipt commits. For a default comparison, remove both `CommitMode` and `CommitBatchSize` from `Receive.KafkaTopic`. Use a small count first. Each default read waits for its offset commit. Keep the original fields when checking an existing workload for regressions.

1. **Isolate the publisher.** Measure a short run and a sustained run with the same acknowledgements, idempotence and key distribution. Record time to first delivery, sustained deliveries per second and final flush time separately. A new client can spend much of a short test discovering brokers and acquiring a producer ID. Keep a continuous stream in one publisher when that matches the workload.
1. **Isolate the consumer.** Fill a fresh topic first, then read it with a fresh group. Record time to first receipt and the rate after that receipt. If the topic has a backlog, measure commit latency before reducing the fetch wait. Compare [per-message and batched receipts](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#kafka-batched-receipt-commits) only if replay is acceptable.
1. **Recheck the complete session.** Restore both actions. Check lag, committed offsets per partition, saved histories and unique delivered IDs after draining. When comparing with a direct client, match the acknowledgement policy, partitioning, commit frequency, retries and flush boundary. Record whether the client also retains history.

To isolate producer polling, add `ManualPollIntervalMessages: 32` under `Send` → `KafkaTopic` and compare with the default of zero. Keep `ReportDeliveryErrors: true`. Measure flush time and test delayed delivery failures during quiet periods. Positive intervals defer callback processing until another poll or flush.

To test a single fixed partition, use a dedicated topic and set `Partition: 0` under `Send` → `KafkaTopic` in both runs. In the second run add `AssignedPartition: 0` under `Receive` → `KafkaTopic`. Keep the group ID unique per run. Check that the assigned reader owns that partition exclusively and other partitions receive no messages. Assignment bypasses group balancing. See [consumer options](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#consumer-receipts).

For a long session, check the broker logs for a group coordinator move if commits fail with Kafka errors 14, 15 or 16. Record the time it takes to load group offsets. In an isolated repeat, try `RetryBackoffMs: 900` and `RetryBackoffMaxMs: 2500` under `Receive` → `KafkaTopic`. These example values adjust the client's first and maximum retry delays. A longer delay can help a coordinator finish loading, but it can also prolong a short interruption. Keep enough time in `MaxPollIntervalMs` for the slowest batch and retries. Compare lag, p99 latency, action failures and final IDs. Leave the settings out when testing the client defaults.

If the client reports `Local_TimedOutQueue`, the commit expired before the client could send it. Check local CPU, memory, disk and broker availability before raising the load. A fixed partition reader in `Batched` mode can retry this error up to twice. A timeout after transmission has an uncertain result. Check committed offsets and compare received IDs before replaying traffic.

#### RabbitMQ

Test a single channel first. If Runner and Framework support confirmed RabbitMQ chunks, keep `PublisherConfirms: true` and omit `Parallel`. Add this block to `Send` alongside `DataSourceNames`.

```yaml
Chunk:
  ChunkSize: 32
  MaxBytes: 1048576
```

Compare with the same queue example without `Chunk`. Use an unpaced test and try `Count: 10003` to include a partial chunk. Check confirmation latency as well as throughput. The publisher waits for all outstanding confirmations before completing the chunk. A failed chunk can leave some messages delivered. Reconcile by ID before retrying. Count and rate policies apply to **chunks** in this mode.

To test parallel publishing separately, remove `Chunk`. Add this block to `Send` alongside `DataSourceNames` in both runs.

```yaml
Parallel:
  Parallelism: 4
```

Keep `PublisherConfirms: true` and start with one publishing channel. Add `PublisherChannelCount: 4` under `Send` → `RabbitMq` in the second run. Check throughput, confirmation time, unroutable messages and out-of-order IDs. Keep the original sequential publisher when send order matters. See [publisher options](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#sender-options).

Separately, keep `UseSubscription: true` and `PrefetchCount: 32`. Compare the default per-receipt acknowledgement with `AcknowledgementBatchSize: 8` under `Receive` → `RabbitMq`. Try `Count: 10003` in the shared shape to exercise a partial final batch. Stop a reader mid-test and check redelivery on restart before accepting the larger replay window.

### Compare transaction workers

For a request and response test, use an isolated service that accepts a binary POST to `http://localhost:8080/echo` and returns the same bytes with status 200. Keep the project, entry point and hooks above. Replace the entire contents of `test.qaas.yaml` with this configuration. Change the host and port to reach your test service. Rebuild and use the [same verification commands](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#verify-run).

```yaml
MetaData:
  Team: LoadLab
  System: Echo
Storages:
  - FileSystem:
      Path: SessionDataStorage
DataSources:
  - Name: Events
    Lazy: true
    Generator: Frames
    GeneratorConfiguration: &shape
      Count: 10000
      Bytes: 1024
      ExpectedHttpStatus: 200
Sessions:
  - Name: RoundTrip
    SaveData: true
    Stages:
      - StageNumber: 2
        TimeoutAfter: 0
    Transactions:
      - Name: Echo
        Stage: 2
        DataSourceNames: [Events]
        TimeoutMs: 10000
        Parallel:
          Parallelism: 4
        Http:
          Method: Post
          BaseAddress: http://localhost
          Port: 8080
          Route: echo
          Retries: 1
Assertions:
  - Name: CheckDelivery
    Assertion: VerifyFrames
    SessionNames: [RoundTrip]
    AssertionConfiguration: *shape
```

This example sets `TimeoutAfter: 0` for its only stage. In Runner 4.12.0 an unconfigured stage waits 2,000 ms **after launching** its actions. That wait can overlap the requests and can dominate short tests. Keep any delay needed for a preceding stage to start listening. Check readiness independently.

The assertion checks the status, payload, unique IDs and response match index. Each ID equals its zero-based input index in this single iteration. As a negative control, change the expected status in a copy of the built configuration to 201 and replay `assert`. It must fail.

1. Measure one worker, then four and eight. For a starting estimate, multiply the target transactions/s by mean response time in seconds. At 1,000 transactions/s and 20 ms per response, expect about 20 requests in flight. Verify actual concurrency at the service. This estimate assumes steady load.
1. With compatible Runner and Framework packages, try `AsyncRequests: true` alongside `TimeoutMs` on `Echo`. Keep the same worker count and deadlines. This frees workers while calls wait for I/O. Compare p99, CPU, thread count and delivered requests/s on a cold start and again under sustained load. Short local calls can be faster synchronously.
1. Test `StreamInputs: true` separately on the transaction to start before all inputs are ready. Leave it off if sending any request before the full iteration is prepared would be unsafe. For a live upstream source, measure time to the first response as well as total throughput.
1. Keep `Retries: 1` for this example. That means one total attempt. When testing retries, use replay-safe operations and count attempts at the service separately from completed IDs.

See [parallel transactions](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/transactions/#tune-parallel-requests) for support requirements and how to handle a timeout.

## Tune each action and protocol

Keep one copy of your working YAML as a baseline. The following recipes show what to change in **one existing action**. Merge fields into the matching mapping. Keep credentials, input, timeouts, stages and delivery requirements fixed. Check the installed schema before using an optional field. Change one setting per trial and keep it only if the receiver confirms the same work within your latency and memory limits.

Run `dotnet run -c Release --no-build -- template test.qaas.yaml -l Information` after rebuilding. Check the effective values and look for unknown-property warnings. Runner and Framework must both support the combination. For example, a version that rejects `Chunk` on `RabbitMq` needs the single-send recipe. If the template omits an option you requested, stop the comparison until you resolve the version mismatch.

| Action          | Protocol or command and YAML                                                                                                                                        | First experiment                                                                           | Downside to check                                                                                |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| Publishers      | [Kafka](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#tune-kafkatopic)                       | Time flush with one sequential producer. Tune `LingerMs` before `BatchSize`.               | More buffering adds latency. Enqueue success can precede delivery failure.                       |
| Publishers      | [RabbitMQ](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#tune-rabbitmq)                      | Keep confirms on. Compare single sends with chunks of 32 and 128.                          | A failed chunk can be partly delivered. More channels can reorder messages.                      |
| Publishers      | [Redis](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#tune-redis)                            | Group independent pushes to one list with `CombineSameKeyWrites`.                          | Notifications and failure boundaries change. Retrying can duplicate pushes.                      |
| Publishers      | [PostgreSQL](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#tune-postgresqltable)             | Try COPY chunks of 32 then 128 rows for compatible types.                                  | A bad row can fail a whole batch. Explicit column types select row inserts.                      |
| Publishers      | [SQL Server](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#tune-mssqltable)                  | Compare bulk copies of 32 and 128 rows on a regular table.                                 | Larger in-memory tables cost RAM. Verify constraints and partial writes.                         |
| Publishers      | [Oracle](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#tune-oraclesqltable)                  | Compare 16 and 64 rows per bulk copy. Reduce the chunk for large LOBs.                     | Type support and buffer limits can require typed inserts.                                        |
| Publishers      | [MongoDB](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#tune-mongodbcollection)              | Try 16 then 64 documents. Use unordered writes only for independent documents.             | Later documents may be written after an earlier error.                                           |
| Publishers      | [Elasticsearch](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#tune-elasticindex)             | Compare 32 and 128 documents per bulk call at a fixed byte cap.                            | Individual writes may fail. Check rejections and refresh lag.                                    |
| Publishers      | [S3](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#tune-s3bucket)                            | Compare one, two and four parallel uploads with unique keys.                               | Memory grows with active bodies. Reused keys can overwrite data.                                 |
| Publishers      | [SFTP](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#tune-sftp)                              | Try a 64 KiB upload buffer, then separate publishers for independent paths.                | Each connection costs memory. Concurrent writers can overwrite files.                            |
| Publishers      | [Socket](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#tune-socket)                          | For TCP compare 64 and 256 KiB buffers. For UDP keep one message per datagram.             | Check framing at the peer. UDP can lose or reorder packets.                                      |
| Consumers       | [Kafka](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#kafka-batched-receipt-commits)          | Measure per-message commit time. If replay is safe, compare batches of 100 and 1,000.      | Crashes can replay uncommitted receipts. Commits can precede processing.                         |
| Consumers       | [RabbitMQ](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#rabbitmq-bounded-subscription)       | Try subscription mode, then sweep prefetch from 8 to 32 to 128.                            | Prefetch counts messages, regardless of size. Batched acknowledgements increase redelivery risk. |
| Consumers       | [IBM MQ](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#tune-ibmmqqueue)                       | Compare one and two readers where shared input is allowed.                                 | Readers compete for messages. Assertion failures cannot undo a read.                             |
| Consumers       | [Socket](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#tune-socket)                           | Size the receive buffer for the transfer and verify reconstructed payloads.                | TCP reads can split or combine messages. Check UDP loss separately.                              |
| Consumers       | [PostgreSQL](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#projected-and-streaming-sql-reads) | Project required columns first. Try `StreamResults` on large results.                      | Streaming holds the connection while reading and can expose partial output.                      |
| Consumers       | [SQL Server](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#tune-mssqltable)                   | Reduce selected columns, then try streaming and disjoint query ranges.                     | Slow readers can occupy connections. Overlapping ranges duplicate rows.                          |
| Consumers       | [Oracle](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#tune-oraclesqltable)                   | Exclude unused LOBs and stream large results.                                              | Preserve identifier case and required fields. A late error can follow valid rows.                |
| Consumers       | [Trino](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#tune-trinosqltable)                     | Project at the source. Compare 50 and 8 MiB read buffers.                                  | Smaller buffers can slow reads. Check scanned bytes and deadlines.                               |
| Consumers       | [Elasticsearch](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#tune-elasticindices)            | Compare `ReadBatchSize` of 500, 1,000 and 2,000 hits.                                      | Large pages need more memory and can delay the next scroll.                                      |
| Consumers       | [S3](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#tune-s3bucket)                             | Scope the prefix, enable streaming and compare one, two and four downloads.                | The slowest object delays each window. Listing and sorting still use memory.                     |
| Transactions    | [HTTP](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/transactions/#tune-http)                            | Compare two, four and eight workers, then try `AsyncRequests` at fixed concurrency.        | Rate limits and retries can inflate attempts or repeat writes.                                   |
| Transactions    | [gRPC](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/transactions/#tune-grpc)                            | Compare async unary calls and streamed input separately.                                   | HTTP/2 queueing can consume the deadline. Count missing replies.                                 |
| Transactions    | [Temporal](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/transactions/#tune-temporal)                    | Start with two workers. Add concurrency only while activity slots remain.                  | A local timeout can leave an activity running. Check IDs before retrying.                        |
| Collectors      | [Prometheus](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/collectors/#tune-prometheus)                  | Compare 30 and 60 second sample intervals for the same time range.                         | Coarser sampling can hide spikes. Aggregation can hide a slow instance.                          |
| Mocker commands | [Redis](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/mockerCommands/#tune-redis)                        | Measure discovery time across all instances before shortening the window.                  | A slow instance can miss the command.                                                            |
| Mocker commands | [ChangeActionStub](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/mockerCommands/#changeactionstub)       | Switch once per phase and wait for every intended acknowledgement.                         | A missing reply can hide a successful change. Concurrent switches can race.                      |
| Mocker commands | [TriggerAction](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/mockerCommands/#triggeraction)             | Set a finite active window and count unique events before retriggering.                    | Triggering again can restart the timer.                                                          |
| Mocker commands | [Consume](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/mockerCommands/#consume)                         | On Redis 6.2+ compare one pop with 16, then tune idle polling.                             | Batch removal is destructive. An error may strand later entries.                                 |
| Probes          | [Hook concurrency](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/probes/#concurrency)                    | Overlap independent probes in one stage. Use only concurrency options exposed by the hook. | Shared resources can race. Verify readiness before starting traffic.                             |

For automation, store the exact changed YAML paths with the [result record](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#result-contract). Reject a faster result if it drops data, changes the measured rate unit, silently narrows the query or leaves a failed action. A run ending on a read timeout can still have missing messages. Verify the final IDs even when the process exits successfully.

## Find the bottleneck

| Observation                                                                                                                                                               | Next experiment                                                                                                                                                                      | Check before keeping the change                                                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kafka send rate is high but lag grows                                                                                                                                     | Measure at the sink. Test producer `LingerMs` and `BatchSize` separately. Add group members only while partitions can be shared.                                                     | Check the final committed offset against each partition's end, consumer errors, rebalances and delivery reports. Retain the required acknowledgement and ordering settings.                                   |
| RabbitMQ reader is idle between polls                                                                                                                                     | Try `UseSubscription: true`. Sweep `PrefetchCount` from 8 to 32 to 128.                                                                                                              | Inspect ready **and** unacknowledged counts, memory, redeliveries and the last partial batch. Multiply the count by the largest payload and leave room for copies and headers. Prefetch limits messages only. |
| RabbitMQ confirmations dominate                                                                                                                                           | Compare confirmed chunks, independent channels or independent publisher actions with disjoint input shards.                                                                          | Keep confirms enabled if required. Give each shard a disjoint ID range. Verify routing and ordering.                                                                                                          |
| Database or object-store requests dominate                                                                                                                                | Project only required columns, try supported bulk/chunk operations, or limit concurrent downloads.                                                                                   | Check row counts, types, transaction boundaries, object keys, full bytes and the memory needed for each outstanding request.                                                                                  |
| HTTP, gRPC or Temporal calls dominate                                                                                                                                     | Compare a single caller with bounded parallel calls and a direct client using the same deadlines and payloads.                                                                       | Check response codes, correlated replies, cancellations and server saturation. Include worker and storage time for Temporal.                                                                                  |
| Runner CPU or memory dominates                                                                                                                                            | Profile generation, serialization, filters and storage separately. Compare `act` with assertion replay and compare a fixed body with realistic data.                                 | Record allocated bytes per completion, GC time, working set and CPU on both sides. A repeated compressible payload can overstate throughput.                                                                  |
| A [collector](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/collectors/index.md) reports a reversed time range | Check the configured offsets first. If a very short session still fails, compare UTC timestamps at full precision with elapsed time from a monotonic timer such as .NET `Stopwatch`. | A clock correction can move UTC backwards inside a VM. Check the test host's clock, keep the failed sample and repeat over a longer interval. Use elapsed time for throughput.                                |
| Worker queues grow with idle CPU                                                                                                                                          | Check blocked calls and the .NET thread-pool queue. Try fewer simultaneous actions first. If starvation persists, test a higher minimum in one isolated process.                     | Check CPU, memory, p99 and the queue over time. Remove the override if it increases contention.                                                                                                               |

For protocol-specific limits see [publishers](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/publishers/#throughput-and-compatibility), [consumers](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/consumers/#throughput-and-compatibility) and [transactions](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/transactions/index.md).

For a targeted .NET thread pool experiment, first confirm that pending work grows while CPU remains available. On .NET 10 with the portable thread pool, compare the ordinary `run` command against this Bash command on a fresh workload. `0x20` means 32 minimum worker threads. It does not set the number of workers on a QaaS action. The environment setting applies only to this invocation.

```bash
DOTNET_ThreadPool_ForceMinWorkerThreads=0x20 dotnet run -c Release --no-build -- run test.qaas.yaml -l Warning
```

## Check a sustained run

- **Budget memory first.** At 10,000 messages/s and 1 KiB for one hour, payload alone is 36.864 GB per retained copy. Input, output, metadata, protocol buffers, assertions and persisted JSON add overhead. `Lazy: true` controls generation. `SaveData: false` omits the session from the results, including data needed by later assertions. Neither setting bounds the memory used while actions run.
- **Choose evidence before scaling.** Use finite windows with complete verification or a bounded capture backed by an independent full-stream counter and integrity check. A small sample cannot prove complete delivery. Filters can remove fields your assertions need. Keep `SaveData: true` for sessions the assertion reads. Use `run` for same-process assertions when you omit the storage backend. The full `CheckDelivery` example requires every row, so leave `CaptureLimit` unset on both actions.
- **Control report size.** If you need the assertion but can omit payloads from Allure, add `SaveSessionData: false` alongside `Assertion: VerifyFrames` under `CheckDelivery`. Keep `SaveData: true` on the session. Verify the assertion still checks all IDs and the report omits `SessionData`. A reporter setting takes precedence over the assertion setting. `SaveAttachments` controls attachments from assertion hooks. Neither option limits live memory or changes data saved by `act`.
- **Exercise pauses and recovery.** Include an intentional idle period in a rehearsal. Size the first-read timeout for initialization and the later timeout for the longest legitimate gap plus scheduling delay. Check Kafka group session and poll limits separately. For example, a producer stall of 10 seconds can end a reader configured with `TimeoutMs: 5000` while the producer still has work. Keep the original timeout for an upgrade check. If a longer pause is part of the workload, measure `TimeoutMs: 20000` in a separate experiment and compare completions. Keep a separate overall test deadline. A longer timeout can extend the final idle wait. Test shutdown with pending records, verify recovery and measure duplicates.
- **Watch the trend.** Record rates, lag, latency, retries, memory, threads and open connections in equal windows. Stop at the agreed safety limits. End publishing, let the system drain, reconcile IDs and save results before removing only test-owned resources.

## Record a reproducible result

Record one row per measured trial. Keep units in the field names. Use `null` for missing measurements. Never interpret an unavailable measurement as zero.

```text
run_id,runner_version,framework_version,protocol,action,workers,payload_bytes,target_per_s,duration_s,offered,valid_unique,duplicates,missing,errors,p99_ms,backlog_start,backlog_end,peak_rss_bytes,verdict
```

Use `target_per_s` for the rate being tested in this step. Use `offered` for the count of distinct logical messages attempted in the window, including any that failed. Count retries separately. Measure `valid_unique` at the receiver over the same duration. After draining, reconcile the IDs from the full run so messages still in transit at a window boundary are accounted for.

Use these verdicts for the checked example. They are conventions for your report, separate from Runner's result states.

- `FAIL` if an action or assertion fails, an ID is missing or duplicated, a payload changes, the delivered rate falls below the step target, backlog grows persistently or a required limit is exceeded.
- `INCONCLUSIVE` if no failure is known but the run ended early or evidence needed to decide is missing. Record the gap and repeat the case.
- `PASS` only when the run completes, delivery reconciles, `valid_unique / duration_s` reaches the target and all required limits hold.

Attach the redacted resolved configuration, delivery guarantees, warm-up interval, counting method, hardware limits and command exit codes. Check the schema matching the installed packages before adding optional fields. A successful [template](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/commands/template/index.md) preview verifies configuration resolution only. Require successful actions, the intended [assertions](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/commands/assert/index.md), and a reconciled receiver count before reporting a passing throughput figure.
