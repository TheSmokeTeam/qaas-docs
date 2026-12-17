# Transactions

> TL;DR — Transactions are communication actions that both send and receive data from the system. Every transaction creates both an Input and an Output in SessionData with its own name.

Transactions are communication actions that both send and receive data from the system. Every transaction creates both an `Input` and an `Output` in `SessionData` with its own name.

Transactions represent request/response actions. At runtime a transaction resolves configured data sources, serializes each input item when needed, calls the selected transactor, records the sent item as session `Input`, and records a response as session `Output` when the transactor returns one. Input and output items receive matching indexes within each source pass. Transactions can run in fixed iterations or loop mode, sleep between iterations, and stop early when the policy chain returns false.

Use this page for behavior and YAML shape. The same action can be built in C# with the [TransactionBuilder API](https://TheSmokeTeam.github.io/qaas-docs/qaas/functions/builders/transactions/index.md); that page is the function reference for the code-first surface.

**Table Property Path** - `Sessions[].Transactions[]`

## Parallel requests and stress workloads

Transactions support `Parallel.Parallelism` in YAML and `.WithParallelism(n)` in code. Omit `Parallel` for sequential execution. A positive value bounds concurrent request/response operations within one transaction action; each worker uses the same transactor instance. Separate transaction actions have separate limits and clients. Input order, start order and completion order can differ. HTTP and gRPC match indexes identify pairs within one source pass and restart on each iteration; for looping or multi-iteration workloads, use an application correlation ID to identify requests across passes. Do not pair retained input and output by list position when responses can be absent.

By default, parallel transactions materialize the selected input for each pass before executing requests. See [streaming and asynchronous requests](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/transactions/#tune-parallel-requests) for alternatives. Use finite data-source sequences; an infinite generator cannot finish that preparation. `Iterations` counts passes through the selected input, `Loop: true` repeats passes until a policy stops, and `SleepTimeMs` pauses after each completed pass, including the final one. `SendEmptyRequest: true` supplies one bodyless GET per pass, so raising the worker count does not multiply those requests. For concurrent GET load, use a finite multi-item source or multiple independently named empty-request actions.

This session fragment posts a reusable, nonempty `Requests` source containing byte-array request bodies. It permits up to eight request/response operations, targets 100 requests/s across the action, and stops through a 60-second policy:

```yaml
Sessions:
  - Name: HttpStress
    Transactions:
      - Name: PostRequests
        Stage: 0
        DataSourceNames: [Requests]
        TimeoutMs: 5000
        Loop: true
        Parallel:
          Parallelism: 8
        Policies:
          - LoadBalance:
              Rate: 100
              TimeIntervalMs: 1000
          - Timeout:
              TimeoutMs: 60000
        Http:
          Method: Post
          BaseAddress: https://api.example.com
          Port: 443
          Route: /events
          Retries: 1
          Headers:
            Content-Type: application/json
```

```csharp
using System.Collections.Generic;
using QaaS.Framework.Policies;
using QaaS.Framework.Policies.ConfigurationObjects;
using QaaS.Framework.Protocols.ConfigurationObjects.Http;
using QaaS.Runner.Sessions.Actions.Transactions.Builders;
using QaaS.Runner.Sessions.Session.Builders;

static SessionBuilder CreateHttpStressSession(string dataSourceName, string baseAddress)
{
    var transaction = new TransactionBuilder()
        .Named("PostRequests").AtStage(0)
        .AddDataSource(dataSourceName)
        .WithTimeout(5000).InLoops().WithParallelism(8)
        .AddPolicy(new PolicyBuilder().WithLoadBalance(
            new LoadBalancePolicyConfig { Rate = 100, TimeIntervalMs = 1000 }))
        .AddPolicy(new PolicyBuilder().WithTimeout(
            new TimeoutPolicyConfig { TimeoutMs = 60000 }))
        .Configure(new HttpTransactorConfig
        {
            Method = HttpMethods.Post, BaseAddress = baseAddress,
            Port = 443, Route = "/events", Retries = 1,
            Headers = new Dictionary<string, string> { ["Content-Type"] = "application/json" }
        });
    return new SessionBuilder().Named("HttpStress").AddTransaction(transaction);
}
```

The example requires the configured data source and a compatible HTTP endpoint; replace the address and authentication as needed. For gRPC, configure its generated client/method and Protobuf input instead of HTTP, with the same action-level parallelism and policies.

Policy evaluation is serialized across workers. `Rate` is an aggregate operation target for this action, not a per-worker target. Count and rate policies count request/response operations, including operations that return no response. HTTP retries can issue multiple network attempts for one operation. An empty loop input performs no requests and does not reach policy evaluation. The timeout policy is checked after operations and does not cancel requests already in flight; `TimeoutMs` and protocol retry settings govern those calls. Operations in progress can finish after a stop condition fires.

For an unpaced capacity test, omit `LoadBalance` and retain a finite input/iteration count or stopping policy. Start with a small worker count, measure response latency and errors, and increase gradually. Multiple simultaneous actions multiply the total offered load. Runner retains inputs/outputs for assertions, so bound run duration and payload size as well as workers.

## Input selection and empty GET requests

Transactions are data-driven by default. `DataSourceNames` and `DataSourcePatterns` select the input items, and the transaction sends one request for each selected item during each `Iterations` cycle. A selector that matches no runtime data sends no requests; multiple selected items each produce a request in every cycle.

When `SendEmptyRequest` is false, which is the default, at least one selector property must be present. Omitting both selector properties, setting both to `null`, or configuring only empty YAML sequences such as `DataSourceNames: []` fails validation. Empty YAML sequences are treated as absent during configuration binding, so use `SendEmptyRequest: true` when the transaction should send a request without input data. A code-first builder accepts a non-null empty selector array, which produces no requests; it does not select a bodyless GET.

Set `SendEmptyRequest: true` to opt into one request with no entity body per `Iterations` cycle. Loop mode likewise sends one empty request per loop cycle, independently of available data sources. Empty-request mode has these constraints:

- The transaction must use `Http.Method: Get`; other HTTP methods and gRPC are rejected.
- `DataSourceNames` and `DataSourcePatterns` must be omitted, `null`, or empty. Any selector entry is rejected.
- `InputSerialize` must be omitted because there is no input body to serialize.

```yaml
Transactions:
  - Name: ReadHealth
    TimeoutMs: 5000
    Iterations: 2
    SendEmptyRequest: true
    Http:
      Method: Get
      BaseAddress: http://service.example
      Port: 8080
      Route: /health
```

The example sends exactly two bodyless `GET /health` requests. In code-first configuration, call `TransactionBuilder.WithEmptyRequest()` for the same behavior.

## Http

Sends an HTTP request and stores the HTTP response when one arrives. The protocol builds a fresh `HttpRequestMessage` for each retry, uses item metadata to override the configured URI or headers when present, captures the response body, status code, reason phrase, HTTP version, content headers, response headers, and trailing headers, and returns no output when the final attempt times out or fails with an HTTP transport exception.

**Table Property Path** - `Sessions[].Transactions[].Http`

```yaml
Http: {}
```

### Supported HTTP methods

Set `Http.Method` to one of the configuration values below.

| HTTP method | `Http.Method` value |
| ----------- | ------------------- |
| GET         | `Get`               |
| POST        | `Post`              |
| PUT         | `Put`               |
| DELETE      | `Delete`            |
| HEAD        | `Head`              |
| PATCH       | `Patch`             |
| OPTIONS     | `Options`           |

### HTTP metadata

Per-item metadata is supplied by a generator as `Data<object>.MetaData.Http`; it is not a set of extra properties under YAML `Sessions[].Transactions[].Http`.

| SDK field         | Outgoing Runner request                                      | Captured Runner response                    |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------- |
| `Uri`             | Destination override, including path and query               | Effective request URI                       |
| `Route`           | Route override when `Uri` is absent                          | Not populated                               |
| `Method`          | HTTP method token override                                   | Effective request method                    |
| `Headers`         | Content headers; non-null replaces the configured dictionary | Response content headers                    |
| `RequestHeaders`  | Request headers; non-null replaces the configured dictionary | Not populated                               |
| `ResponseHeaders` | Not a request option                                         | Response headers other than content headers |
| `StatusCode`      | Not a request option                                         | Response status                             |
| `ReasonPhrase`    | Not a request option                                         | Response reason phrase                      |
| `Version`         | Not a request version selector                               | Observed response version                   |
| `TrailingHeaders` | Not sent as request trailers                                 | Response trailers after reading the body    |
| `PathParameters`  | Values for route placeholders                                | Not populated                               |
| `QueryParameters` | Encoded query pairs appended to the destination              | Not populated                               |

A null header dictionary inherits configuration; an empty dictionary removes that category's configured defaults. Client-level JWT authentication is separate; explicitly supply `Authorization` to override it. Place `Content-Type` in `Headers`, not `RequestHeaders`. Invalid header names, values or categories fail validation in the HTTP client. Captured comma-joined header strings do not represent a lossless multivalue-header round trip.

### Destination and method selection

A generator can select the destination, method and parameter values for each item:

```csharp
new Http
{
    Route = "users/{id}",
    PathParameters = new Dictionary<string, string> { ["id"] = userId },
    QueryParameters = new Dictionary<string, string> { ["page"] = "2" },
    Method = "PATCH"
};
```

- Destination precedence: `Uri` wins over item `Route`, which wins over configured `Route`. An explicit URI bypasses path substitution, including when replaying captured metadata. Relative `Uri` values resolve against the configured base **directory** using normal URI resolution.
- Routes append to the configured base path with one boundary slash. An absolute or authority-relative route is rejected; use `Uri` when changing the destination authority. An explicit configured port overrides the base URI's port; `Port: null` uses the port from `BaseAddress`. The configured default is 8080.
- `{name}` placeholders are substituted only in the path. Values are unescaped strings and are encoded as individual segments. Missing/null values and path-parameter values exactly equal to `.` or `..` fail before network I/O; extra dictionary keys are allowed. This check applies to substituted `PathParameters` values. Literal dot segments in `Route` are not rejected and may be normalized by URI resolution, so validate dynamic routes separately when they must stay under the configured base path. Query text is not a path template.
- `QueryParameters` are encoded and appended to the selected destination, including an explicit `Uri`. Existing pairs are retained, including duplicate keys. Null/empty dictionaries add nothing; empty string values are allowed, null values are rejected. The dictionary cannot itself represent repeated keys.
- Null `Method` inherits the action method. Other values must be valid HTTP method tokens. Each retry resolves metadata into a fresh request without changing shared configuration or the metadata dictionary. The configured method applies when item `Method` is null.
- Response metadata also captures the effective request `Uri` and `Method`. `Version`, status and response header fields remain observations, not outgoing request controls.
- `Retries` counts total attempts, including the first. HTTP error statuses are returned as responses; only transport exceptions and timeouts trigger retries. Invalid metadata fails before sending.

### HTTP PATCH

Configure an HTTP PATCH transaction with the content type required by the endpoint:

```yaml
Http:
  Method: Patch
  BaseAddress: https://api.example.com
  Port: 443
  Route: /items/42
  Headers:
    Content-Type: application/merge-patch+json
```

Supply the patch document through the transaction's selected data source and input serializer. The request sends that payload with the configured content headers and request headers, and captures the response body and status metadata. Use `application/json-patch+json` when the API expects a JSON Patch operations array instead of a Merge Patch document. The per-message metadata override `MetaData.Http.Method = "PATCH"` selects PATCH for an individual item. Retry settings behave as described above for the HTTP transactor.

## Grpc

Invokes a gRPC method with Protobuf message input and output. The protocol loads the configured assembly, resolves the generated service client and RPC method, calls it with a deadline based on the action timeout, stores the returned `IMessage` as output, and returns no output when the call deadline is exceeded.

**Table Property Path** - `Sessions[].Transactions[].Grpc`

```yaml
Grpc: {}
```

Data Structure

```yaml
Body: <Google.Protobuf.IMessage>
```

```yaml
Body: <Google.Protobuf.IMessage>
```

## Temporal standalone activities

Use a Temporal transaction to test **one registered activity per input**. For example, a worker registers an activity named `Echo` that accepts a string and returns `"dotnet:" + input`. Runner can send `alpha` and `beta`, wait for the two results and give a QaaS assertion the original inputs alongside `dotnet:alpha` and `dotnet:beta`.

### Prepare the service and worker

Runner 4.11.1 and Framework 1.9.1 include this transaction. The service must support standalone activities. An *activity* is a named function in a worker process. The worker polls a task queue in a namespace. Runner sends requests to the Temporal frontend, and the service dispatches them to that worker. Set `ActivityName` to the **registered name**, which can differ from the C# method name. Use the frontend's gRPC address in `TargetHost`; the web UI and the worker's own address serve different purposes.

Confirm that the frontend permits starting standalone activities and reading their results in the selected namespace. Omitting `Tls` selects plaintext gRPC for a local development frontend. For an encrypted connection, set `Tls: true` inside `Temporal`. The worker configures its own connection to the frontend.

#### Connect with TLS or mutual TLS

With `Tls: true` alone, Runner verifies the frontend certificate against the SDK's default trust roots. Set `TargetHost` to the DNS name and port of the TLS listener. The certificate must cover that name, or the IP address if you connect by IP. When your on-premises CA is outside the default trust store, mount its public PEM trust bundle on the Runner machine and set `TlsCertificates.ServerRootCaPath`.

For mutual TLS, also mount the client certificate chain with the client leaf certificate first and its matching unencrypted PEM private key. The listener must trust the CA that issued the client certificate. These fields belong under the transaction's `Temporal` configuration:

```yaml
Temporal:
  TargetHost: temporal.internal:7233
  Namespace: default
  TaskQueue: qaas-native
  ActivityName: Echo
  ScheduleToCloseTimeoutMs: 120000
  Tls: true
  TlsCertificates:
    ServerRootCaPath: /run/temporal/ca.pem
    ClientCertificatePath: /run/temporal/client.pem
    ClientPrivateKeyPath: /run/temporal/client.key
```

For server-authenticated TLS, omit both client fields. For default trust, omit `ServerRootCaPath`. The certificate settings require `Tls: true`. Supply file paths in YAML and grant the Runner process read access to the mounted files. Keep private-key contents in the mount. For a .NET worker, set `TemporalClientConnectOptions.Tls` to a `TlsOptions` instance. Its corresponding properties are `ServerRootCACert`, `ClientCert` and `ClientPrivateKey` and take PEM file bytes. Give the worker its own authorized client identity when the listener requires mTLS.

For a local plaintext test with Temporal CLI 1.10.1, start a development service with standalone activities enabled:

```sh
temporal server start-dev --ip 127.0.0.1 --port 7233 --dynamic-config-value activity.enableStandalone=true
```

In a .NET console project with the `Temporalio` package (the Runner integration uses 1.22.0), save the following as `EchoActivities.cs`:

```csharp
using Temporalio.Activities;

public static class EchoActivities
{
    [Activity("Echo")]
    public static string Echo(string input) => "dotnet:" + input;
}
```

Save the worker entry point as `Program.cs` in the same project. Start it before running the QaaS session and leave it polling until the session finishes. Press Ctrl+C to stop it.

```csharp
using Temporalio.Client;
using Temporalio.Worker;

using var shutdown = new CancellationTokenSource();
Console.CancelKeyPress += (_, e) =>
{
    e.Cancel = true;
    shutdown.Cancel();
};
var client = await TemporalClient.ConnectAsync(new("localhost:7233") { Namespace = "default" });
using var worker = new TemporalWorker(client,
    new TemporalWorkerOptions("qaas-native").AddActivity(EchoActivities.Echo));
try
{
    await worker.ExecuteAsync(shutdown.Token);
}
catch (OperationCanceledException) when (shutdown.IsCancellationRequested)
{
    // Ctrl+C requested a graceful worker shutdown.
}
```

### Deploy inside an air gap

The running transaction needs the internal Temporal frontend and a polling worker. Small payloads can stay entirely within Temporal. If you enable S3 offload, both client and worker also need the internal object-store endpoint. Other actions, reporters, hooks or logging sinks in your test may have their own destinations. The example below uses local reporting and disables remote log shipping.

For the portable, framework-dependent deployment below, install the .NET 10 runtime for the host operating system and architecture. For a RID-specific or self-contained publish, also stage the SDK runtime and app-host packs for that target before restore. The `Temporalio` NuGet package carries a native bridge. Keep the native runtime assets with the published application. On Linux, install it on a filesystem that permits executable mappings. If the loader reports `failed to map segment from shared object` for `libtemporalio_sdk_core_c_bridge.so`, check the deployment mount for `noexec` and move the publish directory to an approved application mount. The test host does not need the Temporal CLI when it uses an existing service.

To **build from source** inside the air gap, stage the .NET 10 SDK and a local NuGet source first:

1. Use `qaas-packages.zip` and `not-qaas-packages.zip` from the PackageMirror release containing your Runner and Framework versions. The second archive supplies third-party dependencies, including the Temporal SDK, S3 driver and AWS SDK. Import the `.nupkg` files from both archives into an internal NuGet server, or collect them in one flat directory. Pointing NuGet at the archive's parent folder does not make its nested packages discoverable.
1. Add your site's matching `QaaS.Configuration` package to the local source. Framework Executions 1.9.1 requests version 1.0.3, and PackageMirror intentionally excludes it. Include any extra packages your worker and custom hooks use.
1. Put a `NuGet.airgap.config` alongside the test project. Point the source at your internal package folder or internal NuGet server. The example uses a folder containing the staged packages.

```xml
<configuration>
  <packageSources>
    <clear />
    <add key="on-prem" value="/srv/nuget/qaas" />
  </packageSources>
  <fallbackPackageFolders><clear /></fallbackPackageFolders>
</configuration>
```

With a fresh package directory, restore from the local source and publish. Substitute your project filename. The example uses a feed without an advisory service; perform your organization's dependency audit when preparing the offline feed.

```sh
dotnet restore MyTest.csproj --configfile NuGet.airgap.config --packages ./offline-packages --no-http-cache -p:NuGetAudit=false
dotnet publish MyTest.csproj -c Release --no-restore -o ./published
```

Copy the publish directory and the test YAML to the Runner host. From the directory containing the YAML, run `dotnet ./published/MyTest.dll run echo.qaas.yaml --send-logs false`. If you use a separate .NET worker, restore and publish its project from the same local source. The operator of an existing worker can instead confirm its namespace, queue, activity name and payload contract.

### Run a complete session

In your .NET 10 test project, install the Runner package. It brings in the matching Framework dependency.

```sh
dotnet add package QaaS.Runner --version 4.11.1
```

Add these two public hooks to your test project. The generator supplies two distinct inputs. The assertion checks for session failures, verifies that both replies arrived and matches each reply to its input by `IoMatchIndex`. It also checks that the sent and received records refer to the same activity execution.

```csharp
using System.Collections.Generic;
using System.Collections.Immutable;
using System.Linq;
using QaaS.Framework.SDK.DataSourceObjects;
using QaaS.Framework.SDK.Hooks.Assertion;
using QaaS.Framework.SDK.Hooks.Generator;
using QaaS.Framework.SDK.Session.DataObjects;
using QaaS.Framework.SDK.Session.SessionDataObjects;

public sealed class EchoInputs : BaseGenerator<object>
{
    public override IEnumerable<Data<object>> Generate(
        IImmutableList<SessionData> sessions, IImmutableList<DataSource> sources)
    {
        yield return new Data<object> { Body = "alpha" };
        yield return new Data<object> { Body = "beta" };
    }
}

public sealed class CheckEcho : BaseAssertion<object>
{
    public override bool Assert(
        IImmutableList<SessionData> sessions, IImmutableList<DataSource> sources)
    {
        var session = sessions.Single();
        if (session.SessionFailures.Count > 0)
        {
            AssertionMessage = session.SessionFailures.First().Reason.Message;
            return false;
        }

        var sent = session.Inputs!.Single(action => action.Name == "invoke-echo").Data;
        var received = session.Outputs!.Single(action => action.Name == "invoke-echo").Data;
        var expected = sent.ToDictionary(item => item.MetaData!.IoMatchIndex!.Value);

        foreach (var reply in received)
        {
            if (reply.MetaData?.IoMatchIndex is not int index ||
                !expected.Remove(index, out var request) ||
                request.MetaData?.Temporal is not { } execution ||
                reply.MetaData.Temporal != execution ||
                !Equals(reply.Body, "dotnet:" + request.Body))
            {
                AssertionMessage = "An echo reply had an unexpected index, execution ID or body.";
                return false;
            }
        }

        AssertionMessage = $"Received {received.Count} replies for {sent.Count} inputs.";
        return sent.Count == 2 && expected.Count == 0;
    }
}
```

Save the following configuration as `echo.qaas.yaml` in the test project. `DataSourceNames` selects the generator output. `Transactions[].Name` identifies the input and output collections exposed to assertions. `Temporal.ActivityName` selects the remote operation.

```yaml
MetaData:
  Team: example
  System: echo-worker

DataSources:
  - Name: echo-inputs
    Generator: EchoInputs

Sessions:
  - Name: native-activity-test
    Transactions:
      - Name: invoke-echo
        DataSourceNames: [echo-inputs]
        Parallel:
          Parallelism: 2
        TimeoutMs: 30000
        Temporal:
          TargetHost: localhost:7233
          Namespace: default
          TaskQueue: qaas-native
          ActivityName: Echo
          ScheduleToCloseTimeoutMs: 120000

Assertions:
  - Name: check-echo
    Assertion: CheckEcho
    SessionNames: [native-activity-test]
```

Run the session from the QaaS test project while the worker is polling:

```sh
dotnet run --no-restore -- run echo.qaas.yaml --send-logs false
```

A successful run reports two matching replies and exits with code 0. Each input and output has a timestamp and, with the default data filters, `MetaData.Temporal.ActivityId`, the accepted `RunId` when available, and `MetaData.IoMatchIndex`. Keep the body and metadata in both data filters when using the example assertion.

### Configure the same action in C

Add the following transaction to the session builder used by your test. Use the same data source and assertion as in the YAML example. `WithTimeout` configures the local wait, and `Configure` selects the protocol.

```csharp
using QaaS.Framework.Protocols.ConfigurationObjects.Temporal;
using QaaS.Runner.Sessions.Actions.Transactions.Builders;
using QaaS.Runner.Sessions.Session.Builders;

static void AddEchoTransaction(SessionBuilder session)
{
    session.AddTransaction(new TransactionBuilder()
        .Named("invoke-echo")
        .AddDataSource("echo-inputs")
        .WithParallelism(2)
        .WithTimeout(30000)
        .Configure(new TemporalTransactorConfig
        {
            TargetHost = "localhost:7233",
            Namespace = "default",
            TaskQueue = "qaas-native",
            ActivityName = "Echo",
            ScheduleToCloseTimeoutMs = 120000
        }));
}
```

### Match the worker's argument and result types

By default each selected QaaS body supplies **one positional argument**. An array stays one array and a null body stays one null argument. For a worker with two parameters, set `Temporal.ConfigurationDataSource` as shown below. Supply a data source, select exactly one protocol and omit `InputSerialize`, `OutputDeserialize` and `SendEmptyRequest`. Temporal handles conversion at the client boundary.

| Worker result                                 | Body available to the assertion                                                                         |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| String                                        | A .NET `string`                                                                                         |
| JSON object or array                          | A `System.Text.Json.JsonElement`. Use `GetProperty` or `EnumerateArray` to inspect it.                  |
| JSON number or Boolean                        | A `JsonElement`. Use the accessor that matches the worker contract, such as `GetInt32` or `GetBoolean`. |
| Binary payload with the SDK's binary encoding | A `byte[]`                                                                                              |
| Successful null or void result                | An output record with a null body. A failed call is reported as a session failure.                      |

Each iteration starts a new execution for every selected input. With the example's two inputs, `Iterations: 2` produces four starts and four expected replies. Adjust the assertion's expected count accordingly. Match indices are unique within a Temporal transaction across its iterations. A new action or run has its own indices. Use the activity and run IDs to look up an individual execution in Temporal. Each pending activity occupies a Runner parallelism slot until the call returns, and Runner retains session data for assertions.

### Send input and configuration as two arguments

Use Runner 4.11.1 with Framework 1.9.1 or later. Check that your Runner schema lists `ConfigurationDataSource` under `Temporal`. Runner 4.11.0 with Framework 1.9.0 can ignore the field and send only one argument.

For a worker registered as `Process(input, configuration)`, put the input source in `DataSourceNames` and set `Temporal.ConfigurationDataSource` to the exact name of the configuration source. Listing both sources in `DataSourceNames` alone starts a separate activity for each item.

This example uses the [FromFileSystem generator](https://TheSmokeTeam.github.io/qaas-docs/generators/availableGenerators/FromFileSystem/overview/index.md) from `QaaS.Common.Generators`. Start with these two files in separate directories under your working directory.

| File                      | Contents                  |
| ------------------------- | ------------------------- |
| `inputs/request.json`     | `{"id":123,"score":0.98}` |
| `settings/component.json` | `{"threshold":0.95}`      |

Use `Deserialize` on each **data source** to convert the file bytes into a JSON value before Temporal encodes the arguments.

```yaml
MetaData:
  Team: example
  System: scoring-worker

DataSources:
  - Name: requests
    Generator: FromFileSystem
    GeneratorConfiguration:
      FileSystem:
        Path: inputs
    Deserialize:
      Deserializer: Json
  - Name: component-settings
    Generator: FromFileSystem
    GeneratorConfiguration:
      FileSystem:
        Path: settings
    Deserialize:
      Deserializer: Json

Sessions:
  - Name: score
    Transactions:
      - Name: invoke-process
        DataSourceNames: [requests]
        TimeoutMs: 60000
        Temporal:
          TargetHost: localhost:7233
          Namespace: default
          TaskQueue: qaas-native
          ActivityName: Process
          ConfigurationDataSource: component-settings
          ScheduleToCloseTimeoutMs: 30000
```

A matching .NET worker can register this method in place of `Echo` in the example above.

```csharp
[Temporalio.Activities.Activity("Process")]
public static bool Process(System.Text.Json.JsonElement input, System.Text.Json.JsonElement configuration) =>
    input.GetProperty("score").GetDouble() >= configuration.GetProperty("threshold").GetDouble();
```

The example starts one activity and returns `true`. Add 99 more request files and one iteration starts 100 activities. Runner reads the shared configuration once per action and passes it second on every call, including parallel calls and repeated iterations. Assertions still see the original request as the session input.

The configuration name must identify exactly one source yielding exactly one item. A missing or duplicate name, an empty source or multiple items fail before dispatch. Runner excludes the configuration source even when an input name or pattern selects it. Select at least one other source for the primary input. To call a one-parameter worker, omit `ConfigurationDataSource`.

### Configure S3 for large bodies

Add the following block **inside `Temporal`** when a request or reply can exceed the service payload limit. Provision a bucket and configure the worker's Temporal data converter to use compatible external storage. Both processes need network access, credentials that can perform their respective bucket and object operations, and access to any bucket encryption keys. Keep the objects available until both sides have finished reading them.

```yaml
S3:
  StorageBucket: temporal-payloads
  ServiceURL: ${variables:temporalS3Endpoint}
  ForcePathStyle: true
  Region: ${variables:temporalS3Region}
  AccessKey: ${variables:temporalS3AccessKey}
  SecretKey: ${variables:temporalS3SecretKey}
```

Supply the referenced variables through your deployment's secret and configuration mechanism. For a local QaaS variables file, put the four `temporalS3...` keys under a top-level `variables:` mapping. Pass its path with `-w`, for example `dotnet run --no-restore -- run echo.qaas.yaml -w Variables/local.yaml --send-logs false`. `ServiceURL` is the S3 endpoint, and `StorageBucket` is the existing bucket name. `ForcePathStyle` defaults to true and is useful for local S3-compatible services. Whenever you configure `Temporal.S3`, set `Region` to the signing region your endpoint expects and configure the worker with the same value. Runner rejects a missing, empty or whitespace-only region before creating the S3 client, even if `AWS_REGION` is set. For inline payloads, omit the entire `S3` block. Inline transactions require no region.

For the .NET worker above, reference `Temporalio.Extensions.Aws.S3Driver.AwsSdk` 1.22.0 and the same `AWSSDK.S3` version as the Runner deployment. Add the namespaces `Amazon.S3`, `Temporalio.Converters`, `Temporalio.Extensions.Aws.S3Driver` and `Temporalio.Extensions.Aws.S3Driver.AwsSdk`. Replace the worker's `ConnectAsync` statement with the following code. These environment variable names belong to this worker example. Set their values from your on-prem configuration and secret store.

```csharp
static string Setting(string name) =>
    Environment.GetEnvironmentVariable(name) ?? throw new InvalidOperationException($"Missing {name}");

using var store = new AmazonS3Client(Setting("ECHO_S3_ACCESS_KEY"), Setting("ECHO_S3_SECRET_KEY"),
    new AmazonS3Config
    {
        ServiceURL = Setting("ECHO_S3_ENDPOINT"),
        AuthenticationRegion = Setting("ECHO_S3_REGION"),
        ForcePathStyle = true
    });
var driver = new S3StorageDriver(new AwsSdkS3StorageDriverClient(store), Setting("ECHO_S3_BUCKET"));
var client = await TemporalClient.ConnectAsync(new("localhost:7233")
{
    Namespace = "default",
    DataConverter = DataConverter.Default with { ExternalStorage = new ExternalStorage(driver) }
});
```

The driver checks an object with `HeadObject` before storing it. For a worker and Runner that each write and read large payloads, grant the equivalent of `GetObject` and `PutObject` on the objects, and `ListBucket` on the bucket. Without bucket listing permission, a missing key can appear as a 403 during the existence check. A consumer that only reads existing payloads needs object read access.

For two-argument activities, the SDK evaluates each argument and the result separately. A small request can stay inline while a large configuration travels through S3. To verify both arguments, send a 3 MiB JSON request and a distinct 3 MiB configuration to a worker that returns a distinct large result. Check the decoded values and a successful PUT and GET for each of the three objects. Runner reuses the configuration value in memory. Each activity still sends both arguments.

With this configuration, the SDK offloads each encoded payload **at or above 256 KiB**, counting metadata and any codec output. Payloads below that size stay inline. A 256 KiB JSON document and a 256 KiB encoded payload can measure differently. Runner resolves a large result before recording it, so the same assertion compares small and large values. To verify both directions in a test bucket, use a 3 MiB argument, return a distinct value of at least 3 MiB, compare the entire result and check the bucket access log for a successful PUT and GET for each object. Provision the bucket before running the test. Runner does not create it.

The S3 access-key pair authenticates object storage requests. The SDK labels the S3 driver experimental in 1.22.0. Keep client and worker compatible when upgrading, especially if stored results may outlive a deployment.

### Choose timeouts and interpret failures

`TimeoutMs` and `ScheduleToCloseTimeoutMs` are positive integer milliseconds. Runner applies `TimeoutMs` to the start acknowledgement, then starts a fresh wait of up to `TimeoutMs` for the accepted activity's result. With the example settings, acknowledgement can take up to 30 seconds and the result wait another 30 seconds. Temporal independently enforces the 120-second schedule-to-close budget, including queue time and remote retries.

At Information level, follow one invocation by its `ActivityId`. The start event names the activity and task queue. The acceptance event adds the `RunId` and marks the start of the result wait. The completion event reports elapsed milliseconds from the start through result decoding. At Debug level, the configuration event shows the namespace, queue, both timeout budgets, and whether external storage is enabled.

A Warning identifies a local timeout or shutdown and the wait it interrupted. An Error identifies the failed stage (`start`, `result`, or `decode`) and its classified cause. A run ID of `unknown` means the client has not received the acknowledgement. These lifecycle events omit argument and result bodies, S3 credentials, and raw remote exception messages.

| Observation                                                              | How to investigate                                                                                                                                                                                                  |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TLS certificate file or identity validation failed during setup          | Check the named configuration field, its mount and read permissions. Use a PEM certificate chain and matching private key for mTLS. Keep the key out of diagnostic output.                                          |
| TLS server certificate is untrusted, expired, or has a hostname mismatch | Check the issuing CA bundle, validity dates, system clock, and whether the certificate covers the host in `TargetHost`.                                                                                             |
| TLS connection closed while starting the activity                        | Check the listener address and its logs. A listener that requires mTLS can close the connection for a missing or rejected client certificate. Check the client chain and key and the listener's trusted client CAs. |
| Local wait expired during start                                          | Use the logged activity ID to check whether Temporal accepted the request. An acknowledgement can be lost. Runner sends one start per input and iteration. Rerunning the test creates new IDs.                      |
| Local wait expired after acceptance, or Runner exited                    | Look up the activity ID and run ID. Accepted work can still finish under its remote timeout. For a slow activity, increase the local wait if the test needs its final result.                                       |
| Remote activity timeout                                                  | Check the reported timeout type and the queue's pollers. Verify that the worker uses the configured namespace and queue, then inspect execution duration and retries.                                               |
| Remote application failure                                               | Check the worker's execution history for the recorded IDs. Runner observes the terminal outcome after Temporal applies the activity's remote retry policy.                                                          |
| Service RPC error                                                        | Check the reported phase and RPC status, the service address, namespace and the access requirements of your deployment.                                                                                             |
| S3 failure or decode failure                                             | Check which side wrote the argument or result, the endpoint, signing region, permissions and object lifetime. For decode errors, compare the worker's payload encoding with the client's converter.                 |

## Tune parallel requests

For a [stress test](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/index.md), set `Parallel.Parallelism` to cap concurrent requests. Start with a small limit and track outstanding calls, timeouts and response latency. By default, parallel transactions prepare the entire input iteration before sending.

When the installed Runner schema exposes these fields, configure them on the transaction alongside `Parallel`.

- `AsyncRequests: true` awaits transport I/O for HTTP, unary gRPC and Temporal transactions. It defaults to `false`. Keep `Parallel.Parallelism` fixed to compare the two paths. Omitting `Parallel` keeps the requests sequential. A custom transactor must expose a public instance `TransactAsync(Data<object>)` returning `Task<Tuple<DetailedData<object>, DetailedData<object>?>>`. A gRPC client must expose the unary `RpcNameAsync(request, CallOptions)` overload. A missing method fails the action. See the [HTTP example](https://TheSmokeTeam.github.io/qaas-docs/qaas/quickStart/stressTesting/#http-example).
- `StreamInputs: true` (off by default) feeds requests to workers as data is generated. Use a lazy data source to avoid buffering in the generator. A later generator or serialization error can occur after earlier requests reached the service. Leave it off when preparation must succeed for the entire iteration before the first call.
- `CaptureLimit` bounds the number of completed requests and their available responses retained for live readers, storage and assertions across the action. Omit it to keep all. Zero retains none. Requests, deserialization and policies still run. A timeout may leave a retained input without a response. Correlate by ID when checking parallel work.

Keep request deadlines and retry settings unchanged during a comparison. A final HTTP transport timeout or gRPC deadline can leave an input without a response. An HTTP error status is still a response. A Temporal local timeout fails the action and an accepted activity may still complete remotely. Check its activity and run IDs before considering a retry.

## Tune transactions by protocol

Merge one example into an existing `Sessions[].Transactions[]` item. Keep the same `TimeoutMs`, payloads and destination. Start with the default sequential path, then compare two, four and eight workers. At each step compare synchronous and [asynchronous requests](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/transactions/#tune-parallel-requests) at the same worker count. Count requests at the service, including attempts that no longer have a waiting client.

### HTTP requests

```yaml
Parallel: {Parallelism: 4}
AsyncRequests: true
Http:
  Retries: 1
```

Use multiple inputs so all workers have work. `Retries` counts total attempts and defaults to one. A higher value can repeat a request after a transport failure or timeout, with `MessageSendRetriesIntervalMs` (default 1,000 ms) between attempts. Use idempotency keys for replayable writes. Measure status codes, unique successes and missing responses separately. Check server connection and rate limits before adding workers.

### Unary gRPC calls

```yaml
Parallel: {Parallelism: 4}
AsyncRequests: true
StreamInputs: true
```

Keep the existing `Grpc` mapping, including the generated service and method. Test `AsyncRequests` first with the unary async overload. Try streaming input separately for a lazy generator. This still sends one unary RPC per item. Measure concurrent calls and queueing on the HTTP/2 connection. A missed deadline can leave an input without a reply. Other RPC errors can fail the action.

### Temporal standalone activities

```yaml
Parallel: {Parallelism: 2}
AsyncRequests: true
```

Use `AsyncRequests: true` only with a Framework.Protocols package that exposes a public `TransactAsync` on `TemporalProtocol`. Framework 1.9.1 supports shared configuration but requires synchronous calls, so omit `AsyncRequests` with that version.

Keep the required `Temporal.ScheduleToCloseTimeoutMs` and transaction `TimeoutMs` unchanged. Increase parallelism only while workers have free slots. Check task queue delay, execution attempts and completed activity IDs. Runner applies a fresh local timeout to result retrieval after acceptance. A failed local wait can leave work running remotely. Inspect its state before replay. Include serialization and [S3 transfers](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/types/transactions/#temporal-storage) for both the input and any shared configuration on every call.

## See also

- [Sessions](https://TheSmokeTeam.github.io/qaas-docs/qaas/userInterfaces/runner/configurationSections/sessions/overview/index.md)
